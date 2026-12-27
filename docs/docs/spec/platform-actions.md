# Platform Actions (Preview)

!!! warning "Preview"
    The platform interface works in 1.1.0, but it may still change. This covers
    `api.platform.v1`, the standard Actions (`action.*`), their messages, the
    Executor component and the SDK classes for them. If you build a product on it,
    expect to adapt it when you upgrade. Direct API bindings are not affected.

An App can use one `api.platform.v1` binding to discover and invoke a
Compound's capabilities. The Compound exports that API from a Component
implementing `component.platform_executor.v1`. The Executor selects local
providers and owns resource reservations. The same App can transfer a part
using a robot arm in one deployment and a conveyor in another.

```text
app.production.platform
    -> compound.cell.platform
        -> component.arm.platform_executor
            -> transfer, presence, mode
```

This interface is opt-in. Existing direct API bindings continue to work. The first implementation uses typed Procedures for requests, replies
and polling. No Event stream is required for recovery.

## Declare the two sides

The [Cleaner tutorial](../tutorials/define-platform.md) uses this interface
for teleoperation, goal navigation and learned exploration. Its executor
services all three Apps with the same catalog.

The App declares its Action IDs directly on each platform requirement in
its subsystem manifest. Each ID refers to a versioned Action in the public
or vendor dictionary.

```yaml
requires:
  platform:
    contract: api.platform.v1
    required: true
    actions:
      required:
        - action.material.transfer.v1
        - action.cell.workpiece_presence.v1
      optional:
        - action.cell.mode.v1
```

The outer `required` boolean controls whether the binding must be connected.
The inner `actions.required` list must be satisfied whenever the binding is
connected. The App can use entries in `actions.optional` when they are
compatible and permitted. Each binding has its own `actions` mapping.
Omitted lists are empty. `actions: {}` selects no Actions. Duplicate IDs,
overlapping lists and declarations on providers or exports are invalid.

The Compound selects an API from its required bundle.

```yaml
requires:
  executor:
    contract: component.platform_executor.v1
exports:
  platform:
    contract: api.platform.v1
    from:
      requirement: executor
```

The Component declares a catalog next to its subsystem manifest.

```yaml
platform:
  catalog: cell-catalog.yaml
provides:
  platform_executor:
    contract: component.platform_executor.v1
```

In `cell-catalog.yaml`, providers are names in the Executor's provider
map. Every writer declares at least one exclusive resource. This example
omits the optional mode Action.

```yaml
kind: platform_catalog
version: 1
entries:
  - id: action.material.transfer.v1
    provider: arm
    resources: [arm, transfer_zone]
  - id: action.cell.workpiece_presence.v1
    provider: arm
    resources: []
```

The Python SDK loads a deployment also when a catalog or an App names an Action that
this process has no definition for, for example a vendor Action of another package. It
logs a warning and ignores the entry. Loading fails only when a binding requires that
Action. A subsystem still needs the definition of every required Action in its own manifest.

`r2kernel deploy validate` checks the resolved provider. `r2kernel deploy plan`
reports selected Actions and unavailable optional entries. Mandatory definitions
and payload layouts must match on both sides. At runtime the client intersects
the authorized catalog with the App's declarations. A missing mandatory Action
prevents client initialization. Treat changes to published Action definitions,
including semantics, as versioned changes. The definition hash covers the
complete canonical Action document. Each nested R2DEF message has a separate
codec fingerprint.

## Choose the behavior

| Kind | Example | Completion or validity rule |
| --- | --- | --- |
| Observation | `action.cell.workpiece_presence.v1` | Read a named station. Check the observation timestamp and revision. |
| Task | `action.material.transfer.v1` | Submit once, follow the task ID, then confirm the actual item at its destination. |
| State | `action.cell.mode.v1` | Compare the desired revision before writing. Read the controller's observed mode separately. |
| Session | `action.mobility.drive_reference.v1` | Open a lease and send increasing sequences. The device expires the last reference independently. |

The [API reference](api-contract-reference.md) lists the procedures and
the [message index](message-index.md) describes the envelopes. The Action
selects the inner message for input, feedback, result or observation.
The Python SDK defaults to 8 KiB per nested message, 16 KiB per envelope,
32 entries per page, a 3 second acceptance window and at most a 1 second
lease. Configure matching `Limits` on both sides within the transport budget.
Keep large sensor streams on their existing typed paths.

## Implement a client or provider

The Procedure name selects the `request_fields` and `item_fields` rules
defined in the API. All non-optional R2DEF fields are always required.
For all other fields, `required` means present, `optional` permits omission,
`one_of` requires exactly one selection and `together` requires all or none.
Omit every other field. For example, call `get_task` with either `task_id`
or `request_key`. A successful single-item call has one entry in `items`.
Catalog and task list pages may be empty. Pass a returned `cursor` with the
same `generation` on the next page. Stop when the reply omits the cursor.

1. Call `describe_catalog` with the intended `platform_id`. An empty
   `ledger_id` is permitted for first discovery. Pin the returned ledger ID.
   Compare the Action kind, definition hash and fingerprints before use.
   The fingerprints field contains a compact JSON object with sorted
   direction names and the corresponding native message fingerprints.
2. For a transfer, encode `msg.material.transfer.v1/TransferRequest` with
   R2DEF into `payload`. Send the Action ID, definition hash and a stable
   request key with `submit_task`. Use `get_task` to read the current snapshot.
   Decode `progress` with the Action's feedback type and the final `payload`
   with its result type. Inspect `ok` and `code` before reading any items.
3. A state write compares `revision` with the current desired revision. On a
   state observation, `revision` identifies the measurement, `sequence` is
   the desired revision and `state` describes progress toward that target.
4. Open a session with the current generation and a lease in milliseconds.
   Retain the session ID and generation. Increase `sequence` with every new
   reference and discard references after `expires_ns`. Times are nanoseconds
   on the synchronized R2Kernel clock.

### Rules for a provider

- Return promptly. One slow call delays all other devices of the same Executor.
- `update_session` and `expire_session` return `None`. An exception or any other
  value, also `False`, means that the device did not confirm.
- `cancel` can name a task whose outcome is unknown, also a task from before a restart
  that this provider process has never seen. Stop the device anyway. When `cancel` fails
  or answers `reconciliation_required`, the Executor asks `reconcile` in the same step.
  It repeats both in every `tick()` until the task has ended, so repeating a stop must
  be safe.
- End a state change as `failed` after your own time limit. No App can cancel it, and it
  keeps its resources while `reconcile` answers `running`.
- The Executor calls `expire_session` again until the stop is confirmed. The first
  retry is in the next `tick()`. The pause then grows from 0.1 to 2 seconds, and one
  `tick()` retries one device. Repeating a stop must therefore be safe.
- A provider may call `cancel_tasks_and_sessions()`, but not `tick()` or `close()`.

### Time limits

- A lease ends when the platform clock or the monotonic clock of the Executor reaches
  its end, whichever comes first. Setting the clock back does not extend a lease.
- A queued task or state change that cannot start before `deadline_ns` ends as `failed`
  with the error `expired`. Nothing was sent to the device. Call `tick()` well within
  the 3 second acceptance window.
- The Executor accepts a deadline up to 50 ms beyond its acceptance window, because the
  clock of the App can be slightly ahead. It keeps each nonce until that deadline.
- While the clock is not synchronized, the Executor ends open leases and starts no work.
  `get_task`, `cancel_task`, `get_session` and `close_session` still work, so an App can
  always stop its own work. The deadline is not checked then. The signature, the
  ownership check and the nonce still protect these calls. Each one only reads or stops
  one item, so a late or repeated call cannot start a motion.

### Signed envelopes

Each call has a fresh 16-byte nonce encoded as lowercase hexadecimal and
an acceptance deadline in `deadline_ns`. Use the credential selected by
`key_id` for both directions. For the signature calculation, encode the
entire message with 64 ASCII zero characters in its `signature` field.
Prefix the resulting bytes with these four NUL-terminated ASCII strings,
in order.

1. `api.platform.v1`
2. The exact Procedure name
3. `msg.platform.v1/Request` or `msg.platform.v1/Reply`
4. An empty string for a request, or the request nonce for its reply

Compute HMAC-SHA-256 over the prefix and encoded message. Store the digest
as 64 lowercase hexadecimal characters. Verify the signature and platform
and ledger identities before using the reply. The shared Python and C++
test vectors cover discovery, submission, progress, completion and a
`not_found` reply.

### Codes and states

A refused call has `ok: false` and one of these values in `code`. The clients raise
`PlatformError` with the same value. Treat a code that you do not know as a refusal.

| `code` | Meaning and what to do |
| --- | --- |
| `invalid_argument` | A field is missing, not allowed, or cannot be decoded. Correct the request. |
| `payload_too_large` | The request or the reply does not fit the configured limits. |
| `expired` | The deadline passed, is too far ahead, or the clock is not synchronized. Send a new request. See [Time limits](#time-limits). |
| `replay` | The nonce was used before. Send a new request with a new nonce. |
| `permission_denied` | The caller may not use this platform, Action, or item. |
| `not_found` | This caller has no task with this ID or request key, or no session with this ID in the current generation. |
| `unsupported` | The Action does not have this behavior, for example no observation. |
| `contract_mismatch` | The definition hash or the message layout differs. Update the App or the platform. |
| `generation_changed` | The Executor was started again. Read the catalog again and open new sessions. |
| `ledger_changed` | The Executor uses another ledger, so it does not know earlier request keys. Check the device state before you submit again. |
| `invalid_cursor` | Start the list again without a cursor. |
| `approval_required` | The Action is irreversible and the Executor has no approval check. The platform has to provide one. |
| `request_conflict` | The request key belongs to a different request. |
| `resource_busy` | Another task, state change, or session uses the resource. Try again later. |
| `revision_conflict` | The desired state changed. Read it again before you write. |
| `stale_reference` | The session is not open any more, or the sequence number is not higher than the last one. |
| `reference_unconfirmed` | The provider did not accept the reference. The Executor ends the session. |
| `observation_unavailable` | The provider cannot measure the value now. |
| `unavailable` | The Executor is closed or cannot write its ledger. The outcome of this call can be unknown, so read the item again. |

A client can also raise a `PlatformError` without such a reply.

| Client code | Meaning |
| --- | --- |
| `transport_error` | No reply. The Executor may have accepted the request, so read the task by its request key. |
| `unauthenticated_reply` | The reply has no valid signature. Do not use it. |
| `missing_required` | The platform does not offer an Action that the App declares as required. |

`state` of an item tells how far it is.

| Item | States |
| --- | --- |
| Task and desired state | `queued`, `running`, `reconciliation_required`, then `succeeded`, `failed` or `canceled` |
| Session | `open`, `closing` while the stop is not confirmed, then `closed` or `expired` |
| Reply to `set_state` | `accepted`. Read the observation to follow the change. |
| State observation | The state of the last write, or `unset` before the first one |

`reconciliation_required` means that the outcome is unknown and the resources stay
reserved. `error` contains a code of the provider or one of these from the Executor.

| `error` | Meaning |
| --- | --- |
| `provider_uncertain` | The provider call failed, so the outcome is unknown. |
| `contract_changed` | The catalog changed while the work was not finished. |
| `interrupted` | The work was still queued when the Executor stopped. Nothing was sent to the device. |
| `expired` | The work was still queued at its deadline. Nothing was sent to the device. |
| `details_expired` | The retention time of the details has passed. |
| `released_by_operator` | A person ended the reservation. |

## Recovery and ownership

- Persist the Executor ledger on storage dedicated to one platform. Keep the
  original request key and ledger ID in the App. After a timeout, query the
  key on the same ledger. A changed ledger requires explicit reconciliation.
- A stable owner and request key identify a submission. A different payload
  with that key fails. Cancellation records a request until the provider
  confirms the actual outcome. A task that already completed can still succeed.
- The ledger keeps every task. For state changes and sessions it keeps the last 100 per
  Action. An older request key is not known any more. A repeated state change is then
  refused with `revision_conflict`, and a repeated `open_session` opens a new session.
- Work that was queued when the Executor stopped is not started after a restart.
- The Executor records dispatch before calling the provider. After interruption
  it asks the provider to reconcile an uncertain effect. The reservation remains
  held until a terminal outcome. Retrying a physical action without evidence
  can duplicate it. A person can end the reservation, see
  [Release a reserved resource](#release-a-reserved-resource).
- A cancellation reaches the device whatever is known about the task. It is repeated
  until the provider confirms the end.
- A running task does not depend on its Executor. When the Executor process ends
  unexpectedly, the device continues with the task, and the App can no longer cancel it.
  Stop the Component that moves the device with `r2kernel subsystem stop`, or start the
  Executor again. An orderly stop of the Executor cancels its tasks.
- A provider should read the device's own state in `reconcile` when the device
  reports one. Such a task resolves itself after a restart.
- The Executor stops the device first and then writes the ledger. When the write fails,
  the resource stays reserved, all other devices still get their stop, and `tick()`
  raises the error. `cancel_task` and `close_session` also reach the device when the
  ledger cannot be written.
- An owner can read the state of its tasks also after the catalog has changed. The
  item then has no `payload` and no `progress`, because their format may differ.
- The ledger file is readable only by its user. A log line reports each new ledger.
  An SDK refuses a file with another format version with `ledger_changed`. Use the SDK
  that wrote it, or check the devices and move the file away.
- A provider restart invalidates open leases. A failed stop confirmation keeps
  the resource reserved. The device controller must enforce expiry and its own
  limits even if every upstream process exits.
- The current SDK uses per-credential HMACs supplied by the embedding application,
  with independent owner, Action and resource checks. Keep credentials outside
  manifests and request payloads. Provision each App separately. The tutorial
  shares a process for simulation and assumes one synchronized local clock.
  Managed credential distribution, cross-host validation and coordination
  with independent writers are outside this implementation. Assign each
  physical resource a single controlling path.

## Release a reserved resource

A task whose outcome nobody can determine keeps its resources, also after a
restart. Cancellation stops the device but does not always give an outcome. The same
applies to a session whose stop the device does not confirm, to a canceled task that
does not end, and to a state change that does not end. Check the device first, then
release the work on the Executor's host.

```text
$ r2kernel subsystem reservations
SUBSYSTEM                   ID        ACTION                          RESOURCES  REASON
component.cleaner_executor  fd249431  action.tutorial.cleaner.arm.v1  arm        manual_reconciliation_required

$ r2kernel subsystem release component.cleaner_executor fd249431 --reason "arm checked, stands still"
```

`REASON` contains a code of the provider or one of these from the Executor.

| `REASON` | Meaning |
| --- | --- |
| `outcome_unknown` | The work was sent to the device, for example before a restart. Nobody knows how it ended. |
| `provider_uncertain` | The provider call failed, so the outcome is unknown. |
| `cancel_unconfirmed` | The task was canceled, but the device still reports it as running. |
| `stop_unconfirmed` | The device has not confirmed the stop of a session. |
| `still_running` | A state change that has not ended. This is normal for a short time. |
| `contract_changed` | The catalog changed while the work was not finished. |

- The command warns and asks before it releases anything. `--yes` skips the
  question for scripts. A reason is always required.
- The Executor asks the provider once more. A known outcome is recorded and
  frees the resource without a release. A running task that nobody canceled is not
  released. Cancel it first.
- A released task ends as `failed` with the error `released_by_operator`. The
  Executor never repeats the action. A running App can use the resource at once.
- A released session ends as `expired`. The Executor tries an unconfirmed stop or
  cancellation once more before the release and not again after it.
- The ledger keeps the time, the user, the reason and the previous error of
  every release in its `releases` table.
- Control accepts a release from the same callers as `r2kernel subsystem stop`.
  A managed App cannot send one.
- The Executor handles a release in `tick()`, so the Component must be running.
  An unhandled request expires after 10 seconds.

An unresolved task can also meet a changed catalog, for example after an update.
The Executor then starts, reports the task as `contract_changed` and does not call
the provider for it. Its resources stay reserved until the release and all other
resources work. When the new catalog no longer contains one of these resource
names, nothing tells which Actions use that device, so the Executor refuses every
new task, state change and session with `resource_busy` until the release. A
task that was only queued ends as `failed` with `contract_changed`.

The Python SDK provides all four behaviors and provider interfaces. The
C++ task client supports a pinned Task. See the advanced `platform_actions`
tutorial for the runnable deployment files and timing probe.

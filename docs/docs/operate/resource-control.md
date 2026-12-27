# Resource Control

R2Kernel resource control applies to subsystem processes launched as managed
packages. It validates declared host-resource claims, records ownership, and
releases accepted resources when the managed process scope ends.

It is not a global Linux sandbox. A process started directly from a shell does
not receive managed resource guarantees.

## Operating Model

A managed launch follows this observable sequence.

1. the package declares its resource requirements
2. the host resource service accepts or rejects the claim
3. the process starts only after admission succeeds
4. launch status reports the guarantees that were applied
5. owned resources are released after the managed process scope ends

Web Console Runtime launches and detached CLI launches use the same authority
path.

## Runtime Configuration

```yaml
resource_service:
  mode: "auto"        # auto, required, or disabled
```

| Mode | Operator meaning |
| --- | --- |
| `auto` | Use the resource service. Control startup and every managed package launch require a running `r2kernel-resourced`; Control does not take over Event SHM pool or package ownership after a service failure. |
| `required` | As `auto`. In addition, creating or removing a named Event lock fails when its resource-service call fails; `auto` then performs that one step locally. Recommended after product-host validation. |
| `disabled` | Run without the resource service: no managed resource admission and no managed package lifecycle. Use only for standalone Core development. `off` is accepted as `disabled`. |

Any other `resource_service.mode` value is a configuration error that names the
accepted values.

The event SHM pool has one owner whenever Resource is enabled (`auto` or
`required`). Core requires Resource inspection and allocation to succeed; it
does not take over creation or deletion after a Resource error. Use `disabled`
explicitly for standalone Core development.

When the resource service is not reachable at Control startup, Control stops
with an error of this form:

```text
failed to inspect shm pool through resource service: failed to connect to resource service <socket>: <error>. resource_service.mode=<mode> requires a running r2kernel-resourced (see Operate > Resource Control). Use resource_service.mode: disabled only for standalone Core development; it disables managed packages.
```

For deployments inside a container, see
[Container Deployment](container-deployment.md).

Core and Resource restarts preserve registered storage across ordinary
shutdowns. Missing, replaced or incompatible storage is rejected explicitly.
Do not modify resource state files manually or delete them during an upgrade.

Stop Core and all SDK consumers before changing existing pool geometry or
retiring storage. Then stop Resource and run:

```text
sudo python3 -B <prefix>/runtime/tools/managed_install.py exec --prefix <prefix> -- \
  <prefix>/runtime/bin/r2kernel-resourced --config <prefix>/runtime/config.yaml --retire-shm-pools
```

The `exec` wrapper supplies the service's IPC identities. Without them the
command refuses the pool with a permission policy error.

Use this supported retirement procedure only after all consumers are stopped.
It rejects unsafe retirement and does not guess ownership of unknown storage.
Recovery failures require administrator investigation. Preserve managed
resource state and its configured location across ordinary upgrades.

All cooperating Event/SHM participants must be upgraded together, including SDK
processes. Memory offsets and configured geometry staying unchanged do not make
live mixing with older binaries or direct unsynchronized mappings supported.
Use the SDK or the current low-level transaction/snapshot API; direct memory
access is not a synchronization substitute. These coordination changes have
not established a latency or throughput qualification.

## Service Checks

```text
. <prefix>/env.sh
r2kernel system status
r2kernel resource status
r2kernel resource inventory
```

Install or repair system services from the selected prefix.

```text
sudo <prefix>/bin/r2kernel system install --prefix <prefix>
```

### Serial and device access

Packages that declare `sandbox.devices: managed` open their devices through the
resource service, which checks the claim and passes the open descriptor. No
host policy is needed. A serial port (any terminal device) opened this way is
held exclusively (`TIOCEXCL`): while the package has it open, other programs
without `CAP_SYS_ADMIN` get `EBUSY` when they open it. The port returns to them
when the package closes it. Programs outside R2Kernel keep their usual access,
so R2Kernel arbitrates a port only among its own packages, as it does for CAN.

The optional device policy instead gives every `ttyS*`, `ttyUSB*`, `ttyACM*`,
`ttyAMA*` and `ttyTHS*` (Jetson) port to group `r2kernel-device` (mode 0660) with a udev rule, so
programs outside R2Kernel, including `dialout` users, lose access to them. A
package that opens its devices itself, without `sandbox.devices: managed`,
needs it. Install it with the system services:

```text
sudo <prefix>/bin/r2kernel system install --prefix <prefix> --device-policy install
```

The installer asks the same question (default: leave the ports to the system)
and takes `--device-policy install|skip`. The uninstaller removes the rule and
restores the owner, group and mode the ports had before it.

## Managed Launch

Validate, build, and launch a package.

```text
r2kernel package validate ./my_controller
r2kernel package build ./my_controller \
  --out ./dist/my_controller.r2kernelpkg \
  --force
r2kernel launch run ./dist/my_controller.r2kernelpkg --detach
```

Inspect or stop its lease.

```text
r2kernel resource status
r2kernel launch status <lease-id>
r2kernel resource stop <lease-id>
```

Package parameters must be declared in `package.yaml`. The launcher rejects
undeclared `--set` keys. `package.yaml` must be a regular file of at most 1 MiB;
a FIFO, device or larger file is refused. A parse error names the file, the
kind of error and its line and column, for example
`invalid type at line 3 column 13`; it never repeats text of the file. The
subsystem manifest is read with the
same limits. A file's type is checked before the file is opened, so a FIFO never
blocks and a device node is never opened. A start with bindings (`--bind` or
REST `bindings`) refuses such a subsystem manifest, and package validation
treats it like a missing subsystem manifest. A `subsystem_manifest` path that is
absolute or contains `..` is reported as invalid and is not read. To check a
Gateway's role, validation reads the subsystem manifest a second time and reads
the Gateway contract documents, both without these limits. When the resource
service prepares a launch, it runs that check in a separate process with the
manager's user and groups, a 256 MiB data limit and the launch's 5 s
preparation deadline: a FIFO or an endless file there fails the launch instead
of blocking the resource service. `r2kernel package validate`,
`r2kernel launch run` and package installation in Control run the same check in
their own process without these bounds. Control also runs it, in its own
process, for every package under `packages.additional_paths` on each read of
its package store, not only at installation. Validate, install or add to
`packages.additional_paths` only packages whose files and spec roots you
control.

The same `r2kernel package validate`, `r2kernel launch run` (and restart),
installation and `packages.additional_paths` reads also resolve every public
contract of the subsystem manifest, for every role, against the package's
`contracts.spec_roots`, the configured and installed spec roots and the
dictionary built into the runtime; Gateway contracts keep their own check. They
refuse a spec root that leaves the package, a differing definition of a
standard ID, a new ID under a standard prefix and a message or API document
whose `id` differs from its path or names another path, and then any spec
root the runtime core itself refuses
([Versioning and Resolution](../spec/versioning-resolution.md)). Spec documents
are read with the 1 MiB regular-file limits above. The resource service does
not repeat these contract checks when it prepares a launch; the SDKs apply the
reserved-ID rule again when the subsystem starts.

The resource service reads a package with the identity of the manager that
asked for the launch: that manager's user, group and supplementary groups,
never with more access than the requesting manager has. This covers the package directory, `package.yaml`, the subsystem
manifest, the Gateway role check and every path that validation checks. A
launch of a package the manager cannot read is refused, even when the package
account could read it. Only the instance's runtime directory and log files are
created by the resource service as root, for the package account.

## Package Resource Declaration

A gateway that uses IP networking, CAN and a serial device through the resource
service is shown below. Both gateway examples in this section have a sibling
`subsystem.yaml` that declares `subsystem.role: gateway`.

```yaml
schema_version: 1
name: gateway.arm_fieldbus
entrypoint:
  command: bin/gateway
resources:
  cpu:
    cores: [2, 3]
    exclusive: true
  network:
    interfaces:
      - name: enp4s0
        mode: shared
        policy: control-plane
  devices:
    paths:
      - /dev/ttyUSB0
    can:
      - can0
  sandbox:
    network: brokered
    can: brokered
    devices: managed
```

A gateway that shares an adapter with ordinary traffic declares the address
ranges of its devices in `device_networks`, for example
`device_networks: [198.51.100.0/24]` under the `enp4s0` entry above. The app
uplink then still uses the adapter for other destinations. Without
`device_networks`, the app uplink leaves a shared or advisory gateway adapter
out completely. An `exclusive` or link-layer adapter is always left out. See
[App Network Access](app-outbound-connections.md).

A link-layer claim needs direct `AF_PACKET` sockets, which brokered network
blocks, and its `CAP_NET_RAW` grant reaches CAN interfaces past brokered CAN, so
manifest validation refuses `resources.link_layer` together with either brokered
sandbox. An EtherCAT gateway therefore declares the explicit gateway-only
`network: advisory` exception:

```yaml
schema_version: 1
name: gateway.arm_ethercat
entrypoint:
  command: bin/gateway
resources:
  cpu:
    cores: [4]
    exclusive: true
  link_layer:
    interfaces:
      - name: enp5s0
        mode: exclusive
        access: raw_packet
        protocols: [ethercat]
        grant:
          capabilities: [CAP_NET_RAW]
  sandbox:
    network: advisory
```

Before launching it, approve its capability for `enp5s0` in the resource
authority policy (`link_layer_grants`; see
[Resource Authority](../reference/resource-authority.md#approve-a-link-layer-capability-grant)),
and approve the package for `network: advisory`
([Resource Authority](../reference/resource-authority.md#approve-advisory-networking)).

### Select the adapter per instance

A published gateway package does not need to know each host's adapter name.
Name the interface with one instance parameter instead. The whole `name` must be
a single `{{params.NAME}}` placeholder that refers to a declared `string`
parameter:

```yaml
parameters:
  fieldbus_nic:
    type: string
    required: true
    description: Adapter connected to the EtherCAT segment
entrypoint:
  command: bin/gateway
  args: ["--nic", "{{params.fieldbus_nic}}"]
resources:
  link_layer:
    interfaces:
      - name: "{{params.fieldbus_nic}}"
        protocols: [ethercat]
        grant:
          capabilities: [CAP_NET_RAW]
  sandbox:
    network: advisory
```

Each instance then names its adapter when it starts:

```text
r2kernel launch run ./gateway.arm_ethercat --instance left_arm --set fieldbus_nic=enp5s0 --detach
```

```json
POST /api/v1/control/packages/{package_id}/start
{"instance_id": "left_arm", "params": {"fieldbus_nic": "enp5s0"}}
```

The value must be a Linux interface name. The package receives it through its
arguments (as above) or as `R2KERNEL_PACKAGE_PARAM_FIELDBUS_NIC`. Reservation,
the root approval and the capability grant all use the actual adapter, so the
approval still names `enp5s0`. A `restart` without `params` keeps the previous
value. A missing or invalid value refuses the launch before anything is
reserved. Literal interface names keep working as before.

The instance status lists each declared link-layer interface under
`link_layer`: `declared` (the manifest name), `parameter`, and, while the
instance runs, the admitted `interface` and its granted `capabilities`.

Relative entrypoints resolve inside the package directory and cannot escape it.

### Subsystem CPU Scheduling

Managed subsystem launches select `SCHED_OTHER` with priority zero when the
CPU claim or its `policy` is omitted. An explicit `policy: other` also resets
an inherited real-time policy. Omitting the CPU claim preserves the launcher's
CPU affinity; a CPU claim must list at least one core in `cores`. Attaching an already-running process without a CPU claim leaves its
scheduler unchanged.

For a controller whose execution has been measured, declare the policy and
priority in its package:

```yaml
resources:
  cpu:
    cores: [3]
    policy: fifo
    priority: 10
```

`fifo` and `rr` require an explicit priority from 1 through 99. A Control
interface does not automatically select a real-time policy for user code.
These package settings are separate from `core_scheduling`, which applies to
R2Kernel's own communication workers. See
[Real-Time Scheduling](realtime-scheduling.md) for placement guidance.

A managed package cannot raise its real-time priority above the admitted claim.
The launcher bounds the package's `RLIMIT_RTPRIO` to the admitted priority, or
to 0 for `policy: other` or an omitted CPU claim, so a package that needs a
real-time priority must declare it as a CPU claim. A real-time limit inherited
from the service manager or a container does not let package code raise its
own priority.

### Per-Instance CPU Claims

A managed start can replace the package's `resources.cpu` claim for one
instance. The replacement claim is validated like the manifest claim and
admitted by the resource service in the same way, including exclusive-core
conflicts.

```text
r2kernel launch run <package-dir> --instance demo.left \
  --resources '{"cpu":{"cores":[2],"policy":"fifo","priority":70}}' --detach
```

`POST /api/v1/control/packages/{package_id}/start` accepts the same claim as
`resources: {"cpu": {...}}`. The claim replaces `resources.cpu` as a whole;
fields are not merged with the manifest claim. The instance record keeps the
claim while the instance runs: a `restart` without `resources` reuses it, and
`"resources": null` returns to the manifest claim. Stopping an instance removes
its record, so a later `start` without `resources` uses the manifest claim.
Launch status reports the
instance's `cpu_origin` (`manifest` or `instance`) as reported by the resource
service.

A package can forbid instance claims:

```yaml
resources:
  cpu_instance_override: forbidden   # allowed (default) or forbidden
```

A start that supplies a CPU claim for such a package is refused.

## Resource Semantics

The Settings page distinguishes requested scheduling policy from observed
policy for active Core workers. Empty observations are not evidence that RT
permissions were granted. Resource operations must preserve configured Core
scheduling; investigate denied or mismatched policies explicitly.

| Resource | Public semantics |
| --- | --- |
| CPU | requests affinity and host-supported isolation; launch status reports applied or degraded guarantees |
| NIC | admits IP networking through selected adapters, shared or exclusive among leases (a brokered UDP socket can still send through any adapter; see [Brokered Network Sandbox](#brokered-network-sandbox)) |
| Link layer | reserves an adapter exclusively among leases and, with a root `link_layer_grants` approval, grants `CAP_NET_RAW`/`CAP_NET_ADMIN` for the whole host (not confined to the adapter or to the declared protocols) |
| CAN | admits use of CAN through selected SocketCAN interfaces (not confined to them; see [Brokered Network Sandbox](#brokered-network-sandbox)) |
| Serial and device nodes | requests access to selected device outlets |
| Frontend listener | requests an instance-scoped listener for a package UI backend |

`network` and `link_layer` name network adapters but express different resource
classes. Use `network` for IP networking. Use `link_layer` for fieldbus gateways
that require raw-link access, such as EtherCAT. Conflicting exclusive claims are
rejected.

Supported link-layer protocol labels are `ethercat`, `cclink_ie_tsn`,
`profinet_rt`, and `custom_l2`. They describe the gateway and are not
enforced. A link-layer capability needs a root `link_layer_grants` approval in
the resource authority policy (see
[Resource Authority](../reference/resource-authority.md#approve-a-link-layer-capability-grant)).
The capability applies to every interface of the host, and `CAP_NET_ADMIN`
amounts to host network administration. Request only `CAP_NET_RAW` unless the
gateway must change interface settings.

## Role Policy

- gateway packages may claim hardware-facing resources; they use brokered
  networking by default and may explicitly select `advisory` for direct device
  protocols such as EtherCAT
- component packages may claim compute resources and must use gateway APIs for
  hardware access; they must declare `resources.sandbox.network: brokered`
- declarative compound packages use component spatial surfaces and Control-free
  API exports; they cannot bind directly to gateways or implement behavior
  endpoints, and must declare `resources.sandbox.network: brokered`
- app packages use Event, Procedure, and Operation interfaces through Components,
  directly or via Compound exports, must not claim device-facing resources, and
  must declare `resources.sandbox.network: brokered`

Only a gateway may select `network: advisory`, and only after root approves
that package with `--grant-advisory-network`
([Resource authority](../reference/resource-authority.md#approve-advisory-networking)).
It permits direct socket creation and does not monitor traffic or warn about
undeclared connections. The role and name in a manifest are the package's own
statements, so root decides which package name may do this. The approval does
not bind the package's content. It is not an EtherCAT-only restriction.
Omitting the network setting in a role-free utility package or a gateway keeps
the brokered socket filter enabled. A raw link-layer claim requires explicit
`network: advisory`; omission cannot disable the filter.

A role-free utility package may claim CPU resources, but cannot recover NIC,
device or link-layer claims by omitting its subsystem manifest or selecting an
unknown role. Those hardware claims require a gateway subsystem manifest.
App packages have no general outbound TCP or UDP grant through NIC claims.
Their outbound TCP connections use the host's app uplink; see
[App Network Access](app-outbound-connections.md).

Component and app packages may include static browser assets, which R2Kernel
serves without a package listener. A package-specific REST or WebSocket backend
must declare its loopback endpoint through `frontend.context` and request it
from the broker. The broker retains the TCP listener and relays accepted
connections to an `AF_UNIX` listener returned to the package. This frontend
grant does not permit general outbound connections or a package-owned IP
listener.

After its server stops, the package calls the returned broker result's
`close()` method to shut down the Unix listener and close the descriptor.
Closing only the raw descriptor does not stop the broker's duplicate
immediately. Lease termination also cleans up its frontend listeners and
connections.

The Unix listener has no address that another process can use. The broker
binds it in a private directory and removes that name at once, then reaches it
through a descriptor only the broker holds. `/proc/net/unix` can still show the
removed pathname, but connecting to it fails. A package therefore reaches
another package's frontend only through the TCP port or Control's proxy.

Frontend relays have host-wide listener and connection limits, a per-lease
connection limit, bounded buffers and a connect timeout. Configure these under
`resource_service.frontend_relay` and restart `r2kernel-resourced` after changing
them. The defaults are:

```yaml
resource_service:
  frontend_relay:
    max_listeners: 64
    max_connections: 64
    max_connections_per_lease: 8
    buffer_bytes: 16384
    connect_timeout_ms: 1000
```

Listener and connection limits must be 1–4096, and the per-lease limit cannot
exceed `max_connections`. Buffers must be 1024–65536 bytes and the connect
timeout must be 1–5000 milliseconds.

## Brokered Network Sandbox

With `resources.sandbox.network: brokered`, the package's process tree may
create only `AF_UNIX` sockets. Creating another socket family fails with
`EPERM`, including `AF_INET`, `AF_INET6`, `AF_PACKET`, `AF_CAN`, `AF_VSOCK` and
`AF_BLUETOOTH`. This also applies when a utility package or gateway omits the
network setting. An explicit gateway `network: advisory` exception disables
this network-family restriction.

`resources.sandbox.can: brokered` also blocks direct CAN creation when a
gateway uses `network: advisory`. A package with
`resources.sandbox.can: brokered` cannot also claim `resources.link_layer`: the
link-layer `CAP_NET_RAW` grant opens `AF_PACKET` sockets that reach CAN
interfaces directly, so manifest validation and the resource service refuse the
combination. With `network`
or `can` brokered, `io_uring_setup`, `io_uring_enter` and `io_uring_register`
also fail with `EPERM`, because io_uring can create sockets without the
`socket` call. The filter governs socket creation only: a descriptor passed to
the package from outside (for example over a Unix-domain socket) is not
filtered. Local Control and Event use Unix-domain sockets and are not affected.
Gateway code that needs a TCP, UDP or CAN socket requests it from the resource
service through the SDK, or receives it from the package leader as described
below. Component and app frontend backends receive a Unix listener instead of
the TCP descriptor, so they cannot reconnect that descriptor to another IP
destination.

Brokered CAN decides which packages can use CAN, not which CAN interface they
use. A package with `resources.sandbox.can: brokered` cannot create CAN sockets
itself, so without a CAN claim it cannot reach any CAN interface. Once it holds a
brokered CAN socket, it is not confined to the claimed interface: Linux lets the
holder of a raw CAN socket bind it again or name another interface in each
`sendmsg`, so the package can send and receive on every CAN interface of the
host, including interfaces another package claims exclusively. Give CAN claims
only to gateways you trust with every CAN bus on the host. A gateway with
`network: advisory` and without `resources.sandbox.can: brokered` can open raw
CAN sockets directly, because Linux requires no capability for them. Brokered
networking blocks direct CAN creation even when no separate CAN sandbox mode
is declared.

Brokered network decides which packages get IP sockets, not which adapter
they send through. A package with `resources.sandbox.network: brokered`
cannot create IP sockets itself, so it reaches the network only through
sockets the resource service opens for its claims. Each generic brokered
gateway socket is bound to its claimed adapter, and the package cannot move it
to another adapter. A brokered UDP socket is still not confined to that adapter for
sending: Linux lets the holder name another interface for each datagram
(`IP_PKTINFO` in `sendmsg`). A package holding a brokered UDP socket can
therefore send through every adapter of the host, including adapters another
package claims exclusively. Give UDP claims only to packages you trust to
send through every adapter of the host. These generic gateway sockets remain
real IP descriptors. A frontend listener grant uses a Unix listener and a
broker-owned TCP relay instead.

`tcp_ports` and `udp_ports` of a `resources.network.interfaces[]` entry list the
ports a brokered socket may bind. An empty list allows port 0 (chosen by the
kernel) and every port at or above the host's
`net.ipv4.ip_unprivileged_port_start` (1024 by default); a lower port must be
listed. A non-empty list allows only the listed ports and port 0. If the host
setting cannot be read, a request for an unlisted non-zero port is refused.

The launcher sets `R2KERNEL_SANDBOX_NETWORK=brokered` (and
`R2KERNEL_SANDBOX_CAN=brokered`) in the package environment, for broker
launches and `r2kernel launch run` foreground launches alike. The kernel logs
denied socket calls, subject to the host's `kernel.seccomp.actions_logged`
setting.

### Passing Brokered Sockets To Child Processes

By default (`resources.sandbox.fd_delegation: leader`), only the package's leader
process, the process the launcher started, receives brokered descriptors. Two
patterns serve multi-process packages:

- **Leader pass-through (default).** The leader requests the socket and passes
  it to its child. The child names the inherited descriptor through
  `R2KERNEL_INHERITED_FDS`; the Python and C++ SDKs provide helpers that encode
  the value in the leader and validate the descriptor in the child. Validation
  failure is an error that leaves the descriptor unchanged; the helpers never
  fall back to a broker request. See
  [Subsystem SDK Guide](../api/subsystem-sdk-api.md#brokered-sockets-in-child-processes).
- **Lease-scope delegation (opt-in).**
  `resources.sandbox.fd_delegation: lease_scope` lets any process inside the
  package's lease scope request brokered network descriptors (TCP, UDP, CAN
  and frontend listener sockets) directly. It
  requires Linux 6.5 or later (`SO_PEERPIDFD`); on an older kernel the request is
  refused. Device descriptors (`resources.devices` paths and serial devices)
  stay leader-only. Refusals name the reason and are
  written to the resource service journal, rate-limited.

```yaml
resources:
  sandbox:
    network: brokered
    fd_delegation: lease_scope   # leader (default) or lease_scope
```

## Stop And Cleanup

Lifecycle `stop` and process termination are separate. Lifecycle `stop` asks the
subsystem to enter its safe stopped state. Process `terminate` ends the managed
process scope with a grace period. Process `kill` skips that grace period.

The process-action result reports whether graceful termination succeeded or a
forced kill was required. Resource ownership is not released until the managed
process scope is gone.

The resource service handles a stop without blocking its other work: other
admitted requests keep progressing while a stop runs. A stop takes at most about
9 s (3 s graceful, 2 s forced, 2 s exact-child reap, 2 s scope retirement).
Clients wait up to 10 s;
when that wait expires, the outcome is reported as unknown while the operation
continues. While a stop, kill, terminate or release runs, or while a cleanup is
retained, the lease receives no new descriptors, attachments or membership
proofs.

A reservation whose cleanup failed is retried automatically with back-off
(1–30 s) and reported with its `recovery_state`; it does not consume launch
capacity. When 64 reservations are retained, new launches are refused
explicitly. When the resource service's request queue, reply capacity or
incomplete-request capacity is exhausted (including rotation of a peer's oldest
incomplete request), a still-connected requester receives an explicit refusal
and the request is not dispatched.

On resource service shutdown, all leases are stopped concurrently within about
10 s. Pending shared-memory registry operations are waited for within the same
budget. Work still queued or running at the deadline is abandoned and reported
as an error; an idle registry worker never produces this error.
A scope that cannot be proven empty makes the service exit with an error,
and the next start refuses until the scope is recovered; see
[Manager and Device Authorization](../reference/resource-authority.md#recover-after-a-resource-daemon-crash).
Managed packages are started inside their lease scope and inherit no resource
service descriptors other than standard I/O and their start gate.

Foreground launches by an approved ordinary operator retain that operator's
identity and terminal I/O. Cleanup terminates the owned process scope, reaps
the exact child, and only then releases the reservation. An incomplete cleanup
returns an error and retains the reservation for explicit recovery; a leader
exit or warning alone is not a successful release.


Application signal handlers remain best effort. Product safety must not depend
on application-level signal acknowledgement alone.

## Interrupted Instances

An instance is interrupted when its lease ended without a stop request. This
happens when `r2kernel-resourced` restarts or is upgraded, because it keeps
leases in memory, when the host restarts, and when the process exits or crashes
on its own. Library updates of the operating system do not restart the service;
see [Operating System Updates](../reference/installation-reference.md#operating-system-updates).

Control looks for ended leases every `control.status_update_interval` seconds
(at least 1 s) and writes one line to its log for each interrupted instance. It
keeps the launch request and records why the instance ended:

| Reason | Meaning |
| --- | --- |
| `service_stopped` | `r2kernel-resourced` was stopped or restarted in an orderly way |
| `host_restarted` | the host was started again after the launch |
| `exited` | the process ended on its own; the exit code or signal is recorded |
| `stopped` | somebody ended the lease directly at the resource service |
| `unknown` | nothing recorded the cause: the resource service was killed or crashed, or the instance ran before an upgrade from 1.0.x |

After a crash of the resource service the programs can still run, and the
service does not start until they are retired. Follow
[Recover after a resource daemon crash](../reference/resource-authority.md#recover-after-a-resource-daemon-crash)
first.

The Web Console (**Packages**) and the terminal Console show interrupted
instances with the reason. `GET /api/v1/control/packages` lists their IDs in
`interrupted_instances` and the details in `interruptions`. They are not running
and are not restarted automatically. The 32 most recently started requests per
package are kept. Replacing or removing the package discards them.

### Start Interrupted Instances Again

```bash
r2kernel package recover --list        # show the instances, the reasons and the last start
r2kernel package recover               # show them, ask, and start the selected ones
r2kernel package recover camera_front  # start only this instance, whatever the reason
```

!!! warning
    A program can move the robot as soon as it starts. The tutorial Apps with
    `behavior.auto_start` do. Make sure that nobody is near the robot before you
    confirm.

The command starts each instance once, with its recorded request. Providers
start before the instances that are bound to them; otherwise the order is
gateway, component, compound, app. It waits until an instance has registered
with Control (`--wait`, 8 s by default) before it starts the next one. When a
program ends again before that, the command reports its exit code. An instance is
skipped when a provider named in its launch bindings did not come back. Bindings
made later with `r2kernel subsystem bind` are not checked.

- Without a name, only instances with the reason `service_stopped` or
  `host_restarted` are selected. Instances with the reason `exited`, `stopped`
  or `unknown` are listed but not started: name them, or use `--all` for every
  instance. Two packages can use the same instance ID; then write
  `<package>/<instance>`. An unknown name starts nothing.
- `unknown` means that nothing recorded why the instance ended. The request can
  be old, so check the start time in the list first.
- `--yes` starts without a question, for scripts. It selects the same instances
  as the question would; with `--json`, `not_selected` lists the others.
- An instance that already runs again is refused, never stopped.
- Programs started with `r2kernel deploy up` or `r2kernel launch run` have no
  request in Control. After an orderly service stop the command names them; run
  the original command again. The list shows when each of them ended. An entry
  stays until the instance is started again or the host restarts.

| Exit code | Meaning |
| --- | --- |
| `0` | Every selected instance started, `--list` was used, or no instance was selected |
| `1` | The question was not answered with yes; nothing was started |
| `2` | Error, for example a wrong option, an unknown instance name, no terminal to ask on without `--yes`, or no connection to Control |
| `3` | At least one instance failed, was skipped or did not register in time |

**After an upgrade from 1.0.x**, instances that ran before the upgrade have the
reason `unknown`: 1.0.x recorded neither the reason nor the host boot. Look at
the list, then start the instances by name or with `--all`.

The other operations act on one instance:

- `restart` launches the instance again with its original parameters, bindings,
  runtime directory and resource overrides. With one interrupted instance and
  none running, the instance selector may be omitted. If the launch is refused,
  the request stays retained and other packages can still start. If it is not
  known whether the launch happened, or a running instance was already stopped
  for it, other starts are refused until this instance is restarted or stopped;
  the refusal names it.
- `stop` discards the retained request and any pending restart recovery of that
  instance.
- `start` with the same instance ID is a new request and replaces the retained
  one.

### Packages That Cannot Be Used

Control checks the packages under `packages.additional_paths` each time it reads
the package store. A package with a damaged manifest, a specification that uses
a [reserved ID](../spec/versioning-resolution.md), or a package ID that a second
directory also uses is not available: it cannot be started or restarted, and its
specifications are not used. The other packages are not affected.
`r2kernel package list` and both Consoles show it with the directory and the reason.
`GET /api/v1/control/packages` names it in `invalid_packages`:

```json
{
  "package_id": "acme.vision",
  "package_dir": "/srv/robot/packages/acme.vision",
  "error": "contracts.spec_roots entry `spec`: msg.media.acme.v1 uses the standard prefix msg.media; use a vendor segment such as msg.<vendor>.*",
  "running_instances": [],
  "interrupted_instances": ["vision"]
}
```

`package_id` is `null` when the ID is not known. Launch requests are kept until
the package is repaired, and `stop` still ends a running instance. A later
release can reserve more IDs, so check this list after an upgrade.

A package whose manifest was changed while an instance runs is listed as well.
Control refuses to stop that instance, because the installed package is no longer
the one that was started. Restore the manifest first, or end the lease with
`r2kernel resource stop <lease-id>`.

## Direct Execution

A directly executed SDK process can register identity, bindings, and lifecycle
status, but it does not receive:

- a resource lease
- managed resource admission
- managed process ownership
- host isolation guarantees
- managed frontend listener grants

Use direct execution for development. Use managed launch for product deployment.
Host policy must restrict unmanaged shell or root access when a product requires
R2Kernel to be the only hardware execution path.

## Validation

Use [Resource Policy](../tutorials/advanced-resource-policy.md) to exercise CPU,
network, link-layer, CAN, serial, and device claims on a suitable Linux host.

## Related Pages

- [Resource Authority](../architecture/resource-authority.md)
- [Managed Packages and Runtime Instances](../architecture/managed-packages-and-app-runtime.md)
- [Subsystem Packages](../tutorials/advanced-subsystem-packages.md)
- [Web Console Manual](web-console-manual.md)

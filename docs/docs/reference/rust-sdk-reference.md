# Rust SDK Reference

This page lists the calls of the Rust SDK next to their Python names. The
[Subsystem SDK Reference](subsystem-sdk-reference.md) explains what each call
does; the rules are the same in every language. Start with the
[Rust SDK guide](../api/rust-sdk.md) when you have not written a Rust
subsystem yet.

`cargo doc --open` in your project shows every type with its fields.

## Rules For Every Call

- `ctx` is a `Context`. Hooks and handlers receive it, and a thread can keep a
  clone of it.
- A call blocks until it has its result. Every time limit is a `Duration`.
- A failure is an `Err` with an [error kind](../api/rust-sdk.md#errors).
  No call returns a failed answer as a success.
- `Target` names the other side: `Target::Binding("imu")` for a requirement of the
  manifest or `Target::Subsystem("gateway.imu")` for a name.
- Messages are structs, and the compiler derives their type from the call. Calls
  with `raw` in their name take encoded bytes.

## Construction And Manifest

| Purpose | Rust | Python |
| --- | --- | --- |
| Describe a subsystem | `Options::new("gateway.imu")` | constructor arguments |
| Take the options from the command line | `Options::from_args("gateway.imu")` | `argparse` in the program |
| Run until SIGTERM or SIGINT | `r2kernel::run(options, subsystem)` | `initialize()`, `start()` and a loop |
| Run inside your own program | `Running::new(options, subsystem)` | constructor |
| Read the manifest | `ctx.subsystem_manifest()` | `subsystem_manifest` |
| Read the deployment | `ctx.deployment_manifest()` | `deployment_manifest` |
| List the provided public contracts | `ctx.subsystem_manifest().declared_apis()`, `.declared_components()` | `declared_apis`, `declared_components` |
| List the endpoints that may be registered | `ctx.declared_runtime_endpoints("procedures")` | `declared_runtime_endpoints(...)` |
| Own name and folder | `ctx.name()`, `ctx.user_data_path()` | `name`, the `user_data_path` argument |
| Write to the log | `ctx.log().info("IMU", "connected")` | `logger.info(...)` |

`Options` has the fields `name`, `log_level`, `user_data_path`, `manifest_path`,
`deployment_manifest_path`, `launch_bindings` and `schema_roots`. Create it with
`new` or `from_args`, then change the fields. Without `user_data_path` the log and
the settings go to the [default folder](subsystem-sdk-reference.md#user-data-folder),
which is the same in all SDKs.

Tools that read manifest files without a subsystem use the module
`r2kernel::manifest`. It has the models and loaders of `r2kernel.manifest` in
Python, with the same names.

## Bindings And Configuration

| Purpose | Rust | Python |
| --- | --- | --- |
| Bindings of the launcher | `ctx.launch_bindings()` | `launch_bindings` |
| Bindings that Control has now | `ctx.runtime_bindings()` | `runtime_bindings()` |
| Both, Control first | `ctx.effective_bindings()` | `effective_bindings()` |
| Provider of a requirement | `ctx.resolve_binding("imu")` | `resolve_binding(...)` |
| Provider, only from Control | `ctx.resolve_runtime_binding("imu", timeout)` | `resolve_runtime_binding(..., deadline=...)` |
| Name of the provider | `ctx.binding_target("imu")` | `binding_target(...)` |
| Connect an own requirement | `ctx.bind_requirement("imu", "gateway.imu.source", timeout)` | `bind_requirement(...)` |
| Remove that connection | `ctx.unbind_requirement("imu", timeout)` | `unbind_requirement(...)` |
| Read a setting | `ctx.config("motor.speed")` | `config_get("motor.speed")` |
| Read all settings | `ctx.config_data()` | `config_data` |
| Change a setting | `ctx.set_config("motor.speed", 0.5)` | `config_set(0.5, "motor.speed")` |
| Write or read the file | `ctx.save_config()`, `ctx.reload_config()` | `config_save()`, `config_reload()` |

## Lifecycle

| Purpose | Rust | Python |
| --- | --- | --- |
| Hooks that every subsystem has | `on_initialize`, `on_start`, `on_terminate`, `on_reset` | the same names |
| Hooks you can add | `on_pause`, `on_resume`, `on_stop`, `on_fault`, `on_degraded`, `on_state_changed` | the same names |
| Drive a `Running` | `initialize()`, `start()`, `terminate()` | the same names |
| Request a transition | `ctx.request_transition("pause", None)` | `pause()`, `resume()`, `stop()`, `reset()`, `fault(reason)`, `degrade(reason)` |
| Read the state | `ctx.state()`, `ctx.is_operating()` | `state` |
| End the program | `ctx.request_shutdown()` | your loop ends |

A subsystem without `on_pause`, `on_resume` or `on_stop` refuses that transition.

## Events

| Purpose | Rust | Python |
| --- | --- | --- |
| Announce a topic | `ctx.register_event_publish::<ImuSample>("imu")` | `register_event_publish(topic=..., type=...)` |
| Choose its buffer | `ctx.register_event_publish_sized::<ImuSample>("imu", EventBuffer::new(512).queue_depth(32))` | `size=512, queue_depth=32` |
| Publish | `ctx.publish_event("imu", &sample)` | `publish_event(topic=..., value=...)` |
| Publish with the time of the measurement | `ctx.publish_event_at("imu", &sample, timestamp_ns)` | `timestamp=...` |
| Receive | `ctx.register_event_subscribe("imu", handler)` | `register_event_subscribe(..., callback=...)` |
| Receive with a smaller buffer | `ctx.register_event_subscribe_sized("imu", 512, handler)` | `size=512` |
| Encoded bytes | `register_raw_event_publish`, `publish_raw_event`, `register_raw_event_subscribe` | `type="bytes"` |

A handler receives the context and an `Event` with `topic`, `publisher`,
`message`, `timestamp_ns`, `published_at_sync_ns` and `received_at_sync_ns`. A
plain number is enough as the buffer: `64` means `EventBuffer::new(64)`. The
Python argument `priority` has no counterpart, because it does not change how a
shared-memory Event is delivered.

## Procedures

| Purpose | Rust | Python |
| --- | --- | --- |
| Answer | `ctx.register_procedure("set_speed", handler)` | `register_typed_procedure(...)` |
| Answer, with a rule for timed requests | `ctx.register_procedure_with("set_speed", TimingSupport::Required, handler)` | `timing_support="required"` |
| Call through a binding | `ctx.call_bound_procedure("drive", "set_speed", &request, timeout)` | `call_bound_procedure(...)` |
| Call | `ctx.call_procedure(target, "set_speed", &request, timeout)` | `call_typed_procedure(...)` |
| Open the connection early | `ctx.prepare_procedure::<Request, Answer>(target, "set_speed", Preparation::new(64, 64))` | `prepare_procedure(...)` |
| Encoded bytes | `register_raw_procedure`, `call_raw_procedure` | `request_type="bytes"` |

## Operations

| Purpose | Rust | Python |
| --- | --- | --- |
| Run | `ctx.register_operation("move", handler)` | `register_operation(...)` |
| Run, with a rule for timed requests | `ctx.register_operation_with("move", TimingSupport::Optional, handler)` | `timing_support="optional"` |
| Start through a binding | `ctx.start_bound_operation("arm", "move", &goal, timeout)` | `start_bound_operation(...)` |
| Start | `ctx.start_operation(target, "move", &goal, timeout)` | `start_operation(...)` |
| Ask for the status | `ctx.query_operation(&operation, timeout)` | `query_operation(...)` |
| Ask it to stop | `ctx.cancel_operation(&operation, timeout)` | `cancel_operation(...)` |
| Follow | `ctx.subscribe_operation("component.arm", "move", handler)` | `subscribe_operation_feedback`, `_state` and `_result` |
| Open the connection early | `ctx.prepare_operation::<Goal>(target, "move", Preparation::new(256, 256))` | `prepare_operation(...)` |

A start returns an `OperationHandle`. After a restart, `OperationHandle::new` makes
one from a stored ID. In the handler, `call` is an `OperationCall`:

| Purpose | Rust | Python |
| --- | --- | --- |
| Identify the run | `call.id()` | `context.operation_id` |
| Report progress | `call.publish_feedback(&feedback)` | `context.publish_feedback(...)` |
| Publish a state | `call.publish_state("approaching")`, `call.publish_state_with("approaching", &content)` | `context.publish_state(...)` |
| Notice a cancel request | `call.is_cancel_requested()` | `context.is_cancel_requested()` |
| Succeed | return `Ok(result)` | `context.succeed(result)` |
| End after a cancel request | return `Ok(result)` or `Err(call.canceled())` | `context.canceled()` |
| Fail | return `Err(...)`, or `call.fail_with(code, text, &result)` to add a result | `context.fail(...)` |

## Control

| Purpose | Rust | Python |
| --- | --- | --- |
| Answer | `ctx.register_control_endpoint("imu_cycle", handler)` | `register_control_endpoint(...)` |
| Answer, with a rule for timed requests | `ctx.register_control_endpoint_with("imu_cycle", TimingSupport::Required, handler)` | `timing_support="required"` |
| Call through a binding | `ctx.transact_bound_control("imu", "imu_cycle", &request, Timing::new(period, deadline))` | `transact_bound_control(...)` |
| Call | `ctx.transact_control(target, "imu_cycle", &request, timing)` | `transact_control(...)` |
| Send now, take the answer later | `ctx.send_control(target, "imu_cycle", &request, timing)`, `ctx.receive_control(target)` | `send_control(...)`, `recv_control(...)` |
| Open the connection early | `ctx.prepare_control::<Request, Answer>(target, "imu_cycle", Preparation::new(256, 1024))` | `prepare_control(...)` |
| Get the answer before its buffer is free | `Preparation::new(256, 1024).result_ready()`, then `ctx.wait_control_reclaimed(target, "imu_cycle", timeout)` | `transact_control_result(...)`, `wait_control_reclaimed(...)` |
| Look the provider up again | `ctx.reconnect(target, timeout)` | `handshake_control(...)` |
| Read what Control knows about a provider | `ctx.resolve_control_target(target, timeout)` | `resolve_control_target(...)` |
| Choose address and port for other hosts | `ctx.bind_control("0.0.0.0", 41010)` | `bind_control(port, host)` |
| Schedule the answering threads | `ctx.configure_control_worker(WorkerPolicy::Fifo, 60, &[3])`, `ctx.control_worker_status()` | the same names |
| Encoded bytes | `register_raw_control_endpoint`, `transact_raw_control`, `prepare_raw_control` | `register_raw_control_endpoint`, `type="bytes"` |

The servers start and stop with the subsystem, so there is no counterpart of
`start_control_server` and `stop_control_server`. When the subsystem ends, they
refuse new requests [before `on_terminate` runs](../api/rust-sdk.md#write-a-subsystem).

These calls exist only for `role::Gateway`:

| Purpose | Rust | Python |
| --- | --- | --- |
| Who is bound | `ctx.bound_control_sessions("source")`, `ctx.bound_control_owner("source")`, `ctx.bound_control_session("source", "component.odometry")` | the same names |
| The registration of the owner | `ctx.bound_control_authority("source")` | `bound_control_authority(...)` |
| Refuse a caller that is not the owner | `ctx.validate_control_authority("source", call)` | `validate_control_authority(...)` |

## The Caller Of A Request

A handler of a Procedure or a Control endpoint receives a `Call`. An
`OperationCall` has the same methods, except the ones marked with *.

| Purpose | Rust | Python |
| --- | --- | --- |
| Context | `call.context()` | `self` |
| Name of the caller | `call.source_subsystem()` | `context.source_subsystem_name` |
| Identity that Control proved* | `call.source_authority()` | `context.source_authority` |
| Host that Control proved | `call.host_authority()` | `context.host_authority` |
| Timing of the request | `call.timing()` | `context.execute_at_sync_ns`, `context.late_policy` and others |
| Time of arrival | `call.received_at_sync_ns()`, for an Operation `call.accepted_at_sync_ns()` | `context.accepted_at_sync_ns` |
| Period and time limit of a Control call* | `call.period()`, `call.deadline()` | `context.period_ms`, `context.deadline_ms` |

## Timing

| Purpose | Rust |
| --- | --- |
| Period and time limit of a Control call | `Timing::new(period, deadline)` |
| Its scheduling priority | `Timing::new(period, deadline).priority(200)` |
| Refuse old content | `Timing::new(period, deadline).valid_for(limit)` |
| Procedure or Operation with timing | `CallOptions::new(timeout).request(timing)` |
| All timing values | `RequestTiming::new()` with `generated_at`, `execute_after`, `valid_for`, `priority`, `late_policy` and `max_lateness` |

The provider reads them from `call.timing()`. As in Python, the handler decides
what it does with a late request.

## Frames And Clock

| Purpose | Rust | Python |
| --- | --- | --- |
| Report a moving frame | `ctx.set_frame_transform(FrameTransform::new("base", "tool", translation, rotation))` | `set_frame_transform(...)` |
| Report a fixed frame | `FrameTransform::new(...).fixed()` | `static=True` |
| Withdraw a frame | `ctx.clear_frame_transform("tool")` | `clear_frame_transform(...)` |
| List the own frames | `ctx.frame_transforms()` | `frame_transforms()` |
| Ask for the way between two frames | `ctx.lookup_frame_transform("component.arm/tool", "world")` | `lookup_frame_transform(...)` |
| Shared time | `ctx.now_ns()` | `now_ns()` |
| Quality of the shared time | `ctx.clock_snapshot()` | `r2kernel.core.clock` |

## Messages

| Purpose | Rust | Python |
| --- | --- | --- |
| Standard messages | structs in `r2kernel::msg::…` | dictionaries, or `r2kernel.datatype` |
| Messages of your spec files | `r2kernel_build::messages("spec").generate()` in `build.rs`, `r2kernel::include_messages!()` in the program | dictionaries |
| Announce a message that no contract names | `ctx.register_message::<M>()` | — |
| Convert between JSON and bytes at run time | `ctx.codec("msg.sensor.imu.v1/ImuSample")`, then `encode_json` and `decode_json` | `PreparedCodec` |

## Platform Tasks And Devices

| Purpose | Rust | Python |
| --- | --- | --- |
| Give Tasks to a platform | `PlatformTaskClient::connect(...)`, `submit_task`, `get_task` | `r2kernel.platform.PlatformClient` |
| Open devices and sockets in a package | `ResourceBrokerClient::new()`, `open_can_socket`, `open_device`, … | `ResourceBrokerClient` |
| Pass sockets to another program | `resource::pass_inherited_sockets`, `resource::inherited_socket` | `inherited_fd` |

The guide has [a table of the broker calls](../api/rust-sdk.md#devices-and-sockets-of-a-package).

## What Rust Does Differently

These differences are intended. They are not missing work.

| Python | Rust | Reason |
| --- | --- | --- |
| `connect_control(name, host, port)` | Control always finds the provider | A fixed address bypasses the bindings that an operator sees. |
| JSON requests with a timing header | only typed requests carry timing | Every contract has types; the JSON form is for older programs. |
| Untyped `call_procedure`, `start_operation` | typed calls and calls with bytes | The compiler checks the messages. |
| `start_*_server`, `stop_*_server`, `start_event_transport` | part of the lifecycle | A subsystem cannot forget one. |
| `get_*_info` | none | A program knows what it registered. |
| Endpoints can be registered later | only in `on_initialize` | Control checks the endpoints before the subsystem is ready. |
| A refused `start()` ends in `Error` | it keeps the state, as in C++ | The work that runs goes on. |
| A subsystem can start again after `terminate()` | `terminate()` is final; make a new `Running` | A handler that did not end cannot disturb the next run. |
| A subclass can replace `now_ns()` | `ctx.now_ns()` is always the shared time | All subsystems of a robot share one clock. |
| `asyncio` helpers | none | All calls block; use a thread for work that waits. |

`ControlGuard`, `StreamTransferAssembler` and the platform executor exist only in
Python, not in C++ or Rust. Canceling a platform Task also needs the Python
client.

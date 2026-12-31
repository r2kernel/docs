# Rust SDK

The Rust SDK lets you write subsystems in Rust. It uses the same runtime,
manifests and contracts as the Python and C++ SDKs, so a Rust gateway can serve
Python components without a change on their side.

The Rust SDK is supported since 1.1.0. Two things are not a part of it: a
package on crates.io, and an async interface.

## Requirements

| To | You need |
| --- | --- |
| build | Rust 1.85 or later. The compiler of Ubuntu 24.04 is older; use rustup. R2Kernel is not needed. |
| run | Linux and an R2Kernel installation of the same release |

The program opens `libr2kernel_comm.so` when it starts. It looks in
`<prefix>/runtime/lib`, where `<prefix>` is `R2KERNEL_PREFIX` or the default
install prefix. A missing or older library ends the start with a message
that names the file.

## Add The SDK

The SDK is not on crates.io. Take it from the SDK repository, with the tag of
your R2Kernel release:

```toml
[dependencies]
r2kernel = { git = "https://github.com/r2kernel/sdk.git", tag = "v1.2.0" }
```

Cargo then downloads the other crates that the SDK needs. For a site without
Internet access, run `cargo vendor` on a connected PC first.

## Write A Subsystem

A subsystem is a type that implements `Subsystem`. Four hooks are required, as in
Python. This component reads an IMU 100 times per second and publishes the turn
rate. Its manifest, `subsystem.yaml`:

```yaml
kind: r2kernel.subsystem
version: 1
subsystem: {name: component.turn_rate, role: component}
requires:
  imu: {contract: api.sensor.imu.source.v1}
provides:
  output:
    visibility: internal
    contract: example.turn_rate.v1
    endpoints:
      publishes: [turn_rate]
```

`src/main.rs`:

```rust
use std::process::ExitCode;
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::{Arc, Mutex, PoisonError};
use std::thread::{self, JoinHandle};
use std::time::Duration;

use r2kernel::msg::control::v1::ControlCycle;
use r2kernel::msg::core::common::primitive::v1::Float64Value;
use r2kernel::msg::sensor::imu::v1::{ImuCycleRequest, ImuCycleResponse};
use r2kernel::role::Component;
use r2kernel::{Context, Options, Result, Subsystem, Timing};

const PERIOD: Duration = Duration::from_millis(10);
const DEADLINE: Duration = Duration::from_millis(8);

#[derive(Default)]
struct TurnRate {
    is_running: Arc<AtomicBool>,
    worker: Mutex<Option<JoinHandle<()>>>,
}

impl Subsystem for TurnRate {
    type Role = Component;

    /// Announce every endpoint here. Later it is too late.
    fn on_initialize(&self, ctx: &Context<Component>) -> Result<()> {
        ctx.register_event_publish_sized::<Float64Value>("turn_rate", 64)
    }

    /// The subsystem is ready when this returns, so do not wait here.
    fn on_start(&self, ctx: &Context<Component>) -> Result<()> {
        self.is_running.store(true, Ordering::Release);
        let (ctx, is_running) = (ctx.clone(), Arc::clone(&self.is_running));
        let worker = thread::spawn(move || read_imu(&ctx, &is_running));
        *self.worker.lock().unwrap_or_else(PoisonError::into_inner) = Some(worker);
        Ok(())
    }

    /// End the threads that `on_start` started.
    fn on_terminate(&self, _: &Context<Component>) -> Result<()> {
        self.is_running.store(false, Ordering::Release);
        if let Some(worker) = self.worker.lock().unwrap_or_else(PoisonError::into_inner).take() {
            let _ = worker.join();
        }
        Ok(())
    }

    /// Return to the state before `on_start`.
    fn on_reset(&self, ctx: &Context<Component>) -> Result<()> {
        self.on_terminate(ctx)
    }
}

fn read_imu(ctx: &Context<Component>, is_running: &AtomicBool) {
    let generation = ctx.now_ns();
    let mut sequence = 0;
    let mut session = None;
    while is_running.load(Ordering::Acquire) {
        sequence += 1;
        let request = ImuCycleRequest {
            cycle: ControlCycle { generation, sequence, intent: "sample".into(), state_revision: 0 },
            expected_session_id: session.clone(),
            after_sample_id: None,
            max_samples: Some(1),
        };
        let answer: Result<ImuCycleResponse> =
            ctx.transact_bound_control("imu", "imu_cycle", &request, Timing::new(PERIOD, DEADLINE));
        let published = answer.and_then(|answer| {
            session = Some(answer.session_id);
            answer.samples.last().map_or(Ok(()), |sample| {
                ctx.publish_event("turn_rate", &Float64Value { value: sample.angular_velocity_radps.z.into() })
            })
        });
        if let Err(error) = published {
            ctx.log().warning("IMU", error.to_string());
        }
        thread::sleep(PERIOD);
    }
}

fn main() -> ExitCode {
    r2kernel::run(Options::from_args("component.turn_rate"), TurnRate::default())
}
```

`run` reads the manifests, registers the subsystem, starts it and ends it on
SIGTERM or SIGINT. A program that needs its own loop uses `Running` with
`initialize`, `start` and `terminate`.

A call through a binding fails with `NotBound` until Control has connected the
requirement. `r2kernel deploy up` does that for the bindings of a deployment. The
example only logs the error and tries again in its next cycle.

Hooks and handlers get `&self` and run on threads of the SDK, some at the same
time. Shared state therefore needs a lock or an atomic; the compiler reports it
when one is missing. A thread that keeps a `Context` must end in `on_terminate`,
or the subsystem never ends.

When a subsystem ends, new requests are refused at once, also while
`on_terminate` runs. Handlers that already run get one second to finish.
Operations are then asked to cancel and get another half second. After that
`on_terminate` runs in any case, because Control kills a managed program three
seconds after it asked it to end. A handler that takes longer can therefore still
run beside `on_terminate`.

Events are still delivered while `on_terminate` runs. When an Event handler moves an
output, protect the output with a `Mutex` that also holds a flag. `on_terminate` sets
the flag and makes the output safe under the lock. The handler does nothing when the
flag is set.

For a complete Gateway, see `sdk/rust/examples/imu_gateway` in the SDK repository.
It serves a simulated IMU to any number of Components.

## Roles

The role is a type. A call that the role does not have does not compile; the
other SDKs refuse it at run time.

| Role | Events, Procedures, Operations | Calls Control | Serves Control |
| --- | --- | --- | --- |
| `role::App` | yes | no | no |
| `role::Compound` | yes | no | no |
| `role::Component` | yes | yes | yes |
| `role::Gateway` | no | no | yes |

The start fails when the role in the manifest is another one.

## Names

Names follow the Python SDK. The
[Rust SDK Reference](../reference/rust-sdk-reference.md) lists every call with its
Python name, and [what Rust does differently](../reference/rust-sdk-reference.md#what-rust-does-differently).

A call names its provider with `Target::Binding("imu")` or
`Target::Subsystem("gateway.imu")`. The calls with `bound` in their name take the
requirement directly. A handler gets its context from the call, with
`call.context()`, and the caller with `call.source_subsystem()`.

## Answer Procedures And Receive Events

Register both in `on_initialize`. A handler gets the message as a struct and
returns the answer:

```rust
use r2kernel::msg::core::common::primitive::v1::{Float64Value, Int32Value};
use r2kernel::role::Component;
use r2kernel::{Context, Error, Event, Result};

fn register(ctx: &Context<Component>) -> Result<()> {
    ctx.register_procedure("set_speed", |_, request: Float64Value| {
        if request.value.abs() > 1.5 {
            return Err(Error::refused("too_fast", "the limit is 1.5 m/s"));
        }
        Ok(request)
    })?;
    ctx.register_event_subscribe_sized("battery_percent", 64, |ctx, event: Event<Int32Value>| {
        if event.message.value < 10 {
            ctx.log().warning("Battery", format!("{} reports {} %", event.publisher, event.message.value));
        }
        Ok(())
    })
}
```

The caller waits up to the time limit and can tell the reasons of a refusal apart:

```rust
use std::time::Duration;

use r2kernel::msg::core::common::primitive::v1::Float64Value;
use r2kernel::role::App;
use r2kernel::{Context, Error, Result};

fn slow_down(ctx: &Context<App>) -> Result<()> {
    let request = Float64Value { value: 0.5 };
    let answer: Result<Float64Value> =
        ctx.call_bound_procedure("drive", "set_speed", &request, Duration::from_millis(500));
    match answer {
        Ok(speed) => ctx.log().info("Drive", format!("{} m/s", speed.value)),
        Err(error) if error.code() == Some("too_fast") => ctx.log().warning("Drive", error.to_string()),
        Err(Error::Timeout(_)) => ctx.log().warning("Drive", "no answer; the speed is unknown"),
        Err(error) => return Err(error),
    }
    Ok(())
}
```

All Event handlers of a subsystem run one after the other on one thread. Give long
work to a thread of your own.

## Run An Operation

An Operation is work that takes longer than a call. The handler reports progress
and checks regularly whether it should stop:

```rust
use std::thread;
use std::time::Duration;

use r2kernel::msg::core::common::primitive::v1::Int32Value;
use r2kernel::role::Component;
use r2kernel::{Context, OperationCall, Result};

fn register(ctx: &Context<Component>) -> Result<()> {
    ctx.register_operation("count_down", |call: &OperationCall<_, Int32Value>, from: Int32Value| {
        for left in (0..from.value).rev() {
            if call.is_cancel_requested() {
                return Err(call.canceled());
            }
            call.publish_feedback(&Int32Value { value: left })?;
            thread::sleep(Duration::from_secs(1));
        }
        Ok(Int32Value { value: 0 })
    })
}
```

The other side starts it and follows it. Subscribe first, so that no Event is
missed:

```rust
use std::time::Duration;

use r2kernel::msg::core::common::primitive::v1::Int32Value;
use r2kernel::role::App;
use r2kernel::{Context, OperationContent, OperationHandle, OperationUpdate, Result, Target};

const TIMER: &str = "component.timer";

fn count_down(ctx: &Context<App>) -> Result<OperationHandle> {
    ctx.subscribe_operation(TIMER, "count_down", |ctx, update: OperationUpdate<Int32Value, Int32Value>| {
        match update.content {
            OperationContent::Feedback(left) => ctx.log().info("Timer", format!("{} s left", left.value)),
            OperationContent::State { state, .. } => ctx.log().info("Timer", state),
            _ => {}
        }
        Ok(())
    })?;
    ctx.start_operation(Target::Subsystem(TIMER), "count_down", &Int32Value { value: 10 }, Duration::from_secs(1))
}
```

## Messages

Every message is a struct. The standard messages are in `r2kernel::msg`: for
example, `msg.sensor.imu.v1/ImuCycleRequest` is
`r2kernel::msg::sensor::imu::v1::ImuCycleRequest`. An optional field is an
`Option`, and a forgotten field is a compiler error.

For your own spec files, let the build script make the types:

```toml
[build-dependencies]
r2kernel-build = { git = "https://github.com/r2kernel/sdk.git", tag = "v1.2.0" }
```

`build.rs`, with the folder that contains `messages/` and `apis/`:

```rust
fn main() {
    r2kernel_build::messages("spec").generate();
}
```

Then write `r2kernel::include_messages!();` once in `src/main.rs`. The types are
in `msg::…` and `api::…`.

The start fails when a message of the program differs from the dictionary of the
runtime. Control must also know every message before the subsystem is ready. It
learns them from the contracts in the manifest and from the registered
endpoints. For a message that appears in neither, call
`ctx.register_message::<M>()` in `on_initialize`.

## Errors

A handler that returns `Err` answers its caller with an error. Use
`Error::refused("not_homed", "home the axis first")` when the caller should be
able to tell the reasons apart. For calls, the kind of the error says what
happened:

| Kind | Meaning |
| --- | --- |
| `Refused` | The provider answered with an error. `code()` gives its reason. |
| `Timeout` | No answer in time. It is unknown whether the request had an effect. |
| `Busy` | The last call on this connection has not ended yet. |
| `NotBound` | The requirement has no provider. |
| `Contract`, `Manifest`, `Config`, `Codec` | The program or its files are wrong. |
| `Runtime` | The runtime library, Control or the operating system failed. |

The SDK never sends such a call twice. Only the start is patient: a subsystem
that starts before Control tries to register up to 20 times, 0.1 s apart. When
Control takes the connection and does not answer, each try can last two seconds.

After a panic in a handler, the caller gets an error and the subsystem keeps
running. A panic in a hook fails the transition. Both need the default
`panic = "unwind"`; with `panic = "abort"` the process ends.

## Packages

A managed package starts any program. Keep the Rust sources outside the package
folder and copy only the program into it, for example to `bin/`. The build
otherwise packs the whole `target/` folder, which can have several gigabytes.

## Devices And Sockets Of A Package

A managed package runs in a sandbox. The resource broker opens the devices and
sockets that the package claims and passes them to the program:

```rust
use r2kernel::resource::{CanOptions, ResourceBrokerClient};

let bus = ResourceBrokerClient::new()?.open_can_socket("can0", CanOptions::default())?;
```

`bus.handle` is the open socket, which closes when it is dropped. `bus.metadata`
is the description that the broker sent.

| Call | Type of the handle |
| --- | --- |
| `open_can_socket("can0", CanOptions::default())` | `OwnedFd` |
| `open_udp_socket("eth0", ([0, 0, 0, 0], 5000))` | `UdpSocket` |
| `open_tcp_stream("eth0", ([0, 0, 0, 0], 0), ([10, 0, 0, 5], 502))` | `TcpStream` |
| `open_tcp_listener("eth0", ([0, 0, 0, 0], 7000), 128)` | `TcpListener` |
| `open_device("/dev/ttyUSB0", DeviceOptions::default())` | `File` |
| `open_uplink_tcp("api.example.com", 443, timeout)` | `UnixStream` |
| `open_frontend_tcp_listener(FrontendOptions::default())` | `FrontendListener` |

- CAN sockets and device files do not block by default: a read without data
  returns `WouldBlock`. The options change that.
- For CAN frames, `CanSocket::from(bus.handle)` of the crate `socketcan` works.
- `open_uplink_tcp` is for Apps and has no TLS. Give the stream to the TLS library
  of your choice.
- A `FrontendListener` gives Unix connections; `address()` is where browsers
  connect. Keep it until the server ends, because dropping it stops the listener.
- A refusal is `Error::Refused`, for example with the code `app_uplink_off`.
- `pass_inherited_sockets` gives sockets to a program that yours starts, and
  `inherited_socket` takes them there.
- When the sandbox refuses a socket that the program opens itself,
  `sandbox_socket_denial` explains the reason.

[Resource Control](../operate/resource-control.md#package-resource-declaration)
shows how a package claims devices, and
[App Network Access](../operate/app-outbound-connections.md) how a host allows
outbound connections.

### A Gateway For A Serial Device

This gateway switches a lamp over a serial port. It opens the port through the
broker, answers one Control topic and leaves the lamp off when it ends. The lamp
also goes off when no request arrived for a second:

```rust
use std::fs::File;
use std::io::Write;
use std::process::ExitCode;
use std::sync::{Arc, Mutex, MutexGuard, PoisonError};
use std::thread;
use std::time::{Duration, Instant};

use r2kernel::msg::core::common::primitive::v1::BoolValue;
use r2kernel::resource::{DeviceOptions, ResourceBrokerClient};
use r2kernel::role::Gateway;
use r2kernel::{Context, Error, Options, Result, Subsystem};

/// The lamp goes off when no request came for this time.
const COMMAND_TIMEOUT: Duration = Duration::from_secs(1);

#[derive(Default)]
struct Output {
    port: Option<File>,
    /// While the lamp is on: when it goes off without another request.
    on_until: Option<Instant>,
}

impl Output {
    fn switch(&mut self, is_on: bool) -> Result<()> {
        let port = self.port.as_mut().ok_or_else(|| Error::refused("not_open", "the port is closed"))?;
        let command: &[u8] = if is_on { b"on\n" } else { b"off\n" };
        port.write_all(command).map_err(|error| Error::refused("device_failed", error.to_string()))?;
        self.on_until = is_on.then(|| Instant::now() + COMMAND_TIMEOUT);
        Ok(())
    }
}

#[derive(Default)]
struct Lamp {
    output: Arc<Mutex<Output>>,
}

fn lock(output: &Mutex<Output>) -> MutexGuard<'_, Output> {
    output.lock().unwrap_or_else(PoisonError::into_inner)
}

/// Switches the lamp off when the requests stop. Ends when the port is closed.
fn watch(ctx: &Context<Gateway>, output: &Mutex<Output>) {
    loop {
        thread::sleep(COMMAND_TIMEOUT / 10);
        let mut output = lock(output);
        if output.port.is_none() {
            return;
        }
        if output.on_until.is_some_and(|end| Instant::now() >= end) {
            // After a failure `on_until` stays, so the next round tries again.
            if let Err(error) = output.switch(false) {
                ctx.log().error("Lamp", error.to_string());
            }
        }
    }
}

impl Subsystem for Lamp {
    type Role = Gateway;

    fn on_initialize(&self, ctx: &Context<Gateway>) -> Result<()> {
        let device = ResourceBrokerClient::new()?.open_device("/dev/ttyUSB0", DeviceOptions::default())?;
        lock(&self.output).port = Some(device.handle);
        let (watcher, output) = (ctx.clone(), Arc::clone(&self.output));
        thread::spawn(move || watch(&watcher, &output));
        let output = Arc::clone(&self.output);
        ctx.register_control_endpoint("set_lamp", move |call, request: BoolValue| {
            if !call.context().is_operating() {
                return Err(Error::refused("not_operating", "start the gateway first"));
            }
            lock(&output).switch(request.value)?;
            Ok(request)
        })
    }

    fn on_start(&self, _: &Context<Gateway>) -> Result<()> {
        lock(&self.output).switch(false)
    }

    fn on_terminate(&self, _: &Context<Gateway>) -> Result<()> {
        let mut output = lock(&self.output);
        let result = output.switch(false);
        output.port = None;
        result
    }

    fn on_reset(&self, _: &Context<Gateway>) -> Result<()> {
        lock(&self.output).switch(false)
    }
}

fn main() -> ExitCode {
    r2kernel::run(Options::from_args("gateway.lamp"), Lamp::default())
}
```

A request can also arrive while the gateway is paused or in a fault, so the handler
checks `is_operating`. The caller repeats its request while it wants light: when
its program or the connection fails, nobody else switches the lamp off. Give every
output that stays on such a time limit. The public contracts for motors, digital
outputs and speakers already have one; see
[Gateway Device Contracts](../spec/gateway-device-contracts.md#data-flow).

The package claims the port in its `package.yaml`:

```yaml
schema_version: 1
name: gateway.lamp
entrypoint:
  command: bin/gateway
resources:
  devices:
    paths: [/dev/ttyUSB0]
  sandbox:
    network: brokered
    devices: managed
```

## Several Subsystems Or Your Own Loop

`run` is for a program with one subsystem. A program that holds several, or that
must keep its main thread, uses `Running`:

```rust
use r2kernel::{Options, Result, Running, Subsystem};

fn serve<S: Subsystem>(subsystem: S, work: impl FnOnce(&Running<S>)) -> Result<()> {
    let running = Running::new(Options::new("component.mine"), subsystem)?;
    running.initialize()?;
    running.start()?;
    work(&running);
    running.terminate()
}
```

Such a program handles SIGTERM itself. Dropping a `Running` also ends its
subsystem.

## Compatibility

A program written for 1.1.0 compiles with every later 1.x release and behaves the
same. A call that must go is first marked as deprecated for one minor release.
Two things can still need a change in your program or on your build PC:

- When a new release adds an optional field to a message, the compiler shows where
  your program must set it.
- The minimum Rust version can rise in a minor release.

A call or a message type for an interface that is a preview itself can change with this
interface: [Platform Actions](../spec/platform-actions.md),
[Gripper Motion](../reference/gripper-motion.md),
[Localizer Start Pose](../reference/localizer-start-pose.md),
[4D radar](../reference/radar4d-source-control.md), and
[microphone and speaker](../reference/microphone-and-speaker.md).

These parts are made so that later releases can add to them:

- Most structs and enums are `#[non_exhaustive]`. Create such a struct with its
  constructor and change its fields, as in
  `let mut options = CanOptions::default(); options.can_fd_frames = true;`.
  Give a `match` on such an enum a `_` arm.
- `Subsystem` can get more hooks that have a default.
- `Role` and `Message` are not for your own types.

The [Rust SDK Reference](../reference/rust-sdk-reference.md#what-rust-does-differently)
has the intended differences to Python, such as calls that always block.

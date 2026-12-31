# Support and Compatibility

Use this page to check whether R2Kernel fits the intended deployment. For
version-specific changes, measured qualification conditions and release downloads,
see [R2Kernel Releases](https://github.com/r2kernel/r2kernel/releases).

## Supported Targets

Runtime bundles target Linux `x86_64` and `aarch64`. The documented installation
path targets Ubuntu/Debian. macOS and Windows are not runtime deployment targets.

The `aarch64` bundles are not qualified for ARM hardware in general. Test builds of
1.1.0 and 1.2.0 were run on one Jetson Orin Nano: a fresh installation with system
services, upgrades between these builds, a reboot, the single-host release tests with
Python, C++ and Rust, the two-host release tests together with one `x86_64` host, and
managed packages that open CAN, UDP and serial devices through the resource broker.
Other ARM computers were not tested.

The public subsystem SDKs are Python, C++ and Rust. They follow the same
validation rules. The [Subsystem SDK Reference](subsystem-sdk-reference.md) lists
the Python and C++ names, and the [Rust SDK](../api/rust-sdk.md) has its own guide
with its [compatibility rules](../api/rust-sdk.md#compatibility). Rust was tested
with simulated devices, not with a physical sensor. No other language SDK is
published. The C ABI of the
communication library `libr2kernel_comm` (`r2kernel_comm.h`,
`r2kernel_comm_control.h`) is the low-level interface used by those SDKs.

Managed execution needs the Linux authority prerequisites, including a delegated
cgroup v2 subtree and the supported process/descriptor facilities. Check
[Resource Authority](resource-authority.md) and
[Container Deployment](../operate/container-deployment.md) before deploying in a
container.

## Version Compatibility

Keep the runtime, SDKs and subsystem processes on the same release. Upgrade every
host in a federation or PTP domain together. There is no mixed-version transport
fallback. The C++ SDK and C ABI use the 1.x ABI baseline; compatible ABI versioning
does not make arbitrary runtime/SDK combinations supported.

There is one tested exception, for the time of an upgrade: on one host, Control 1.1.0
works with programs that use the 1.0.2 SDK, and Control 1.0.2 with programs that use the
1.1.0 SDK. This was tested with Python programs on `x86_64`. The C++ library exports the
same symbols in both versions. Hosts with different versions in one federation were not
tested and are not supported.

An existing prerelease, a newer version, or an installation without a readable
final version requires a clean installation. Keep configuration and credentials
you need, then follow [Replacing an installation](installation-reference.md#replacing-an-installation).
Historical rename lists and
upgrade changes belong in the official release notes.

## Timing and Hardware Limits

R2Kernel is not qualified for hard-real-time operation. A finite benchmark is not
a WCET bound, physical-actuator completion guarantee or general 1 kHz acceptance
result. Python is outside strict 1 ms periodic acceptance. Same-slot named
shared-memory synchronization latency and throughput are not measured.

Host-to-host Control is best effort. Hardware PTP following under the standard
PTP timescale and interoperability with third-party PTP hardware have not been
verified on hardware; no hardware time-sync accuracy is claimed. If the time-sync
supervisor is killed with `SIGKILL`, kernel tick and frequency settings are not
restored. Use [Time Sync Operations](../operate/time-sync-operations.md) and
[Deployment Checks](../operate/deployment-checks.md) for workload acceptance.

## Trust and Recovery Boundaries

- Shared IPC groups and federation keys are for mutually trusted participants.
  Control authentication does not encrypt payloads or prove physical sample time.
  Brokered CAN/UDP descriptors and host-wide network capabilities do not provide
  hostile-tenant isolation. See [Web and API Security](../operate/web-and-api-security.md).
- Some package-provided spec and Gateway contract reads are not bounded by file
  type, size or execution time. Treat package inputs as trusted; validation is
  not a sandbox. Blocking filesystem operations can outlast a request deadline.
- Keep recovery state after failed or uncertain cleanup. Package uninstall can
  retain instance runtime directories under `<prefix>/var/run/packages/<uid>/`;
  remove them only when no longer used. See [Troubleshooting](../operate/troubleshooting.md).
- Participants in a named shared-memory topic must use the same release, apart from
  the exception in [Version Compatibility](#version-compatibility).
  Interrupted writes have no rollback. Do not reuse a shared-memory handle in a
  forked child. See [Data Types and Binary Encoding](data-types-and-binary-encoding.md).
- A forked child must not use or destroy an inherited native client. C++ lifecycle
  calls need coordinated ownership: cross-thread dependency cycles are not
  detected, `terminate()` is not async-signal-safe, and a handler that ignores
  cancellation can block shutdown. See the [Subsystem SDK Reference](subsystem-sdk-reference.md).
- Resource-service stalls and admission overload can delay handlers, heartbeat
  and federation readiness. Event timing diagnostics can have coverage gaps.
  WebSockets do not provide a general ping, idle-limit or send-timeout contract.
  See [Deployment Checks](../operate/deployment-checks.md).

Use the package instance API for link-layer status that the Console does not
show. Retiring a federation key pauses affected Event traffic until the peer
reconnects. For product-specific release limitations and qualification evidence,
use the official [R2Kernel Releases](https://github.com/r2kernel/r2kernel/releases).

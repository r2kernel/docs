# API Reference

Use this section when you need table-oriented lookup for public R2Kernel API
surfaces.

The Develop API pages explain which API to use and how the flow works. The
Reference API pages list the public surface in a denser form.

| Reference | Scope |
| --- | --- |
| [GNSS Source Control](gnss-source-control.md) | GNSS source cycle, receiver fix, clock and uncertainty semantics, and session handling |
| [IMU Source Control](imu-source-control.md) | IMU sample batches, cursor and session handling, clocks, and several consumers |
| [4D Radar Source Control (Preview)](radar4d-source-control.md) | 4D radar frames, detection fields, sign of the radial velocity, and coverage |
| [Force/Torque Source Control](force-torque-source-control.md) | sign, raw values, zero point, and overload |
| [Device Inputs And Outputs](device-inputs-and-outputs.md) | latest inputs, unknown values, change counts, and held digital and analog outputs |
| [Thruster Control](thruster-control.md) | arming, command values, and what happens when commands stop |
| [Microphone And Speaker (Preview)](microphone-and-speaker.md) | audio blocks, recording with an index, playback queue, stop, and gaps |
| [Articulated Power And Controlled Stop](articulated-power-and-controlled-stop.md) | joint drive power, drive faults, and a latched stop with measured rest |
| [Gripper Motion (Preview)](gripper-motion.md) | goals, outcomes, limits, and the force on a held object |
| [Localizer Start Pose (Preview)](localizer-start-pose.md) | start pose, confirmation, outcomes, and states |
| [Subsystem SDK Reference](subsystem-sdk-reference.md) | Python and C++ subsystem-author classes, lifecycle hooks, method groups, and resource helpers |
| [Rust SDK Reference](rust-sdk-reference.md) | The calls of the Rust SDK with their Python names |
| [Host Control REST Routes](host-control-rest-routes.md) | HTTP routes exposed by the control backend |
| [Host Control WebSocket Messages](host-control-websocket-messages.md) | WebSocket endpoints, client message kinds, server responses, and common fields |
| [WebSocket Facade](websocket-facade.md) | Browser-facing Event observation and Procedure/Operation control boundary |
| [Data Types And Binary Encoding](data-types-and-binary-encoding.md) | Binary message encoding and typed payload rules |

Language-neutral semantic contracts are separate from runtime API methods.

| Spec reference | Scope |
| --- | --- |
| [Message Index](../spec/message-index.md) | `msg.*` message namespaces and message types |
| [API Contract Reference](../spec/api-contract-reference.md) | `api.*` endpoint contracts |
| [Components](../spec/components.md) | component contract bundles |
| [Gateway Device Contracts](../spec/gateway-device-contracts.md) | which contract a device gets, data flow, and servo codes |
| [Domain Coverage](../spec/domain-coverage.md) | domain-level coverage map |

## Source Of Truth

The versioned Python, C++ and Rust SDKs, installed C++ headers, generated spec
dictionary, and Host API reference are the public sources of truth. Public
integrations must not depend on runtime implementation modules or undocumented
routes. A mismatch between a released SDK and this reference is a documentation
defect and should be reported against that release.

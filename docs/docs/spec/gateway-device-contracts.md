# Gateway Device Contracts

A Gateway connects devices to R2Kernel. It may use only contracts whose
endpoints are all Controls. An App cannot use Controls, so it reaches a device
through a Component.

## Choose A Contract

<!-- gateway-contracts:begin, written by generate_reference_docs.py -->

| Contract | Control | Data flow | Description |
| --- | --- | --- | --- |
| [`api.actuator.drive.v1`](api-contract-reference.md#api-actuator-drive-v1) | `drive_command` | not defined | **Deprecated since 1.1.0.** Use `api.actuator.servo.v1`. Deterministic low-level drive command and state exchange. |
| [`api.actuator.servo.v1`](api-contract-reference.md#api-actuator-servo-v1) | `servo_control` | periodic command | Periodic servo command and sampled link-state Control contract. |
| [`api.actuator.thruster.v1`](api-contract-reference.md#api-actuator-thruster-v1) | `thruster_control` | periodic command | Periodic command and sampled state of the propellers or jets of one device. |
| [`api.io.analog.timed_output.v1`](api-contract-reference.md#api-io-analog-timed-output-v1) | `analog_output_control` | held output | Analog output Control with explicit command and keep cycles under a binding-selected update-gap lease. |
| [`api.io.digital.timed_output.v1`](api-contract-reference.md#api-io-digital-timed-output-v1) | `digital_output_control` | held output | Digital output Control with explicit command and keep cycles under a binding-selected update-gap lease. |
| [`api.io.input.source.v1`](api-contract-reference.md#api-io-input-source-v1) | `io_input_cycle` | latest value | Control-only polling contract for the latest state of the digital and analog inputs of one device. |
| [`api.media.display.v1`](api-contract-reference.md#api-media-display-v1) | `display_cycle` | held output | Control-only visual transfer admission, retention, and output status contract. |
| [`api.media.speaker.v1`](api-contract-reference.md#api-media-speaker-v1) | `speaker_cycle` | held output | **Preview.** Not yet used with a real sound device, so it may still change. Control-only audio playback with an explicit stop and a binding-selected update-gap lease. |
| [`api.sensor.camera.source.v1`](api-contract-reference.md#api-sensor-camera-source-v1) | `camera_cycle` | sample in parts | Control-only polling contract for prepared camera samples and typed visual transfer parts. |
| [`api.sensor.depth.source.v1`](api-contract-reference.md#api-sensor-depth-source-v1) | `depth_cycle` | sample in parts | Control-only polling contract for prepared depth measurements and typed transfer parts. |
| [`api.sensor.force_torque.source.v1`](api-contract-reference.md#api-sensor-force-torque-source-v1) | `force_torque_cycle` | every sample | Control-only polling contract for every sample of one six-axis force/torque sensor. |
| [`api.sensor.gnss.source.v1`](api-contract-reference.md#api-sensor-gnss-source-v1) | `gnss_cycle` | latest value | Control-only polling contract for the latest receiver-reported GNSS fix. |
| [`api.sensor.imu.source.v1`](api-contract-reference.md#api-sensor-imu-source-v1) | `imu_cycle` | every sample | Control-only polling contract for every sample of one inertial measurement unit. |
| [`api.sensor.lidar.source.v1`](api-contract-reference.md#api-sensor-lidar-source-v1) | `lidar_cycle` | sample in parts | Control-only polling contract for native LiDAR scans and typed transfer parts. |
| [`api.sensor.microphone.source.v1`](api-contract-reference.md#api-sensor-microphone-source-v1) | `microphone_cycle` | every sample | **Preview.** Not yet used with a real sound device, so it may still change. Control-only polling contract for every audio frame of one microphone or microphone array. |
| [`api.sensor.pointcloud.source.v1`](api-contract-reference.md#api-sensor-pointcloud-source-v1) | `pointcloud_cycle` | sample in parts | Control-only polling contract for prepared point-cloud samples and typed transfer parts. |
| [`api.sensor.radar.source.v1`](api-contract-reference.md#api-sensor-radar-source-v1) | `radar_cycle` | every sample | Control-only polling contract for prepared sectors from an integrated 360-degree rotating radar; no external motor is required. |
| [`api.sensor.radar4d.source.v1`](api-contract-reference.md#api-sensor-radar4d-source-v1) | `radar4d_cycle` | every sample | **Preview.** Not yet used with a real radar, so it may still change. Control-only polling contract for every detection frame of one 4D radar. |
| [`api.sensor.rgbd.source.v1`](api-contract-reference.md#api-sensor-rgbd-source-v1) | `rgbd_cycle` | sample in parts | Control-only polling contract for paired color/depth samples with explicit capture-set identity. |

These contracts also have only Controls, but they are for motion controllers, which are Components:

- [`api.motion.articulated.trajectory.offset.v1`](api-contract-reference.md#api-motion-articulated-trajectory-offset-v1)
- [`api.motion.articulated.velocity.v1`](api-contract-reference.md#api-motion-articulated-velocity-v1)
- [`api.motion.manipulator.cartesian.offset.v1`](api-contract-reference.md#api-motion-manipulator-cartesian-offset-v1)
- [`api.motion.manipulator.velocity.v1`](api-contract-reference.md#api-motion-manipulator-velocity-v1)

<!-- gateway-contracts:end -->

If no contract fits the device, define one in the
[package](contracts-and-components.md#public-and-package-local-contracts). Start
from a contract with the same data flow.

## Rules

1. **One contract per kind of device.** Every motor uses the servo contract, for
   example. This limits the number of contracts, not of interfaces: a Gateway
   provides one interface per device, also several with the same contract, such as
   `camera_left` and `camera_right`. A bumper, a limit switch, a suction cup or a signal
   lamp has no contract of its own. It is an
   [input or output](../reference/device-inputs-and-outputs.md).
2. **A contract states how its data flows.** See the next section.
3. **Large data and fast commands do not share an interface.** Every bound
   consumer of an interface has one Control lane, and a lane carries one exchange
   at a time. A video frame would delay the motor command behind it. In Python,
   also use a separate Gateway process for a fast actuator, because the interfaces
   of one process share one interpreter.
4. **A sensor contract carries what the device measured.** Leave out what the
   device does not report. Do not send an estimate, a placeholder or a
   simulator's true value instead.
5. **Facilities are Components.** A door, an elevator or a conveyor combines
   inputs, outputs and safety logic. Its Component uses the Gateway's contracts.

## Data Flow

| Data flow | Consumer | After missed cycles |
| --- | --- | --- |
| Periodic command | sends a new command every cycle | The Gateway brings the device to its safe state. |
| Held output | sends a command once and keeps it alive with `keep` cycles | The output goes to its safe state when the update gap is exceeded. |
| Every sample | asks for what follows the last sample it received | The next requests return the missed samples that the Gateway still holds. A lost sample shows as a gap in the IDs or as `resync_required`. |
| Sample in parts | the same, but one sample arrives in several bounded parts | The consumer finishes the sample or asks for a new one. |
| Latest value | asks for the newest value | The next request returns the newest value. |

R2Kernel does not stop a device by itself. A safe state is part of the Gateway,
and the person who builds the system has to validate it. See
[Control Cycles and Typed Streams](control-cycles-and-streaming.md).

## Servo

`api.actuator.servo.v1` commands all axes of one drive link together. Each axis
has a name and takes a position, velocity or effort target, with optional
stiffness and damping.

The contract leaves the command codes to the controller. Use these unless the
device needs others, and document yours if they differ:

| Field | Values |
| --- | --- |
| `servo_cmd` | 0 no change, 1 on, 2 off, 3 clear fault |
| `drive_mode`, per axis | 0 position, 1 velocity, 2 effort, 3 impedance. Leave it empty if the controller has one fixed mode. |
| Targets and state | rad, rad/s and N·m. For a linear axis m, m/s and N. |

`api.actuator.drive.v1` is deprecated. It addresses channels by number, does not
define what happens when commands stop, and does not say whether a command was
applied. It keeps working. Use the servo contract for new Gateways.

Propellers and jets are not servos. They have
[their own contract](../reference/thruster-control.md), whose only stopped state is
zero output.

To switch the power of an arm from an App, use
[`api.motion.articulated.power.v1`](../reference/articulated-power-and-controlled-stop.md).
A Component provides it.

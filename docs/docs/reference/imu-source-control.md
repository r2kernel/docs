# IMU Source Control

`api.sensor.imu.source.v1` is a Control-only interface for the samples of one
inertial measurement unit. A consumer usually integrates them, so a response
carries every sample since the consumer's last one, not only the latest.

The endpoint is `imu_cycle`. Its typed request and response are
`msg.sensor.imu.v1/ImuCycleRequest` and `msg.sensor.imu.v1/ImuCycleResponse`.
The complete field inventory is in the generated
[API Contract Reference](../spec/api-contract-reference.md#api-sensor-imu-source-v1)
and [Message Index](../spec/message-index.md#msg-sensor-imu-v1).

## Sample Exchange

The request includes a `ControlCycle` with an explicit generation, strictly
increasing sequence, `sample` intent and state revision.

| Request | Response |
| --- | --- |
| No `expected_session_id` | The current `session_id` and the newest sample alone. Use this once, to discover the source. |
| `expected_session_id` and `after_sample_id` | Every held sample after the cursor, oldest first. |
| `expected_session_id` without a cursor | The newest sample alone. |

`max_samples` limits one response and is at least 1. The provider may return
fewer; the next request continues where the cursor stands. A provider holds at
least 64 samples, which cover 128 ms at 500 Hz. A cursor without its session is
invalid.

| Response status | Meaning |
| --- | --- |
| `sample_available` | `samples` has at least one new sample. |
| `no_new_sample` | Nothing newer than the cursor. A source that stopped delivering answers this; it never repeats an old sample. |
| `resync_required` | The source session changed. Adopt the response `session_id`, drop the cursor and start again in a new cycle. |
| `device_error` | The provider knows of a device failure. |

Every status except `sample_available` has empty `samples`.

### Lost Samples

`sample_id` increases by one per sample within a session. A gap is a loss:
either the consumer polled too late and the provider no longer holds the
samples, or the device dropped them and the provider gave them IDs. Neither
case causes `resync_required`. The consumer decides whether it can bridge the gap.

### Several Consumers

More than one Component may bind to the same IMU. Each keeps its own cursor and
its own cycle numbers. Every bound consumer has its own Control lane, so two
requests can reach the provider at the same time; it must guard its samples with
a lock. After a failed request, a consumer sends a new cycle with the same
cursor and loses no sample that the provider still holds.

A provider for several consumers keeps its cycle order per calling subsystem and
checks the caller with `bound_control_session(interface, source_subsystem)`.
`validate_control_authority` and `bound_control_owner` expect a single owner and
refuse everybody once a second consumer is bound. Self-binding allows one holder
per Gateway interface, so further consumers need deployment or operator bindings.

## Time

`source_time_ns` is the measurement time on `source_clock` and the only time to
integrate over. It increases strictly within a session. A new session
has its own clock, so restart the integration after `resync_required`.

| `source_clock` | Meaning |
| --- | --- |
| `device` | The sensor stamps its own samples. |
| `simulation` | Simulation time. It may run slower or faster than real time. |
| `receive` | The sensor gives no time and the Gateway stamped the arrival. |

`observed_at_sync_ns` is present only when the provider has a verified mapping
from `source_clock` to `r2kernel_sync`. Never fill it with the receive time.

## Measurement

- `frame_id` is the sensor frame. No mounting correction is applied.
- `angular_velocity_radps` is always present. Sensors without an accelerometer
  omit `linear_acceleration_mps2`.
- `linear_acceleration_mps2` is specific force with gravity included. A level
  sensor at rest reads about +9.81 on its up axis.
- `orientation` is present only when the device reports it. Omit it instead of
  sending an identity quaternion.

Pose, velocity, contacts and simulator truth do not belong to this contract. The
contract has a Control endpoint, so an App cannot require it; an App reads
derived state from a Component.

The rotating radar of the [Cleaner Robot gateway](../tutorials/build-gateway-subsystem.md#four-data-flows)
is read in the same way. The Rust SDK guide has a complete
[Gateway for an IMU](../api/rust-sdk.md).

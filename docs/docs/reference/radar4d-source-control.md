# 4D Radar Source Control (Preview)

`api.sensor.radar4d.source.v1` is a Control-only interface for the detections of
one 4D radar. A 4D radar measures range, azimuth, elevation and radial velocity.
For a rotating 2D radar use `api.sensor.radar.source.v1`.

!!! warning "Preview"
    This contract works in 1.1.0, but it was only used with a simulator. It may
    change until it has been used with a real radar. If you build a product on it,
    expect to adapt it once.

The endpoint is `radar4d_cycle`. Its typed request and response are
`msg.sensor.radar4d.v1/Radar4dCycleRequest` and
`msg.sensor.radar4d.v1/Radar4dCycleResponse`. The complete field inventory is in
the generated
[API Contract Reference](../spec/api-contract-reference.md#api-sensor-radar4d-source-v1)
and [Message Index](../spec/message-index.md#msg-sensor-radar4d-v1).

## Frame Exchange

One response carries one frame: all detections of one acquisition.

| Request | Response |
| --- | --- |
| No `expected_session_id` | The current `session_id` and the newest frame. Use this once, to discover the source. |
| `expected_session_id` and `after_sample_id` | The oldest held frame after the cursor. |
| `expected_session_id` without a cursor | The newest frame. |

| Response status | Meaning |
| --- | --- |
| `sample_available` | `frame` is present. |
| `no_new_sample` | Nothing newer than the cursor. |
| `resync_required` | The source session changed. Adopt the response `session_id` and drop the cursor. |
| `device_error` | The radar cannot measure. `detail` says why. |

A provider holds at least 4 frames, which cover 200 ms at 20 Hz. To catch up, a
consumer asks again at once. Cycles, lost samples, several consumers and clocks
work as in the [IMU contract](imu-source-control.md).

A frame without detections means that the radar measured and found nothing. A
radar that cannot measure answers `device_error` instead.

## Detections

Every vector has one entry per detection, in the same order.

| Field | Meaning |
| --- | --- |
| `range_m` | distance from the sensor |
| `azimuth_rad` | `atan2(y, x)`, positive to the left |
| `elevation_rad` | angle above the sensor's x-y plane, positive up |
| `radial_velocity_mps` | **positive when the point moves away**, negative when it approaches |

These four are always present. The Gateway fills an optional field only when the
radar reports it: `time_offset_ns`, `rcs_dbsm`, `snr_db`, the standard deviations
`*_std_*`, `existence_probability` and `ambiguity_flags`.

The sensor frame has x forward, y left and z up. The Gateway converts a radar that
reports x, y and z, or uses other angles or the opposite sign. It applies no
mounting correction.

## Frame

| Field | Meaning |
| --- | --- |
| `source_time_ns`, `acquisition_duration_ns` | Start and length of the acquisition on `source_clock`. The duration is 0 when the radar does not tell it. |
| `time_offset_ns` | Time of each detection after `source_time_ns`. |
| `coverage` | Field of view, largest range and Doppler span. It tells where an empty frame means "nothing there". |
| `velocity_reference` | `sensor` for the raw Doppler relative to the moving sensor. `ground` when the radar already removed its own motion. |
| `truncated` | The detection limit was reached, so detections are missing. |
| `degraded` | The radar reports reduced performance, for example blockage or interference. |

Object classes, tracks and the pose of the sensor do not belong to this contract.
A Component derives them.

## Size

A frame of 800 detections with every optional field has about 40 KB. With the
Python SDK it takes about 5 ms to encode and 4 ms to decode on a desktop PC. For
several thousand detections per frame use C++ or Rust on both sides.

The rotating radar of the [Cleaner Robot gateway](../tutorials/build-gateway-subsystem.md#four-data-flows)
is read in the same way.

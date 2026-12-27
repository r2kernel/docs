# Force/Torque Source Control

`api.sensor.force_torque.source.v1` is a Control-only interface for one six-axis
force/torque sensor, such as the one between the arm and the tool. A response
carries every sample since the consumer's last one, because a short contact can lie
between two requests.

The endpoint is `force_torque_cycle`. Its typed request and response are
`msg.sensor.force_torque.v1/ForceTorqueCycleRequest` and
`msg.sensor.force_torque.v1/ForceTorqueCycleResponse`. The complete field inventory
is in the generated
[API Contract Reference](../spec/api-contract-reference.md#api-sensor-force-torque-source-v1)
and [Message Index](../spec/message-index.md#msg-sensor-force-torque-v1).

Requests, response statuses, lost samples, several consumers and clocks work as in
the [IMU contract](imu-source-control.md). A provider holds at least 64 samples.

## Sign

`force_n` and `torque_nm` are **what the tool side exerts on the sensor**, in the
sensor frame `frame_id`. The torque is about the origin of that frame.

| Situation, with the z axis from the sensor towards the tool | `force_n.z` |
| --- | --- |
| The tool hangs below the sensor. | positive, the weight pulls |
| The tool is pressed on a table. | negative, the table pushes |

A sensor or a simulator may report the opposite, the load on the tool. Then the Gateway
changes the sign of all six values. Check it once: hang a known weight on the sensor.

## Raw Values

The provider removes no zero offset, no tool weight and no gravity. The consumer
knows the tool and the pose, so it does this:

1. Take the mean of some samples while nothing touches the tool. This is the zero
   point for this pose.
2. When the tool turns, calculate its weight in the sensor frame again.
3. Take a new zero point after `resync_required`.

Some sensors can zero themselves. The Gateway then starts a new source session, so
that no consumer goes on with the old zero point.

## Overload

`overrange` is true when the load exceeds the measuring range on any axis. The axes
influence each other, so no value of that sample is reliable. A sensor that does not
report an overload omits the field. An omitted field does not mean that the value is
good.

This contract is not a safety function. A collision stop needs its own device.

The rotating radar of the [Cleaner Robot gateway](../tutorials/build-gateway-subsystem.md#four-data-flows)
is read in the same way.

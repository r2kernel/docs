# Thruster Control

`api.actuator.thruster.v1` is a Control-only interface for the propellers or jets
of one device. A Component, usually a flight controller, sends one command per
cycle, typically at 250 to 500 Hz.

A thruster is not a servo. It holds no position, and its only stopped state is
zero output. For motors use `api.actuator.servo.v1`.

The endpoint is `thruster_control`. Its typed request and response are
`msg.actuator.thruster.v1/ThrusterControlRequest` and
`msg.actuator.thruster.v1/ThrusterControlResponse`. The complete field inventory is
in the generated
[API Contract Reference](../spec/api-contract-reference.md#api-actuator-thruster-v1)
and [Message Index](../spec/message-index.md#msg-actuator-thruster-v1).

!!! danger "The gateway does not land a vehicle"
    A flying vehicle falls when its thrusters stop. The flight controller has to
    keep sending commands while it lands. This contract is not a safety function.

## Command

| Field | Meaning |
| --- | --- |
| `armed` | `false` stops every thruster. |
| `mode` | `speed` with values in rad/s, or `throttle` with a fraction of full output from 0 to 1. A device that can reverse accepts values down to -1. A device may support only one mode. |
| `names` | Every thruster of the device, in any order. |
| `value` | One value per name. |

- A value beyond the range of the device is limited to that range. The rest of the
  command still applies.
- With `armed: true`, a command is `rejected` as a whole when a name is missing or
  unknown, a value is not finite, or the mode is not supported. The previous
  command stays in effect until the update gap ends.
- `armed: false` is never rejected because of its other fields.

## Arming

A stopped device starts only in this order:

1. a command with `armed: false`
2. a command with `armed: true` and every value at zero
3. any other values

This also applies after the Gateway starts and after the device stopped by itself. A
controller that returns with its last values therefore cannot start the thrusters.

## When Commands Stop

The Gateway stops every thruster when the time since the last applied command
exceeds the update gap of the binding. A rejected command does not extend it. The
Gateway needs its own timer for this, because no request arrives in that case.

`stop_reason` says why the device disarmed itself:

| `stop_reason` | Meaning |
| --- | --- |
| `update_gap` | The commands stopped. |
| `link_lost` | The Gateway cannot reach the device. |
| `fault` | The device reported a fault that needs a stop. |

A fault of one thruster does not have to stop the others. Report it in
`fault_code` and let the controller decide.

When the Gateway cannot reach the device, it cannot stop it either. Configure the
motor controllers so that they stop by themselves when their signal is lost.

## Response

| `status` | Meaning |
| --- | --- |
| `applied` | The device has the command. It does not mean that the speed is reached. |
| `rejected` | Nothing changed. `detail` says why. |
| `device_error` | The command did not reach the device, also when it was a stop. |

`state` has the measured values in the order of its own `names`. Leave out a vector
that the device does not measure. `thrust_n` and `torque_nm` are for devices with a
thrust stand or a load cell. Do not fill them with an estimate or with a
simulator's true value.

The wheels of the [Cleaner Robot gateway](../tutorials/build-gateway-subsystem.md#four-data-flows)
get their commands in the same way, but as servos.

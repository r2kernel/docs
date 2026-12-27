# Device Inputs And Outputs

A Gateway serves the inputs and outputs of an I/O board, a robot's tool connector or
a PLC with these contracts:

| Contract | Control | Purpose |
| --- | --- | --- |
| `api.io.input.source.v1` | `io_input_cycle` | the latest state of all digital and analog inputs of one device |
| `api.io.digital.timed_output.v1` | `digital_output_control` | one digital output that stays on only while it is refreshed |
| `api.io.analog.timed_output.v1` | `analog_output_control` | one analog output that keeps its value only while it is refreshed |

The complete field inventory is in the generated
[API Contract Reference](../spec/api-contract-reference.md#api-io-input-source-v1)
and [Message Index](../spec/message-index.md#msg-io-input-v1).

`api.io.digital.input.v1`, `api.io.digital.output.v1`, `api.io.analog.input.v1` and
`api.io.analog.output.v1` have Procedures. A Component provides them, for example to
an App.

Bumpers, limit switches, suction cups and signal lamps have no contract of their
own. They are inputs and outputs. An input that is read this way is not a safety
function, and an emergency stop needs its own circuit.

## Inputs

One response carries every configured input of the device, read at one time.

| Request | Response |
| --- | --- |
| No `expected_session_id` | The current `session_id` and the latest state. Use this once, to discover the source. |
| `expected_session_id` and `after_sample_id` | The latest state, when it is newer than the cursor. |

| Response status | Meaning |
| --- | --- |
| `sample_available` | `sample` is present. |
| `no_new_sample` | The device was not read again since the cursor. |
| `resync_required` | The source session changed. Adopt the response `session_id`, drop the cursor and start the change counts again. |
| `device_error` | The device cannot be read. `detail` says why. |

The consumer gets the latest state, not every read. A jump of `sample_id` is normal.
Clocks and several consumers work as in the [IMU contract](imu-source-control.md).

- **Unknown is not false.** Leave out `value` while an input is unknown, for example
  after a wire break. The consumer has to handle the missing value.
- **`change_count`** counts the changes of a digital input since the session started.
  It shows a button press or a meter pulse that began and ended between two reads.
  One pulse adds 2. Compare two counts modulo 2^32.
- **`unit`** is the unit of an analog value from the device configuration, for example
  `V`, `mA` or `kPa`.

The Gateway sees only changes that its own reading or the counter of the device
catches.

## Held Outputs

Both output contracts work the same way:

| Cycle | Effect |
| --- | --- |
| `command` with `output` and a new `state_revision` | Sets the value of the channel. |
| `keep` without `output`, with the same `state_revision` | Keeps the value for another update gap. |

When the time since the last applied cycle exceeds the update gap of the binding, the
Gateway brings the output to its safe value. After that a `keep` is `rejected`. The
consumer has to send a new command, so an output never comes back by itself.

- **The safe value** belongs to the device configuration. It is off for a digital
  output. For an analog output choose it with care: 0 V can also mean "full speed
  backwards".
- **An analog value outside the configured range is rejected.** The output keeps its
  previous value until the update gap ends.
- **An interface holds one channel.** A command for another channel brings the first
  one to its safe value. Provide one interface per channel for outputs that have to
  stay on together.
- **`observed_value`** is only for hardware that reads its output back.

The incinerator of the [Cleaner Robot gateway](../tutorials/build-gateway-subsystem.md#four-data-flows)
is such an output.

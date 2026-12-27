# Microphone And Speaker (Preview)

A Gateway serves a sound device with two Control-only contracts:

| Contract | Control | Purpose |
| --- | --- | --- |
| `api.sensor.microphone.source.v1` | `microphone_cycle` | every audio frame of one microphone or microphone array |
| `api.media.speaker.v1` | `speaker_cycle` | playback that goes on only while the consumer refreshes it |

!!! warning "Preview"
    These contracts work in 1.1.0, but they were only used with a simulated sound
    device. They may change until they have been used with a real one. If you build a
    product on them, expect to adapt it once.

The complete field inventory is in the generated API Contract Reference for the
[microphone](../spec/api-contract-reference.md#api-sensor-microphone-source-v1) and the
[speaker](../spec/api-contract-reference.md#api-media-speaker-v1), and in the
[Message Index](../spec/message-index.md#msg-media-audio-v1).

Speech recognition, speech synthesis and echo removal belong to Components. An App
reaches sound through a Component.

!!! note "Privacy"
    R2Kernel gives no package a sound device by itself. The operator
    [grants the exact device](resource-authority.md#authorize-an-exact-device). Tell the
    people near the robot when it listens.

## Audio

An `AudioBlock` has uncompressed audio: `s16le`, or `f32le` with values from -1 to 1.
The channels are interleaved. One **audio frame** is one sample of every channel, so
20 ms at 48 kHz are 960 audio frames, in stereo with `s16le` 3,840 bytes.

`first_frame_index` counts the audio frames from zero, within the source session of a
microphone or within one playback.

## Microphone

| Request | Response |
| --- | --- |
| No `expected_session_id` | The current `session_id` and the newest block. Use this once, to discover the source. |
| `expected_session_id` and `next_frame_index` | The audio from that index on, in one block without a gap. |
| `expected_session_id` without `next_frame_index` | The newest block. |

| Response status | Meaning |
| --- | --- |
| `sample_available` | `block` is present. Continue with its `first_frame_index` plus its `frame_count`. |
| `no_new_sample` | Nothing newer. |
| `resync_required` | The source session changed, for example with another format. Adopt the response `session_id` and drop the index. |
| `device_error` | The microphone cannot record. `detail` says why. |

A `first_frame_index` after the requested one is a loss. A provider holds at least one
second of audio. `source_time_ns` is the capture time of the first audio frame. Cycles,
several consumers and clocks work as in the [IMU contract](imu-source-control.md).

Silence is audio. A muted microphone that still records delivers zeros.

## Speaker

The device has a queue. The consumer fills it ahead of time and keeps the playback
alive.

| Action | Cycle | Effect |
| --- | --- | --- |
| `play` with `playback_id` and `block` | `command` with a new `state_revision` | Adds the block to the queue. |
| `continue_output` | `keep` with the `state_revision` of the last applied command | Lets the queued audio play on. |
| `stop` | `command` with a new `state_revision` | Silences at once and drops the queue. It is never refused. |

- **A new `playback_id` starts a new playback** at audio frame zero. It drops what is
  still queued from the one before.
- **The next block starts at `played_frames` plus `queued_frames`.** Any other index is
  `rejected`, so no audio is played twice or left out.
- **When the consumer falls silent, so does the device.** After the update gap of the
  binding the Gateway drops the queue and ends the playback. Only a new playback makes
  a sound again. Keep refreshing until everything is played, also after the last block.
- **`gain`** runs from 0 to 1. The device configuration decides how loud 1 is.

| Response status | Meaning |
| --- | --- |
| `applied` | The request took effect. |
| `buffer_full` | The queue has no room for the block. Nothing of it was taken. Send it again later. A block larger than the whole queue is `rejected`. |
| `unsupported_format` | `supported_format` names a format that the device takes. |
| `rejected` | Nothing changed. `detail` says why. |
| `device_error` | The device cannot play. |

`applied` and `buffer_full` start the update gap again, the others do not.

### Counts

| Field | Use |
| --- | --- |
| `played_frames` | How much was heard. After a `stop` it still tells where a sentence was cut off. |
| `queued_frames` | How far ahead the queue is. Keep it longer than your longest delay, from the first block on. A long queue does not slow down a `stop`. |
| `gap_count` | How often the queue ran empty before a later block came. Each one was heard. |

### After A Request Without An Answer

The consumer does not know whether the block arrived. Send `continue_output` with the
`state_revision` of that command:

- `applied`: the block arrived.
- `rejected` while `active` is true: it did not arrive. Send it again in a new command.
- `rejected` while `active` is false: the playback is over, or it never began.

The [Cleaner Robot tutorial](../tutorials/build-gateway-subsystem.md#four-data-flows) has
a speaker. Its gateway serves it in `speaker_output.py`, the incinerator plays through it
in `burn_sound.py`, and `tutorials/lib/speaker_playback.py` has the rules of both sides.
The rotating radar of that robot is read as a microphone is.

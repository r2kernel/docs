# Localizer Start Pose (Preview)

A localizer that tracks its pose against a map needs a start pose, and a new one when it
got lost. `api.localization.initialization.v1` gives it that pose and tells whether
measurements confirmed it. An App may use it directly or through a Compound export. The
contract is a preview: it was not yet used with a real localizer.

| API | Component | Purpose |
| --- | --- | --- |
| [`api.localization.v1`](../spec/api-contract-reference.md#api-localization-v1) | `component.localizer.v1` | pose and status as Events |
| [`api.localization.initialization.v1`](../spec/api-contract-reference.md#api-localization-initialization-v1) | `component.localizer.initialization.v1`, which contains both | start pose |

A localizer that finds its pose by itself does not need it. A mobile base with its own
localization can provide the API beside its component contract.

## Give A Pose

`initialize_pose` takes the pose of the body that the provider localizes.

| Field | Rule |
| --- | --- |
| `frame_id` | The frame of the provider's port with the semantic `map_reference`. That port is `map` in `component.localizer.initialization.v1` and `reference` in `component.mobile_base.localized.v1`. The provider refuses every other frame and does not transform it. |
| `pose` | Metres, and a unit quaternion. |
| `covariance` | Order x, y, z, then the rotations about the x, y and z axes, all in `frame_id`, in metres and radians. Absent: the search range of the provider. |
| `timeout_ms` | How long to wait for the confirmation. Absent: the default of the provider. |

**Taken is not confirmed.** A localizer takes a wrong pose as easily as a right one. The
Operation succeeds only when a measurement from after the request supports the pose.

The localizer has one goal at a time. A new goal ends the running one as `preempted`.

| `outcome` | State of the Operation | Meaning |
| --- | --- | --- |
| `confirmed` | `succeeded` | `pose` has the confirmed pose. |
| `not_confirmed` | `failed` | The time is over. The pose stays applied and the localizer goes on. |
| `preempted` | `failed` | A new goal. |
| `fault` | `failed` | The localizer cannot go on. `code` has the fault. |
| `refused` | `failed` | `code` has the reason. Nothing changed. |
| `canceled` | `canceled` | Only the wait ended. The pose stays applied. |

An Operation that is canceled before its handler starts has no result.

| `code` of a refusal | Reason |
| --- | --- |
| `invalid_argument` | A value is not a number, the quaternion has no unit length, a variance is negative, or `timeout_ms` is 0. |
| `invalid_frame` | `frame_id` is not the map frame of the provider. |
| `robot_moving` | The provider needs a robot that stands still. It checks this itself and does not stop the robot. |
| `not_ready` | For example, there is no map yet. |
| `fault` | The localizer cannot work, for example without its sensor. |
| `busy` | The localizer is in other use, for example it loads a map. |

## State

`get_initialization_state` reads the state at any time.

| `state` | Meaning |
| --- | --- |
| `uninitialized` | There is no estimate. |
| `initializing` | A pose was given, and no measurement has confirmed it yet. |
| `localized` | Measurements support the estimate. |
| `degraded` | There is an estimate, but measurements support it badly at the moment. |
| `lost` | The localizer no longer trusts its estimate and needs a new pose. |
| `fault` | The localizer cannot work. `fault_code` has the reason. Afterwards nothing supports the estimate until a new measurement does. |

Only `localized` means that the pose is good. Treat an unknown value as not localized.

## Rules For A Provider

- Use the same words in `state` of `localization_status`. Before the confirmation neither
  of them may say `localized`. `pose_estimate` can already carry the unconfirmed pose, so
  a consumer that moves the robot has to look at the status.
- Document your defaults for the time and for the search range.
- Send the result with every end, also with a refusal.
- **Python:** register the Operation with `concurrent=True`. Otherwise a new goal waits
  until the running one has ended ([Operation Methods](subsystem-sdk-reference.md#operation-methods)).

Searching the whole map, choosing between several poses and maps with several floors are
not part of this contract.

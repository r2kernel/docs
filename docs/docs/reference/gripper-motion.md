# Gripper Motion (Preview)

`api.end_effector.gripper.motion.v1` moves the fingers of a gripper to a width, or
grasps an object with a limited force. An App may use it directly or through a
Compound export. The contract is a preview: it was not yet used with a real gripper.

| API | Component | Purpose |
| --- | --- | --- |
| [`api.end_effector.gripper.v1`](../spec/api-contract-reference.md#api-end-effector-gripper-v1) | `component.gripper.v1` | open and close |
| [`api.end_effector.gripper.motion.v1`](../spec/api-contract-reference.md#api-end-effector-gripper-motion-v1) | `component.gripper.motion.v1` | width, speed, force, and whether an object is held |

A provider may offer both. `open` and `close` then act like a new goal.

Widths are the free distance between the fingers in metres, speeds in m/s, forces in N.
A force is the force of **one** finger on the object, as a force sensor between the
fingers shows it. Some manufacturers state the sum of all fingers: convert it.
`opening_width` of `msg.perception.v1/GraspCandidate` is also in metres.

## Goals

| Operation | Ends well as | What it does |
| --- | --- | --- |
| `move_gripper` | `reached` | Moves to `width_m` without gripping. Ends a grasp. |
| `grasp_object` | `held` | Closes until the fingers stop at the object, and keeps the force on it. |

`grasp_object` ends as `held` when the fingers stop between
`width_m - tolerance_inner_m` and `width_m + tolerance_outer_m`. Without `width_m`,
every width above the closed gripper counts.

The gripper has one goal at a time. A new goal ends the running one as `preempted`. A
refused goal changes nothing: a running goal goes on, and a held object stays held.

## How A Goal Ends

Every result has an `outcome`. It also decides the state of the Operation:

| `outcome` | State | Meaning |
| --- | --- | --- |
| `reached`, `held` | `succeeded` | |
| `missed` | `failed` | No object, or one of another width. The gripper does not press on it. |
| `blocked` | `failed` | Something was in the way of `move_gripper`. The gripper does not press on it. |
| `stopped` | `failed` | `stop_gripper` |
| `preempted` | `failed` | A new goal. |
| `fault` | `failed` | `code` has the fault, also when the drive went off during the motion. |
| `refused` | `failed` | `code` has the reason. Nothing moved. |
| `canceled` | `canceled` | The caller canceled the Operation. |

An Operation that is canceled before its handler starts has no result.

| `code` of a refusal | Reason |
| --- | --- |
| `invalid_argument` | A value is missing or not a number, a tolerance is negative or came without `width_m`, or a speed or force is not above 0. |
| `out_of_range` | Outside of `get_gripper_limits`. |
| `force_not_supported` | `force_n` was given, but the provider cannot limit the force. |
| `drive_off`, `not_ready`, `fault` | The gripper cannot move now. |
| `busy` | The gripper is in other use, for example it calibrates itself. |

## Force On A Held Object

After `held`, the force stays until the next goal. It stays when the Operation has
ended, after `stop_gripper`, and when the caller is gone. `stop_gripper` and a cancel
end a motion where the fingers are. They never open the gripper, so the object does not
fall. This is not a safety function: the object falls when the gripper loses its drive
and has no brake.

## State

`gripper_motion_state` is an Event, and `get_gripper_motion_state` reads the same at any
time.

| `state` | Meaning |
| --- | --- |
| `idle` | No goal, no object held. |
| `moving` | A goal is running. |
| `holding` | An object is held with force. It ends when the object is gone. |
| `fault` | `fault_code` has the fault. |
| `not_ready` | The provider cannot read or move the gripper, for example because the drive is off. |

Treat an unknown value as `not_ready`. `width_m`, `force_n` and `object_held` are absent
when the provider does not know them. Absent is not false and not zero.

## Rules For A Provider

- Document your defaults for speed, force and both tolerances.
- End every goal in a limited time. Fingers that no longer move end it.
- Send the result with every end, also with a refusal.
- **Python:** register both Operations with `concurrent=True`. Otherwise a new goal waits
  until the running one has ended ([Operation Methods](subsystem-sdk-reference.md#operation-methods)).
- Drive power is not part of this contract. A gripper may also provide
  [`api.motion.articulated.power.v1`](articulated-power-and-controlled-stop.md).

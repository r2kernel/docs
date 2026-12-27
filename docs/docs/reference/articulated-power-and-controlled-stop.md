# Articulated Power And Controlled Stop

Two contracts let an application power an articulated device and bring its
controller to a confirmed rest. Both have Events and Procedures only, so an App
may use them directly or through a Compound export.

| API | Component | Purpose |
| --- | --- | --- |
| [`api.motion.articulated.power.v1`](../spec/api-contract-reference.md#api-motion-articulated-power-v1) | `component.articulated.power.v1` | turn the joint drives on and off, clear a drive fault |
| [`api.motion.controlled_stop.v1`](../spec/api-contract-reference.md#api-motion-controlled-stop-v1) | `component.controlled_stop.v1` | stop once, hold, and report measured rest |

Neither is a safety function, and neither replaces an emergency stop.

Every Procedure returns at once. The caller follows the state by Event or with
the `get_` Procedure and uses its own time limit. Both states carry
`controller_id`, which is new at every controller start. When it changes,
earlier requests are gone, including a stop.

## Articulated Power

| `state` | Meaning |
| --- | --- |
| `off` | Drives are off. |
| `turning_on`, `turning_off` | A request was taken; the hardware has not confirmed it. |
| `on` | Every joint drive is reported on. `drive_on` is true only here. |
| `fault` | A drive fault is latched. `fault_code` is present only here. |

Treat an unknown value as not on. The result of a request holds `accepted`, a
`code` and the state after taking the request. An accepted
`enable_joint_drive` therefore shows `turning_on` or `on`, never the state from
before.

| `code` | Refused because |
| --- | --- |
| `fault_active` | A fault is latched, or its cause is still present. |
| `stop_active` | A controlled stop has begun. |
| `not_at_rest` | `disable_joint_drive` on a moving device. A joint without a brake falls when its drive goes off. |
| `not_ready` | The controller cannot read the device yet. |
| `busy` | The opposite change is still running. |
| `nothing_to_clear` | No fault is latched. |

Rules for a provider:

- Enabling holds the measured position. A motion commanded earlier does not start.
- Repeating a request changes nothing, in particular not a running motion.
- `clear_joint_drive_fault` leaves the drives off. It releases no protective
  stop and no emergency stop.

## Controlled Stop

`begin_controlled_stop` takes a `request_id` of 1 to 64 characters. The first
request counts; a later one changes nothing and returns the current state with
the first ID.

| `phase` | `detail` | Rest confirmed |
| --- | --- | --- |
| `running` | empty: no stop has begun | no |
| `stopping` | `decelerating`, `not_still` or `waiting_for_follower` | no |
| `holding` | empty: still, drives on, held | yes |
| `off` | `drive_off`: still, with the drives off since before the stop; `device_absent` | yes |
| `failed` | `drive_lost` or `feedback_lost` | no |

Only `holding` and `off` confirm rest. Treat an unknown value as not at rest.

Rules for a provider:

- **Rest is measured, not commanded.** Document the tolerance and the time.
- **The stop is latched.** Afterwards every motion and every drive change is
  refused, drive requests with `stop_active`. Reads and an operator's own stop
  keep working. Only a controller restart ends the stop.
- **Followers count.** If another program keeps the device in balance, report
  `waiting_for_follower` until that program holds too. How it reports is up to
  the provider.
- **One controller per request.** A Compound does not fan a stop out. The caller
  asks each controller.

# Step 5 - Run Applications

Run Radar first. Then try Learned Radar with the same platform to compare
navigation tasks with a drive session. Both applications use a single
`api.platform.v1` binding. The
[Teleop walkthrough](advanced-websocket-facade.md) uses the same binding
with an operator frontend.

The simulator and world viewer are still provided by `run_sim_world.py`. This
is the first step that uses `r2kernel deploy up` to reconcile the platform and an
application together. Earlier steps used `r2kernel launch run` so each
gateway/component/compound layer could be inspected on its own.

## 1. Run Radar Autonomy

Start the complete Radar deployment from the installed root under the same
OS user as the executor. [Step 4](define-platform.md#run-this-stage) explains
how the local demo keys are created.

```text
cd <prefix>
r2kernel deploy up tutorials/deployments/radar.deployment.yaml --replace
```

Expect eleven managed instances, including `app.cleaner.radar`,
`compound.cleaner`, and `component.cleaner_executor`. Verify the single
application binding.

```text
r2kernel subsystem bindings
```

Look for `app.cleaner.radar.platform` connected to
`compound.cleaner.platform`. The executor handles the signed Procedures
behind that export.

If managed platform subsystems from earlier steps still match the desired
package, instance and launch settings, `deploy up` keeps them. `--replace`
permits replacing owned managed instances that need reconciliation. Same-name
unmanaged or federated registrations cause conflicts. If a stop fails, resolve
the reported ownership or runtime error before relaunching.

## 2. Observe The Robot

Open the world viewer with the same host rule from Step 1. For a local browser
and runtime, use the following.

```text
http://127.0.0.1:8091/?app=app.cleaner.radar
```

For a remote runtime host, use the two SSH forwards from Step 1. The viewer
relays events and policy controls on port `8091`, so it does not need a separate
forward to Control. The browser URL remains the local URL above.

The world viewer automatically polls the simulator API and observes runtime app
status when the runtime is reachable. Use **Reconnect** only after restarting
the runtime or changing the network path. The `app` query parameter selects the
already-running application for the viewer's **Start policy** and **Stop policy**
controls. These controls invoke that application's behavior; they do not launch
subsystem processes or replace the deployment. `deploy up` starts the deployment.

When the robot burns trash, the page plays the sound of its speaker, about 0.3 seconds
late. A browser allows sound only after your first click or key press on the page.

The localizer publishes its standard typed estimate through `pose_estimate`.
The browser viewer subscribes to that same standard event.
The solid robot is simulator ground truth. The amber marker is the estimated
map pose, and **Pose error** reports their current planar distance. Ground truth
is exposed to the tutorial viewer; the Gateway receives receiver-shaped
simulated GNSS samples through its source adapter.

The Radar App pairs fresh `action.tutorial.cleaner.scan.v1` observations with
the map pose from `action.tutorial.cleaner.pose.v1` on the same Platform.
The mobile component publishes odometry while stationary so the localizer
can establish the initial pose before the first move. To approach a target
inside the configured scan range, Radar
submits a framed goal as an `action.tutorial.cleaner.navigate.v1` task.
Stale tracks remain visible for diagnostics but
cannot trigger a new navigation or collection command.
The tutorial centers `cleaner_radar` on `cleaner_base` and rotates it
15 degrees about the vertical axis. The simulator
measures from this sensor pose, and navigation resolves the declared Spatial
transform before converting a sensor-relative goal into a map goal. Between
updates the viewer moves the beam origin with the displayed robot and keeps
each detection at its measured position.
The App transforms each radar-relative target to the body frame to plan a
body-centered stand-off and calculate gripper extension. It expresses that
body goal back in the radar frame when calling navigation, so navigation's
own Spatial lookup is exercised as part of the tutorial.
`component.navigation` owns the localization feedback loop and periodic mobile
commands. The robot backs away if the target is too close to grasp and turns
in place if only alignment is needed. After navigation succeeds, the App waits for another fresh scan to
confirm that the target is in reach before submitting collection tasks.
If no trash is inside range, the app reports `radar.no_target` and submits no
navigation goal.

The tutorial uses a deliberately limited range of 0.30 m. The
seeded arena contains a reachable cluster and isolated trash outside that
cluster. Radar cleans what it can discover, then remains stopped with the
out-of-range trash still visible. This is intentional and demonstrates that
the application cannot act on objects its perception surface does not report.

The sensor does not reveal the full circle at once. Its beam rotates at
20 RPM, so one revolution takes three seconds. A nominal 100 ms acquisition
covers about 12 degrees. The Gateway returns bounded,
time-stamped sectors with range, bearing, and signal measurements as the beam
crosses objects. It does not return trash IDs, world coordinates, or a complete
360-degree detection list. The perception Component consumes those sectors and
maintains short-lived tracks with Component-owned IDs. The executor calls
the Component's `scan` Procedure for each scan observation. The viewer may also show simulator
ground truth for teaching, but that is not part of the robot-facing radar
contract. The application polls scans separately from navigation and pickup, so
the **Radar sample** in the viewer can advance during motion.
This tutorial uses the current Spatial transform for fresh observations; it
does not yet provide historical transform lookup at each return timestamp or
motion compensation across a moving robot's full revolution.

The rule-based application tracks a stationary contact by its map position across
changes in the perception Component's track ID. A newer or closer contact does not
replace it. The defaults in `tutorials/config/cleaner_platform.yaml` allow 350 ms
between pose and scan timestamps. Radar ignores readings taken during motion and
the next 200 ms, then looks for a contact within 1.5 cm of the original position.
It releases the target after 4.2 seconds without a match while stationary, a sensor
session reset, or a successful collection. The cyan **TARGET** ring keeps the same
number for the active lock. After pickup and burning, the viewer increments
**Burned** and shows the longer burn effect.

Resetting or restarting the simulator starts a new servo travel baseline. The
mobile component keeps the previous odometry translation rather than integrating
the reset as wheel travel, and restores heading from the new arena's zero-yaw
reference. GNSS realigns map position; it does not provide an independent heading.

The App keeps the active target's identity while it opens the
gripper, extends the arm, closes the gripper, retracts the arm, and requests
disposal. Each step is a task. The executor calls the incinerator's `trigger`
Procedure for disposal. A pulse that fails with its output confirmed off ends the
task as `failed` and leaves the incinerator free. If it is uncertain whether the
output is off, the executor keeps the incinerator reserved for reconciliation. It
never automatically repeats the pulse.

The world viewer should show the cleaner arena without Teleop controls. Use
**Start policy** and **Stop policy** to control the running radar behavior.

![Robot cleaner radar application](../assets/tutorials/robot-cleaner/cleaner-ui-radar.jpg)

Inspect the running deployment.

```text
r2kernel deploy status tutorials/deployments/radar.deployment.yaml
```

## 3. What The Deployment Adds

Open the radar deployment.

```text
nano tutorials/deployments/radar.deployment.yaml
```

The important fields are these.

| Field | Meaning |
| --- | --- |
| `robot` | the cleaner platform manifest used for slot validation |
| `application` | the selected app-role subsystem manifest |
| `instances` | package instances that should be running |
| `bindings` | how app requirements, spatial compound requirements, and component requirements connect |

The robot declares compatible slots. The deployment selects their
implementations and connects the App to the Compound export. These two
bindings resolve the whole App interface.

```yaml
bindings:
  app.cleaner.radar.platform:
    to: compound.cleaner.platform
  compound.cleaner.executor:
    to: component.cleaner_executor.platform_executor
```

Follow an individual call in `tutorials/lib/app_base.py`. For example,
`_scan` uses `read_observations`, and `_navigate_to_pose` submits a task,
then polls its ID through `get_task`. The executor uses the local
`component.navigation` Operation and translates the result. See
[Platform Actions](../spec/platform-actions.md) for the request and recovery rules.

## 4. Compare Learned Radar

To try the model, stop Radar and start Learned Radar. Keep the world
terminal open.

```text
r2kernel deploy down tutorials/deployments/radar.deployment.yaml
r2kernel deploy up tutorials/deployments/learned-radar.deployment.yaml --replace
```

`deploy down` stops the App first. The App cancels its tasks and closes its
drive session, so the next App finds every resource free. After a crash, the
arm or the incinerator can stay reserved. Then see
[Release a reserved resource](../spec/platform-actions.md#release-a-reserved-resource).

Open the viewer for the new instance.

```text
http://127.0.0.1:8091/?app=app.cleaner.learned_radar
```

Choose **Reset with far target**. Use **Start policy** if the policy is
stopped. The model uses the latest map pose and radar tracks to explore
until it can see the target. It opens a drive session and updates its body
velocity reference as it explores or approaches. The **Learned Policy**
panel compares **Proposed** model output with **Applied** velocity read
back from the mobile controller. At collection range the App closes the
session and uses the same arm, gripper, and disposal tasks as Radar.

Both the Radar navigation task and the Learned Radar drive session reserve
`base_drive`. Run one application at a time. Check either deployment plan
to see its selected Actions and the same `compound.cleaner.platform` export.

## 5. Remote Host Reminder

For a remote runtime, keep the simulator ports on loopback and forward them as
described in [Step 1](start-simulation-world.md#if-the-runtime-is-remote).

```text
python3 tutorials/run_sim_world.py --host 127.0.0.1
```

Then start the radar deployment on that host.

```text
r2kernel deploy up tutorials/deployments/radar.deployment.yaml --replace
```

With the two SSH forwards from Step 1 active, open this world viewer URL.

```text
http://127.0.0.1:8091/?app=app.cleaner.radar
```

The world viewer has no application selector. To switch robot behavior, stop
the active deployment or package instance and start the next application path.

## Runtime Graph

Open the [Classic Console](../operate/web-console-manual.md#classic-console) at
`/classic.html` and select **Runtime > Graph** while the deployment is running. The
**Topology** page of the start page shows the same bindings and mounts with less detail.
Follow the single App binding to `compound.cleaner.platform` and its
`executor` requirement to `component.cleaner_executor.platform_executor`.
The executor has seven internal component bindings. In the diagram below,
the dotted lines indicate the Compound's spatial dependencies.
Enable the **Spatial** layer
on the same graph to see each component's attachment points and provided frames,
the cleaner's compound-owned mounts, and its provided frames. Enable
**Internal frames** to include each component's
static or dynamic transform. Select a spatial item to inspect its translation,
rotation, update time, and freshness.

```mermaid
flowchart LR
  Browser["Browser world viewer"]
  Simulator["Provided simulator process"]
  App["app.cleaner.radar"]
  Compound["compound.cleaner"]
  Executor["component.cleaner_executor"]
  Mobile["component.mobile"]
  Arm["component.manipulation"]
  Grip["component.gripper"]
  Incinerator["component.incinerator"]
  Perception["component.perception"]
  Localizer["component.localizer"]
  Navigation["component.navigation"]
  Gateway["gateway.device_gateway"]

  Browser -->|"HTTP simulator API"| Simulator
  App -->|"api.platform.v1"| Compound
  Compound -->|"executor"| Executor
  Compound -.-> Mobile
  Compound -.-> Arm
  Compound -.-> Grip
  Compound -.-> Perception
  Compound -.-> Localizer
  Executor --> Navigation
  Executor --> Mobile
  Executor --> Arm
  Executor --> Grip
  Executor --> Incinerator
  Executor --> Perception
  Executor --> Localizer
  Mobile --> Gateway
  Arm --> Gateway
  Grip --> Gateway
  Incinerator -->|"periodic DIO control + lease"| Gateway
  Perception --> Gateway
  Localizer -->|"gnss_cycle Control"| Gateway
  Localizer -->|"odometry"| Mobile
  Navigation -->|"map pose"| Localizer
  Navigation -->|"velocity command"| Mobile
  Localizer -->|"internal viewer diagnostic"| Browser
  Gateway --> Simulator
  App -->|"robot_cleaner/app/status"| Browser
```

## What This Proves

- A deployment can bring up a full platform plus a selected application.
- The application is the top-level behavior policy for the robot.
- Each App declares its required Actions on a single Compound binding.
- The world viewer provides visualization and simulator controls.
- The core tutorial can run an application without requiring package installation
  or a custom browser frontend.
- Teleoperation is an advanced topic because it adds managed package
  installation, package instance context, and package frontend proxy behavior.

When finished, stop the active deployment. Use the command matching the
application you ran. Keep the world terminal open for the Teleop walkthrough,
or stop the world with Ctrl+C to finish here.

```text
# Radar
r2kernel deploy down tutorials/deployments/radar.deployment.yaml

# Learned Radar
r2kernel deploy down tutorials/deployments/learned-radar.deployment.yaml
```

Continue to [Advanced Subsystem Packages](advanced-subsystem-packages.md).

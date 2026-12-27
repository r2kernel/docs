# Step 4 - Define Platform

The cleaner now has a simulator, a gateway, seven components, and a browser
view. Add two subsystems to give every Cleaner application one binding.
`component.cleaner_executor` translates Actions into calls to those seven
components. `compound.cleaner` declares the spatial composition and exports
`api.platform.v1` from the executor. This interface is a
[preview](../spec/platform-actions.md) in 1.1.0.

The general R2Kernel composition model is this.

```text
robot = platform + application + deployment
deployment = what runs, where it runs, and how it connects
```

In this tutorial, that model is applied to the cleaner like this.

```text
platform = the cleaner's reusable body, components, gateway, and exported API
application = one behavior that runs on that robot, such as teleop or radar cleaning
```

Teleop, Radar, and Learned Radar select different Actions from the same
catalog. The deployment chooses which application runs.

## Run This Stage

Keep the Step 3 subsystems running. Start the executor first, then bind the
compound to its `platform_executor` interface and the five components that
provide spatial ports.

```text
cd <prefix>
r2kernel launch run tutorials/subsystems/component.cleaner_executor \
  --instance component.cleaner_executor \
  --bind mobility=component.mobile.mobile_base \
  --bind localization=component.localizer.localizer \
  --bind navigation=component.navigation.navigation \
  --bind manipulation=component.manipulation.manipulator \
  --bind gripper=component.gripper.gripper \
  --bind incinerator=component.incinerator.incinerator \
  --bind perception=component.perception.perception \
  --detach

r2kernel launch run tutorials/subsystems/compound.cleaner \
  --instance compound.cleaner \
  --bind executor=component.cleaner_executor.platform_executor \
  --bind mobility=component.mobile.mobile_base \
  --bind localization=component.localizer.localizer \
  --bind manipulation=component.manipulation.manipulator \
  --bind gripper=component.gripper.gripper \
  --bind perception=component.perception.perception \
  --detach

r2kernel subsystem status component.cleaner_executor
r2kernel subsystem status compound.cleaner
r2kernel subsystem bindings
```

Check that both subsystems are running and that
`compound.cleaner.executor` points to
`component.cleaner_executor.platform_executor`. The executor's own
`navigation` and `incinerator` bindings go directly to those components.

Run the executor and the selected application on the same host under the
same OS user. For this single-user simulation the executor generates a
separate key per App in the private directory
`/tmp/r2kernel-cleaner-<uid>`. The application reads its key on first use.
If you set `R2KERNEL_CLEANER_KEY_DIR`, give both processes the same absolute
path to an owner-only directory. Keep the instance IDs shown in the tutorial.
`tutorials/lib/cleaner_contract.py` grants each ID its own set of Actions.
All processes under that OS user share the trust boundary.

Open the browser with the same host rule from Step 1. For a local browser and
runtime, use the following.

```text
http://127.0.0.1:8091/
```

For a remote runtime, use the same URL after setting up SSH forwarding in
[Step 1](start-simulation-world.md#if-the-runtime-is-remote).

The world is still visible, but no top-level app is running yet. This stage
checks that the reusable platform stack can exist before any specific
application is attached.

This still uses `r2kernel launch run`, so the required interfaces are connected
with explicit `--bind` options. The deployment command is introduced below as
validation/planning first, then as full execution in the application step.

## 1. Open The Robot Manifest

```text
nano tutorials/robot/r2kernel.robot.yaml
```

This file is the platform provider's manifest. It is not stored inside
`subsystems/compound.cleaner` because it describes the app-less platform, not
only the compound subsystem implementation.

The manifest begins with the reusable robot identity.

```yaml
kind: r2kernel.robot
version: 1

robot:
  name: cleaner_2d
  model: tutorial-cleaner-2d
  profiles:
    - tutorial.robot_cleaner.cleaner_2d.v1
```

The `profiles` field stores optional platform compatibility labels. It lets an
application say "I run on this class of robot" when that matters. Concrete
application compatibility is checked by resolving the binding and matching
each required Action definition and payload layout.

## 2. Declare Spatial Ports And Mounts

The robot manifest names reusable parts and slots. Concrete frame
topology belongs to the subsystem manifests that implement the platform.

Open the mobile component manifest.

```text
nano tutorials/subsystems/component.mobile/subsystem.yaml
```

```yaml
spatial:
  participation: required
  ports:
    reference:
      direction: export
      semantic: odometry_reference
      frame: odom
    body:
      direction: export
      semantic: mobile_body
      frame: cleaner_base
```

`component.mobile_base.odometry.v2` requires these spatial ports. The component spec
defines their portable meaning, while this subsystem chooses the concrete local
frame names. Its odometry API (`api.locomotion.odometry.v2`) also binds the
frames of each odometry sample to these ports: `frame_id` is the `reference`
frame and `child_frame_id` the `body` frame. Both ports must therefore declare a
literal `frame` rather than a `source` alias, and the SDK refuses a sample that
names other frames.

Open the compound manifest.

```text
nano tutorials/subsystems/compound.cleaner/subsystem.yaml
```

Its mounts connect bound component ports.

```yaml
spatial:
  participation: required
  mounts:
    - name: arm_on_body
      parent:
        requirement: mobility
        port: body
      child:
        requirement: manipulation
        port: base
      transform:
        translation: [0.0, 0.0, 0.0]
        rotation_xyzw: [0.0, 0.0, 0.0, 1.0]
    - name: radar_on_body
      parent:
        requirement: mobility
        port: body
      child:
        requirement: perception
        port: sensor
      transform:
        translation: [0.0, 0.0, 0.0]
        rotation_xyzw: [0.0, 0.0, 0.1305261922, 0.9914448614]
```

The mount uses logical requirement names rather than concrete subsystem names.
It remains valid when deployment selects another compatible mobile or
manipulator component. The mobile and manipulator implementations report their
changing transforms through the SDK. R2Kernel combines those dynamic transforms
with the compound's static mounts.

The mobile component owns `odom -> cleaner_base`. The localizer aliases the
mobile `reference` frame through its odometry binding and owns `map -> odom`.
The compound re-exports the localizer's `map` frame and mounts the arm, gripper,
and radar onto the localized mobile body. The radar is centered on the body.
Its 15-degree yaw means the App still needs a Spatial lookup to convert
sensor bearings into body bearings.

After this stage is running, inspect the graph.

```text
r2kernel frame graph
r2kernel frame lookup component.localizer/map component.manipulation/cleaner_gripper
```

## 3. Bind Software Roles To Robot Slots

The robot slots say which public contracts and subsystem roles are
required.

```yaml
slots:
  actuator_gateway:
    role: gateway
    part: device_bus
    contract: api.actuator.servo.v1
  timed_digital_output_gateway:
    role: gateway
    part: device_bus
    contract: api.io.digital.timed_output.v1
  radar_sensor_gateway:
    role: gateway
    part: radar
    contract: api.sensor.radar.source.v1
  gnss_sensor_gateway:
    role: gateway
    part: positioning
    contract: api.sensor.gnss.source.v1
  mobile_base_controller:
    role: component
    part: base
    contract: component.mobile_base.odometry.v2
  manipulator_controller:
    role: component
    part: arm
    contract: component.manipulator.v1
  gripper_controller:
    role: component
    part: gripper
    contract: component.gripper.v1
  incinerator_component:
    role: component
    part: incinerator
    contract: component.trigger_actuator.v1
  perception_controller:
    role: component
    part: radar
    contract: component.perception.v1
  localization_component:
    role: component
    part: localization
    contract: component.localizer.v1
  navigation_component:
    role: component
    part: navigation
    contract: component.navigation.v1
  platform_executor:
    role: component
    part: platform
    contract: component.platform_executor.v1
```

Gateway slots expose Control-only APIs. The device Gateway serves the servo,
timed digital-output, radar-source, and GNSS-source Controls.
The perception Component turns rotating radar sectors into tracked
observations. The Localizer combines GNSS measurements with odometry. The
gripper binds directly to the Gateway's package-local digital-I/O Controls.

The deployment fills 12 slots with one Gateway and eight Components. The
Gateway fills four slots, and each Component fills one. The Compound owns
the spatial mounts and the public export. It needs no slot.

Simulator controls such as resetting the arena or spawning trash stay in the
provided simulator support API.

## 4. Export One Platform API

The Compound selects the executor's API through this declaration in
`tutorials/subsystems/compound.cleaner/subsystem.yaml`. The other requirements
provide the spatial ports shown above.

```yaml
requires:
  executor:
    contract: component.platform_executor.v1
    cardinality: one
    required: true

exports:
  platform:
    contract: api.platform.v1
    from:
      requirement: executor
```

The runtime resolves that export to the executor. The Compound runs no
forwarding code. Open the executor's catalog and its component adapters.

```text
nano tutorials/subsystems/component.cleaner_executor/catalog.yaml
nano tutorials/subsystems/component.cleaner_executor/providers.py
```

| Action ID | Type | What the executor does |
| --- | --- | --- |
| `action.mobility.drive_reference.v1` | Session | Send bounded body velocity commands and read back the accepted twist |
| `action.tutorial.cleaner.navigate.v1` | Task | Ask the navigator to reach a pose in the given frame |
| `action.tutorial.cleaner.arm.v1` | Task | Request an arm extension from 0 to 1 and confirm simulated servo acceptance |
| `action.tutorial.cleaner.gripper.v1` | Task | Set the gripper to closed or open and check the output |
| `action.tutorial.cleaner.dispose.v1` | Task | Request an irreversible disposal pulse and confirm safe off |
| `action.tutorial.cleaner.scan.v1` | Observation | Read the perception component's radar tracks and source frame |
| `action.tutorial.cleaner.pose.v1` | Observation | Read the latest map pose and sample timestamp from the localizer |

The drive Action belongs to the standard dictionary. The six Cleaner Actions
live under `tutorials/spec/actions/action/tutorial/cleaner/`. Each application
package includes the definitions it needs in its own `spec/` directory. The
executor package includes all six.

Navigation and driving reserve the same resource, `base_drive`. A navigation
task and a drive session cannot command the base at the same time. In
`tutorials/config/cleaner_platform.yaml` the default drive lease lasts
1,000 ms. Each update carries a shorter command validity of at most 500 ms.
The executor checks the separate `allow_simulated_disposal` setting before
accepting a disposal task. The application decides when to collect an item
and which actions to take in sequence.

See [Platform Actions](../spec/platform-actions.md) for the contract,
authorization, recovery, and session rules.

## 5. Compare Application Requirements

Open the Teleop manifest.

```text
nano tutorials/subsystems/app.cleaner.teleop/subsystem.yaml
```

```yaml
requires:
  platform:
    contract: api.platform.v1
    cardinality: one
    required: true
    actions:
      required:
        - action.mobility.drive_reference.v1
        - action.tutorial.cleaner.arm.v1
        - action.tutorial.cleaner.gripper.v1
        - action.tutorial.cleaner.dispose.v1
```

Compare the `actions.required` lists in the other two manifests.

```text
nano tutorials/subsystems/app.cleaner.radar/subsystem.yaml
nano tutorials/subsystems/app.cleaner.learned_radar/subsystem.yaml
```

All three applications request arm, gripper, and disposal tasks. Teleop adds
a drive session. Radar adds pose and scan observations and navigation tasks. Learned
Radar adds pose and scan observations plus a drive session for model output.
Each App still has exactly one binding to `compound.cleaner.platform`.

## 6. Validate Deployment Plans

Each cleaner deployment binds one application to the same standard-contract
platform.

```text
r2kernel deploy plan tutorials/deployments/teleop.deployment.yaml
r2kernel deploy plan tutorials/deployments/radar.deployment.yaml
r2kernel deploy plan tutorials/deployments/learned-radar.deployment.yaml
```

Look for the following lines in the Teleop plan.

```text
Instances: 11
Bindings: 24
  - app.cleaner.teleop.platform -> component.cleaner_executor.platform_executor via compound.cleaner.platform
    action.mobility.drive_reference.v1 (cleaner)
    action.tutorial.cleaner.arm.v1 (cleaner)
    action.tutorial.cleaner.dispose.v1 (cleaner)
    action.tutorial.cleaner.gripper.v1 (cleaner)
```

The other two plans each list six Actions with the same
instance and binding counts. The platform by itself has ten instances and
23 bindings. To inspect it without an application, run the following.

```text
r2kernel deploy validate tutorials/deployments/stages/robot.deployment.yaml
```

## Cleaner Robot Graph After This Step

The solid lines show requirements and the dotted lines identify the
Compound's spatial dependencies. Step 5 adds the App.

```mermaid
flowchart TB
  Compound["compound.cleaner<br/>exports api.platform.v1"]
  Executor["component.cleaner_executor"]
  Mobile["component.mobile"]
  Arm["component.manipulation"]
  Grip["component.gripper"]
  Incinerator["component.incinerator"]
  Radar["component.perception"]
  Localizer["component.localizer"]
  Navigation["component.navigation"]
  Gateway["gateway.device_gateway"]

  Compound -->|"executor"| Executor
  Compound -.-> Mobile
  Compound -.-> Arm
  Compound -.-> Grip
  Compound -.-> Radar
  Compound -.-> Localizer
  Executor --> Mobile
  Executor --> Arm
  Executor --> Grip
  Executor --> Radar
  Executor --> Incinerator
  Executor --> Navigation
  Executor --> Localizer
  Navigation --> Localizer
  Navigation --> Mobile
  Localizer --> Mobile
  Localizer --> Gateway
  Mobile --> Gateway
  Arm --> Gateway
  Grip --> Gateway
  Radar --> Gateway
  Incinerator --> Gateway
```

The cleaner is now a reusable platform. The next step attaches applications to
that platform and makes it move.

Continue to [Step 5 - Run Applications](run-applications.md).

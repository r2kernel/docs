# Work with a Robot from the Command Line

These commands do in a shell what the Consoles do on a page: install packages,
watch Events, call Procedures, run Operations, read contracts, manage API keys
and apply settings. You can use them over SSH and in scripts.

| Command | Purpose | Role |
| --- | --- | --- |
| `r2kernel event list`, `event watch` | show topics and their Events | `viewer` |
| `r2kernel procedure list`, `procedure call` | call a Procedure | `viewer`, `operator` to call |
| `r2kernel operation list`, `start`, `status`, `cancel` | run an Operation | `viewer`, `operator` for the last three |
| `r2kernel spec list`, `spec show` | read contracts and messages | `viewer` |
| `r2kernel package install`, `package uninstall` | change the installed packages | `admin` |
| `r2kernel api-key list`, `create`, `revoke` | manage the keys of the Control API | `admin` |
| `r2kernel config apply` | apply saved settings | `admin` |

Each command prints its help with `--help`. [CLI Tools](cli-tools.md) lists the
other commands.

## Common Options

| Option | Meaning |
| --- | --- |
| `--json` | print JSON, for scripts |
| `--api URL` | address of the Control API; the default is `http://127.0.0.1:8001` |
| `--api-key-file PATH` | read an API key from this file |
| `--` | the words after it are not options |

The commands use the Control API of the host. When
[API security](web-and-api-security.md) is on, give a key with
`--api-key-file`. Keep this file readable only for you. A key
is sent only to the same host. For another computer, run the command there over
SSH.

| Exit code | Meaning |
| --- | --- |
| 0 | done |
| 1 | you answered no |
| 2 | an error, or the result is not known |
| 3 | the provider refused the request, or it did not succeed |

## Watch Events

```text
r2kernel event list
r2kernel event watch gripper_motion_state
r2kernel event watch gripper_motion_state pose_estimate --count 10 --json
```

`event watch` prints one line for each new Event: the topic, the publisher and
the value. It ends with Ctrl-C, after `--count` Events or after `--timeout`
seconds. When the time ends before the count is reached, the exit code is 3.

- It shows the Events of topics that a subsystem on this host publishes or
  receives. For a topic that only another host uses, run it on that host.
- It is a tool to look at Events. When they come faster than it can print them,
  some are left out.
- The command reads the value with the spec of the message. When this host does
  not have the same spec as the publisher, it prints the reason and the raw
  bytes as Base64.

## Call Procedures and Run Operations

!!! warning
    A Procedure or an Operation can move the robot. Make sure that nobody is near
    it.

```text
r2kernel procedure list component.gripper
r2kernel procedure call component.gripper get_gripper_motion_state
r2kernel operation start component.gripper move_gripper '{"width_m": 0.02, "speed_mps": 0.05}' --wait
```

The parameters are JSON. `@goal.json` reads them from a file, and `@-` from the
standard input. Without parameters, the command sends `{}`. A field of the type
`bytes` is hexadecimal text, such as `"01ab"`, in the parameters and in the answer.

Before it sends anything, the command compares the parameters with the message
type. It refuses a field that is missing or unknown, so a misspelled
`sped_mps` does not start a motion at the default speed. When this host does not
have the spec of the provider, it says that the parameters were not checked, and
sends them.

`--timeout` is the time that the provider has to answer, 1 second by default. When
Control itself does not answer, a command can take about 30 seconds longer, and with
`--wait` a minute or more.
When no answer arrives, the provider may still have got the request. Look at the
current state before you repeat it.

Without `--wait`, `operation start` prints the ID of the Operation and ends:

```text
r2kernel operation status component.gripper OPERATION_ID
r2kernel operation cancel component.gripper OPERATION_ID
```

With `--wait`, it waits for the end and prints the result:

- The exit code is 0 only when the Operation succeeded.
- Ctrl-C cancels the Operation, and the command waits until it has ended. When the
  subsystem is busy, the command repeats the cancel.
- When you press Ctrl-C before the provider has answered the start, the command waits
  for the answer and then cancels. If the answer does not come within `--timeout`,
  the command cannot cancel: it ends with exit code 2, and the Operation may still
  start. Use a longer `--timeout` for a provider that can be slow.
- A second Ctrl-C, one second later or more, ends the command at once; the Operation
  may then still run.
- The end of the terminal, for example of an SSH connection, and `kill` cancel the
  Operation in the same way. When they come again, the command still waits; to end
  it, use `kill -INT`. A command that you start with `nohup` goes on without a
  terminal.
- `--cancel-after SECONDS` cancels an Operation that runs longer. This works only
  while the command runs.
- When the provider refuses the cancel or no longer answers, the command goes on for
  at least 10 seconds. Then it ends with exit code 2 and tells you how to look at the
  Operation later. When it loses the connection to Control, it does so at once. The
  Operation may still run then, and `--cancel-after` no longer cancels it.

A cancel is a request to the provider. It is not an emergency stop.

!!! warning
    Use `ssh -t` when you start an Operation over SSH, for example
    `ssh -t robot r2kernel operation start … --wait`. Without `-t`, Ctrl-C ends only
    the SSH connection: the command and the Operation go on.

## Read Contracts

```text
r2kernel spec list gripper
r2kernel spec show msg.end_effector.gripper.v1/MoveGripperGoal
```

`spec show` prints the fields of a message, or the Procedures, Operations and
other parts of an API with their message types.

## Install and Remove Packages

```text
r2kernel package install ./packages/app.tar.gz
r2kernel package install ./packages/app.tar.gz --replace
r2kernel package uninstall vendor.app
```

The archive is a `.tar.gz` file on the computer that runs the command.
Installing starts nothing. Use [`r2kernel launch`](cli-tools.md) or a deployment
to start an instance.

`--replace` and `uninstall` also remove the record of interrupted instances of the
package. [`r2kernel package recover`](resource-control.md#interrupted-instances) can then no longer start them again.

`--replace` replaces an installed package with the same ID. Stop the instances of
a package before you replace or uninstall it. `package uninstall` asks first;
`--yes` leaves out the question.

## Manage API Keys

```text
r2kernel api-key create monitoring --role viewer --out ./monitoring.key
r2kernel api-key list
r2kernel api-key revoke monitoring
```

Control shows a new key only once. With `--out`, the command writes it into a new
file that only you can read, and does not show it. Without `--out`, it prints the
key. `api-key list` shows names and roles, never a key.

These commands use the key file of
[Web and API Security](web-and-api-security.md#api-keys).

## Apply Saved Settings

`r2kernel config set` saves a setting. Control uses it after a restart:

```text
r2kernel config set control_transport.shm_max_channels 128
r2kernel config apply
```

`config apply` checks the saved settings, stops the managed package instances,
restarts Control and starts the same instances again. It asks first; `--yes`
leaves out the question. When an instance has no recorded start request, the
command refuses and stops nothing. See
[Package Builds and Runtime Apply](cli-tools.md#package-builds-and-runtime-apply).

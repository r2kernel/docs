# Terminal Console

The terminal Console shows and controls a R2Kernel host in a text terminal. It
uses the same Control API as every other client. You can use it in three ways:

- in a terminal on the host
- over SSH, without a browser
- in a browser, as the start page of the Web Console

The terminal Console is not a shell. It cannot run commands of the operating
system. For single commands and scripts, see [Robot Commands](robot-commands.md).

## Start on the Host

```bash
. <prefix>/env.sh
r2kernel console
```

The Console connects to Control at `http://127.0.0.1:8001`. Press `q` to quit.

| Option | Meaning |
| --- | --- |
| `--api URL` | use another Control address, for example `--api http://127.0.0.1:9001` |
| `--api-key-file PATH` | read an API key from this file |
| `--graphics MODE` | how to draw the Topology page: `text` (default), `auto` or `kitty` |

`--api` accepts only an `http://` address without a path, a user name or a
password. The connection is not encrypted. Use an address on the same host, or
use SSH as described below.

## Start over SSH

Run the Console on the robot, not on your computer. Replace `<user>` with your
user name on the robot, and `<robot>` with the address of the robot:

```bash
ssh -t <user>@<robot> '<prefix>/bin/r2kernel console'
```

SSH encrypts the connection, and the Control API does not have to be open to the
network. The option `-t` is necessary. Without it the Console stops with
"the Console requires a terminal".

When the SSH connection ends, the Console ends too. To keep it open, run it
inside `tmux` or `screen` on the robot.

## Use an API Key

When API security is on, Control requires an API key. Write the key into a file
that only you can read, and give the path to the Console:

```bash
umask 077
mkdir -p ~/.config/r2kernel
cat > ~/.config/r2kernel/console.key    # paste the key, press Enter, then Ctrl-D
r2kernel console --api-key-file ~/.config/r2kernel/console.key
```

- The file contains one key and nothing else. The limit is 4096 bytes.
- The key is sent only to an address on the same host: `localhost`,
  `127.0.0.1` or `::1`. The Console refuses a key together with another address,
  because the connection is not encrypted.
- Do not write the key into the command line. Other users of the host can see
  command lines.

The role of the key decides what you can do. See [Permissions](#permissions).

## Open in a Browser

The terminal Console is the start page of the Web Console. Open the address of
the Web Console, for example `http://127.0.0.1:18080/`. When Console login is on,
sign in with the Console password first.

The rules are the same as for the other pages of the Web Console: who may
connect, HTTP or HTTPS, and login. See
[Web and API Security](web-and-api-security.md).

!!! warning
    Plain HTTP is not encrypted. The page shows **Not encrypted** when it is open
    over the network without HTTPS. Turn on HTTPS on the page Settings, group
    Console connection.

The page has these buttons:

| Button | Meaning |
| --- | --- |
| **Install package** | choose a package file on your computer and install it |
| **Disconnect**, **Connect** | close or open the terminal Console; you stay signed in |
| **Sign out** | end the session and close the terminal Console; only with Console login |
| **Classic Console** | open the [earlier Web Console](web-console-manual.md#classic-console) |
| **Open OS Terminal**, **Open package UI** | appear after you choose an Open action in the terminal Console; package UIs do not open at the native HTTPS address |

The address keeps the open page. Add `?app=` and the name of a page to open it
directly, for example `http://127.0.0.1:18080/console?app=packages`.

When the connection ends, for example because Control restarts, the page keeps
the last screen, makes it darker, and connects again. When the network fails without
ending the connection, the page notices it after about one minute. After a restart of Control
you have to sign in again when Console login is on. The page does not connect again after you selected
**Disconnect**.

The page does not need the OS terminal. It works when
`control.web_terminal.enabled` is `false`.

When Control runs as root, for example in a container, or not on Linux, it cannot
run the terminal Console. The Classic Console is the start page there.

## Pages

| Key | Page | What it shows |
| --- | --- | --- |
| `1` | Overview | readiness, resource service, time sync, your sign-in state, the open listeners, and connected hosts |
| `2` | Runtime | subsystems with their state, and actions for them |
| `3` | Resources | CPU, memory, network interfaces, CAN and other devices, and active leases |
| `4` | Topology | subsystems as cards, and the bindings between them as lines |
| `5` | Spatial | frames and transforms |
| `6` | Specs | dictionary of the message specs |
| `7` | Packages | installed packages and their instances |
| `8` | Messages | Events, Procedures and Operations |
| `9` | Terminal | settings and state of the OS terminal, and its address |
| `0` | Settings | configuration, security and Console connection |

## Keys

| Key | Action |
| --- | --- |
| `1` to `9`, `0` | open a page |
| `Tab`, `Shift+Tab` | next page, previous page |
| `Up`, `Down`, `Page Up`, `Page Down`, `Home`, `End` | select a row |
| `Enter` | show the actions for the selected row |
| `/` | filter the list; `Enter` keeps the filter, `Esc` removes it |
| `Esc` | close a window or remove the filter |
| `Ctrl+R` | update the page now |
| `q`, `Ctrl+C` | quit; in a browser, close the page instead |

In the list of actions, press `Enter` or the letter of the action. In a form,
`Tab` goes to the next field. `Enter` sends the request from any field, so fill
in all fields first. `Esc` closes the form and sends nothing.

### Mouse

| Mouse | Action |
| --- | --- |
| click the name of a page | open the page |
| click a row | select it |
| click the selected row | show its actions, as with `Enter` |
| click an action or a field of a form | choose it |
| click **/ Filter** or **Enter Actions** at the bottom, or a key of an open window, for example **Enter Submit** | the same as the key |
| click next to a list of actions | close it; a form stays open |
| wheel | move the selection |

To select text for copying, hold `Shift` while you drag. In a browser on a Mac,
hold `Option` instead. Some terminal programs use another key.

### Topology Page

The cards stand in columns from left to right: gateways, components, compounds
and apps. Each role has its own color, and the bottom line of the page explains
the colors. Components that use each other stand in neighboring columns. Inside a
column, the order keeps the lines short and avoids crossings. Cards without a
binding are at the bottom.

| Key | Action |
| --- | --- |
| `Up`, `Down` | select a card |
| `Space` | show or hide the interfaces, frames and mounts of the selected card |
| `Enter` | show the bindings of the selected card; `Enter` or `Esc` goes back |
| `Left`, `Right`, `Page Up`, `Page Down` | move the view |
| `r` | align all cards automatically |
| `s` | show or hide the lines of the mounts |

With the mouse, click a card to select it, drag it to move it, and point at a line
to see the binding. Hold the middle button and drag to move the view, also when
the pointer is on a card. Click **Auto align** at the top right to put all cards
back into their columns. It does the same as `r`.

An open card also lists the frames of the subsystem and, for a compound, its
mounts. `Frame body ← mobility.body` is a frame that the compound takes from its
requirement `mobility`. `Mount arm_on_body` names a mount, and the row below shows
its parent and its child.

Click **[ ] Spatial** at the top right to draw the mounts as dashed lines. Each
mount has two lines, one from the subsystem with the parent frame and one from
the subsystem with the child frame. The bottom line explains the colors. The
button is there only when the graph has mounts. Point at a line, a frame or a
mount to see the frames, the position and the rotation. A mount has a fixed pose.
When the measured pose of one of its parts is old, the text says `Stale`.

`--graphics kitty` draws the Topology page with pixels. The terminal must support
the Kitty graphics protocol. `--graphics auto` does this only when it recognizes
Kitty, Ghostty or WezTerm, and never inside `tmux` or `screen`. The browser page
always uses text; it shows a graphical Topology next to the terminal when you
open page `4`.

## Actions on the Selected Row

The selection belongs to a name, not to a position in the list. When other rows
appear or disappear, your selection stays on the same subsystem, package instance
or API key.

- When the selected item disappears, nothing is selected, and the Console tells
  you this. Select a row again before you use an action for a row.
- On the pages Runtime, Packages and Settings, the title of a form names the item
  that the action changes. On the page Messages, the first fields name it.
- When a subsystem, a package instance or an API key ends, restarts or changes
  while its form is open, the Console does not send the form. Look at the current
  state, and open the form again.
- The state on the screen can be up to about two seconds old.

!!! warning
    A program can move the robot as soon as it starts. Make sure that nobody is
    near the robot before you start or restart an instance.

These actions ask you to type a word or a name first: terminate and force kill a
process, restart an instance on the Runtime page, uninstall a package, revoke an
API key, apply settings, unset a setting, and restart Control.

### Packages

| Row | Actions |
| --- | --- |
| package | start an instance, uninstall |
| running instance | stop, restart, start another instance, open its page |
| interrupted instance | restart with the recorded request, start with a new request, discard the recorded request |

A package row with exactly one instance also has the actions of this instance.
You can uninstall a package only when none of its instances runs.

A package that Control cannot use has the label `ERR`: its details show the
directory and the reason, and it has no actions until you
[correct the problem](resource-control.md#packages-that-cannot-be-used).

**Install archive** asks for a path. The path is on the computer that runs
`r2kernel console`. In the browser, use the button **Install package** instead.
An installation can take up to 5 minutes. You can go on with actions on the other
pages meanwhile. Control works on one package request at a time: start, stop,
restart and uninstall wait until the installation has ended, and the Packages page
shows the list from before it. When an action waits longer than 30 seconds, the
Console stops waiting. After the installation, look at the state of the instance,
and repeat the action when nothing has changed.

In the restart form, empty fields keep the recorded values.

An instance is *interrupted* when it ended without a stop request, for example
after a restart of the host. Control keeps its start request. **Restart with the
recorded request** starts it again after you enter `yes`. **Discard the recorded
request** deletes the request, and you cannot get it back. To start several
interrupted instances in the correct order, use `r2kernel package recover` on
the host. See
[Interrupted Instances](resource-control.md#interrupted-instances).

### Messages

When you call a Procedure or start an Operation, the Console compares the names
and types of the parameters with the message type of the provider. If they do not
fit, it sends nothing and shows the reason in the form, so that you can correct
it. If it cannot compare them, for example because this host has another version
of the message, it sends the request and says that the parameters were not
checked.

### When No Answer Arrives

The Console waits 30 seconds for the answer to an action, and 5 minutes for an
installation. If no answer arrives, it shows "The result is not known". Control
may still carry out the request.
Look at the current state before you repeat it.

## Permissions

| Role | What you can do in the terminal Console |
| --- | --- |
| `viewer` | read the state, specs and Events |
| `operator` | also start, stop and restart instances, change bindings, send lifecycle requests, and call Procedures and Operations |
| `admin` | also install and uninstall packages, and read and change settings |

- With `--api-key-file` you have the role of the key.
- In the browser you have the role `admin`, with and without Console login.
- When API security is off, everyone who can reach the API has the role `admin`.
  By default the API is open only to the same host.

Some settings are available only in a browser: the administrator password, the
Console connection (HTTP or HTTPS) and **Apply saved Terminal policy**. With the
role `admin` you can also create and revoke API keys in a terminal, here or with
[`r2kernel api-key`](robot-commands.md#manage-api-keys).

## Security of the Browser Page

- Control runs the terminal Console as its own user, and the Console cannot get
  more rights. It is not a login to the operating system.
- The page uses your browser session. The terminal program does not get your
  password or the session cookie.
- Control checks the session again for every request. When you sign out, or when
  the session ends, the terminal Console closes.
- Everybody who uses your signed-in browser can control the robot. Sign out when
  you finish.
- When Console login is off, everybody who can reach the address can control the
  robot. Turn login on before you open the address to the network.

## Limits

These limits apply to the browser page. The limits of the
[OS terminal](web-console-manual.md#terminal) do not count here.

| Limit | Value |
| --- | --- |
| open pages at the same time, for all users together | 16 |
| new connections per minute from one address | 30 |
| length of the Console login | 1 hour, setting `security.web.session_timeout_sec` |

Each open page runs one small program on the robot. A page without input stays
open. When a computer goes to sleep or loses the network, Control closes its page
after about 45 seconds.

The Messages page keeps the newest 32 Event messages. An answer from Control can
have at most 8 MiB.

## Problems

| Message | What to do |
| --- | --- |
| `the Console requires a terminal` | run it in a terminal; with SSH use `ssh -t` |
| `API keys require a loopback HTTP endpoint` | run the Console on the robot, see [Start over SSH](#start-over-ssh) |
| `Control API unavailable` | check that Control runs: `r2kernel system status` |
| `The terminal connection could not be opened.` | see the list below |

When the browser page cannot open the terminal connection, check these points:

- Not more than 16 pages are open. Close one.
- You did not connect more than 30 times in the last minute. Wait one minute.
- A proxy between the browser and Control passes WebSocket connections and the
  headers `Host` and `Origin` unchanged.
- Control does not run as root.

If the page still does not work, use the Classic Console at `/classic.html`.

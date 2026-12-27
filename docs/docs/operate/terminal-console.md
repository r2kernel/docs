# Terminal Console

The terminal Console shows and controls a R2Kernel host in a text terminal. It
uses the same Control API as the Web Console. You can use it in three ways:

- in a terminal on the host
- over SSH, without a browser
- in a browser, on the page `/webtcli.html`

The terminal Console is not a shell. It cannot run commands of the operating
system.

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

1. Set an administrator password and turn on Console login. See
   [Web Login](web-and-api-security.md#web-login).
2. Open the Web Console address with the path `/webtcli.html`, for example
   `https://robot.example.com:8443/webtcli.html`.
3. Sign in with the Console password.

The page works only in these cases:

- The browser uses the native HTTPS address of the Web Console, or it runs on
  the same host and uses `http://localhost` or `http://127.0.0.1` with the port
  of the Web Console. Plain HTTP over the network is refused.
- There is no proxy between the browser and the HTTP address.
- Console login is on.
- Control does not run as root. A normal installation runs Control as the user
  `r2kernel`.

The page has these buttons:

| Button | Meaning |
| --- | --- |
| **Install package** | choose a package file on your computer and install it |
| **Disconnect**, **Connect** | close or open the terminal Console; you stay signed in |
| **Sign out** | end the session and close the terminal Console |
| **Open OS Terminal**, **Open package UI** | appear after you choose an Open action in the terminal Console |

The page does not need the OS terminal. It works when
`control.web_terminal.enabled` is `false`.

## Pages

| Key | Page | What it shows |
| --- | --- | --- |
| `1` | Overview | readiness, resource service, time sync, your sign-in state, and connected hosts |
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
| `q`, `Ctrl+C` | quit |

In the list of actions, press `Enter` or the letter of the action. In a form,
`Tab` goes to the next field. `Enter` sends the request from any field, so fill
in all fields first. `Esc` closes the form and sends nothing.

Keys on the Topology page:

| Key | Action |
| --- | --- |
| `Up`, `Down` | select a card |
| `Space` | show or hide the interfaces of the selected card |
| `Enter` | show the bindings of the selected card; `Enter` or `Esc` goes back |
| `Left`, `Right`, `Page Up`, `Page Down` | move the view |
| `r` | put all cards back to their first position |

You can also use the mouse there: click a card to select it, drag it to move it,
and point at a line to see the binding.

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

In the restart form, empty fields keep the recorded values.

An instance is *interrupted* when it ended without a stop request, for example
after a restart of the host. Control keeps its start request. **Restart with the
recorded request** starts it again. **Discard the recorded request** deletes the
request, and you cannot get it back. To start several interrupted instances in
the correct order, use `r2kernel package recover` on the host. See
[Interrupted Instances](resource-control.md#interrupted-instances).

### When No Answer Arrives

The Console waits 30 seconds for the answer to an action. If no answer arrives,
it shows "The result is not known". Control may still carry out the request.
Look at the current state before you repeat it.

## Permissions

| Role | What you can do in the terminal Console |
| --- | --- |
| `viewer` | read the state, specs and Events |
| `operator` | also start, stop and restart instances, change bindings, send lifecycle requests, and call Procedures and Operations |
| `admin` | also install and uninstall packages, and read and change settings |

- With `--api-key-file` you have the role of the key.
- In the browser you are signed in as the administrator, so you have the role
  `admin`.
- When API security is off, everyone who can reach the API has the role `admin`.
  By default the API is open only to the same host.

Some settings are available only in the Web Console and on the browser page, for
every role: the administrator password, API keys, the Console connection (HTTP or
HTTPS) and **Apply saved Terminal policy**.

## Security of the Browser Page

- Control runs the terminal Console as its own user, and the Console cannot get
  more rights. It is not a login to the operating system.
- The page uses your browser session. The terminal program does not get your
  password or the session cookie.
- Control checks the session again for every request. When you sign out, or when
  the session ends, the terminal Console closes.
- Everybody who uses your signed-in browser can control the robot. Sign out when
  you finish.

## Limits

These limits apply to the browser page. It shares the first four with the
[OS terminal](web-console-manual.md#terminal).

| Limit | Default | Setting |
| --- | --- | --- |
| open terminals at the same time | 2 | `control.web_terminal.max_sessions` |
| time without input | 15 minutes | `control.web_terminal.idle_timeout_sec` |
| length of one terminal session | 1 hour | `control.web_terminal.max_session_duration_sec` |
| new connections per minute from one address | 5 | fixed |
| length of the Console login | 1 hour | `security.web.session_timeout_sec` |

Updates on the screen do not count as input. When you apply the settings of the
OS terminal, Control closes the open terminal Consoles.

The Messages page keeps the newest 32 Event messages. An answer from Control can
have at most 8 MiB.

## Problems

| Message | What to do |
| --- | --- |
| `the Console requires a terminal` | run it in a terminal; with SSH use `ssh -t` |
| `API keys require a loopback HTTP endpoint` | run the Console on the robot, see [Start over SSH](#start-over-ssh) |
| `Control API unavailable` | check that Control runs: `r2kernel system status` |
| `Enable Console login to use the terminal Console.` | turn on Console login, then sign in |
| `The terminal connection could not be opened.` | see the list below |
| `Terminal Console closed.` | the session ended, for example because of a limit; select **Connect** or sign in again |

When the browser page cannot open the terminal connection, check these points:

- The address uses HTTPS, or the browser runs on the same host.
- There is no proxy between the browser and an HTTP address.
- No more terminals are open than the limit allows. Close one, or wait until it
  ends.
- You did not connect more than five times in the last minute. Wait one minute.
- Control does not run as root.

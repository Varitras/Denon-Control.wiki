# Installation and setup

Denon Control runs on 64-bit Windows 10 or newer and on Linux (64-bit Intel or AMD, with an X11 or Wayland desktop).
Both programs are portable single files: they keep their files next to the program and touch
nothing else on the machine. On Linux, put them into a folder you can write to, such as one in
your home folder.

## Getting the programs

Download the package for your system from the
[releases page](https://github.com/Varitras/Denon-Control/releases): the `.zip` for Windows or the
`.tar.gz` for Linux (Ubuntu 24.04, Debian 13 or newer). Unpack it into a folder you can write to and
keep both programs together: `denon-desktop` (the desktop app) and `denon` (the command line); on
Windows both end in `.exe`. To update, replace the two programs and keep the other files.

The programs are not signed, so Windows may warn at the first start: choose **More info** and then
**Run anyway**.

To build them yourself instead, with a Rust toolchain:

```powershell
cargo build --release -p denon-desktop
cargo build --release -p denon-cli
```

Both land in `target/release`; copy them into a folder of your choice.

## Files next to the program

| File | Written by | Purpose |
|---|---|---|
| `config.toml` | setup screen, device menu, or by hand | the receivers: `name`, `host`, optional `mac` and `web_control_url` |
| `config.toml.<seconds>.bak` | every change the app makes | the previous `config.toml`; never overwritten or deleted |
| `denon-desktop.log`, `denon.log` | the programs | log; at program start a file above 1 MB is rolled to `*.log.1`, during a run it grows |
| `denon-desktop.state.toml` | desktop app | the language, whether names from the receiver are shown, the last tab and the tab to open at start, the window's size and place, the appearance, and what you hid, added to Home or reordered (per receiver model); see below |
| `denon-desktop.state.toml.<seconds>.bak` | desktop app | a `denon-desktop.state.toml` that could not be read at all, moved aside before the app wrote a new one |

## First start of the desktop app

1. Start `denon-desktop`. Without a `config.toml` the setup screen opens and
   searches the local network by itself.
2. Windows may ask whether the program may use the network. Allow it for private networks: the
   search sends multicast and receives the receivers' answers. Without the permission the search
   finds nothing. A firewall on Linux does not ask; if it blocks the answers, enter the address
   yourself.
3. The receivers found are listed with check boxes (all checked). **Apply** writes `config.toml`
   and opens the dashboard.
4. Nothing found: **Search again** after allowing the firewall request, or open **Enter address
   yourself** and type the receiver's IP address or host name; it is checked like a found
   receiver.

The setup and message screens have a **DE | EN** switch; in the dashboard the language is
chosen under **Settings**. The choice is stored in `denon-desktop.state.toml`. The first start
follows the display language of Windows or Linux.

The app writes into `denon-desktop.state.toml` only what you changed, so two open app windows
keep each other's choices. A value it cannot read, for example one written by a newer version,
counts as its default and stays in the file until you change that choice; the other choices are
kept.

## Configuration file

```toml
[[devices]]
name = "Living room"
host = "192.0.2.10"
mac = "AA:BB:CC:DD:EE:FF"   # optional, written by the search

[[devices]]
name = "Bedroom"
host = "192.0.2.11"
```

- Names must be unique; capital and small letters count as the same for A to Z only (`Küche` and
  `KÜCHE` are two names); `all` is reserved.
- `mac` lets the search recognise a receiver that got a new address and update its entry instead
  of adding it again.
- `web_control_url` (optional, for example `https://192.0.2.10:10443`) overrides the Web Control
  detection (`http://<host>:11080` on the 2022 models, `https://<host>:10443` on older ones). It
  must name the same host as `host` and carry no path, query or fragment; the search moves it
  along with the host.
- When the app edits the file (search, rename, remove) it keeps comments and order, writes a
  timestamped backup first, validates the result, and refuses the change if the file changed
  meanwhile: since the search opened, or, for rename and remove, since the receivers shown were
  started from it.

## When the settings cannot be read

An unreadable or invalid `config.toml`, or a configured receiver whose connection cannot even be
started, shows a plain message; the reason goes to the log. A receiver that is only unreachable
shows in its tab as connecting or waiting, and the app keeps trying. **Set up again** moves the
old file aside as a backup and opens the setup screen. If the file was changed while the message
was shown, for example repaired, the app starts with it as at a normal start instead.

## Receiver settings needed

- The receiver and the PC must be in the same network segment, because the search uses SSDP
  multicast.
- For control from standby, set the receiver's **Network Control** to **Always On**; then every
  port stays open in standby. This costs ~2 W in standby instead of 0.1 W.

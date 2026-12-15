# Troubleshooting

## The search finds no receiver

- Windows asked whether the program may use the network and the request was dismissed or denied:
  allow the program for private networks (Windows Defender Firewall → Allow an app) and search
  again. The setup screen reminds of this.
- A firewall on Linux can block the receivers' answers without asking: enter the address yourself.
- PC and receiver are in different network segments; the search uses multicast.
- The receiver is in standby: with Network Control "Always On" every port stays open;
  the other setting is **not tested**.
- Enter the receiver's address by hand under **Enter address yourself**.

## On Linux

- The app does not start and reports "Library libxkbcommon-x11.so could not be
  loaded": install the library (`libxkbcommon-x11-0` on Debian and Ubuntu).
- The app draws with Vulkan or, without it, with OpenGL; one of the two drivers must be installed.
- Under Wayland the app remembers the size of its window but not its place: Wayland does not tell
  programs where their windows are.

## A change shows "Receiver did not confirm"

- The zone is off: the main zone's controls are dimmed and zone 2's are left out; a change sent
  anyway is not confirmed.
- The setting is one the receiver does not accept over the network in its current state (see
  [[Limits-and-Untested]]); the app then shows the receiver's real value again.
- Zone 2 commands take about two seconds to confirm; the app waits for them.
- A sound mode menu entry that is reached by stepping takes a few seconds; when the receiver's own
  step order does not lead to it, the app says so and shows the mode the receiver is in.

## Values are missing

- Channel levels appear once the receiver reports them, for example after a level step.
- The serial number appears only after the receiver sent it on its own.
- Now playing appears only while a network source plays.
- The speaker grids and the Audyssey state are read over Web Control after the connection is
  synchronised. On a model without that page the speaker grids are not shown, and the Audyssey
  values stay visible without a calibration check.

## A row, section or tab is gone

- It does not apply right now: for example bass and treble while tone control is off, zone 2's
  volume, mute, source, quick select and sleep timer while zone 2 is off, or sound details the
  current mode does not offer.
- It was hidden: press **Customise** in the header to see hidden parts faint and tick them
  again, or choose **Default** → **Reset** to show everything. See
  [[Hiding parts|Desktop-App#hiding-parts]].

## A receiver shows "Reconnecting…"

The receiver cannot be reached: its tab shows a grey dot (hover over it for the status), its
last values stay visible but dimmed, and nothing is sent until the connection returns. The app
keeps trying. Check that the receiver is on the network. For control from standby, set its
Network Control to "Always On"; see
[[Receiver settings needed|Installation-and-Setup#receiver-settings-needed]].

## The settings could not be read

`config.toml` is unreadable, invalid (for example duplicate names), or a receiver could not be
started. The reason is in `denon-desktop.log` next to the program. **Set up again** moves the file
aside as a backup and opens the setup screen.

## Where to look

- `denon-desktop.log` / `denon.log` next to the program.
- `denon watch` streams every change the receiver reports; `denon read snapshot --json` shows a
  summary of the state.

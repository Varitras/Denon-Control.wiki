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

## Dirac no longer works

Signs: Dirac switches off again whenever you choose a slot, **Dirac details** says "The receiver
holds no Dirac filter data", or the receiver's own menu says Dirac is not calibrated.

On an AVC-X3800H the filters were lost when the speaker layout was changed (centre speaker on and off
again) and the receiver was then cut from the mains, even though the layout was back as before.
Cutting the power alone did no harm. Neither did standby, switching the source or the speaker preset,
or changing the subwoofer mode or layout and setting it back.

- Export the filters from Dirac Live to the receiver again. Keep your Dirac Live project on the
  computer for this.
- Denon Control shows the speaker layout but cannot change it.
- After a change of the layout the app warns above the tabs while the filters can still be there.
  Export them again and open **Dirac details**; the app then asks the receiver once more and the
  warning goes. No warning does not prove that filters are stored.

## The app asks for a restart

"The configuration changed since the app was started – restart the app": `config.toml` was changed by
hand or by another window while the app was running. The app does not overwrite it. Close the app and
start it again, then make the change to the receiver list.

## Values are missing

- Channel levels appear once the receiver reports them, for example after a level step. While Dirac
  is on they cannot be changed.
- The serial number appears only after the receiver sent it on its own.
- Now playing appears only while a network source plays.
- The Audyssey state is read over Web Control after the connection is synchronised, and so are the
  speaker grids on models other than the AVC-X3800H and AVR-X3600H. On a model without these pages the
  grids are not shown, and the Audyssey values stay visible without a calibration check.

- A value the receiver does not answer is asked for three times. The app then leaves it alone for
  five minutes, tries once, and waits longer after each further miss, up to 40 minutes. The same holds
  for the receiver's web pages. What you open or read again yourself is always asked for at once.
- The web pages of a receiver can stop answering while everything else works; the channel grids (not on the
  AVC-X3800H and AVR-X3600H), the list of TV resolutions on some models and "All settings" are then missing.

## A row, section or tab is gone

- It does not apply right now: for example bass and treble while tone control is off, zone 2's
  volume, mute, source, quick select and sleep timer while zone 2 is off, or sound details the
  current mode does not offer.
- It is in the strip above the tabs: what is playing and the main zone's volume, mute and power
  are not repeated below it. See [[With header|Desktop-App#with-header]].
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

## Your receiver is not tested

The scan tool in the repository's `tools` folder reads everything a receiver tells over the network
into one file. Attached to an [issue](https://github.com/Varitras/Denon-Control/issues), that file
helps to support a model we have no access to.

- **Windows:** put `denon_scan.bat` and `denon_scan.ps1` into one folder, double-click
  `denon_scan.bat` and enter the receiver's IP address.
- **Linux:** install PowerShell 7 and run `pwsh denon_scan.ps1 <address>`.
- Close Denon Control and other control apps first: some receivers accept only one Telnet
  connection. Switch the receiver on; in standby many values stay empty.
- It only reads: Telnet queries, HTTP pages, the app's "Get" commands, HEOS status. Of the setup
  pages, the older web interface (HTTPS, port 10443) is asked for each area's menu page, the pages
  those menus offer (without quick select, firmware, usage data, locks, save and load, reset,
  diagnostics, remote ID and Crestron) and a fixed set of global pages; the newer one (port 11080)
  for a fixed list without diagnostics and firmware. On an AVC-X3800H the whole scan took about eight
  minutes.
- It stops when someone switches the receiver or a zone on or off, or changes the main zone's
  source, volume or mute, and keeps what it has read.
- Serial numbers, MAC addresses, private IP addresses, e-mail addresses, the Wi-Fi name, user names
  of music services, HEOS player and group numbers, and the names of the receiver, its zones,
  sources and Dirac filters are replaced with `[redacted]` or a placeholder. A copy of a name in an
  answer that does not mark it as one can be missed, above all a name shorter than four characters:
  look through the file before you share it. An existing file is never replaced.

## Where to look

- `denon-desktop.log` / `denon.log` next to the program.
- `denon watch` streams every change the receiver reports; `denon read snapshot --json` shows a
  summary of the state.

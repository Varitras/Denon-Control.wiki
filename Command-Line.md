# Command line

`denon` controls receivers from a shell or a script and streams their changes. It reads the same
`config.toml` as the desktop app (see [[Installation-and-Setup]]). The full command list,
options, JSON format and exit codes are in the repository README.

```text
denon [-d <name>|all] [--json] [--config <path>] [-v] <command> ...
```

| Area | Commands |
|---|---|
| Zones | `power`, `system-power`, `volume`, `mute`, `source`, `sleep`, `quick` |
| Sound | `sound-mode`, `tone`, `bass`, `treble`, `subwoofer`, `subwoofer-mode`, `dirac` |
| HEOS | `play`, `pause`, `stop`, `next`, `previous`, `repeat`, `shuffle`, `play favourite`, `play history`, `play playlist`, `favourite add`, `favourite remove`, `search`, `play search`, `queue`, `queue play`, `queue remove`, `queue move`, `queue clear`, `queue save` |
| Overview | `status`, `watch` |
| Reads | `read setup` (older Web Control: pages outside the menus need a yes, asked before Telnet and before reading the page, or `--anyway`), `read dirac-slots`, `read app-command`, `read now-playing`, `read speaker-map`, `read speaker-setup`, `read snapshot`, `read favourites`, `read history`, `read playlists` |
| Devices | `devices`, `discover` |

- `-z 2` addresses zone 2 for `power`, `volume`, `mute` and `sleep`; without it they act on the
  main zone. `-d all` works for `status` and `watch` only.
- One-shot commands use a quick start that reads only what the command needs, including the
  current value of what it sets; `status`, `watch`, `read snapshot` and `read now-playing`
  synchronise fully.
- `<dB>` is always relative dB, also when the receiver displays absolute volume: an absolute
  display of 40 is `volume -40`.
- Above 0 dB needs `--loud`, for absolute values and for steps.
- A value the receiver already has is not sent again (`already set`).
- `read snapshot` shows a summary of the state, not every value (speaker distances, levels and
  crossovers come from `read speaker-setup`, the queue from `queue`): identity (MAC, firmware, serial number when known),
  audio and device settings including the receiver's sound mode menu and the sound details with
  their availability (`available`, `not_adjustable`, `not_available`, or unknown), the device
  details and services (AirPlay, Spotify Connect, locks), zone and quick select names with each
  slot's source, the zone 2 settings, the values of the receiver's setup menu (with the time zone), sources,
  signal, now playing. `watch` prints `sound_detail <name> <value>` and
  `zone2_setting <name> <value>` for each change.
- `play`, `pause`, `stop`, `next`, `previous`, `repeat off|all|one` and `shuffle on|off` control
  what HEOS plays; HEOS confirms each one. They are refused while the main zone plays another
  source, and `next` and `previous` are refused for a station.
- `read favourites`, `read history [stations|tracks]` and `read playlists` list the HEOS library
  with numbers (up to 100, the rest counted); `play favourite|history|playlist <n>` plays entry
  `<n>`. Off the HEOS source they are refused unless `--switch-to-net` is given, which switches
  the main zone to NET first. `favourite add` saves the station playing now, `favourite remove
  <n>` removes favourite `<n>`. The receiver must be signed in to a HEOS account.
- `queue` lists the whole HEOS queue with numbers, on any source. `queue play <n>`, `queue
  remove <n>`, `queue move <n> <to>` (the title becomes number `<to>`), `queue clear` and
  `queue save <name>` change it; they are refused off the HEOS source. The numbers change after
  every move or removal, so list again before the next change. Saving under a name that exists
  adds a second playlist of that name.
- `search <source> <text> [--criterion <name>]` searches a HEOS music source, named as the
  receiver lists it without case and spaces (`tunein`, `local music`), and numbers the hits.
  `play search <source> <text> <n>` searches again and plays hit `<n>`: at once, or with
  `--next`, `--end` or `--replace` after the current title, at the end of the queue or in place
  of it; a station always plays at once. Off the HEOS source it is refused unless
  `--switch-to-net` is given. A streaming service needs a sign-in in the HEOS app.
- `sound-mode` takes only the basic modes the receiver accepts as a direct set (`stereo`,
  `mch stereo`, `direct`, `pure direct`, `auro2dsurr`, `mono movie`, `rock arena`, `jazz club`,
  `matrix`, `video game`); the desktop app selects every other mode from the receiver's menu.
- `watch` prints a `playback` line (state, repeat, shuffle, position, queue length) about every
  5 seconds while HEOS plays.
- `discover` searches the local network and prints a `config.toml` snippet; `discover <host>`
  finds further receivers through HEOS, starting from that known receiver.
- Exit codes: 0 success, 1 refused (also a value out of range) or unconfirmed, 2 usage or
  configuration (also a malformed value or one off its step, such as 10.25 dB where half steps
  are allowed), 3 unreachable within 10 seconds. The range is checked before the step.
- `read snapshot` and `watch` show per speaker preset whether the speaker layout was changed since
  the Dirac filters were exported (`dirac_layout_changed`).
- When the receiver does not confirm a switch of the source, the command asks for the value up to
  three times before it gives up, which can take about six seconds.
- These can only be changed in the desktop app so far: LFE, channel levels, display brightness,
  auto standby, zone 2 source, quick select and settings, the sound details, HDMI output and
  HDMI audio output, upscaler, HDCP and the 4K/8K format, Bluetooth transmitter, speaker preset, the speaker setup,
  the inputs (name, connectors, input mode, level, shown or hidden), and sound modes outside the
  basic set. The keys for the on-screen menu are also only in the desktop app.

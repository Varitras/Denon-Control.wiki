# HTTP and Web Control

## Port 8080: device description and status

- `GET /goform/Deviceinfo.xml`: capability descriptor — model, zones, functions and value ranges,
  supported `Get`/`Set` commands with API version, MAC address.
- `GET /goform/formMainZone_MainZoneXmlStatusLite.xml` and `formZone2_Zone2XmlStatusLite.xml`:
  power, input, volume, mute.
- The older status pages (`formMainZone_MainZoneXml(Status).xml`, `formNetAudio_StatusXml.xml`,
  `formTuner_*`) answer 403 on the 2022 model.
- **`GET /goform/formiPhoneAppTuner.xml` takes the whole port-8080 server down for about 60 s**
  (reproduced twice; Telnet, Web Control and HEOS keep running). Never call it.
- `formiPhoneAppDirect.xml?<telnet command>` tunnels a Telnet command; no body, the result arrives
  on Telnet.
- Latency ~15 ms; ten parallel clients reached ~600 requests/s without failures; single requests
  sporadically take ~1 s.

### AppCommand

- `POST /goform/AppCommand.xml` with `<tx><cmd id="1">Name</cmd>…</tx>`; several commands per
  request. The body must be **multi-line** XML: a single-line body sent as `text/xml` returns an
  empty `<rx>`. Unknown commands answer `<error>2</error>`.
- At most **five commands per request**, on `AppCommand.xml` and `AppCommand0300.xml` alike: six
  answered `<error>1</error>` every time, seven sometimes. Denon Control splits longer reads.
- Answering (ver 1): `GetAllZonePowerStatus`, `GetAllZoneVolume`, `GetAllZoneSource`,
  `GetAllZoneMuteStatus`, `GetSurroundModeStatus`, `GetZoneName`, `GetRenameSource`,
  `GetDeletedSource`, `GetSourceStatus`, `GetECO`, `GetECOMeter`, `GetDimmer`, `GetAutoStandby`,
  `GetSubwooferLevel`, `GetQuickSelectName`, `GetAllZoneStereo`.
- `AppCommand0300.xml` (ver 2/3 commands) needs the parameter names:
  `<cmd id="3"><name>…</name><list><param name="…"/></list></cmd>`; it returns only parameters it
  knows. The vendor app's own queries name them, and all of them answered on the X3800H: sound
  mode, Dirac Live, Audyssey, surround parameters, Dialogue Enhancer, active speakers, audio
  info, audio delay, Restorer, HDMI audio output, video output, input mode, AirPlay, Spotify
  Connect, Bluetooth transmitter, zone 2 tone and levels, Bass Sync, EQ, menu lock and setup
  lock. Each value carries `control`: 0 = not available right now (empty value), 2 = available;
  1 probably means shown but not adjustable (see [[Telnet-Protocol]], sound details).
- Denon Control asks Telnet first whether a sound detail applies right now (see [[Telnet-Protocol]],
  sound details). It reads the queries for that here (Audio Delay, Audyssey, Bass Sync, Dialogue
  Enhancer, EQ, Restorer, surround parameters) when Telnet does not answer within a second or says
  something unknown, on models other than the AVC-X3800H and AVR-X3600H, and for the command line.
  AirPlay, Spotify Connect and the menu and setup locks always come from here. The others repeat
  values it already gets over Telnet, Web Control or the Dirac interface.
- Zone names and quick select names come from `GetZoneName` and `GetQuickSelectName`, read once
  after connecting; Telnet has no query for them.

## Web Control `/ajax`

| Generation | Base URL |
|---|---|
| 2022 (AVC-X3800H) | `http://<receiver>:11080` |
| 2019 (AVR-X3600H) | `https://<receiver>:10443` (self-signed certificate); 11080 does not answer |

Denon Control tries `http://<receiver>:11080` first, then `https://<receiver>:10443`, unless
`web_control_url` is set in `config.toml`.

- `GET /ajax/<area>/get_config?type=N`; areas `globals`, `info`, `audio`, `inputs`, `speakers`,
  `video`, `network`, `general`, `option`, `control`, `advanced`, `account`; about 120 non-empty
  types on the X3800H.
- Answers are XML with raw codes (volume `550` = 55.0, `Mute 2` = off); the meaning of the codes is
  in the web app's own JavaScript.
- Setup values, among them amp assign, HDMI setup and diagnostics, trigger outputs and network
  information. Speaker distances, levels and crossovers, the input assignment, HDCP and the
  4K/8K format per input are here too, but Telnet answers them as well (see
  [[Telnet-Protocol]]). Denon Control sets them over Telnet and takes from these pages the unit
  of the distances and which connectors a source can use.
- Setters (`set_config`, `set_post_config`): tested only for a speaker distance and for the sound
  mode (see Sound mode below); the rest is untested. A distance is set with
  `GET /ajax/speakers/set_config?type=4&data=` + URI-encoded
  `<Distances><List><Speaker index="n">raw</Speaker></List></Distances>`; it takes effect, and
  Telnet then reports the new distance.
- Latency 15–30 ms; the signal page (`info` 2) ~320 ms.
- Page `type=1` of each area lists what its menu offers: `1` not offered, `2` shown greyed, `3`
  offered. On the X3600H every page offered that way answered; pages it does not offer answered
  HTTP 500, and after a few of those its web server stopped answering for good, until the receiver
  was cut from the mains (2026-12-17). Telnet and port 8080 kept working.

### Input signal and active speakers

`info` type 2 holds `<InputSignal><List>` and `<ActiveSpeaker><List>` with
`<Speaker index="n">v</Speaker>`: `v` 2 = active, 1 = present but idle, 0 = not shown. The indices
are not the speaker-setup indices; the web app's info-screen grid tables place them (5 columns,
row by row, 99 = empty cell; in the active-speaker grid each group of three height alternatives,
such as front height / top front / front Dolby, shares one cell): 0 FL, 1 FR, 2 C,
3 LFE (input) / SW (active), 5 SL, 6 SR, 7 SBL, 8 SBR, 9 SB, 10/11 FWL/FWR, 12/13 FHL/FHR, 35 EXT (input only). Checked against the receiver's own
info screen.

Telnet tells the same with the digits of `OPINFINS` and `OPINFASP` (see [[Telnet-Protocol]]), and Denon
Control takes them from there on the AVC-X3800H and the AVR-X3600H. It reads this page on other
models, when the digits are missing or unknown, after a speaker preset switch and for the command
line. Entries outside the grid or with unknown values are skipped, never guessed.

### Sound mode

`control` type 9 is the receiver's sound mode menu for the current category:
`<SoundModeSettings><Genre>n</Genre><SoundMode><List><Item index="i" selected="1|2">name`
(`selected="1"` = active). The names and their order equal the Telnet `OPSMLALL` entries of that
category; Pure also lists "Auto". The app's own setter, `GET /ajax/control/set_config?type=4&data=`
+ URI-encoded `<SoundMode>i</SoundMode>`, sets that entry directly, upmixers included, which
`MS` cannot: Telnet pushes one `MS` line about 0.9 s later and the list, as after an `MS` set.
`<Genre>n</Genre>` in the same request switches the category (1 Movie, 2 Music, 3 Game, 4 Pure)
and selects its default mode, like `MSMOVIE`. Denon Control sets the basic modes with their
Telnet `MS` command and every other menu entry this way; if Web Control fails or the receiver
does not confirm, it steps with `MSRIGHT`/`MSLEFT`.

### Audyssey calibration

`audio` type 9 tells whether Audyssey is calibrated: `<Audyssey><Setup>1</Setup>` on the X3600H
(calibrated, active), `<Setup>2</Setup>` on the X3800H (not calibrated); `MultEQ` `1` vs `4`
(4 = off). Telnet has no such flag: the Audyssey queries answer as usual and their set
commands are silently ignored when Audyssey is not calibrated. Denon Control reads the
flag after every connect; when it is `2`, the app leaves the Audyssey values out and shows one
note instead.

### HDMI signal and TV

`general` type 12 is the information page: signal (resolution, HDR, colour space, pixel depth) and,
per HDMI output, what the TV takes. On the X3600H it took 5 seconds. Telnet tells most of it too
(`SSINFSIG… ?`, `SSINFMO1… ?`), but the X3600H leaves `SSINFMO1RES ?` unanswered, so Denon Control
takes the list of resolutions from this page when Telnet gives none, once per connected TV. The
X3600H writes `1080p:24/60Hz`, the X3800H `1080p24/60`.

### HDMI tests

The X3800H has a service menu for HDMI under `advanced`. Measured there on 2026-12-25; not tried on
any other model. A test is started with
`GET /ajax/advanced/set_config?type=N&data=` + URI-encoded XML and followed with `get_config?type=N`.

| Type | Test | Start | Status | End |
|---|---|---|---|---|
| 5, 6 | Picture, sound (3 s) | `<value>0</value>` | 2 running, 3 passed, 4 and up a fault code | `<value>1</value>` |
| 10 | Which inputs have a device (under 1 s) | `<DeviceDetect><Value>0</Value></DeviceDetect>` | 2 running, 3 done | `<DeviceDetect><Value>1</Value></DeviceDetect>` |
| 11 | One input (11 s) | `<SourceTest index="n">0</SourceTest>`; read with `&opt1=n` | 2 running, 3 passed | `<SourceTest index="n">4</SourceTest>`, then `<SourceTestCancel>1</SourceTestCancel>` |
| 7 | Cable from HDMI 6 to MONITOR 1 (14 s) | `<value>0</value>` | 2 running, 3 done, then one digit per level from 8K 40 Gbit/s to 480p: 1 passed, 2 failed | `<value>1</value>` |

- The cable test sets the highest resolution of the source playing to "no limit" and leaves it so.
  Writing the old value back with type 8 makes the 4K/8K format of that source custom
  (`SS48K<source> CTM`). Sending the old format afterwards (`SS48K<source> ENH`) put everything back.
- The other tests left all limits as they were.
- Telnet reports the progress too, see [[Telnet-Protocol]].
- A test picture (type 14) was confirmed by the receiver, but nothing appeared on the TV in two tries.
- Leave the other types of this area alone unless you know what they do: they import or reset
  settings, or handle log files.

### All setup values

Web Control prints every setup value on eight pages, read with `get_config`: `audio` type 15, `video`
15, `inputs` 7, `speakers` 21, `network` 14, `account` 10, `general` 24 and `advanced` 17 (X3800H).
Each holds titled groups with labelled values in the receiver's menu language. Reading them changed
nothing on the receiver, the speaker preset included. They contain network addresses, the serial
number and the HEOS account name.

## Dirac Live REST (port 8090, Dirac models only)

- `GET /api/list-slots`: every slot with name, filter type and per-channel gain (dB) and delay
  (ms); `/api/active-slot`, `/api/filtering`, `/api/limits/speaker`, `/api/speaker` (master
  gain); JSON, 2–20 ms.
- `list-slots` answers `null` when the receiver holds no filters, and `active-slot` then -1.
- Channels are identified only by number, never by name.
- This API numbered the slots from 0 in the measurement, while Telnet `PSDIRAC` uses 1–3; how
  the two numberings map is **not verified**.
- Read-only use is safe; write endpoints are **not tested**.

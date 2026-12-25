# Limits and untested

## Never send

| Command | Why | Source |
|---|---|---|
| `CVZRL` (any form) | resets every channel level to factory defaults | Denon sheet |
| `MSQUICK<n> MEMORY`, `Z2QUICK<n> MEMORY` | overwrites a quick select slot | Denon sheet |
| `GET /goform/formiPhoneAppTuner.xml` | takes port 8080 down for ~60 s | measured (twice) |

Denon Control's Telnet encoder refuses any line containing `CVZRL`, `MEMORY` or `formiPhoneApp`, and
any line break, as a last line of defence.

## Not accepted over the network (tested state)

Dynamic EQ, Dynamic Volume, MultEQ, reference level and ECO: no echo, value unchanged (details in [[Device-Behaviour]]). The same for
eight sound details (Headphone EQ, Audyssey LFC, Containment Amount, Neural:X, Dialog Control,
the Auro-Matic settings) in the eight basic modes and the three upmixers tried,
and for video processing (`VSVPMGAME`), speaker selection (`PSSP:FL`) and front speakers
(`PSFRONT SPB`). Denon Control shows these values but offers no control for them.

Also not taken, with no echo and the value unchanged:

- Graphic EQ while a Dirac filter is active (it is taken with Dirac off and MultEQ off).
- The Auro-3D sound mode (`MSAURO3D`) and the Auro-Matic settings with a 5.1 PCM signal.
- A main zone channel level as an absolute value (`CVFL 52`); only steps (`CVFL UP`) work.
- The upmixer and decoder sound modes as `MS` commands (see the sound mode menu on
  [[Telnet-Protocol]]); Denon Control selects them over Web Control or by stepping.

## Limits

- The receiver does not tell a change made in its own setup menu (measured on the AVC-X3800H); a
  program has to ask for the value again.
- Commands closer than ~100 ms on one connection lose answers.
- `CV?` returns nothing; channel levels are known only after the receiver reports them.
- The serial number is only known after an unsolicited `VIALL` block.
- AppCommand0300 answers only the parameters it is asked for by name; the names come from the
  manufacturer app's own requests (see [[HTTP-and-Web-Control]]). Denon Control uses it
  for AirPlay, Spotify Connect and the menu and setup locks, and to learn whether a sound detail
  applies right now where Telnet does not tell.
- The meaning of most Web Control codes must be taken from the web app's JavaScript.
- Some commands answer only after more than a second: zone 2 power on, zone 2 source and zone 2
  quick select (up to 2.15 s), the start of All Zone Stereo (2.19 s), main zone quick select
  (1.97 s), speaker preset (up to 1.94 s),
  sound mode (up to 1.21 s) and main zone source (up to 1.2 s). A one-second confirmation window
  misses them.

## Not tested on hardware

- Models other than the AVC-X3800H and the read-only AVR-X3600H.
- On the X3600H, containment amount 0, which it sends although the sheet does not offer it, is shown
  but never sent; whether it would take it is not tested.
- The IMAX filters at 70 Hz were set on the AVC-X3800H only. The AVR-X3600H reports that value, and
  its menu offers it, too.
- The on-screen menu keys (`MN…`) only on the AVC-X3800H, and not with the main zone in standby.
  Whether a menu timeout or standby sends `MNMEN OFF` is not known. Enter and Left/Right inside
  the menu were not watched on the TV. Whether the arrows of the CH Level overlay change
  levels, and whether the receiver reports such levels as lines, was not tried.
- Any write on a receiver with a calibrated, active Audyssey.
- Setting Cinema EQ, loudness management and dynamic compression with anything but Dolby TrueHD
  and Dolby Digital Plus (taken) and stereo PCM (ignored) on the AVC-X3800H. With DTS it offers only Cinema EQ.
- Standby with Network Control "Off in standby" (expected: network down).
- Whether a wake with `PWON` still hangs UPnP (a wake with `ZMON` did not, twice).
- Setting the sound details without an echo while a DTS:X or Auro-3D stream plays. Both were
  only read; with Auro-3D, AppCommand0300 kept the Auro-Matic preset and strength unavailable
  even in Auro-2D Surround.
- Headphone EQ with headphones connected.
- Restorer and Center Spread with Dolby Surround on top of another format: with Dolby TrueHD the
  AVC-X3800H ignored both. Other combinations (`Multi In + DSurr` …) were not tried.
- The setup menu values the app can change were set on the AVC-X3800H only. Of the power-on volumes,
  1, 5, 10, 40, 45, 47 and 60 (zone 2: 40 and 60), "last used" and (main zone) "mute" were set there;
  of zone 2's fixed levels only 40. Other models get the same choices, except for Auto Lip Sync and the main zone's volume limit on
  the AVR-X3600H, which are shown only.
- What zone 2's volume is, and whether it can still be changed, while its level is fixed. The app
  leaves the volume control as it is.
- A main zone volume limit below the current volume.
- All Zone Stereo was started with zone 2 off, and stopped with zone 2 as the start had left it.
  Starting it with zone 2 already on was not tried, nor was what the receiver does with other zone 2
  or sound mode commands during the two seconds of the start; Denon Control sends those afterwards.
- TV audio switching, power-off control and power saving as sets while HDMI control is off.
- That Auto Lip Sync is kept per source is taken from the owner's manual, not measured.
- That the mute levels `040` and `060` mean −40 and −20 dB comes from another project's command table;
  how much they lower the sound was not measured.
- Setting the other values the app shows from the receiver's setup menu: ARC, HDMI pass-through and its source, source selection by remote, TV format, trigger, time zone,
  network control, LFE and bass settings, speaker outputs. They
  were only read. The AVC-X3800H did not take "off" for now playing on screen, so that is not offered.
- The graphic EQ curves were set on the AVC-X3800H only, one band at a time by 1 dB, and only with HEOS as the source.
  With the EQ itself off only a left/right curve was tried. That it needs MultEQ off is taken from what the receiver
  offers; a set with MultEQ on was not tried.
  Whether the receiver keeps them per source or speaker preset is not known. For some height and Dolby speakers
  its own page shows only the five bands up to 1 kHz; the app shows all nine.
- The HDMI tests ran on the AVC-X3800H only, each with a good result (the cable passed up to 4K). A
  failed picture, sound or input test, and an input test of a source other than the one playing, were
  never seen; the meaning of the fault codes comes from the receiver's own web page.
- The cable test was measured with a script and not yet run from the app on a receiver; there the app's
  test and the putting back were only tried against a simulated receiver.
- Putting the HDMI settings back after a cable test was measured with the 4K/8K format "Enhanced"
  only, not with "Standard" or a custom setting, and not while the receiver is in standby.
- Video Select was set on the AVC-X3800H only, with HEOS as the source and to Media Player and SAT/CBL.
  Whether the receiver offers it with Bluetooth, tuner, phono or CD is not known.
- The input mode (`SD`) and the Bluetooth output mode (`BTTX SP`/`BT`) as sets.
- Audio Delay and Bass Sync were set at both ends and one step from the start; Effect Level at
  both ends (1 and 15) and one step from 10, Delay Time at its upper end (300) and one step from 0
  and from 30. The values between were not set.
- Quick select slot 5: the protocol sheet allows 1–5, the receivers report 4 slots.
- Settings while the receiver is in standby: five were tried on the AVC-X3800H (audio delay, Cinema
  EQ, LFE, display brightness, screen saver) and ignored. Others were not tried.
- Distances in feet on the AVR-X3600H: no recording with feet set; the app shows them and does
  not change them.
- Setting a crossover to Full Band (`SSCFR<group> FUL`), and setting a frequency for a group that
  is at Full Band.
- Web Control setters other than the sound mode entry and category and the speaker distance;
  `set_post_config`; Dirac REST write endpoints.
- AppCommand set commands.
- HEOS: next and previous on a source with titles, and the duration of a title; replies while
  the HEOS account is signed out; what a HEOS command does while the main zone plays another
  input (Denon Control refuses it); whether Bluetooth playback appears in HEOS.
- RS-232C.
- HTTP keep-alive timeout; UPnP event renewal over hours.
- The mapping between Dirac REST slot indices and Telnet `PSDIRAC` slots.

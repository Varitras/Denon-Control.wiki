# Telnet protocol (port 23)

The receiver's main bus: state, events and control in one ASCII stream. The same command set as
RS-232C.

## Line format

- Every command and every answer ends with `\r` (no `\n`).
- Answers are `PREFIXVALUE`: `PWON`, `MV55`, `MV555` (= 55.5), `SITV`, `PSDYNEQ OFF`.
- Queries end in `?`, often after a space: `PSDYNEQ ?`, `SSINFAISFSV ?`.
- Volume: `MV55` is 55 on the absolute scale = −25.0 dB (absolute = dB + 80); a half step has three
  digits, `MV555`.

## Broadcasts and connections

- Every client receives every state line, including changes caused by the remote, the HEOS app,
  Web Control or another client's HTTP read. A passive connection received ~700 lines in 20 min
  caused only by other clients.
- Answers are not paired with requests: some queries answer with a burst of related lines
  (`MS?` → sound mode, tone, `SYSDA`), and other clients' lines interleave. Parse by prefix into
  state, never by position.
- Two connections at once were accepted on the X3800H, both receiving all lines. Older
  models are reported to allow one only.
- No heartbeat: a silent connection stayed open 20 min, but nothing is sent while nothing changes.
  Detect a dead link by polling something cheap such as `PW?`.
- A set of the value the receiver already has gets no answer at all (tried with mute, source,
  zone power, tone control and bass). Compare with a known or freshly queried value instead of
  waiting for an echo.
- The channel layout (`SSINFAISFOR`) and the video resolution (`SSINFSIGRES`) are reported only
  when asked. Ask for the layout after the new `OPINFINS` line; asked before it, the receiver
  gives the old layout. A resolution change within one source sends no line at all.

## Pacing

- First answer after ~30–60 ms.
- Commands closer than ~100 ms lose answers: 50 back-to-back `PW?` → 42 answered; 10–50 ms gap →
  44–45; 100 ms gap → 50. The sheet asks for ≥ 50 ms. Denon Control sends
  one line per 120 ms.
- Web Control reads in parallel raise the Telnet answer latency (median ~40 → ~92 ms) without
  losing answers.
- The limit holds per connection: a query sent on a second connection 30 or 70 ms after another
  client's query was answered every time. Other clients do not cost a client its commands.

## Echo times

| Command | Echo after |
|---|---|
| `MVUP`/`MVDOWN` | 45–110 ms (median ~80 ms) |
| `PSLFE`, `CV<ch> UP/DOWN`, `DIM`, `STBY` | 25–96 ms |
| `Z2ON`, `Z2<source>`, `Z2QUICK<n>` | **2.04–2.15 s** |
| `Z2OFF` | ~0.04–0.06 s |
| `SI<source>` (main zone) | 0.07–1.2 s |
| `MSQUICK<n>` (main zone) | 1.97 s (the slot's source first, 1.82 s) |
| `MS<mode>`, `MSRIGHT`/`MSLEFT`, `MSMOVIE`/`MSMUSIC`/`MSGAME` | 1.04–1.21 s (`MSPURE DIRECT` 0.08 s) |
| `OPSMLALL ?` (until `OPSMLALL END`) | 1.55–1.7 s |
| Sound detail, zone 2 setting and device detail sets (`PSDEH`, `Z2CS`, `VSAUDIO` …) | 28–102 ms |
| `BTTX ON`/`OFF` | 338–388 ms |
| `SPPR <n>` | **0.97–1.94 s** |
| `MNMEN ON`/`OFF` | 0.17–0.21 s; 1.68 s once during a burst of state lines |

A client that waits one second for confirmations misses the zone 2, sound mode and speaker preset
echoes, a slow main zone source switch and a main zone quick select. Denon Control waits 3 s for
those commands, for the setup menu (`MNMEN`), for the menu list and for the speaker setup lists
(their `END` line), and 1 s for all others. The other menu keys get no answer, so they wait for
nothing: a key counts as done once it is written.

## Useful queries

| Query | Answer |
|---|---|
| `PW?`, `ZM?`, `Z2?` | system power; main zone power; zone 2 power, source and volume |
| `MV?` | volume plus `MVMAX` (the volume limit) |
| `MNMEN?` | `MNMEN ON` or `MNMEN OFF`: whether the setup menu is open on the TV (X3800H) |
| `MS?` | sound mode, followed by tone and signal lines |
| `SSINFAISFSV ?`, `SSINFAISFOR ?`, `SSINFSIGRES ?` | sample rate (`441` for 44.1 kHz, `48K`, `96K`, `192`; `NON` without a signal), channel layout (`3/2/.1`), input/output resolution |
| `SSINFFRM ?` | firmware versions per part, ending `SSINFFRM END` |
| `SSFUN ?`, `SSSOD ?` | source names (user renames) and source usage (`USE`/`DEL`) |
| `SSHDM ?`, `SSDIN ?`, `SSANA ?` | per source the HDMI (`HD1`…), digital (`CO1`, `OP2`…) and analogue (`AN1`…) connector, `OFF` for none |
| `SSIPM ?`, `SSSLV ?` | per source the input mode (`AUTO`, `HDMI`, `EARC`…) and the level (`50` = 0 dB, one step per dB) |
| `PSDIRAC ?`, `OPDLS ?` | active Dirac slot; Dirac slot list |
| `PSLFE ?`, `ECO?`, `DIM ?`, `STBY?`, `Z2QUICK ?` | LFE, ECO, dimmer, auto standby, zone 2 quick select |
| `MNZST?` | All Zone Stereo, `MNZST ON` or `MNZST OFF`, then sound lines. Written without a space; `MNZST ?` gets no answer. Started at the receiver, it sends `MSALL ZONE STEREO`, `MNZST ON` and `OPZSTZ2S ON` and switches zone 2 on with the main zone's source; stopping switches zone 2 off and gives it its old source back |
| `SSVCTZMA ?`, `SSVCTZ2S ?` | volume settings of the main zone and zone 2: scale (`DIS`, main zone), level (`LEV`, zone 2: `VAR` or a fixed volume), limit (`LIM`), mute level (`MLV`), power-on volume (`PON`). `SSVCTZ ?` alone gets no answer |
| `SYSDA ?` | input audio format in words |
| `SSINFAISSIG ?` | the same format as a number (see [Audio format codes](#audio-format-codes)) |
| `SSSDPSTS ?`, `SSAUDSTS ?` | which surround parameters and audio menu entries apply right now (see [Sound details](#sound-details)) |
| `NSAPY ?`, `NSSPO ?` | AirPlay and Spotify Connect, `ON` or `OFF` (X3800H) |
| `SSHOS ?` | HDMI control: `CON` control, `CONARC` ARC, `TAS` TV audio switching, `CONPOF` power-off control (`ALL`, `VDO`, `OFF`), `PAS` pass-through, `CONSTS` pass-through source (`LAS` or a connector), `CONPSV` power saving, `RSS` source selection by remote; ends with `SSHOS END` |
| `SSOSD ?` | on-screen display: `VOL`, `TXT`, `PBS` (now playing: `ALW`, `30S`), `SCR` (screen saver), `219` (21:9), `FMT` (`PAL`); no end line |
| `SV?` | Video Select: `SVON` or `SVOFF`, on the X3800H then the stored source (`SVSAT/CBL`), also while it is off |
| `OPVSE ?` | which sources Video Select can show: `OPVSEMPLAY ON`, `OPVSETV OFF`; the X3800H ends with `OPVSELAST AVL` or `NSA` (meaning unknown), the X3600H sends no last line |
| `OPSTS ?` | 28 digits for the option menu; `2` for an entry that is offered: 15 speaker preset, 16 audio delay, 17 tactile transducer, 18 Dirac, 22 dialogue enhancer, 23 channel levels, 24 tone, 25 Video Select, 27 All Zone Stereo (names taken from the web interface's list). Video Select is offered with the source NET, not with TV, SAT/CBL or Media Player; 23 and 24 were not offered while Dirac was on. An entry that is not offered can still take a command: tone with Dirac on and a Dirac slot in Pure Direct did. Not sent after a source change, ask for it |
| `OPCLA ?`, `SSEACSTS ?`, `SSLRSSTS ?` | digits for the channels in use: of the channel levels (center, two subwoofers, front, surround), of the graphic EQ one by one (front, center, surround) and in left/right pairs. Worked out from the recordings |
| `OPTXM ?` | comes with the Bluetooth transmitter, meaning unknown: `NSA` with it off and on in one test, in another `AVL` with it off, `ACT` and `DIS` with it on |
| `TR?`, `SSTO1 ?` | trigger output 1, and the zones, HDMI outputs and sources that switch it |
| `SSVDO ?` | analogue video connector per source (`VD1`, `CO1`, `OFF`) |
| `SSLFL ?`, `SSSWO ?`, `SSLDS ?`, `SSBEL ?`, `SSSCO ?`, `SSPAA ?`, `SSDSS ?` | LFE low-pass, subwoofer output, LFE distribution, bass extraction, speaker outputs, amplifier assignment, ceiling distance of Dolby speakers (cm) |
| `SSGEQSPS ?`, `SSAEQALL ?`, `SSAEQLRS ?`, `SSAEQEAC ?` | which speakers a curve of the graphic EQ is for (`ALL`, `LRS` left/right, `EAC` each), and the curves for all, per group (ends with `SSAEQLRSEND`) and per speaker (ends with `SSAEQEACEND`). These are three views of one curve per speaker: `SSAEQALL ?` and the front pair tell the curve of the front left speaker, also when others differ. The X3800H answers the first query with the curves of the way chosen, too. One line of the list of groups and two of the list of speakers arrive without their beginning |
| `SYHDDMAX ?`, `SYHDDHDR ?`, `SYHDDCBT ?`, `SYIPTRES ?`, `SYIPTMAX ?`, `SYDT1 ?` and others | HDMI service menu: limits of what each input offers its player, results of the cable and input tests. Answers only to the whole name, not to `SYHDD ?`. `NO` and `DEF` mean no limit. `SYIPTRES` says `NG` and `Failed` also for inputs never tested. Setting them over Telnet was never tried |
| none (sent unasked) | progress of the HDMI tests, `WAT` running, `OK` passed, `NOR` idle: `SYHDDVDT` picture, `SYHDDADT` sound, `SYIPT<source>` input, `SYHDDCBT` cable, there followed by one line per level (`SYHDDCBT4K18G OK`, `SYHDDCBT8K40G NG`). The tests are started over [[Web Control\|HTTP-and-Web-Control#hdmi-tests]] |
| `SSLAN ?`, `SSTIZ ?`, `NSNST ?` | menu language, time zone, network control in standby |
| `OPINFINS ?`, `OPINFASP ?` | input channels (20 digits) and speakers in use (32 digits), see [Channel digits](#channel-digits) |
| `OPSMLALL ?`, `SSSMG ?` | the sound mode menu and its current category (see below) |
| `VSMONI ?`, `VSAUDIO ?`, `VSVPM ?`, `VSSCH ?`, `SD?`, `BTTX ?`, `SPPR ?`, `PSSP: ?`, `PSFRONT?` | HDMI output, HDMI audio output, video processing, upscaler, input mode, Bluetooth transmitter and output (two lines), speaker preset, speaker selection, front speakers (`PSFRONT?` also sends `SSFRSDST`) |
| `Z2PSBAS ?`, `Z2PSTRE ?`, `Z2CV?`, `Z2CS?`, `Z2HPF?`, `Z2HDA?`, `Z2STBY?` | zone 2 bass, treble, front left and right level (`Z2CV?` answers both lines), stereo/mono, high-pass filter, HDMI audio, auto standby; all answered with zone 2 off |
| `PSDEH ?`, `PSDELAY ?`, `PSBSC ?`, `PSGEQ ?`, `PSHEQ ?`, `PSRSTR ?`, `PSLFC ?`, `PSCNTAMT ?`, `PSCES ?`, `PSSPV ?`, `PSNEURAL ?`, `PSDIC ?`, `PSIMAX ?`, `PSIMAXAUD ?`, `PSIMAXHPF ?`, `PSIMAXLPF ?`, `PSIMAXSWO ?`, `PSEFF ?`, `PSDEL ?`, `PSAUROPR ?`, `PSAUROST ?`, `PSAUROMODE ?`, `PSDRC ?`, `PSLOM ?`, `PSCINEMA EQ. ?` | the sound details (see below); `PSRSZ ?` answered nothing |

77 of 122 tried queries answered on the X3800H.

The X3600H (read only, about 200 queries on 2026-12-17) differs:

| Only the X3600H answers | Only the X3800H answers |
|---|---|
| `VSASP ?` (aspect ratio, `VSASPFUL`), `VSSC ?` (analogue resolution), `PV ?` (picture mode), `PVCN ?`, `PVBR ?`, `PVST ?`, `PVENH ?`, `PVDNR ?` (contrast, brightness, saturation, enhancer, noise reduction), `SSCNV ?` (video conversion per source), `SSSWM ?` (subwoofer mode), `SS4SF ?` (4K signal format), `PSCLV ?` (centre level), tuner `TFAN?`, `TPAN?`, `TMAN?`, Auto Lip Sync as `SSALS…` | Dirac (`PSDIRAC`, `OPDLS`, `PCDIRAC`, `PCDLS`, `SSPRS`), Bass Sync, speaker presets (`SPPR`), HDCP and 4K/8K format per source (`SSHDC`, `SS48K`), Auto Lip Sync as `OPALS…`, tactile transducer (`CVTTR`) |

- The X3600H also sends values the sheet does not offer: containment amount `PSCNTAMT 00` (Audyssey
  LFC off), which Denon Control shows but never sends, and the IMAX filters at 70 Hz
  (`PSIMAXHPF 070`, `PSIMAXLPF 070`), which the X3800H takes as a set.
- Its front HDMI input is `FRO` in the connector list (`SSHDMAUX1 FRO`).
- Its colour space code 1 is YCbCr 4:2:2 (`SSINFSIGCOS 11`). With an HDR10 film it sent code 9
  (`SSINFSIGCOS 99`), which its own web page names BT.2020. The X3800H reports BT.2020 separately, as
  colorimetry (`SSINFSIGECI 55`).
- Without HDR its HDR value comes with spaces (`SSINFSIGHDR I --- `).

## Set commands verified on the device

Each was set to another value, its echo seen, and restored. Where a cell lists more values than
were tried, the note says so:

| Function | Command | Values |
|---|---|---|
| Zone power | `ZMON`/`ZMOFF`, `Z2ON`/`Z2OFF` | |
| System power | `PWON`/`PWSTANDBY` | acts on all zones |
| Volume | `MV<nn>`/`MV<nnn>`, `Z2<nn>`, `MVUP`/`MVDOWN`, `Z2UP`/`Z2DOWN` | main 0.5 dB steps, zone 2 whole dB only |
| Mute | `MUON`/`MUOFF`, `Z2MUON`/`Z2MUOFF` | |
| Source | `SI<source>`, `Z2<source>` | zone 2: no TV; `Z2SOURCE` follows the main zone |
| Sound mode | `MS<mode>` | basic modes only (see [Sound mode menu](#sound-mode-menu)); echo after ~1.1 s, none for the mode already active |
| Tone | `PSTONE CTRL ON/OFF`, `PSBAS <nn>`, `PSTRE <nn>` | −6 to +6 dB (`44`–`56`). Bass is ignored while tone control is off. With Dirac on the X3800H took tone control and bass, but whether they are heard then was not checked |
| Subwoofer | `PSSWL <nn>`, `PSSWL2`–`PSSWL4`, `PSSWR ON/OFF` | half steps (`505`) work |
| Dirac slot | `PSDIRAC <n>`, `PSDIRAC OFF` | not in the sheet. A taken slot is echoed after ~70 ms, also when changing from one slot straight to another. A refused one is answered with `PSDIRAC OFF` within ~0.2 s, sometimes after an echo of the slot, and Dirac stays off; that was seen only after a change of the speaker layout, until the filters were exported from Dirac Live again. The active slot follows the source or quick select (`SITV` was followed by `PSDIRAC 2`, `SIMPLAY` and `MSQUICK3` by `PSDIRAC OFF`). Refusals first seen with the subwoofer mode set to directional (`SSSPCSWM DRC`) were the same lost filters after a layout change; the filters later survived a switch of the subwoofer mode (2026-12-16) |
| Dirac slot per source | `PCDIRAC ?` | read only. One line per source and speaker preset: `PCDIRACTVSP1 2`, `PCDIRACCDSP1 OFF`, then `PCDIRAC END`. The list is right about 0.1–0.9 s after a slot is set, but the receiver never sends it by itself. It names a slot for presets without filters too. `PCBSC ?` (Bass Sync) and `PCSCH ?` (upscaler) work the same way, without the preset |
| Dirac slot names of both presets | `PCDLS ?` | read only. Name, filter loaded and filter type per slot and speaker preset (`PCDLSSL1NAMESP2 …`); `OPDLS ?` covers only the active preset |
| Setup of both speaker presets | `PCSPC ?`, `PCSCO ?`, `PCPAA ?`, `PCSWO ?`, `PCBEL ?`, `PCLFL ?`, `PCLDS ?` | read only, without switching the preset. One list with `SP1` or `SP2` in every name: speakers, connection, amp assignment, subwoofer mode, bass extraction, LFE low-pass, LFE distribution; ends with `<stem> END` |
| Levels, crossovers and distances of a preset | `PCLEVSP1 ?`, `PCCFRSP2 ?`, `PCSDESP1SL1 ?` | read only. `SP1`/`SP2` is the preset, `SL1`–`SL3` the Dirac slot; without it the values without a filter. With a slot, distances are delays in 0.1 ms (`…STP 01S`). An empty slot answers as well, partly with old values: check `PCDLS ?` first. The receiver pauses up to 0.5 s inside such a list |
| State of the Dirac filters | `SSPRS ?` | read only. Per speaker preset, `SSPRSPR1 NON` after a change of the speaker layout (measured with `SSSPCCEN`), also when the old layout was set again, and `SSPRSPR1 USE` once the filters were exported again. `USE` does not prove that filters are there: a preset without any reported it too. After such a change and a mains cut the filters were gone, while `OPDLS` still listed the slots |
| Quick select recall | `MSQUICK<n>`, `Z2QUICK<n>` | 1–5 in the sheet; the device info gives `MaxQuickSelect` 4 on the X3800H and X3600H |
| Sleep timer | `SLP<nnn>`/`SLPOFF`, `Z2SLP<nnn>`/`Z2SLPOFF` | 1–120 min |
| LFE | `PSLFE <nn>` | `00`–`10` = 0 to −10 dB |
| Channel level step | `CV<ch> UP`, `CV<ch> DOWN` | 0.5 dB; the answer is the whole level list `CV<ch> <nn>` … `CVEND`. Ignored without an answer while Dirac is on (X3800H, tried once) |
| Dimmer | `DIM BRI`, `DIM DIM`, `DIM DAR`, `DIM OFF` | |
| Auto standby | `STBY15M`, `STBY30M`, `STBY60M`, `STBYOFF` | |
| Zone 2 tone | `Z2PSBAS <nn>`, `Z2PSTRE <nn>` | `40`–`60` = −10 to +10 dB; works with zone 2 off |
| Zone 2 level | `Z2CVFL <nn>`, `Z2CVFR <nn>`, `Z2CV<ch> UP`/`DOWN` | `38`–`62` = −12 to +12 dB, whole dB, set directly (unlike the main zone); the echo lists both channels; works with zone 2 off; echo after 50–112 ms |
| Speaker setup level | `SSLEV<ch> <nn>` | −12 to +12 dB in 0.5 dB; echo plus the mirrored `SSTTL<ch>` line; see [Speaker setup](#speaker-setup) |
| Speaker distance | `SSSDE<ch> <nnnn>` | raw in the unit of the Web Control distances page |
| Crossover | `SSCFR<group> <nnn>` | 40, 60, 70 (not on the AVR-X3600H), 80, 90, 100, 110, 120, 150, 180, 200, 250 Hz; the answer can also be `FUL` (Full Band, after a speaker preset switch), never set |
| Tactile transducer | `SSTTR ON`/`OFF`, `SSTTRLEV <nn>`, `SSTTRLPF <nnn>` | the answer is the whole `SSTTR` block. On and off left the Dirac filters intact, also after a power cut (AVC-X3800H, tried once). The channel level command `CVTTR OFF` was ignored while `SSTTR` was off |
| Sound details | `PSDEH OFF/LOW/MED/HIGH`, `PSDELAY <nnn>`, `PSBSC <nn>`, `PSGEQ ON/OFF`, `PSSPV ON/OFF`, `PSIMAX AUTO/OFF`, `PSIMAXAUD AUTO/MANUAL`, `PSIMAXHPF <nnn>`, `PSIMAXLPF <nnn>`, `PSIMAXSWO LFE/L+M`, `PSEFF <nn>`, `PSDEL <nnn>`, `PSRSTR OFF/LOW/MED/HI`, `PSCES ON/OFF`, `PSDRC OFF/AUTO/LOW/MID/HI`, `PSLOM ON/OFF`, `PSCINEMA EQ.ON/OFF` (no space) | the answer form; Audio Delay 0–500 ms, Bass Sync 0–16, the IMAX filters only the frequencies of their query answer, every value of the range tried, and 70 Hz, which the sheet leaves out; Graphic EQ only with Dirac off and MultEQ off; Effect Level only in Rock Arena, Jazz Club, Video Game and Mono Movie, Delay Time only in Matrix (where AppCommand0300 gives `control=2`); Restorer in Dolby Surround, DTS Neural:X and DTS Virtual:X (AppCommand0300 `control=2` there, 1 in the basic modes); Center Spread only in Dolby Surround, as the manual says, although AppCommand0300 reports `cspread` with `control=0` on the X3800H (the X3600H reports `control=2` there) |
| Zone 2 settings | `Z2CSST`/`MONO`, `Z2HPFON`/`OFF`, `Z2HDA THR`/`PCM`, `Z2STBY2H`/`4H`/`8H`/`OFF` | works with zone 2 off |
| HDMI and video | `VSSCHAUTO`/`OFF`, `VSMONIAUTO`/`1`/`2`, `VSAUDIO AMP`/`TV` | |
| Video Select | `SV<source>`, `SVON`, `SVOFF` | X3800H, source NET: a source switches it on, `SVMPLAY` after 0.04 s and `SVON` after 0.11 s; for the source already stored `SVON` comes first. While it is on, only the source comes back. `SVOFF` keeps the stored source. With the source TV nothing is taken and no line comes |
| Graphic EQ | `SSGEQSPS ALL`/`LRS`/`EAC`, `SSAEQALLALL <curve>`, `SSAEQLRS<group> <curve>`, `SSAEQEAC<channel> <curve>` | X3800H, Dirac off: the same line after about 0.1 s. A curve is nine values for 63 Hz to 16 kHz with colons between them, `500` = 0 dB, `510` = +1 dB; the web page allows −20 to +6 dB. Each way can be set whichever one is chosen, and the choice stays. A set for all or for a pair replaces the curves of all its speakers; only the line that was set is echoed. A left/right curve was taken with the EQ off too. After `SSGEQSPS` the receiver sends the curves of that way as well |
| Volume settings | `SSVCTZMADIS ABS`/`REL`, `SSVCTZMAPON LAS`/`MUT`/`<nn>`, `SSVCTZMAMLV MUT`/`040`/`060`, `SSVCTZ2SLIM 070`/`080`, `SSVCTZ2SPON LAS`/`<nn>`, `SSVCTZ2SMLV MUT`/`040`/`060` | the same line after 0.02–0.1 s. Power-on volumes have two digits, below 10 with a leading zero; `01`, `05`, `10`, `40`, `45`, `47` and `60` were set. `040` is −40 dB, `060` is −20 dB |
| Volume limit, main zone | `SSVCTZMALIM 60`/`70`/`80`/`OFF` | two digits, unlike zone 2; `080` got no answer and changed nothing. `MVMAX` with the new limit comes first, the same line 0.03–0.07 s later. Set on the X3800H; the X3600H reports three digits and was not tried |
| Level, zone 2 | `SSVCTZ2SLEV VAR`/`<nn>` | the same line after 0.11–0.12 s; `40` and `VAR` were set |
| All Zone Stereo | `MNZST ON`/`OFF` | X3800H, with zone 2 off before. `ON`: `Z2ON` after 0.05 s in one run and 2.1–2.5 s in others, `MSALL ZONE STEREO` after 2.07 s, zone 2's new source (the main zone's) after 2.11 s and `MNZST ON` after 2.19 s, then sound lines, the menu list and `MVMAX 98`. `MVMAX` was 98 or 97 while it ran. `Z2OFF` does not end it (`MNZST?` still says `ON`), a sound mode set is not taken meanwhile, and `ZMOFF` ends it (`MNZST OFF` after 0.83 s in one run). `OFF`: `Z2OFF`, the old sound mode, zone 2's old source and `MNZST OFF` within 0.18 s |
| HDMI control | `SSHOSCON ON`/`OFF`; with control on also `SSHOSTAS ON`/`OFF`, `SSHOSCONPOF ALL`/`VDO`/`OFF`, `SSHOSCONPSV ON`/`OFF` | X3800H: the same line after 0.1–0.33 s, then the `MVMAX 98` pair. `SSHOSCON ON` also sends `SDAUTO` and the `SSIPM` list before its own line. The last three were set with control on only |
| On-screen display and menu language | `SSOSDVOL BOT`/`TOP`/`OFF`, `SSOSDTXT ON`/`OFF`, `SSOSDPBS ALW`/`30S`, `SSOSDSCR ON`/`OFF`, `SSOSD219 ON`/`OFF`, `SSLAN DEU`/`ENG` | the same line; `SSOSDPBS OFF` got no answer and changed nothing |
| Auto Lip Sync | `OPALSSET ON`/`OFF` | the whole `OPALS` block, then the `MVMAX 98` pair; on the X3800H. `OPALSDSP` still has its old value in this answer. The X3600H's `SSALSSET` was never tried |
| Bluetooth transmitter | `BTTX ON`/`OFF` | the echo is followed by the output mode line (`BTTX SP`) and `OPTXM` lines |
| Source name | `SSFUN<src> <name>` | UTF-8, 16 characters at most; the answer pads the name with spaces to 16 characters and is the whole name list; a longer name is cut to 16 without a note |
| Source shown or hidden | `SSSOD<src> USE`/`DEL` | answer: the whole usage list |
| Source connectors | `SSHDM<src> HD1`, `SSDIN<src> OP1`, `SSANA<src> AN4`, `OFF` for none | answer: the whole list of that kind, after 30–75 ms; a connector another source uses is taken too, both then list it. A connector set also sends `SDEARC`, the `SSIPM` list and the `MVMAX 98` pair |
| Source input mode | `SSIPM<src> AUTO`/`HDMI` | answer: the whole list and the `MVMAX 98` pair; `DIGITAL` and `ANALOG` were not taken, the tokens of these modes are unknown |
| Source level | `SSSLV<src> <nn>` | `50` = 0 dB, one step per dB; answered with the whole list only for the playing source, for the others not at all (`SSSLV ?` shows the new value) |
| Speaker preset | `SPPR 1`/`2` | the receiver then sends the whole speaker setup of that preset (~200–290 lines), including its Dirac state; on the test receiver preset 2 had no Dirac filter. An `OPINF` line came in only one of two switch tests, although the speaker configuration changes; Denon Control reads the speaker map (and an open speaker setup) again after every switch. Denon Control ignores the burst's other setup lines (`SSBEL`, `SSDSS`, `SSLDS`, `SSLFL`, `SSPAA…`, `SSSCO`, `SSSWO`, `SSAUSCHS`, `SSDYNEQ DONE` …) |

The Dialogue Enhancer, Speaker Virtualizer, IMAX, zone 2 HDMI audio, Auto Lip Sync and `VS` sets are followed by
the `MVMAX 98` pair described under [Speaker setup](#speaker-setup).

Commands that are **not** answered in the tested state, and commands that must never be sent, are
in [[Limits-and-Untested]].

## Sound mode menu

Not in the sheet. `OPSMLALL ?` lists the modes the receiver offers for the current input signal,
`OPSMLALL <category><nn><active><name>` … `OPSMLALL END`: category `MOV`, `MUS`, `GAM` or `PUR` (the
remote's four mode buttons), a running number over all categories, `1` for the active entry, and the
display name (`OPSMLALL MUS091Stereo`). `SSSMG ?` names the current category. `OPSML ?` lists the
current category only.

- The whole list is sent again, unasked, after every source switch and every sound mode change;
  `SYSMI <name>` follows, `SSSMG` when the category changed.
- The list depends on the input format: a 2-channel PCM signal offers Dolby Surround, DTS Neural:X
  and DTS Virtual:X (Dolby Digital 2.0 the first two only),
  PCM multichannel offers Multi In + …, Dolby Digital offers Dolby Audio – DD + …, TrueHD and
  DD+ offer Dolby Audio – Dolby TrueHD / Dolby Digital Plus, Dolby Atmos/DSurr and … + Neural:X.
  DTS offers DTS Surround and DTS + DSurr / Neural:X / Virtual:X, DTS-HD offers DTS-HD and DTS-HD +
  DSurr / Neural:X / Virtual:X (+ Neural:X only up to 48 kHz), DTS:X offers DTS:X and DTS:X +
  Virtual:X.
  A list name can differ from the `SYSMI` name: Dolby Atmos/DSurr shows as Dolby Audio – TrueHD +
  DSurr and is reported as `DOLBY AUDIO-TRUEHD+DSUR`, or `DOLBY ATMOS` once the stream carries
  Atmos.
- Only the basic modes can be set directly with `MS<token>` (Stereo, Direct, Pure Direct, Multi Ch
  Stereo, Auro-2D Surround, Mono Movie, Rock Arena, Jazz Club, Matrix, Video Game). `MSMULTI CH IN`
  recalls the multi-channel variant used last: after Multi In + Virtual:X it set that again. The
  sheet's upmixer and decoder tokens (`M CH IN+DSUR`, `NEURAL:X`, `DOLBY AUDIO-DD+DSUR`,
  `DOLBY AUDIO-TRUEHD`, `DOLBY ATMOS` …) were
  ignored as sets with every signal tried, although the receiver reports them as the active mode.
  Web Control sets every entry directly (see [[HTTP-and-Web-Control]]); Denon Control uses that
  first and steps only when it fails.
- `MSRIGHT` and `MSLEFT` step to the next and previous mode. The steps follow the receiver's own
  order, not the list: from Multi Ch Stereo in Movie one step went to Rock Arena in Music and skipped
  Mono Movie. Two steps 150 ms apart gave one echo; send the next step only after the previous echo.
- `MSMOVIE`, `MSMUSIC`, `MSGAME` and `MSDIRECT` switch to a default mode of that category, which
  depends on the input signal and not on the modes used before: with Dolby signals Movie and Music
  land on the plain decoder mode (Dolby Audio – Dolby Digital Plus), with PCM multichannel Movie
  landed on Multi Ch In, Music on Stereo, Game on Multi In + DSurr. They also switch inside the
  active category and answer nothing only when the default is already active. When the default has
  the same token as the current mode, only `SSSMG` and the list come. `MSDIRECT` is also the Direct
  mode itself.
- Setting the mode that is already active answers nothing at all.

## Sound details

Dialogue Enhancer, Audio Delay, Bass Sync, Graphic EQ, Headphone EQ, Restorer, Audyssey LFC and
Containment Amount, Center Spread, Speaker Virtualizer, Neural:X, Dialog Control, the IMAX
settings, Effect Level, Delay Time, the Auro-Matic settings, Dynamic Compression, Loudness
Management and Cinema EQ each answer their query with one
line in the sheet's format, for example `PSDEH OFF`, `PSDELAY 000`, `PSIMAXHPF 080`.

- Telnet reports a value even when the function does not apply in the current mode. Whether it
  applies comes from HTTP AppCommand0300 (`GetDialogEnhancer`, `GetSurroundParameter` …): each
  value carries `control` 0 (not available, empty value), 1 (apparently shown but not
  adjustable) or 2 (available). In Multi Ch In with Dirac on nearly all were 0.
- Effect Level answered `PSEFF 00`, although the sheet's range starts at 1.
- Set in their answer form, Dialogue Enhancer, Audio Delay, Bass Sync, Speaker Virtualizer and
  the IMAX settings were echoed in STEREO. Effect Level and Delay Time were echoed exactly in the
  modes where AppCommand0300 gives them `control=2` (Effect Level in Rock Arena, Jazz Club, Video
  Game, Mono Movie; Delay Time in Matrix). Restorer was echoed in Dolby Surround, DTS Neural:X and
  DTS Virtual:X (set over Web Control), Center Spread in Dolby Surround only. Graphic EQ was
  echoed with Dirac off and MultEQ off and ignored with a Dirac slot active;
  AppCommand0300 gives `eqenable` `control=2` and `control=0` in these two states. Graphic EQ
  with Dirac on, Headphone EQ, Audyssey LFC, Containment Amount, Neural:X, Dialog Control and the
  Auro-Matic settings got no echo in STEREO, Multi Ch Stereo, Rock Arena, Jazz Club, Matrix, Video Game, Mono Movie,
  Auro-2D Surround, Dolby Surround, DTS Neural:X and DTS Virtual:X. The manual ties Neural:X to the
  DTS:X mode, Dialog Control to a DTS:X signal, Graphic EQ to MultEQ XT32 off, LFC to Audyssey, and
  Auro-Matic also to Auro-2D Surround, where it was not taken.
- Dynamic Compression, Loudness Management and Cinema EQ depend on the sound signal. With Dolby
  TrueHD AppCommand0300 gave all three `control=2`, and every value was echoed after about 30 ms
  and read back. With multichannel PCM only Cinema EQ had `control=2`, the other two 0. With stereo
  PCM sets of all three were ignored (of `PSDRC` only `AUTO` was tried). With DTS and DTS-HD the
  receiver offers only Cinema EQ, with Dolby Digital all three (read, not set). All on the AVC-X3800H.
- `SSSDPSTS` carries the same availability over Telnet: 32 digits, `2` for a parameter that can be
  set now. Found by comparing recordings, so positions not listed are unknown:

  | Position | Parameter |
  |---|---|
  | 1 | Cinema EQ |
  | 2 | Loudness Management |
  | 4 | Dynamic Compression, `1` (greyed) while Loudness Management is off. Which of 2 and 4 is which is inferred: Loudness Management could be switched on again while 4 was `1` |
  | 5 | LFE |
  | 7 | Center Spread (seen on the X3600H only) |
  | 14 | Delay Time |
  | 15 and 16 | Effect Level and Room Size |
  | 19 | Subwoofer (stereo modes) |
  | 20 | Dialog Control |
  | 21 | Neural:X |
  | 24 | IMAX |
  | 29 | probably Speaker Virtualizer (Dolby modes) |

- `SSAUDSTS` does the same for the audio menu, with 16 digits: `2` can be set, `1` greyed out, `0` not
  there. Position 3 is Bass Sync, 5 Restorer, 9 Audyssey and 10 Graphic EQ. Dialogue Enhancer has no
  position of its own but goes with Graphic EQ: both only without room correction.
- Asked right after the echo of a sound mode or Dirac set, the positions named here were already
  right; position 2 of `SSAUDSTS` can change from `1` to `2` a second or two later (meaning unknown).
  The receiver also sends both lines on its own, but not after every change.
- Restorer and Loudness Management sets are followed by the `MVMAX 98` pair too.
- A sound mode set is followed by the `MVMAX 98` pair too. `VSMONI2` switched the sound mode to
  Stereo. `MSMULTI CH IN` got no answer after Auro-2D Surround with a multichannel PCM signal (the
  receiver stayed in Auro-2D Surround).
- `PSSURLEV` answers (`HEV`) but is not in the sheet.

## Audio format codes

`SSINFAISSIG` gives the number of the format that `SYSDA` names. Seen so far:

| Code | `SYSDA` |
|---|---|
| `01` | Analog |
| `02` | PCM |
| `03` | Dolby Audio - DD |
| `04` | Dolby Audio - DD+ |
| `05` | Dolby Audio - TrueHD |
| `06` | DTS |
| `09` | DTS-HD MSTR (X3600H) |
| `12` | Unknown, for a moment after a change |
| `13` | PCM ZERO (silence) |
| `16` | WAV |
| `17` | AAC |
| `18` | FLAC |
| `23` | Dolby Atmos - TrueHD |
| `24` | Dolby Atmos - DD+ |
| `25` | Dolby Atmos |
| `31` | DTS:X |
| `38` | DTS-HD (X3800H) |

## Input mode

The `SD` lines are the input mode of the current source: `SDAUTO` came after a switch to NET,
`SDEARC` after a switch to TV. ARC and eARC are values of it, not a separate state.

## On-screen menu

The keys of the remote for the menu the receiver draws on the TV (X3800H, three runs watched on the
TV).

| Key | Line | Answer |
|---|---|---|
| Setup menu open / close | `MNMEN ON` / `MNMEN OFF` | echo of the same line, only when the state changes |
| Cursor | `MNCUP`, `MNCDN`, `MNCLT`, `MNCRT` | none |
| Enter | `MNENT` | none |
| Back | `MNRTN` | none; on the top level `MNMEN OFF` |
| Option, Info | `MNOPT`, `MNINF` | none |
| CH Level | `MNCHL` | none |
| Read the state | `MNMEN?` | `MNMEN ON` or `MNMEN OFF` |

- The keys other than `MNMEN` are command-only: the receiver answers no line, so the app cannot
  confirm them and counts a key as done once it is written.
- `MNMEN ON` or `OFF` is echoed after 0.17–0.21 s, once after 1.68 s while the receiver sent a
  burst of state lines. No echo came when the menu already was in the asked state.
- Back (`MNRTN`) and Left (`MNCLT`) on the top level of the menu close it and are answered
  with `MNMEN OFF`.
- On the TV the menu opened and the cursor moved. Info, Option and the CH Level overlay
  showed. Enter and Left/Right inside the menu were not watched.
- Denon Control sends `MNMEN` even when it believes the menu already is in the asked state, then
  reads `MNMEN?`; it waits 3 s for the echo.

## Channel digits

`OPINFINS` and `OPINFASP` hold one digit per channel: `2` active, `1` present but idle, `0` not shown.
The receiver sends them with every change of the signal. Their order is that of the entries in the
[[Web Control|HTTP-and-Web-Control]] page `info` type 2:

- `OPINFINS`: FL, FR, C, LFE, SL, SR, SBL, SBR, SB, FHL, FHR, FWL, FWR, EXT, CH, SHL, SHR, TS, then two unused digits.
- `OPINFASP`: FL, FR, C, SW, SL, SR, SBL, SBR, SB, FHL, FHR, FWL, FWR, SHL, SHR, RHL, RHR, FDL, FDR, SDL,
  SDR, BDL, BDR, TFL, TFR, TML, TMR, TRL, TRR, TS, CH, then one unused digit.

Page and digits were equal in all five recordings of the AVC-X3800H that hold both. The first nine input
channels also fit the reported channel layout, an Auro-3D signal lit exactly its height and top channels, and
the digits of an AVR-X3600H fit its speakers. Height speakers and wide channels were never seen in use, so their
places rest on the order of the page alone. After a speaker preset switch the new speakers came about seven
seconds later, or only when asked for.

## Channel levels

`CV?` returned nothing on the X3800H, although the sheet lists it. `CVZRL`
resets all channel levels to factory defaults; `CVZRL ?` returned the list once,
but whether the `?` makes it harmless is unverified, so it must never be sent. A level step
(`CV<ch> UP`/`DOWN`) answers with the complete list and is the safe way to learn the levels.
`SSLEV ?` (also sent unasked on a source switch) answers a level list for every channel, but these
are the speaker setup levels of the Web Control level page, not the `CV` adjustment: on one day
`CV` was 0 dB everywhere while `SSLEV` read −0.5, −1, −0.5, +0.5 and +1 dB.

## Speaker setup

Not in the sheet. `SSSPC ?` lists the speaker configuration (`SSSPCFRO YES`, `SSSPCSWM STD` …;
`SBK` can come twice, `NO` and then `2SP`), `SSLEV ?` the setup level of every channel,
`SSSDE ?` the distance of every channel (`SSSDESL 0040`, then `SSSDESTP 01S` and `SSSDE END`),
`SSCFR ?` the crossover per speaker group (`FRO`, `CEN`, `SUA`, `SBK`, `FRH`, `TFR`, `TPM`, `FRD`,
`SUD`, `TPR`, `RHE`, `BKD`, `SHE`, `TPS`, `CHE`) and `SSTTR ?` the tactile transducer.

- The answer form works as a set command and is echoed, even while a Dirac filter locks these
  values in the receiver's own menu.
- Each list query (`SSLEV ?`, `SSSDE ?`, `SSCFR ?`, `SSTTR ?`) answers over about 0.4 s and ends
  with `<family> END`; Denon Control waits for that marker. `SSSPC ?` has none.
- A distance is raw in the unit the Web Control distances page reports: centimetres for metres
  and feet, tenths of a millisecond for milliseconds. For feet the page names the conversion
  (`M2FConvertRatio`): 3048 on the AVC-X3800H, 3000 on the AVR-X3600H (whose web interface then
  truncates to tenths). Telnet does not say which unit is set.
- A value the receiver does not take (`SSLEVFL 375`, half a step below −12 dB; `SSCFRFRO 050`,
  not offered) gets no echo and leaves the value unchanged.
- After every distance or crossover change, a speaker preset switch and most read value sets
  (see the set table) the receiver sends `MVMAX 98` and its real volume limit 0.3–1.9 s later;
  changes close together share one such pair. The real limit came up to 3.5 s after the 98 when
  All Zone Stereo started and up to 5.31 s after it when the main zone was switched on (X3800H).
  No line before the 98 says what caused it. Denon Control holds a `MVMAX 98` back for 6 s and
  drops it when another limit follows; a limit of 98 that stands alone is taken after the 6 s.

### Speaker configuration tokens (`SSSPC`)

| Token | Value | Meaning | Source |
|-------|-------|---------|--------|
| `FRO` | `YES` | Front speakers present | Receiver menu photo |
| `CEN` | `NO` | Center speaker absent | Receiver menu photo |
| `SUA` | `YES` | Surround speakers present | Receiver menu photo |
| `SBK` | `NO` | Surround back speakers absent (first line) | Receiver menu photo |
| `SBK` | `2SP` | Assumed: number of surround back speakers, used when surround back is on (the menu showed "No"); second line, sent only after the presence line | Recordings |
| `SWF` | `2SP` | Subwoofer: 2 speakers | Receiver menu photo |
| `SWF` | `NON` | No subwoofer (reading); Denon Control treats `NO` the same | Recordings |
| `SBK` | `NON` | No surround back speakers (AVR-X3600H, followed by `1SP`; the count does not mean present) | Recordings |
| `FRO`, `CEN`, `SUA` | `LAR` / `SMA` | Large / small speaker (AVR-X3600H); a Large group without a subwoofer, or with the subwoofer output on LFE (owner's manual), plays Full Band whatever `SSCFR` stores | Recordings, Denon manual |
| `SWM` | `STD` | Subwoofer mode: Standard | Receiver menu photo |
| `SWM` | `DRC` | Subwoofer mode: Directional | Receiver menu, read 2026-12-13 |
| `SWL` | `2LR` | Subwoofer layout: left/right (menu shows it only in Directional mode) | Receiver menu (Left/Right under "Directional"), recordings |
| `SWL` | `2FR` | Subwoofer layout: front/back | Receiver menu and the read of 2026-12-13 |

The menu photos show the receiver menu pages "Speakers / Speaker layout" and "Speakers / Crossover frequency" of speaker preset 1
(2026-12-13). The crossover names `FRO` and `SUA` are Front and Surround there (80 Hz each).

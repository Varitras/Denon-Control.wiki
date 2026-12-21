# Device behaviour

## Power and standby

- `PWON`/`PWSTANDBY` are **system** power and act on all zones: `PWON` switched zone 2 on although
  it had been off. Use `ZMON`/`ZMOFF` and `Z2ON`/`Z2OFF` for one zone.
- The sheet asks for 1 s before the next command after `PWON`.
- With **Network Control = Always On** every port stays open in standby; Telnet connections
  survive and `PW?` answers in ~20 ms.
- Wake-up: `PWON` echo after ~70 ms, `ZMON` ~0.5 s, HTTP status ON ~0.5 s; sound mode and signal
  lines settle over the next ~10 s (in one wake: `MSDOLBY AUDIO-DSUR`, then `MSSTEREO`, then
  `MSMULTI CH IN`).
- With zone 2 off, `ZMOFF` alone put the whole receiver into standby (`PWSTANDBY`); `ZMON` woke it
  again.

## Zone 2

- Zone 2 answers `Z2ON`, `Z2<source>` and `Z2QUICK<n>` only after **2.04–2.15 s**; `Z2OFF`
  answers at once.
- `Z2<source>` while zone 2 is off **switches zone 2 on**.
- Zone 2 offers no TV input: `Z2TV` got no echo and zone 2 stayed on its source.
- Zone 2 volume takes whole dB only; a half step (`Z2405`) got no echo.
- A zone 2 quick select recall set zone 2 to the slot's source (`Z2SAT/CBL`) before echoing
  `Z2QUICK1`; the volume stayed unchanged in that test.
- The sheet notes that zone 2 commands need "Amp assign = Zone2".

## HEOS and the main zone source

Stopping HEOS while a TuneIn stream is still starting lets HEOS switch the main zone back to
`NET` about 4 s later, even after the source was set to another input.

## Settings the receiver ignores

In the tested state of the X3800H (Dirac off, input TV, sound mode STEREO, PCM 2.0) these set
commands produced **no line at all for 5 s** and the value stayed unchanged:

| Command | Likely reason |
|---|---|
| `PSDYNEQ`, `PSDYNVOL`, `PSMULTEQ:`, `PSREFLEV` | Audyssey not calibrated on this receiver (see [[HTTP-and-Web-Control]]) |
| `PSCINEMA EQ.`, `PSLOM`, `PSDRC` | depends on the sound signal: with Dolby TrueHD the same receiver takes all three (see [[Telnet-Protocol]], sound details) |
| `ECOON`/`ECOAUTO`/`ECOOFF` | not verified |

The same Audyssey commands were also ignored with Dirac Live active.
On a receiver with a calibrated Audyssey they are **not tested** (the X3600H is read-only for this
project). More commands the receiver does not take are listed in [[Limits-and-Untested]].

## Things that change by themselves

The sound-mode genre (`SSSMG`), the Web Control sound-mode list, `MVMAX` and some Web Control
"gray" flags follow the **input signal**, not user settings; they changed when the signal went
from 2-channel to 3/2/.1 PCM during a test.

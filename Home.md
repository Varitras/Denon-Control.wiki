# Denon Control

Denon Control reads and controls Denon AV receivers of the HEOS generation over the local
network: a desktop app for Windows and Linux (`denon-desktop`) and a command-line tool (`denon`), both built on
one Rust core library. This wiki has two parts: how to use the programs, and a reference of the
receivers' network interfaces as measured on real hardware. The reference applies to any client,
not only to these programs.

## How the reference was made

The reference pages describe what was read from and written to the receivers listed below; every
write was checked by the receiver's own answer and restored. Where something comes from Denon's
command sheet or was not checked on hardware, the text says so. The evidence behind every
statement is kept with the wiki's source.

## Hardware measured

| Model | Year | Connection | Room correction | Firmware measured | Use |
|---|---|---|---|---|---|
| AVC-X3800H | 2022 | wired | Dirac Live | AVR `6000-1060-0071-9831`, HEOS `3.139.173` | read and write tests |
| AVR-X3600H | 2019 | Wi-Fi | Audyssey (calibrated) | HEOS `3.139.173` | read only |

Other models are **not tested on hardware**. The command sheet covers the AVC-A1H, AVC-X4800H,
AVC-X3800H, AVR-X2800H and AVR-S970H; the X3600H is not in it. For another model, the scan tool
helps: see [[Your receiver is not tested|Troubleshooting#your-receiver-is-not-tested]].

## Interfaces at a glance

| Interface | Port | Used for | Source |
|---|---|---|---|
| Telnet (ASCII control protocol) | 23 | state, events and control | measured, Denon sheet |
| HTTP (`/goform`, `AppCommand`) | 8080 | device description, model, MAC, zone status, sound detail availability, services | measured |
| Web Control `/ajax` | 11080 (HTTP, 2022 models) or 10443 (HTTPS, older models) | setup values, speaker map, speaker distances, Audyssey state, sound modes beyond the basic ones | measured |
| Dirac Live REST | 8090 (Dirac models only) | Dirac slots with per-channel gain and delay | measured |
| HEOS CLI | 1255 | now playing, playback control, favourites, history and playlists, browsing and searching music sources, player list | measured, HEOS spec |
| UPnP | 60006 | not used (describes the HEOS module, hung after a standby) | measured |

*measured* = read or written on the receivers above; *Denon sheet* = Denon's "CY2022 AVR control
protocol" Ver.02; *HEOS spec* = HEOS CLI Protocol Specification.

## Pages

| Page | Content |
|---|---|
| [[Installation-and-Setup]] | Building, first start, the setup screen, `config.toml`, firewall |
| [[Desktop-App]] | What the window shows and what can be changed, the Home tab, hiding and reordering parts, settings |
| [[Command-Line]] | The `denon` tool in short |
| [[Telnet-Protocol]] | Line format, pacing, broadcasts, queries, verified set commands, echo times |
| [[HTTP-and-Web-Control]] | Port 8080, Web Control `/ajax`, Dirac REST, the Audyssey calibration flag |
| [[HEOS-and-UPnP]] | What HEOS describes, music sources, why UPnP is not used |
| [[Identity-and-Discovery]] | SSDP search, confirmation, HEOS player list, model, MAC, serial number |
| [[Device-Behaviour]] | Power and standby, zone 2, settings the receiver ignores |
| [[Limits-and-Untested]] | Commands left out, forbidden commands, what is not verified |
| [[Troubleshooting]] | Nothing found, "not confirmed", missing parts and values, reconnecting, unreadable settings |

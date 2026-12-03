# Identity and discovery

## Finding receivers

1. **SSDP:** an `M-SEARCH` with `ST: ssdp:all` to `239.255.255.250:1900`. Normally the receiver
   answers for several device types (`ACT-Denon:1`, `AiosDevice:1`, `MediaRenderer:1`,
   `MediaServer:1`).
2. **After the UPnP hang** (see [[HEOS-and-UPnP]]) the X3800H announced **only** its Dirac Live
   description (`:36756/Device.xml`), so a search for one device type would miss it; search for
   `ssdp:all` and confirm every responder.
3. **Confirm:** read `Deviceinfo.xml` on port 8080; only a Denon AV receiver answers with a model.
4. **Complement:** HEOS `player/get_players` on a confirmed receiver lists the other HEOS devices,
   also receivers that stayed silent on SSDP.

On a Windows PC with several network adapters, a search message sent to the whole network
(multicast) from `0.0.0.0` left on the wrong adapter and found nothing; Denon Control sends the
search from every active, non-loopback, non-link-local IPv4 address, and once from the default
adapter when none of them can send. It waits 2 s for answers.

Denon Control stores each receiver's MAC address, so a receiver that got a new IP address is
updated instead of being added twice.

## Model, MAC address, firmware, serial number

| Value | Where | Reliable |
|---|---|---|
| Model | `Deviceinfo.xml` | yes |
| MAC address | `Deviceinfo.xml` | yes |
| Firmware versions | Telnet `SSINFFRM ?` (`SSINFFRMAVR …`, `SSINFFRMDTS …`, `SSINFFRM END`) | yes |
| Further module versions, MAC, serial number | Telnet `VIALL…` block (`S/N.`, `MAC:`, `MAIN:`, `DSP:`, `HEOSVER:` …) | no |

The `VIALL` block arrived only unsolicited in a passive capture; no query that triggers it is
known, so a client cannot count on the serial number. Denon Control shows the serial
number once the receiver sent it and "–" until then.

## Names

- Source names (the user's renames) come from Telnet `SSFUN ?`; which sources are used comes from
  `SSSOD ?` (`USE`/`DEL`).
- Denon Control names a found receiver after its HEOS player name (`get_players`), or after its
  model when HEOS does not list it.
- Zone names and quick select names come only from AppCommand `GetZoneName` and
  `GetQuickSelectName` (see [[HTTP-and-Web-Control]]), read once per connection. The app shows
  them only when they differ from the factory names.

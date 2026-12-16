# HEOS and UPnP

## HEOS CLI (port 1255)

- A JSON protocol documented by the manufacturer (HEOS CLI Protocol Specification), one message per line terminated by `\r\n`; events via
  `system/register_for_change_events?enable=on`.
- ~1 ms per request, at least 9 parallel connections.
- **HEOS describes the streaming module, not the receiver.** With a non-HEOS input active,
  `get_volume` returned level 0 and `get_mute` "on" while the receiver played at −25 dB, and no
  HEOS event fired when the receiver's volume changed. Use HEOS for now playing,
  queue, music sources and groups — not for the receiver's state.
- `player/get_players` on any HEOS device lists every HEOS device in the network with model,
  address and firmware; usable for discovery (see [[Identity-and-Discovery]]).
- `player/get_now_playing_media` names the music source only by its id (`sid`). The names come
  from `browse/get_music_sources` (`name`, `type`, `sid`, `available`). The device answers with
  its own list, so read it instead of hard-coding ids. Measured on the X3800H: TuneIn 3,
  Deezer 5, SoundCloud 9, Tidal 10, Amazon 13, Qobuz 30, Local Music 1024, Playlists 1025,
  History 1026, AUX Input 1027, Favorites 1028.
- Denon Control follows now playing, play state, play mode, position and queue only while the
  main zone's source is `NET`. Playback commands are refused for any other source, and next and
  previous are refused for a station. The library and the music sources can be browsed while
  another source plays; playing an entry switches to `NET` only when the user agrees. The
  music-source list is read once per HEOS connection and asked again if the receiver refused it.

### Playback

- `player/get_play_state`, `player/get_play_mode` and `player/get_queue` read the state; the
  commands are `player/set_play_state` (`play`, `pause`, `stop`), `player/play_next`,
  `player/play_previous` and `player/set_play_mode` (`repeat=off|on_all|on_one`,
  `shuffle=on|off`). Each command is confirmed by its reply.
- Events (after `system/register_for_change_events`): `player_state_changed`,
  `repeat_mode_changed`, `shuffle_mode_changed`, `player_queue_changed`,
  `player_now_playing_changed` (also for a title change on a station, often several in a row)
  and `player_now_playing_progress` every 5 seconds (`cur_pos` and `duration` in ms; `duration`
  0 for a station). Events of every HEOS player in the network arrive on one connection; only
  the receiver's own `pid` counts.
- On a station (measured on the X3800H): pause ends in `stop`; play passes briefly through
  `state=unknown`; next fails with `eid=17` "Reached skip limit"; previous answers success and
  does nothing; repeat and shuffle are accepted. The queue is empty.
- Telnet reports no playback state; only signal lines (`SYSDA`, `SYSMI`, `SSINFAISFSV`) follow a
  pause or play.
- The control protocol sheet for the 2022 models says network operation goes through the HEOS
  CLI, not through Telnet `NS` commands.
- A queue filled with songs from a USB stick (`aid=1`, then `aid=3`) grew from 1 to 2 entries.

### Editing the queue

Measured on the X3800H with a queue of four USB titles:

- `player/play_queue?pid&qid`, `player/remove_from_queue?pid&qid`,
  `player/move_queue_item?pid&sqid&dqid`, `player/clear_queue?pid` and
  `player/save_queue?pid&name` answer success and do what the HEOS CLI specification says.
- The `qid` is the place in the queue: after every move or removal the titles are numbered
  1, 2, 3 … again, and the playing title's `qid` follows it. A number read before a change
  must not be used after it.
- A moved title ends at place `dqid`, upwards and downwards.
- Playback goes on through a move or removal; clearing stops it.
- Every change raises `player_queue_changed` 19–56 ms after the reply, sometimes twice.
  Playing a title of the queue raised none; starting other music raised one 22 ms after the
  reply. `move_queue_item` first answers "command under process".
- Saving under a name that exists adds a second playlist of that name. A saved queue appears
  under Playlists; `browse/delete_playlist?sid=<playlists>&cid` removes it.
- `player/get_queue` with a range that starts past the end answers success with no entries.
  Denon Control reads the queue 50 entries at a time.
- Not measured yet: next and previous, and the duration, on a source with titles.

### Browsing and search

- `browse/browse?sid=<source>[&cid=<container>]&range=<first>,<last>` lists one level, up to
  100 entries per request. TuneIn's top level answered `returned=9&count=0`: the total is at
  least the number returned.
- A container id must be sent with only `%`, `&` and `=` escaped. With `/` quoted as `%2F`,
  every level of a USB stick failed (`eid=12`, "System error").
- Local Music lists the receiver's own media server for a USB stick (a negative `sid`). Its
  levels: All, Artists, Albums, Genres, Playlists, Browse Folders. Albums and folders open and
  also play.
- `browse/get_search_criteria?sid=3` gives TuneIn one criterion (Station); `browse/search`
  pages like a level ("Jazz": 86 stations).
- A station from a level plays with `browse/play_stream?pid&sid&cid&mid&name`. A song plays with
  `browse/add_to_queue?pid&sid&cid&mid&aid`: `aid=1` plays now, `aid=3` adds to the end.
  `aid=2` (play next) and `aid=4` (replace the queue) are from the HEOS CLI specification only;
  Denon Control offers them too, unmeasured.
- A streaming service without a sign-in (Amazon): browsing fails with `eid=12` "System error",
  and its search criteria are empty.
- Entry names arrive with `&` as `%26` and must be unescaped. Entries that neither open nor play
  still take up places, so the next page starts at first + returned.
- Replies take less than 0.1 s, TuneIn levels about 0.7 s. Right after switching to NET a reply
  can first arrive as "command under process", with the result following later (about 0.65 s,
  once not within 5 s).

### Library

- Favourites are listed by `browse/browse` on the Favorites source; their place in the list is
  the `browse/play_preset` number.
- History holds the containers `STATIONS` and `TRACKS`; a history station plays with
  `browse/play_stream`.
- `browse/set_service_option` option 19 saves the station playing now; option 20 with `mid`
  removes a favourite.
- Match stations by `mid`, never by name: the history listed one station under several names.

## UPnP (port 60006)

- Services: AVTransport, RenderingControl, ConnectionManager, ContentDirectory, QPlay and the Denon
  services `ACT`, `ZoneControl`, `GroupControl`, `ErrorHandler`.
- Denon `ACT` lists 75 actions; its 31 `Get…` actions need no arguments, answer within a few ms
  and return plain XML (`GetAvrZoneStatus`, `GetBluetoothStatus`, `GetLowLatencyConfig`,
  `GetQuickSelectNames`, network and firmware). Only UPnP showed the Bluetooth receiver status
  (connected device, paired devices) and the low-latency setting.
- `GetAudioConfig`, `GetSurroundSpeakerConfig`, `GetTvConfig` and `GetDevicePowerState` describe
  the HEOS module, not the receiver: `GetDevicePowerState` said OFF while zone 1 was on.
  `GetConfigurationToken` hands out a token and should not be called by a reader.
- RenderingControl and its events describe the HEOS layer too: an event reported
  `Volume=0, Mute=1` while the receiver played. No event fired on receiver volume changes.
- **After `PWSTANDBY` → `PWON` the UPnP server hung for more than 20 minutes** on the X3800H: TCP
  accepted, every HTTP request reset, and SSDP no longer answered for the UPnP device (only the
  Dirac Live service still announced itself, see [[Identity-and-Discovery]]); everything else
  kept working. Waking from standby with `ZMON` instead (tested twice) left UPnP working; a
  `PWON` wake was not repeated. The server was working again weeks later; when it recovered was
  not recorded.
- Denon Control uses only the SSDP search (for discovery), nothing else of UPnP.

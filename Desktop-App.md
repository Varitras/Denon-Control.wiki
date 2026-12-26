# Desktop app

One tab per receiver in `config.toml`, each with a status dot: online, standby, connecting,
synchronising, unreachable. Every configured receiver stays connected in the background, so a
tab switch is instant. A control always shows the receiver's reported value, never the
clicked one: a change is "pending" until the receiver confirms it, and a refused or unconfirmed
change returns to the real value with a short message.

The header holds the receiver tabs, the **Remote** button, the setup buttons (**Inputs**, **Speaker setup**, **Dirac
details**, **Device info**, **History**, **All settings…**), the **Device menu**, **Customise**, **Settings** and **Allow loud**. The chosen receiver tab and the chosen page tab are underlined in the accent colour; the page
tabs have a symbol before their name. The setup buttons, **Device menu**, **Customise** and
**Settings** show only a symbol (hover for the name) and a frame only under the pointer. **Allow loud** is a
switch with a loudspeaker symbol and its name, in the warning colour while it is on. **Settings** → **Language** changes the language at once and is remembered; the first
start follows the display language of Windows or Linux.

While a receiver cannot be reached, its tab shows a grey dot (hover over it for the status), its
last values stay visible but dimmed with the note "Reconnecting…", and nothing is sent until the
connection returns.

> This page describes the current source code. The download v0.9.24 does not yet have the settings from
> the receiver's own setup menu: the HDMI control, Volume and On-screen display cards, and the values
> from that menu on Zone 2, Device, Sound, Speaker setup and Inputs. It has no **About** tab, no HDMI
> diagnostics window either, and it always shows the classic layout.

## Tabs

The app opens with a strip above the tabs. It shows what is playing and the main zone's volume, mute and
power on every tab, so these parts are not in the tabs below. The lists here name them where the
classic layout has them; see [[With header|Desktop-App#with-header]].

Home · Listen · Sound · Signal and picture · Zone 2 (receivers with a second zone) · Device.
Home holds the main zone and the active speakers until you change it (see
[[Home|Desktop-App#home]]). The window opens on Home, or on the tab chosen under **Settings** →
**Open at start**; if the receiver lacks that tab, the first tab opens. It opens at the size and
place where you closed it (maximized if it was), fitted into the free screen area. On Windows that
is the area of the screen it was closed on while that screen is still connected, otherwise the main
screen's.

Values that cannot be changed appear as rows with the value only, without a control. Controls that do not
apply right now are left out: bass and treble while tone control is off, the Audyssey values
without a calibration (one note instead), sound details the current mode does not offer, and
zone 2's volume, mute, source, quick select and sleep timer while zone 2 is off.

### Listen

- One line with what arrives: input format, sample rate, channel layout, output resolution,
  each in a small frame, most with a small symbol for their kind; hover over a value to see what
  it is (a sample rate or resolution the
  receiver reports as "no signal" is left out). It spans the
  tab above the sections; **Move down** in its right-click menu puts it below them, **Move up**
  back.
- The main zone card (see [[Zone cards|Desktop-App#zone-cards]]), ending with a zone 2 line:
  its switch and, while zone 2 is on, its source and volume.
- Sound mode and Dirac slot.
- Now playing with the playback controls and **Library…** (see
  [[Now playing and library|Desktop-App#now-playing-and-library]]).
- Side by side in a wide window, stacked in a narrow one. On a window wider than two sections,
  the tab row and the sections stand in the middle.

### Sound

- Sound mode: when the receiver reports its sound mode menu, the picker shows that menu in the
  receiver's categories Movie, Music, Game and Pure, grouped into stereo, Dolby, DTS,
  multi-channel input and other modes. Every entry is set directly: the basic modes over Telnet,
  the others (upmixers such as Dolby Surround or Neural:X) over Web Control. When Web Control
  cannot be reached or the receiver does not confirm, the app steps through the receiver's modes
  from the nearest basic mode before the entry, which takes a few seconds; if the receiver's own
  step order does not lead to the entry, the app says so. Without a menu the picker lists only
  the basic modes the receiver takes as a direct set; the receiver ignores the other modes as a
  set or lands on another mode. The menu is read shortly after connecting.
- Dirac slot with the active slot's filter. The slot follows the source and quick select, so it
  can change without a click. While a switch of the source, of the speaker preset or a quick
  select is on its way, the row is greyed, because the slot would go to the wrong source. Once the
  source has changed, the app shows the new source's slot at once, as the receiver lists it per
  source. Without such an entry the row stays greyed until the slot is known, at most about
  2.5 seconds; the sound mode menu always waits that way. A list entry counts once the filter of
  its slot has loaded. The
  receiver can refuse a slot and switch Dirac off again at once. The app counts a slot as taken
  only when Dirac stays on for a second after the receiver confirmed it. With the zone on, the
  app then says so and suggests trying again after a few seconds. If it never works, export the
  filters from Dirac Live again (see
  [[Dirac no longer works|Troubleshooting#dirac-no-longer-works]]).
- Tone control, bass, treble, subwoofer levels and mode, LFE (0 to −10 dB), and the channel
  levels the receiver has reported (steps of 0.5 dB within −12 to +12 dB).
- Shown only: Dynamic EQ, Dynamic Volume, MultEQ, Reference level offset. The receiver does not accept these over the network in the
  tested state (see [[Limits-and-Untested]]). When Audyssey is not calibrated, one note replaces
  them.
- Sound details:
  - a choice: Dialogue Enhancer, Speaker Virtualizer, Restorer, Center Spread (in Dolby Surround
    only), Graphic EQ (only while the receiver offers it: measured with Dirac off; left out
    otherwise), the IMAX settings, Dynamic compression, Loudness management and Cinema EQ. Which
    of the last three the receiver offers depends on the sound signal: with Dolby TrueHD all
    three, with multichannel PCM or DTS only Cinema EQ (AVC-X3800H);
  - steps: Audio delay (1 ms), Bass Sync, Effect level and Delay time (1 ms);
  - shown only, because the receiver takes no set for them (see [[Limits-and-Untested]]):
    Headphone EQ, Audyssey LFC and Containment amount, Neural:X, Dialog control and the
    Auro-Matic settings;
  - Auto Lip Sync, on or off; shown only on the AVR-X3600H, where setting it was never tried;
  - the speakers the graphic EQ works on. On the AVC-X3800H **Adjust EQ…** beside them opens a window
    with the curves, see [Graphic EQ](#graphic-eq); on other models they are shown only.

  A detail the receiver says is not available in the current mode is left out; one it says
  cannot be adjusted now is shown only. This is read again after a change of sound mode, Dirac
  slot, MultEQ, the sound signal or a sound detail.

#### Graphic EQ

- Nine sliders from 63 Hz to 16 kHz, each from −20 to +6 dB in steps of 0.5 dB. Drag a knob, click above or
  below it, turn the mouse wheel over it or use the up and down keys; a double click sets it to 0.
- A change is sent when you let go. Quick steps are not lost: the last one follows as soon as the receiver
  has confirmed the one before.
- Choose whether a change is for all speakers, for a left/right pair or for a single speaker. Only speakers your
  receiver has are offered; until the app knows them, every speaker the receiver has a curve for.
- Every speaker has one curve. A change for all speakers or for a pair therefore replaces the curves these speakers
  had. If they differ, the window says so and shows the curve of the first one, for a pair the left one.
- [Undo](#history) brings each speaker's own curve back, one speaker after another; the sliders are locked until
  that is done.
- **Set all to 0** sets the curve of the speakers chosen to 0.
- The receiver's graphic EQ works only while Dirac and MultEQ are off. The window opens then too, but is
  greyed and says why. While only the EQ itself is off, the curves can already be changed.
- After a change of the source, the speaker preset or the Dirac slot the curves are read again; until then the
  sliders are locked.

### Signal and picture

- Input format, sample rate, channel layout, input and output resolution (read again every
  10 seconds while the main zone is on, because the receiver does not report a picture change);
  a value the receiver reports as "no signal" is left out.
- HDMI output, HDMI audio output and upscaler (a choice); video processing and the input mode of
  the current source (Auto, HDMI, digital, analogue, ARC, eARC), shown only.
- Video select: the picture of another source than the sound, for example of a media player while
  HEOS plays music, or "Off". On the AVC-X3800H it is a choice of the sources the receiver names,
  but only while the receiver offers it: it did with HEOS and not with TV, SAT/CBL or Media Player.
  Otherwise, and on every other model, it is shown only.
- The input signal and active speakers grids, in the receiver's own arrangement. While the
  receiver is still being read, both stand at their place with a spinner and "Being read from
  the receiver…", so nothing moves when they fill. A model that has no such grids does not
  show them.
- **TV and HDMI**, a card of its own:
  - For each HDMI output with a TV, under "TV on HDMI 1 supports": what the TV can take, not
    what is playing now. These are its HDR formats, features (eARC, ALLM, VRR …) and highest
    data rate, and a grid of the resolutions it accepts with their frame rates (a dot where
    the TV takes the rate). A value the program cannot sort into the grid is shown as text
    below it. Without any TV: "No TV connected".
  - The HDMI signal as "in → out": HDR, colour space, colour depth, colorimetry (only while
    there is one) and data rate. A code without a known name is shown as "code n".
  - HDCP (the copy protection version) and the 4K/8K format of the source playing in the main
    zone, named with the source ("HDCP (Blu-ray)"). They can be changed for CBL/SAT, Media
    Player, Blu-ray, Game, AUX1 and AUX2 and are only shown for TV Audio and CD; other sources
    have none. Picking another value asks first, naming source and value, because the picture
    can go black; to undo, pick the old value again.
  - While the main zone is on, the card is read when the receiver comes online, when the main
    zone switches on, when the resolution changes and every 30 seconds while any part of it is
    shown. Values that could not be read again stay,
    dimmed, under "Last read at hh:mm, could not be read since". If the receiver answers none
    of these reads after connecting, only the HDCP and format rows are shown.

  - **HDMI diagnostics…** (AVC-X3800H only) opens the window described
    [[below|Desktop-App#hdmi-diagnostics]].
- **HDMI control**, a card of its own:
  - HDMI control, on or off. Switching it on asks first, because the TV can then switch on or off or
    change its source.
  - While HDMI control is on, these can be changed: TV audio switching, power-off control (all, video
    or off) and power saving.
  - Shown only: ARC, pass-through and its source, and source selection by remote in standby.
  - Values the receiver keeps but does not use while HDMI control is off are greyed; hover to read why.

#### HDMI diagnostics

Only on the AVC-X3800H. The window helps to find out why a picture is missing or worse than expected:

- **The way of the signal:** what the player sends, what the receiver outputs and what the TV supports.
- **Hints**, only when there is something to say: no picture arrives, the TV lacks an HDR format, an
  input is restricted, or its 4K/8K format is a custom setting.
- **Inputs:** per input the 4K/8K format, HDCP, highest resolution, restrictions and the last input
  test. "No passed test" means failed or never tested; the receiver does not tell the two apart.
- **Copy report:** everything in the window as text, for a forum or the support. It holds model and
  firmware, but not the receiver's name, serial number or network address.

| Test | What it checks | Time |
|---|---|---|
| Picture test, Sound test | The HDMI source playing now | about 3 seconds |
| Test input | The input playing now: signal in and out | about 15 seconds |
| Test cable… | An HDMI cable plugged from HDMI 6 to MONITOR 1; no picture needed | about 20 seconds |

One test runs at a time, and the window stays open until it is done. Picture and sound can drop out
for a moment.

**Test cable…** first shows what to plug where. Leave the receiver switched on. The TV has no picture
until its own cable is back. The result names the highest level the cable passed, for example "4K
(18 Gbit/s)", and lists all eight levels below.

For the cable test the receiver lifts the highest resolution of the source playing and does not set
it back. The app therefore saves the HDMI settings on the computer first, puts them back after the
test and reads them again.

- If that was not possible (app closed, connection lost, receiver switched off), a note above the
  tabs says so and leads to **Put back**. Nothing is sent until you press it, and no new cable test
  starts before that is settled.
- **Put back** returns the source tested to the saved values, and any other input the test changed.
  Other inputs stay as they are.
- If putting back fails, **Keep as they are** drops the saved values after a question that shows what
  is different now. It sends nothing to the receiver.
- The cable test is not offered when the app could not restore the source's 4K/8K format afterwards.
  That is so for TV Audio, CD and formats the app does not know. Play another HDMI source then.

### Zone 2

- The zone 2 card (see [[Zone cards|Desktop-App#zone-cards]]).
- Bass, treble, front left and front right level: 1 dB steps (bass and treble −10 to +10 dB,
  levels −12 to +12 dB). Channels (stereo or mono), high-pass filter, HDMI audio and auto
  standby: a choice. All of these work while zone 2 is off and appear once the receiver has
  reported them.
- From the receiver's setup menu: whether the zone's volume is variable or fixed (at 10 to 60 in
  steps of 5), volume limit (70 or 80), power-on volume (last used, or 1 to 60) and
  mute level (full mute, −40 dB or −20 dB). While the volume is fixed, the limit and the power-on
  volume are greyed and cannot be changed; hover to read why. The receiver's own menu offers them
  only with a variable volume, too.
- All Zone Stereo, on or off. Starting it asks first: zone 2 switches on and plays the main zone's
  source, and the main zone changes to the sound mode All Zone Stereo. It takes about two seconds
  and starts only while the main zone is on. Stopping it switched zone 2 off again (tried with zone 2
  off before the start). Switching zone 2 off does not end it, switching the main zone off does. While
  it runs the receiver takes no other sound mode, so the sound mode is greyed.

### Device

- Display brightness, auto standby, Bluetooth transmitter, speaker preset and the language of the
  receiver's own menu (German or English) can be changed. The speaker preset asks first, because
  switching loads that preset's whole speaker setup, possibly without the Dirac filter.
- Shown only: ECO mode, Bluetooth output, speaker selection, front speakers, AirPlay, Spotify
  Connect, setup lock, menu lock (a service not read yet shows "–"). Speaker selection is left
  out when the receiver has no height speakers set up, because it then has nothing to select.
- Also shown only: trigger output 1, what switches it ("13 of 15 on"; hover for the list), the
  time zone and network control in standby.
- **Volume**, a card of its own with values from the receiver's setup menu: the main zone's volume
  display (absolute or relative), power-on volume (last used, mute, or 1 to 60), mute
  level (full mute, −40 dB or −20 dB) and volume limit (60, 70, 80 or off; shown only on the
  AVR-X3600H). The limit in the device info window is the one in effect now and can be lower.
- **On-screen display**, a card of its own: where the volume appears (bottom, top or off),
  information and what is playing in the picture (always or for 30 seconds), the screen saver and
  21:9 mode. The TV format is shown only.
- A power-on volume above 60 is never sent, so that the receiver does not start loud. A value set at
  the receiver that the app does not offer stays in the list while it is the current one. An undo
  goes back to it only if the app can send it.

The values from the receiver's setup menu on these cards are read after connecting and every 30 seconds
as long as they are shown, in standby too. The receiver does not report a change made in
that menu by itself, so it can take up to 30 seconds to show here. The screen saver, for example, is
kept by the receiver only once you leave its menu page. The speaker setup and Inputs windows read
theirs when you open them. All Zone Stereo is the exception: the receiver reports when it starts and
stops, so it shows within a few seconds. A value that cannot be read again keeps its last known state.
A value the receiver does not tell is left out.

### Zone cards

The main zone card is on Listen, the zone 2 card on the Zone 2 tab.

- Power, volume (slider and steps; main zone 0.5 dB, zone 2 1 dB; the value in large type), mute
  (the speaker button beside "+"; while the zone is muted it is filled and the volume is grey, but
  can still be changed), source, quick select (as many framed buttons as the receiver names slots: 4 on the X3800H),
  sleep timer, each row with a symbol before its label.
- The other cards have symbols too: sound mode, Dirac, filters, bass and treble, LFE, subwoofer,
  the Audyssey values, the surround, IMAX and Auro-Matic settings, display brightness, standby,
  ECO, AirPlay, Spotify, locks, the speaker preset and selection, Bluetooth, video processing,
  the upscaler and the signal values. A setting without a symbol of its own shows a small point.
  Rows named by data (a channel, a speaker) have none; a card made only of such rows (channel
  levels) starts its labels at the edge.
- The source shows a symbol for its kind (TV, Blu-ray, game, network and so on), in the list too.
  The symbol follows the receiver's input, so a renamed source keeps it.
- Volume above 0 dB needs **Allow loud** in the header. It applies until you close the window
  and is never saved.
- Dragging the volume slider sends at most one command per 100 ms and ends on the value where
  you let go.
- The main zone's source list ends with the sources hidden on the receiver.
- Zone 2's source list includes **Follow main zone**; TV is not offered (zone 2 has no TV
  input). The source can only be changed while zone 2 is on, because a source command switches
  zone 2 on. For the same reason it waits while All Zone Stereo starts or stops and while zone 2 or
  the whole receiver is being switched.
- With **Show names from the receiver** (see [[Settings|Desktop-App#settings]]), a zone renamed
  on the receiver titles its card, a renamed main zone quick select slot labels its button, and
  hovering over a slot shows its name and source. Factory names keep the app's own labels;
  zone 2's quick select keeps its numbers.

### Now playing and library

- Now playing (on Listen) has two groups; their headings show only in Customise mode. While
  nothing plays, the card says "Nothing is playing." above **Library…**.
  **Track details** shows the cover, 112 points wide,
  beside the rows: the title in large bold type without a label, then the artist in normal type,
  and album, station and music source in dimmer type. A placeholder shows while a cover the
  receiver names is loading or could not be loaded; when the receiver names no picture there is
  no cover part at all. Long texts wrap.
- **Playback** appears while a HEOS source plays. It has a row of six icon buttons: previous,
  play/pause, stop, next, shuffle and repeat. Play/pause is the widest and filled with the accent
  colour; shuffle and repeat are narrower, show a frame only under the pointer and are in the
  accent colour while on, and repeat one shows a small "1". Previous and next are greyed out for a station. Below the
  buttons, a progress bar shows the time played on the left and the time left on the right; it
  moves on every second while playing. A station shows the time played only, without a bar.
  **Library…** is below.
- Covers come from the address the receiver names, which may be the receiver itself or an
  internet service. Only http and https addresses are loaded, each within 5 seconds and up to
  2 MB. Covers are kept in memory only and are not saved.
- In Customise mode the parts of both groups are a plain list with check boxes, so every part
  can be hidden and moved on its own, and a group as a whole too. The **Cover** part shows a
  small thumbnail. Shuffle and repeat are no separate parts; they belong to the buttons.
- The **Queue** card (on Listen, below Now playing) appears while HEOS reports a player, also
  with an empty queue. It lists every title with its number, artist and album, in a list that
  shows five titles, scrolls and reads the next 50 titles when you reach its end; ▶ and a lightly tinted row mark the title playing now.
  A double click plays a title. Drag a title by its handle to move it; its **…** button offers
  **Play**, **Play next**, **Move to end** and **Remove**. **Save…** asks for a name and saves
  the queue as a HEOS playlist; **Clear** asks first and stops playback. While a change is on
  its way the card waits, because the receiver numbers the titles anew after every change.
  If the receiver does not send the queue after a change, the card keeps the old titles, says
  they may be out of date and offers **Read again**; until then playing, moving, removing,
  **Clear** and **Save…** are off. When the queue changed between your click and the moment the
  app would send it, for example because other music was started, nothing is sent and a note
  asks you to check the queue and try again; this holds for **Clear** and **Save…** too. An open **…**, **Clear** or **Save…** menu closes when the titles
  change, also when a title is added elsewhere; reading further pages leaves it open. If further titles cannot be read, the ones shown stay usable and **Read again**
  below them fetches the rest. A queue that could not be read at all, or whose titles were all
  unreadable, says so instead of looking empty.
- **Library…** (in the strip, or in the Now playing card of the classic layout) works also while another source plays. Its tabs are
  Favourites, History (Stations, Tracks), Playlists and Sources; a list is read when it is shown
  and on **Refresh**. Clicking an entry plays it; while the main zone plays another source, the
  app first asks "Switch to NET and play?". If a favourite's place in the list no longer holds
  the same favourite (it was changed elsewhere), the app plays nothing, says so and reads the
  list again. A favourite is removed after a confirmation. While the receiver is not connected,
  the tabs, lists and **Refresh** are greyed and the window says why.
  **Save as favourite** appears while a station plays on NET. When the receiver is not signed in to
  HEOS, the dialog says "Sign in in the HEOS app."
- The **Sources** tab lists the HEOS music sources (TuneIn, Local Music, the streaming
  services). A source or folder opens on click, with a path line and **Back**; up to 100 entries
  show, and **Load more** reads the next 100. A source that offers search gets a search field.
  Clicking a station or title plays it; an album or folder opens. The **…** button next to
  anything playable that is not a station offers **Play next**, **Add to queue** and **Replace
  queue**. A streaming service that is not signed in shows "This service is not signed in in the
  HEOS app."

## Hiding parts

- You can hide a row or a group of rows that belong together (such as volume with its slider,
  or the Audyssey values), a section or a whole tab. Right-click anywhere on it,
  also on its buttons, and choose **Hide**, or press **Customise** in the header. The right-click
  menu also offers **Customise…**. The boxes in the zone 2 line go with that line; sound mode and
  Dirac slot on Listen and on Sound are hidden separately.
- In Customise mode every row, section and tab has a check box (ticked means shown; a section
  with only one row has one check box, unless that row is hidden). Hidden parts appear faint and
  come back when you tick them again, or right-click them and choose **Show**. A click on a
  row that only shows a value hides or shows it. **Done** ends the mode; **Default** → **Reset** shows
  everything again. In a very small window **Default** is in the device menu.
- If you hide the tab you are looking at, or everything on it, the window shows another tab and
  remembers that one. While you customise, the tab you are editing stays on screen until
  **Done**, and a tab you pick meanwhile is remembered then. Switching to another receiver ends
  Customise mode.
- Mute is a part of its own here: hide it and the button beside the volume goes too. Where mute
  is shown without the volume in the same section, it stays a switch.
- What you hide applies to every receiver of the same model (two receivers of one model look
  alike) and is saved in `denon-desktop.state.toml`. **Customise** is available once the receiver
  has reported its model, also while it reconnects. The last visible part cannot be hidden.
- Parts that do not apply right now (see [[Tabs|Desktop-App#tabs]]) stay away in Customise mode
  too.

## Home

- Home is the first tab. At first it holds the main zone and the active speakers. To add more,
  right-click a row or a section and choose **Add to Home**. Home shows each
  part under the name of its section, and the part also stays where it was. A section brings all
  its rows, also rows the receiver adds later.
- On Home, or on a row of a section that is on Home, **Remove from Home** takes it off again.
  When you remove the last part, the Home tab disappears and does not come back by itself.
- Home has no check boxes and no **Hide**; a part hidden at its own place still shows on Home.
- What is on Home applies to every receiver of the same model; **Default** → **Reset** restores
  the original Home together with everything you hid.

## Order

- Right-click a row, a section or a tab and choose **Move up** or **Move down** (**Move left**
  or **Move right** for tabs). The entry is greyed out at an
  end; outside Customise mode, hidden neighbours are skipped.
- In Customise mode, drag a row or section by the dots beside its check box, or drag a row that
  only shows a value or a tab itself; a line shows where it will land. On Home, parts can be dragged too.
- Rows stay in their section (rows that only show a value stay together), sections in their
  tab, tabs in the tab bar. Home stays first and has its own order of sections, while the rows of
  a section look the same everywhere.
- The order applies to every receiver of the same model, and **Default** → **Reset** clears it
  together with the rest. A part the receiver adds later appears after its usual neighbour.

### Columns

- Every tab has two columns, so two sections can sit side by side, for example the main zone and
  the signal on Home. On a narrow window the right column moves below the left one.
- In Customise mode an empty right column shows **Drag here**; drag a section onto it.
- A part inside a section (Audyssey, sound details, channel levels, the two signal grids) can be
  dragged out as well and then stands as a section of its own. Dragged between the other such
  parts of its section, it goes back.
- Without dragging: right-click a section or such a part and choose **To the other column**;
  **Back into the card** puts a part back at its usual place. The left column always keeps at
  least one section.
- Home has its own columns. **Default** → **Reset** clears the columns with the rest.
- Sections are at most about 460 points wide, so controls stay close to their labels.
- When the window has room for two sections and a tab has all its sections in the left column,
  they are spread over both columns in their order, also in Customise mode. A tab with a single
  large section shows its later parts (for example the speaker grids) as sections of their own on
  the right. A tab where you put
  sections in the right column keeps your arrangement. **Settings** → **Appearance** → **Two columns when there is room**
  switches this off.
- In the classic layout, with **Settings** → **Appearance** → **Third column in wide windows** (off at first), a window
  wide enough for three sections side by side (about 1420 points) shows the tab in three columns,
  in the same reading order; a large section can show its later parts as sections of their own.
  Nothing stored changes: Customise mode and narrower windows show two columns. A tab with too
  little for three columns keeps two and stands at the left. While three columns are shown, the
  right-click menu offers only moves that change the order you see.

### With header

**Settings** → **Appearance** → **Layout** offers two layouts: **With header**, which the app opens
with, and **Classic** without the strip. You can switch at any time; your order and hidden parts stay
as they are.

- With the header, a strip above the tabs shows what plays on every tab: cover, title, artist,
  playback buttons and progress, **Library…**, and the main zone's volume, mute and power.
- A source that plays no HEOS music (such as Blu-ray) shows its name, the sound mode, the Dirac slot
  and the incoming signal instead.
- What the strip shows is left out of the tabs below. A tab that would be empty is not shown.
- Sections have no frames, and a window from about 1080 points wide shows them in three columns
  while **Two columns when there is room** is on.
- The accent colour comes from the cover. **Settings** → **Colours** → **Accent colour from the cover**
  switches that off; it is off at first if you have chosen an accent colour of your own. Without a
  cover, or with one in black and white, your accent colour is used.
- The parts of the strip cannot be hidden or moved. Hiding or moving other parts works as in the
  classic layout and applies to both.
- In a small window the cover shrinks and the volume moves below it. In a very low one only the
  title, play or pause, volume, mute and power remain.

### Adding parts to a tab

- In Customise mode the list **Add parts** stands beside the cards when the window is wide
  enough (from about 1060 points). In a narrower window press **+ Add** in the header (only **+**
  when there is little room); the list then opens under the button and stays open until **Close**,
  Escape or **Done**.
- It lists the parts of the other tabs, by area, with a search field. A whole section reads for
  example "Sound (whole card)". Beside the cards, a click on an area's name folds it.
- A click puts a copy on the tab shown and the entry gets a tick; the part stays at its usual
  place too. On Home the list adds to Home.
- Parts that do not apply right now are faint. They can be added all the same: the entry gets its
  tick at once, the part appears when the receiver offers it.
- A copy has no check box and no **Hide** (that would hide the original); right-click it and
  choose **Remove from tab**, which takes off the whole copied section with everything added into
  it; it is greyed out when the copy is the last thing left to show. Copies can be moved and put into the other column like any part.
  **Default** → **Reset** removes them.

## Settings

**Settings** in the header opens a dialog with the choices that are remembered between runs, in
the tabs **General**, **Appearance** and **Colours**; **About** shows the version of the app, its
licence and the address of the project page, to select and copy. **Close** closes it.

**General**
- **Language**: **Deutsch** or **English**; it changes at once.
- **Open at start**: the tab the window opens with: **Last used** (the tab shown last), **Home**
  (the default) or one of the other tabs.
- **Show the volume**: **dB** (the default) or **0–98**, the receiver's own scale (0 dB is 80),
  for the zone volumes and the maximum volume in **Device info**.
- **Show names from the receiver** (on unless you switch it off): names given on the receiver
  title the zone cards and label the quick select buttons (see
  [[Zone cards|Desktop-App#zone-cards]]).
- **Show unavailable settings greyed out** (off at first): settings that do not apply right now,
  for example zone 2's volume while zone 2 is off, bass and treble while tone control is off, or
  sound details the current mode does not offer, stay on their tab greyed out with their last
  value or "–". They can only be read, not changed, and their menu offers no **Hide**. A tab
  that only such settings would fill stays hidden. Customise mode works on what applies now.

**Appearance** (for the whole app)
- **Theme**: **As Windows**, on Linux **As the system** (follows the light or dark mode of Windows
  or the Linux desktop), **Light** or **Dark**.
- **Layout**: **With header** (at first) or **Classic**, see [[With header|Desktop-App#with-header]].
- **Zoom** from 80 % to 150 % in steps of 10 %; Ctrl + Plus and Ctrl + Minus work too and are
  remembered.
- **Labels**: **Symbols and text** (at first) or **Text only**, which shows no symbols.
- **Two columns when there is room** (on at first) spreads one-column tabs over two columns.
- **Third column in wide windows** (off at first; needs the choice above) shows tabs in three
  columns where they fit. Only for the classic layout; with the header the choice above covers it.

**Colours**
- Click a colour in the list; the colour wheel (hue around the circle, paler towards the centre),
  the **Brightness** slider and the **Hex code** (`#a3a0d8` or `a3a0d8`; an incomplete code gets a
  red frame and changes nothing) then edit it. At first that is the accent.
- **Accent and status**: the accent colour for the chosen tabs' underline, switches, sliders,
  play/pause and selected entries (the text on it turns black or white, whichever reads better),
  and the colours for success, warning and error, the same in both themes.
- **Base colours** of the light and the dark theme in a table: background, card, card border
  (also the lines inside a card), field, field border, hover, pressed, text, dimmed text and
  faint text.
- **Reset this colour** brings the original of the colour being edited back.

**Reset appearance and colours**, on both of these tabs, resets everything on them. The choices
under **General** stay.

## Setup windows and device menu

The setup windows open from buttons in the header, left of the device menu; **Dirac details**
appears only on a receiver with Dirac. When they do not fit beside the receiver tabs (with words
instead of symbols in a small window), the device menu lists those that do not, **All
settings…** first.

| Entry | Effect |
|---|---|
| Search for receivers… (menu) | Search the network while the dashboard keeps running; add new receivers, update moved ones. The search only reads from the receivers, and the tab you were looking at stays selected |
| Remote (header) | A small window with the keys of the receiver's on-screen menu and the main zone's volume; see [Remote](#remote). Stays in the header; with words only in a very small window it shows its symbol |
| Device info… (header) | Model, MAC address, serial number, firmware versions, volume limit, volume display |
| Dirac details… (header) | Dirac models: every slot with filter type, gain and delay per channel (read when opened). When the receiver holds no filter data, the window says so; see [[Dirac no longer works\|Troubleshooting#dirac-no-longer-works]] |
| Speaker setup… (header) | Configuration (in the receiver menu's words, e.g. Front Yes, Subwoofer 2 speakers; the subwoofer layout only in Directional mode; unknown tokens as received); level (0.5 dB) and distance (in the receiver's unit) per present speaker; subwoofer output and LFE low-pass, LFE distribution, bass extraction, speaker outputs, amplifier assignment, distance to the ceiling for Dolby speakers and the graphic EQ curves, all shown only; crossover per group (Full Band shown only, also for Large speakers without a subwoofer or with the subwoofer output on LFE; the choices follow the model, the AVR-X3600H has no 70 Hz); tactile transducer on/off, level and low-pass. Changeable, also under Dirac with a warning; while a speaker preset or Dirac slot switch is on its way, after a source change until the receiver reports or lists the new source's Dirac slot (the app asks for it if needed; not before the device information is read), or while the receiver is not connected the controls are greyed and the window says why; distances shown only when the Web Control page cannot be read, and in feet unless the page names the 30.48 cm foot (the AVR-X3600H's own conversion is shown, an unknown one as the raw value); read again after a reconnect or a speaker preset or Dirac slot switch; a value whose list the receiver did not answer in the last read is greyed "not read" and cannot be changed until a read answers it; a receiver that answers no setup query gets a plain hint |
| Inputs… (header) | Per source: name (16 characters at most), HDMI, digital and analogue connector, analogue video connector (shown only), input mode, shown in the source list or hidden ("–" while unknown), level (−12 to +12 dB). Leaving the front HDMI socket warns that the app cannot choose it again. Changes are collected and sent with **Apply**; a value the receiver changed meanwhile, also while Apply is still sending, is not sent and marked, one it did not take is marked "Not taken". Changing a connector can make the receiver change that source's input mode by itself; Apply sends the connector first and then the input mode you chose, unless the receiver already set that one; the history lists both either way. If you change only the connector, the history also lists the input mode the receiver set by itself right after, so an undo restores both. **Apply** is off while the receiver is not connected; your changes stay, and after a reconnect only those whose value the receiver changed meanwhile are dropped and marked. If the connection drops while Apply sends, the rest is not sent and stays for the next Apply; a connector change the receiver's web interface can no longer check after a reconnect stays too, marked "Cannot be checked". A value the receiver did not answer in the last read is greyed "not read" and cannot be changed; a change you made to it before stays, is marked "Cannot be checked" and is sent only once a read answers it; while all your changes wait like this, **Apply** is off. **Read again** reads the receiver once more without closing the window, so such a change does not have to wait for a reconnect: your changes stay, those whose value the receiver changed meanwhile are dropped and marked, the others can be sent once the new read answers their value; if it does not, they stay marked "Cannot be checked". It is off while Apply sends, while a question is open and while the receiver is not connected. A connector may serve two sources; the receiver allows it. Input modes other than AUTO, HDMI and eARC are shown only. Without the receiver's web interface the connectors are shown only. **Reset connectors…** and **Reset names…** restore the receiver's factory settings after a confirmation; afterwards a name that stayed is marked "Not reset" (or "Reset cannot be checked" where the web interface does not tell the receiver's own name), while a connector reset cannot be checked |
| History (header) | Changes of this session, with an undo where the value before is known; see [History](#history) |
| All settings… (header) | Every setup value the receiver lists; see [All settings](#all-settings) |
| Rename… (menu) | New name for the receiver: not empty, not used by another receiver, not `all` (Enter confirms); confirming the unchanged name only closes the dialog |
| Remove (menu) | Remove the receiver from the list after a confirmation; removing the last one opens the setup screen |
| Switch whole receiver off (menu) | System standby after a confirmation |

## Remote

The **Remote** button in the header opens a small window with the keys of the receiver's remote
control for its on-screen menu (the menu the receiver draws on the TV). It is meant to be used with
the TV in view. It belongs to the receiver tab you are looking at and follows a tab switch.

| Key | What it sends |
|---|---|
| Setup | Opens the receiver's setup menu, or closes it when the app knows it is open |
| CH Level, Info | The remote's channel level and info keys |
| Up, Down, Left, Right, Enter, Back, Option | The cursor keys, Enter, Back and Option of the remote |
| Volume down, Volume up, Mute | The main zone's volume steps and mute, as on the dashboard |

- **Keyboard:** click into the window and it also takes the arrow keys, Enter and Backspace (Back);
  a frame and "Keyboard active" show it. A click anywhere else gives the keyboard back. While you
  type in a field or a question or another window is open, the keys go there and nothing is sent
  to the receiver.
- **Not available:** while the receiver is not connected or the main zone is off, the keys are
  greyed, key presses send nothing and the window stays open.
- **Held key:** a key held down is sent once, then again only after that press has been sent;
  further presses of that key in the meantime are dropped, so the cursor stops when you let go.
- **Setup shows its state:** the Setup key is filled in the accent colour while the app knows the
  menu is open. The app reads this state when it connects, when the main zone switches on and
  after each Setup press. A menu closed by the physical remote may be noticed only by those
  reads (see [Limits and untested](Limits-and-Untested.md)).
- **CH Level:** the receiver's channel level overlay then shows on the TV. Whether its arrows
  change the levels was not tried, and neither was whether the receiver reports such levels back;
  the app lists nothing of it in the history.
- **History:** menu keys are not listed; volume and mute are, as on the dashboard.
- **Not kept:** the window is closed again when you restart the app.
- The app sends a menu key only when you press it; it never sends keys on its own.

## All settings

**All settings…** shows every setup value the receiver lists, as its own web pages print them: audio,
video, inputs, speakers, network, HEOS account, general and the menu for installers (CI). The window
only shows; nothing can be changed in it.

- The values are read when you open the window, which takes a few seconds. **Read all again**
  below the areas reads everything once more, **Read this area again** above the values only the
  area shown. Earlier values stay until the new ones arrive; if an area cannot be read again, a
  note says so. Closing the window ends a read still running.
- The speakers come last and can take up to 20 seconds: the receiver lists them once per speaker
  preset and Dirac filter. Each filter has its own column.
- Names and values come in the language of the receiver's own menu, whatever language the app has.
- The search looks through names, values and headings of all areas and shows how many entries match
  in each. A "!" marks an area that could not be fully read.
- Settings the receiver keeps per source stand in one table. Lists of the same things share a table;
  where one list lacks an entry, its cell stays empty.
- The window is there only with the newer Web Control (plain HTTP, as on the X3800H). The older one
  (HTTPS, as on the X3600H) has none of these pages, and asking it for pages it does not know made
  its web pages stop answering. If a page is missing, the window says that an area could not be
  read; after a server error it asks for no further page.
- The window can show network addresses, the serial number and the name of your HEOS account. Look
  before you share a screenshot.

## History

The **History** button in the header opens a list of the changes the receiver confirmed in this
session, for the receiver you are looking at. Each receiver has its own list. It starts empty,
keeps the last 500 entries and is gone when you close the app. Changes from the device menu
(search, rename, remove) keep the lists of the receivers that stay; one whose `mac` in
`config.toml` changed counts as another receiver and starts with an empty list. When another
receiver answers at the address after a reconnect (another MAC address or serial number), the list
is emptied and a note says so; a receiver whose identity is not known yet counts as the same.

- Newest first, with the time, what changed and the value before and after. A change the
  receiver refused or did not confirm is not listed. The one exception is the factory reset of
  source names or connectors: it is listed as soon as it is requested ("Source name reset
  requested"), because the app cannot always check the result.
- Choosing the value the receiver already has is no change and is not listed.
- A change made while another command of the app is still changing the same value has no known
  value before, for example a volume set while a quick select is on its way. It is listed, but
  cannot be taken back.
- Changes of the same control within 2 seconds are one entry, for example a volume drag. It
  shows the value from before the drag. A speaker setting changed on another speaker preset
  starts a new entry, and so does a distance changed with another distance unit.
- An **Apply** in the Inputs window is one entry, and so is each undo.
- If an Apply or an undo sets a connector and the receiver then changes that source's input
  mode by itself, the entry lists that input mode too. Its undo sets the connector back first,
  then the input mode.
- **Undo** sets the value from before back. It follows the same rules as a click: the volume
  limit (above 0 dB only with **Allow loud**) and the questions for a speaker preset, HDCP and
  the 4K/8K format.
- If the receiver was changed since, for example by hand or from the app, a question shows,
  for each value, what it is now and what it was after the change. **Undo anyway** sets them
  back, **Cancel** changes nothing.
- If all values are already back, nothing is sent and the entry is marked as undone.
- If another control changes a value while an undo is under way or while its question is
  open, the app stops before setting that value and asks again. An input mode the receiver
  changed by itself because the undo set a connector of that source back does not count. If the
  receiver already has the input mode from before then, the app does not set it again, but the
  undo entry still lists it, so undoing that undo sets the input mode too.
- For a source or speaker value, a graphic EQ curve and a value of the receiver's setup menu, the app first reads
  it from the receiver, then asks if it differs. If the receiver does not answer, the question shows
  the value as unknown. While it reads, the entry says "Reading…". All Zone Stereo is not read
  first, because the receiver reports it by itself.
- A speaker setting (level, distance, crossover, tactile transducer) cannot be taken back
  while another speaker preset or another Dirac slot is active, because each keeps its own
  speaker values; the entry says "Another speaker preset, Dirac slot or distance unit is active
  now" without reading the receiver first. A Dirac slot is not taken back on another speaker
  preset either. A distance is not taken back either once the receiver uses another distance
  unit; the app finds that out when it reads the values for the undo, and the entry then shows
  the same reason until you undo again or close the History window.
- The receiver keeps the Dirac slot, the sound mode, Bass Sync, the upscaler, Video Select and Auto Lip Sync
  separately for each source. They are not taken back while another source is selected; the entry says "Another
  source is selected now". The app treats the curves of the graphic EQ the same way, and as belonging to one
  speaker preset and Dirac slot, because it is not known how the receiver keeps them.
- Zone 2's source is not taken back while zone 2 is off or its state is unknown, because the
  receiver would switch zone 2 on; the entry says "Zone 2 is not on".
- When the last read left a value out, the app does not know what a change replaced, and the
  entry offers no undo.
- An undo that would switch the receiver to standby asks first, like the power button. So does one
  that would start All Zone Stereo or switch HDMI control on.
- All Zone Stereo is not started by an undo while the main zone is off, and the settings that need
  HDMI control are not taken back while it is off; the entry says what has to be on. Zone 2's volume
  limit and power-on volume are not taken back while its volume is fixed, channel levels not while Dirac is on, the
  graphic EQ not while Dirac or MultEQ is on, and Video Select and sound settings not while the receiver does not
  offer them.
- Taking back the removal of a connector also puts back the input mode you had set, which the
  receiver resets to AUTO when the connector returns.
- **Ctrl+Z** does the same for the newest change that is not undone, and goes one change further
  back with each press. It also works with the History, Device info or Dirac details window open.
  It does nothing while you type, while a question, the settings, the library, or a search,
  rename or remove dialog is open, or while the Inputs or speaker setup window is open.
  While one of those two windows is open, the Undo button of a source or speaker entry is off
  and says to close the window first.
- An entry waits while the receiver still has to answer something that can change its value: a
  volume you are dragging, an undo of the same control, or a source, quick select, power or
  speaker preset command on its way. It then says "Waiting for the receiver…" and can be taken
  back once the receiver answered. An undo already under way stops before such a value and asks
  again.
- **Ctrl+Z** also does nothing while your newest change is unanswered, so that it does not take
  back an older one. The dashboard then shows "Waiting for the receiver…"; press it again once
  that is gone. When the newest change cannot be taken back now, a note above the tabs says why;
  older changes can be taken back in the History window.
- Entries without an undo say why: undone already, value from before unknown, or the change
  cannot be taken back (playback, favourites, queue changes, quick select, a running sleep timer,
  factory reset of names or connectors).
- While a receiver is not connected, its entries say "Not connected" instead of offering an undo.

## Notes

- The serial number is known only after the receiver sent it on its own; there is no query for
  it. See [[Identity-and-Discovery]].
- Channel levels appear once the receiver reports them, for example as the answer to a level step;
  there is no safe query for them. While Dirac is on they are greyed, because the receiver then
  ignores a level step; hover to read why. See [[Telnet-Protocol]].
- Zone 2 commands are confirmed after about two seconds, sound modes after about one, a main
  zone source switch after up to 1.2 seconds, a main zone quick select after about two seconds
  and a speaker preset switch after up to two; the app waits for them. A source you choose while
  a quick select is under way is sent once the quick select has settled, and what you change
  for that source meanwhile (sound mode) after it. A volume change waits as well while a
  waiting quick select, or a zone 2 source with its power-on volume, would set that zone's
  volume; mute and the other zone do not wait. Without **Allow loud**, a step up is refused after
  a quick select, switching on or a zone 2 source until the receiver reports that zone's volume
  (at most 3 seconds after it confirmed the command). The Dirac slot can be chosen again once the
  source has changed. Switching the zone off drops a source still waiting and what you set for
  it.
- A quick select clicked right after dragging the volume decides the volume.
- When the receiver does not confirm a switch of the source or the speaker preset, the app asks
  for the value up to three times, which can take about six seconds. If there is still no
  answer, it says that the receiver did not confirm the switch and asks you to check the value
  shown.
- Closing the window can take up to 5 seconds while a receiver does not answer.

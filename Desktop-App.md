# Desktop app

One tab per receiver in `config.toml`, each with a status dot: online, standby, connecting,
synchronising, unreachable. Every configured receiver stays connected in the background, so a
tab switch is instant. A control always shows the receiver's reported value, never the
clicked one: a change is "pending" until the receiver confirms it, and a refused or unconfirmed
change returns to the real value with a short message.

The header holds the receiver tabs, the **Device menu**, **Customise**, **Settings**, **Allow
loud** and the language switch **DE | EN**. The language switch changes the language at once and
is remembered; the first start follows the Windows display language.

While a receiver cannot be reached, its tab shows a grey dot (hover over it for the status), its
last values stay visible but dimmed with the note "Reconnecting…", and nothing is sent until the
connection returns.

## Tabs

Home · Listen · Sound · Signal and picture · Zone 2 (receivers with a second zone) · Device.
Home holds the main zone and the active speakers until you change it (see
[[Home|Desktop-App#home]]). The window opens on Home, or on the tab chosen under **Settings** →
**Open at start**; if the receiver lacks that tab, the first tab opens.

Values that cannot be changed appear as small labelled boxes, not as rows. Controls that do not
apply right now are left out: bass and treble while tone control is off, the Audyssey values
without a calibration (one note instead), sound details the current mode does not offer, and
zone 2's volume, mute, source, quick select and sleep timer while zone 2 is off.

### Listen

- One line with what arrives: input format, sample rate, channel layout, output resolution
  (a sample rate or resolution the receiver reports as "no signal" is left out).
- The main zone card (see [[Zone cards|Desktop-App#zone-cards]]), ending with a zone 2 line:
  its switch and, while zone 2 is on, its source and volume.
- Sound mode and Dirac slot.
- Now playing with the playback controls and **Library…** (see
  [[Now playing and library|Desktop-App#now-playing-and-library]]).
- Side by side in a wide window, stacked in a narrow one.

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
- Dirac slot with the active slot's filter, tone control, bass, treble, subwoofer levels and
  mode, LFE (0 to −10 dB), and the channel levels the receiver has reported (steps of 0.5 dB
  within −12 to +12 dB).
- Shown only: Dynamic EQ, Dynamic Volume, MultEQ, Reference level offset, Cinema EQ, Dynamic
  compression, Loudness management. The receiver does not accept these over the network in the
  tested state (see [[Limits-and-Untested]]). When Audyssey is not calibrated, one note replaces
  them.
- Sound details:
  - a choice: Dialogue Enhancer, Speaker Virtualizer, Restorer, Center Spread (in Dolby Surround
    only), Graphic EQ (only while the receiver offers it: measured with Dirac off; left out
    otherwise) and the IMAX settings;
  - steps: Audio delay (1 ms), Bass Sync, Effect level and Delay time (1 ms);
  - shown only, because the receiver takes no set for them (see [[Limits-and-Untested]]):
    Headphone EQ, Audyssey LFC and Containment amount, Neural:X, Dialog control and the
    Auro-Matic settings.

  A detail the receiver says is not available in the current mode is left out; one it says
  cannot be adjusted now is shown only. This is read again after a change of sound mode, Dirac
  slot, MultEQ or a sound detail.

### Signal and picture

- Input format, sample rate, channel layout, input and output resolution (read again every
  10 seconds while the main zone is on, because the receiver does not report a picture change);
  a value the receiver reports as "no signal" is left out.
- HDMI output, HDMI audio output and upscaler (a choice); video processing and the input mode of
  the current source (Auto, HDMI, digital, analogue, ARC, eARC), shown only.
- The input signal and active speakers grids, in the receiver's own arrangement.

### Zone 2

- The zone 2 card (see [[Zone cards|Desktop-App#zone-cards]]).
- Bass, treble, front left and front right level: 1 dB steps (bass and treble −10 to +10 dB,
  levels −12 to +12 dB). Channels (stereo or mono), high-pass filter, HDMI audio and auto
  standby: a choice. All of these work while zone 2 is off and appear once the receiver has
  reported them.

### Device

- Display brightness, auto standby, Bluetooth transmitter and speaker preset can be changed. The
  speaker preset asks first, because switching loads that preset's whole speaker setup,
  possibly without the Dirac filter.
- Shown only: ECO mode, Bluetooth output, speaker selection, front speakers, AirPlay, Spotify
  Connect, setup lock, menu lock (a service not read yet shows "–").

### Zone cards

The main zone card is on Listen, the zone 2 card on the Zone 2 tab.

- Power, volume (slider and steps; main zone 0.5 dB, zone 2 1 dB), mute, source, quick select
  (as many slots as the receiver names: 4 on the X3800H), sleep timer.
- Volume above 0 dB needs **Allow loud** in the header. It applies until you close the window
  and is never saved.
- Dragging the volume slider sends at most one command per 100 ms and ends on the value where
  you let go.
- The main zone's source list ends with the sources hidden on the receiver.
- Zone 2's source list includes **Follow main zone**; TV is not offered (zone 2 has no TV
  input). The source can only be changed while zone 2 is on, because a source command switches
  zone 2 on.
- With **Show names from the receiver** (see [[Settings|Desktop-App#settings]]), a zone renamed
  on the receiver titles its card, a renamed main zone quick select slot labels its button, and
  hovering over a slot shows its name and source. Factory names keep the app's own labels;
  zone 2's quick select keeps its numbers.

### Now playing and library

- Now playing (on Listen) shows what plays while a HEOS source plays, with the music source by
  name. Below it are the playback controls: previous, play/pause, stop, next (previous and next
  are greyed out for a station), repeat (off, all, one) and shuffle, the position (it moves on
  every second while playing) and the queue, folded, with up to 50 titles.
- **Library…** in the Now playing card works also while another source plays. Its tabs are
  Favourites, History (Stations, Tracks), Playlists and Sources; a list is read when it is shown
  and on **Refresh**. Clicking an entry plays it; while the main zone plays another source, the
  app first asks "Switch to NET and play?". A favourite is removed after a confirmation. **Save
  as favourite** appears while a station plays on NET. When the receiver is not signed in to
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
  or the Audyssey values), a labelled box, a section or a whole tab. Right-click anywhere on it,
  also on its buttons, and choose **Hide**, or press **Customise** in the header. The right-click
  menu also offers **Customise…**. The boxes in the zone 2 line go with that line; sound mode and
  Dirac slot on Listen and on Sound are hidden separately.
- In Customise mode every row, section and tab has a check box (ticked means shown; a section
  with only one row has one check box, unless that row is hidden). Hidden parts appear faint and
  come back when you tick them again, or right-click them and choose **Show**. A click on a
  labelled box hides or shows it. **Done** ends the mode; **Default** → **Reset** shows
  everything again.
- If you hide the tab you are looking at, or everything on it, the window shows another tab and
  remembers that one. While you customise, the tab you are editing stays on screen until
  **Done**, and a tab you pick meanwhile is remembered then. Switching to another receiver ends
  Customise mode.
- What you hide applies to every receiver of the same model (two receivers of one model look
  alike) and is saved in `denon-desktop.state.toml`. **Customise** is available once the receiver
  has reported its model, also while it reconnects. The last visible part cannot be hidden.
- Parts that do not apply right now (see [[Tabs|Desktop-App#tabs]]) stay away in Customise mode
  too.

## Home

- Home is the first tab. At first it holds the main zone and the active speakers. To add more,
  right-click a row, a labelled box or a section and choose **Add to Home**. Home shows each
  part under the name of its section, and the part also stays where it was. A section brings all
  its rows, also rows the receiver adds later.
- On Home, or on a row of a section that is on Home, **Remove from Home** takes it off again.
  When you remove the last part, the Home tab disappears and does not come back by itself.
- Home has no check boxes and no **Hide**; a part hidden at its own place still shows on Home.
- What is on Home applies to every receiver of the same model; **Default** → **Reset** restores
  the original Home together with everything you hid.

## Order

- Right-click a row, a section, a labelled box or a tab and choose **Move up** or **Move down**
  (**Move left** or **Move right** for labelled boxes and tabs). The entry is greyed out at an
  end; outside Customise mode, hidden neighbours are skipped.
- In Customise mode, drag a row or section by the dots beside its check box, or drag a labelled
  box or a tab itself; a line shows where it will land. On Home, parts can be dragged too.
- Rows stay in their section, labelled boxes among the boxes of their section, sections in their
  tab, tabs in the tab bar. Home stays first and has its own order of sections, while the rows of
  a section look the same everywhere.
- The order applies to every receiver of the same model, and **Default** → **Reset** clears it
  together with the rest. A part the receiver adds later appears after its usual neighbour.

### Two columns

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

## Settings

**Settings** in the header opens a dialog with the choices that are remembered between runs;
**Close** closes it.

**General**
- **Show names from the receiver** (on unless you switch it off): names given on the receiver
  title the zone cards and label the quick select buttons (see
  [[Zone cards|Desktop-App#zone-cards]]).
- **Open at start**: the tab the window opens with: **Last used** (the tab shown last), **Home**
  (the default) or one of the other tabs.

**Appearance** (for the whole app)
- **As Windows** (follows the Windows light or dark mode), **Light** or **Dark**.
- **Zoom** from 80 % to 150 % in steps of 10 %; Ctrl + Plus and Ctrl + Minus work too and are
  remembered.
- **Accent colour** for the highlighted tab and selected entries, picked on a colour wheel
  (hue around the circle, paler towards the centre) with a **Brightness** slider, or typed into
  **Hex code** as `#a3a0d8` or `a3a0d8`; an incomplete code gets a red frame and changes nothing.
  The text on it turns black or white, whichever reads better; **Default colour** brings the
  blue back.
- **Density** **Compact**, **Normal** or **Spacious** changes the spacing, not the font size.
- **Default** resets the appearance.

## Device menu

| Entry | Effect |
|---|---|
| Search for receivers… | Search the network while the dashboard keeps running; add new receivers, update moved ones. The search only reads from the receivers, and the tab you were looking at stays selected |
| Device info… | Model, MAC address, serial number, firmware versions, volume limit, volume display |
| Dirac details… | Dirac models: every slot with filter type, gain and delay per channel (read when opened) |
| Speaker setup… | Configuration; level (0.5 dB) and distance (in the receiver's unit) per present speaker; crossover per group (Full Band shown only); tactile transducer level and low-pass. Changeable, also under Dirac with a warning; distances shown only when the Web Control page cannot be read; read again after a reconnect or a speaker preset switch; a receiver that answers no setup query gets a plain hint |
| Rename… | New name for the receiver: not empty, not used by another receiver, not `all` (Enter confirms) |
| Remove | Remove the receiver from the list after a confirmation; removing the last one opens the setup screen |
| Switch whole receiver off | System standby after a confirmation |

## Notes

- The serial number is known only after the receiver sent it on its own; there is no query for
  it. See [[Identity-and-Discovery]].
- Channel levels appear once the receiver reports them, for example as the answer to a level step;
  there is no safe query for them. See [[Telnet-Protocol]].
- Zone 2 commands are confirmed after about two seconds, sound modes after about one, a main
  zone source switch after up to 1.2 seconds, a main zone quick select after about two seconds
  and a speaker preset switch after up to two; the app waits for them.
- Closing the window can take up to 5 seconds while a receiver does not answer.

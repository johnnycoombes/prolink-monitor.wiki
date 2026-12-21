# Desktop App

The sidebar holds **Monitor, Devices, Health, Library, Session, Overlay, Settings, About**. Toggle it with **☰** or `Ctrl+B`.

| Shortcut | Action |
|---|---|
| `+` / `=` / `Ctrl+=` | Zoom in (fewer bars) |
| `-` / `Ctrl+-` | Zoom out |
| `Ctrl+B` | Show or hide the sidebar |
| `Ctrl+R` | Start or stop session recording |
| `Ctrl+O` | Open the overlay URL |

## Monitor

![Monitor](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/monitor.png)

The Monitor shows one row per deck, laid out as decks 1–2 or 3–1–2–4 (`max_decks` 2 or 4). Each row can show:

- artwork, title, artist, and album, genre and label
- MASTER / SYNC / ON AIR
- BPM and tempo %
- elapsed and remaining time
- key and play state
- the overview and the scrolling detail waveform

Toggle elements under **Settings → Deck elements** (`deck_show_*`), and hide empty decks with `show_empty_decks`.

### Waveforms

There are three colour styles, the same ones a CDJ draws:

| Style | Analysis tag | How a column is read |
|---|---|---|
| RGB | `PWV5` | Height in bits 2–6. Colour in bits 13–15 red, 7–9 green, 10–12 blue. |
| 3-band | `PWV7` (detail), `PWV6` (overview) | Three bytes, **low, mid, high** by default. *Mid, high, low* is a setting. Two palettes: *CDJ-3000* (default) and *Beat Link*. |
| Blue | `PWV3` | Height in bits 0–4. Bits 5–7 pick a shade. |

**Auto** follows the colour the player reports at status byte `0xDA`, or else `waveform_style_fallback`. The overview is the detail wave reduced by peak (PWV6 for 3-band), not `PWV4`.

![3-band palettes](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/3band-palettes.png)

| 2 decks, RGB | 4 decks, RGB |
|---|---|
| ![2 decks, RGB](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/desktop-2deck-rgb.png) | ![4 decks, RGB](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/desktop-4deck-rgb.png) |

| 2 decks, Blue | 4 decks, Blue | 4 decks, 3-band |
|---|---|---|
| ![2 decks, Blue](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/desktop-2deck-blue.png) | ![4 decks, Blue](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/desktop-4deck-blue.png) | ![4 decks, 3-band](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/desktop-4deck-3band.png) |

### Zoom

- The bar buttons are 1, 2, 4, 8, 16 and 32 bars (4/4 bars), plus **All**.
- The mouse wheel over a deck's scrolling wave zooms it from 2 to 96 seconds (×1.15 per notch). A double-click resets it.
- The bar buttons and the wheel share one zoom. A button sets bars × 4 beats at the track's BPM, and the wheel adjusts from there. The button lights up while the wheel sits on one of its windows.
- **All** clears per-deck and wheel zoom. Each deck can keep its own zoom.

### Playhead

- **Position:** Auto / Centre / Left. Left is a quarter of the width. Auto follows the player: it uses Centre for a CDJ-3000, and Left for an XDJ-AZ or Opus Quad when the settings byte is missing. CDJ-2000NXS2 and XDJ-XZ stay centred.
- **Smoothing** (`playhead_smoothing`, default Normal):
  - **Direct** snaps to each packet.
  - **Normal** moves at most 15% of one packet's travel when the error is 80 ms or more, and 8% when it's smaller.
  - **Strong** uses 8% and 4%.
  - After a second with no packet, the needle holds. A seek, pause, reverse, loop wrap or track change snaps immediately. A jump past 400 ms counts as a seek.

The window paints at 60 Hz by default (`poll_hz`, clamped 5–60), and the state refreshes at 20 Hz. See [Performance](Performance).

### Cues, phrases, vocals and counters

- **Cues:** hot cues A–H in their colours, memory cues in red when they have no colour, and stored loops as a bar along the top. Hover a wave for a time, and click to pin a cue time.
- **Phrase strip:** rekordbox phrase names under the overview, when **Phrase strip under waveform** is on.
- **Vocal lane:** an optional strip under the phrases. A column counts as vocal when the mid band is above the PWVC threshold and the low and high bands stay under theirs. It's on by default (`show_vocals`).
- **Bar.beat counter:** the position as `Bar <bar>.<beat>` in 4/4 (for example `Bar 33.2 · Chorus`), computed from the beat-grid beat number the player sends.
- **NEXT countdown:** `NEXT: <name> in m:ss` for the next hot cue, memory cue or phrase change after the playhead. A hot cue with no name shows as `CUE A` (and so on), and a memory cue with no name as `MEMORY`. Loop cues are skipped. The text is amber at 10 seconds or less and red at 3 seconds or less. It's on by default (`show_next_cue`).

## Devices

Every player and mixer seen on the link, with its number, name, kind and IP.

![Devices](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/desktop-devices.png)

## Health

Health has everything you need to diagnose a connection:

- **LINK:** mode, player, model (chosen or detected, and its capabilities), all-in-one units, device number, XDJ-AZ mode (*Pro DJ Link*, *4-deck / rekordbox lighting*, or *unknown* for the first 5 s), Observe-only status, and XDJ-XZ mixer tempo and tempo master.
- **Deck position:** per deck, beat and Absolute Position packet counts and rates, and whether the playhead comes from Absolute Position or the beat grid.
- **Link timing** over 30 s: last status, interval, jitter, max gap, late (> 400 ms) and sequence holes.
- **Library source** (live dbserver, NFS cache, or none), with the exact dbserver failure. Also **dbserver reconnects**, OneLibrary status, artwork source, and **ANLZ path** per deck.
- **NFS latency** per mount: RTT, calls and timeouts.
- **What's Now Playing** status.
- **Web server:** listening, clients, threads and last error. **Restart web server** rebinds without dropping the link.
- **Capture:** a 5–60 s listen-only packet recording to a `.plc` file, which you can replay with `python probe.py --replay`.
- **Export XZ probe report:** read-only JSON (also `GET /api/xz-probe`).
- **Warnings:** two network paths, an XDJ-XZ that announced but sent no status in 15 s, and the web port fallback reason.

## Session

**Record session** (`Ctrl+R`) logs on-air tracks with a set clock that pauses when nothing is on air. You can export CSV, JSON or M3U. With `session_autosave` on, all three are written on Stop to `session_autosave_dir` (default `~/.prolink-monitor/sessions`).

## Other pages

- [Library](Library)
- The **Overlay** page builds the OBS overlay URL from the overlay settings, shows a preview, and opens the floating window. See [Web Panel and Overlays](Web-Panel-and-Overlays) and [Floating Now Playing](Floating-Now-Playing).
- [Settings](Settings)

![Overlay settings](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/overlay-settings.png)

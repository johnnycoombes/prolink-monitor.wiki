# Web Panel and Overlays

The built-in web server serves the web panel and the OBS overlay. Phones, tablets and TVs on the same network can open the panel too.

## Web panel

![Web panel](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/web-panel.png)

**Open web panel** (or `python app.py`) serves a browser copy of the Monitor: decks, waveforms, cues, phrases, the vocal lane, the playhead, zoom (wheel and pinch, remembered in the browser) and the countdown. The panel has no settings and no library pill; it follows the desktop display settings. A fullscreen button on the page works only after you click it.

A short clip of the web panel live, about 14 s: [web-panel.mp4](https://github.com/johnnycoombes/prolink-monitor/blob/main/doc/web-panel.mp4).

![Web panel animation](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/web-panel.gif)

Since 1.0.24, the web panel adapts to phones and tablets. Below 900 px wide, deck cards take their own height and the page scrolls. Decks stack one per row on phones and two per row from 600 px, and the layout respects notches and home bars.

### Port

The server tries `port` (default **8777**) first, retrying briefly in case a reconnect still holds it. If it can't bind, it tries **8787**, 8877, 9777, 18777, then any free port. On Windows, a port inside a `netsh … excludedportrange` block is skipped, and the range is named in Health and the log. Settings keep 8777, so the next launch tries it again. Every link the app opens uses the port that actually listened.

```
http://127.0.0.1:8777/                  # this computer
http://<computer-ip>:8777/              # phone/tablet/TV on the same network
http://<computer-ip>:8777/?readonly=1   # hides the Record button (also ?ro=1)
```

Replace 8777 with 8787 (or whatever Health shows) when the fallback was used. Access from the network needs `http_bind` = `0.0.0.0` and the firewall allowing the app. Panel query parameters are `readonly=1`/`ro=1`. `vocals=0` and `next=0` only affect the offline `mock=1` demo.

## OBS overlay

With the web server running, add a **Browser source** pointing at `http://127.0.0.1:<port>/overlay`, and size it to your canvas (for example 1920×1080). The background is transparent. The **Overlay** page in the desktop app builds the URL from your settings and shows a preview.

![Overlay settings](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/overlay-settings.png)

### Layouts

| `layout` | What it shows |
|---|---|
| `nowplaying` (default) | One deck (the audience track when `mix` is on), in a `style` |
| `dual` | Several decks across the window (`decks`, default 2). Doesn't follow the audience pick. |
| `minimal` | Compact now-playing line |
| `setlist` | Now playing plus a scrolling history (12 entries) |

### Now Playing styles

| `style` | Look | `pos` |
|---|---|---|
| `card` (default) | Tall card, large cover, overview wave, time | `tl`, `tr`, `bl` (default), `br` (`left`/`right` are aliases for `bl`/`br`) |
| `panel` | Full-width strip, larger cover, overview and scrolling detail wave, spectrum visualiser, elapsed and remaining time | `bottom` (default), `top` |
| `bar` | The same strip with a small cover. The spectrum follows the same switch. | `bottom` (default), `top` |

| Card | Panel | Bar |
|---|---|---|
| ![Overlay card](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/overlay-card.png) | ![Overlay panel](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/overlay-panel.png) | ![Overlay bar](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/overlay-bar.png) |

![All decks overlay](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/overlay-all-decks.png)

### URL parameters

All parameters are read in `web/overlay.html`. Anything not listed is ignored.

| Param | Values | Default | Effect |
|---|---|---|---|
| `layout` | `nowplaying`, `dual`, `minimal`, `setlist` | `nowplaying` | Layout |
| `style` | `card`, `panel`, `bar` | `card` | Now-playing style |
| `pos` | card: `tl` `tr` `bl` `br`; strips: `bottom` `top` | `bl` / `bottom` | Position of that style |
| `corner` | `bl`, `br`, `tl`, `tr`, `center` | `bl` | Position for the other layouts |
| `decks` | `1`–`4` | `1` (`2` for dual) | Max decks |
| `playing` | `0` | on | `0` also shows decks without a playing track |
| `mix` | `0` | on | `0` disables the SmartTiming audience pick |
| `wave` | `auto`, `rgb`, `3band`, `blue` | `rgb` | Waveform colour. `auto` follows the player. |
| `wavefb` | `rgb`, `3band`, `blue` | `rgb` | What `wave=auto` draws when the player doesn't say |
| `palette` | `cdj3000`, `beatlink` | `cdj3000` | 3-band colours |
| `zoom` | seconds | desktop bar zoom | Fixed scrolling-wave window |
| `spectrum` | `1`, `0` | on | Visualiser on panel and bar. `1`/`0` lock it regardless of the desktop switch. |
| `barbeat` | `0` | on | Hide the `Bar 33.2` counter |
| `tags` | `0` | on | Hide MASTER / SYNC / ON AIR |
| `bpm` | `0` | on | Hide BPM |
| `next` | `0` | on | Hide the MixStatus "about to take over" lower third |
| `scale` or `font` | `0.5`–`2.5` | `1` | Size |
| `accent` | 6-digit hex, with or without `#` | — | Accent colour (deck 1 colour too) |
| `preview` | `1` | off | Dark background (local preview) |
| `embed` | `1` | off | Tighter frame |
| `float` | `1` | off | Floating-window mode |
| `mock` | `1` | off | Offline demo data, no server needed |
| `v` | any | — | Cache-buster added by the app |

There's no `band` parameter: 3-band is `wave=3band`. Overlays use the **lite** event stream (`/api/events?lite=1`) automatically. See [HTTP and SSE API](HTTP-and-SSE-API).

With `mix` on, the single-deck layouts (now playing, minimal and setlist) follow the audience track: playing and on air for 128 beats, with short drop-outs ignored. This is SmartTiming, from prolink-connect. The cue countdown follows the desktop **Next cue countdown** setting.

Examples:

```
http://127.0.0.1:8777/overlay?layout=nowplaying&style=panel&pos=bottom
http://127.0.0.1:8777/overlay?layout=nowplaying&style=bar&pos=top&spectrum=0
http://127.0.0.1:8777/overlay?layout=nowplaying&style=card&pos=br&wave=3band
http://127.0.0.1:8777/overlay?layout=dual&corner=tl&decks=4&playing=0
http://127.0.0.1:8777/overlay?layout=setlist&corner=bl&scale=1.25&accent=ff6b61
```

### Spectrum visualiser

Pro DJ Link carries no audio, so the bars follow the analysed low/mid/high wave at the playhead and decay while paused. **Bar visualiser: use system audio** (`overlay_spectrum_audio`) switches the input to WASAPI loopback, which needs the optional `soundcard` package. That checkbox picks the input; it isn't the on/off switch.

### Card corners

| Top left | Top right |
|---|---|
| ![Card top left](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/docs/screenshots/parity-card-tl.png) | ![Card top right](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/docs/screenshots/parity-card-tr.png) |

| Bottom left | Bottom right |
|---|---|
| ![Card bottom left](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/docs/screenshots/parity-card-bl.png) | ![Card bottom right](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/docs/screenshots/parity-card-br.png) |

See also [Floating Now Playing](Floating-Now-Playing).

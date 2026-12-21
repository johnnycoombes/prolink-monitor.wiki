# HTTP and SSE API

The built-in server (`app.py` `Handler`) answers **GET only**; other methods get the standard 501. The base URL is `http://<host>:<port>`, where the port is the one that actually bound: 8777 by default, otherwise 8787, 8877, 9777, 18777, or a free port (Health shows it). By default it listens on `0.0.0.0`. `http_bind = 127.0.0.1` (or `--http-host 127.0.0.1`) keeps it local.

**There's no authentication, so keep it on a trusted network.** All endpoints are read-only towards the players. The session endpoints only change the app's own in-memory recorder, but they're GET requests that change state, so don't expose the server to untrusted networks.

Response shapes and examples are in [docs/api.md](https://github.com/johnnycoombes/prolink-monitor/blob/main/docs/api.md).

## Routes

| Route | Returns |
|---|---|
| `/`, `/index.html` | Web panel. `readonly=1` or `ro=1` hides Record. |
| `/overlay`, `/overlay.html` | OBS overlay. See [Web Panel and Overlays](Web-Panel-and-Overlays) for the query parameters. |
| `/<file>` | Static files from `web/`. Paths outside `web/` are 404. |
| `/api/state` | Full state snapshot, built from cache only |
| `/api/events` | Server-Sent Events. `lite=1` gives the overlay subset. |
| `/api/track/<id>` | Track metadata, beat grid, cues, phrases, vocals. Optional `deck` and `key`. |
| `/api/waveform/<id>` | Binary waveforms. Optional `deck` and `key`. |
| `/api/artwork/<id>` | JPEG artwork. `deck`, `key`, `size=large\|small`. |
| `/api/setlist` | SmartTiming now playing and setlist |
| `/api/session`, `/start`, `/stop`, `/clear` | Session recorder state, start, stop (list kept), clear |
| `/api/session/export?fmt=csv\|json\|m3u` | Download `session.csv`, `session.json` (default) or `session.m3u` |
| `/api/library/tracks` | Track search |
| `/api/library/playlists` | Playlist tree and history |
| `/api/library/playlist/<id>` | Tracks in a playlist (`host`, `limit`, default 200) |
| `/api/library/loaded` | Tracks on decks |
| `/api/library/diagnostics` | Download `library-diagnostics.json`: live dbserver tree vs USB copy |
| `/api/xz-probe` | Download `xz-probe-report.json`: read-only XZ probe report |

## State and events

- **`/api/state`** returns the full snapshot: decks (number, name, firmware, track, slot, play state, BPM, pitch, position, beat and bar, loop, master/sync/on air, title, artist, key), display settings, devices, mode, model, library and NFS diagnostics, mix and audience deck, What's Now Playing, setlist and session.
- **`/api/events`** (`text/event-stream`) sends each event as a single `data:` line of JSON:
  - **State frames** (`"paint": false`), about 15 per second, have the same shape as `/api/state`, or the lite subset with `lite=1`.
  - **Paint frames** (`"paint": true`), about 30 per second in between, carry `t`, `decks`, `audience_deck`, a `display` subset and `spectrum`.
  - Identical frames are skipped, but something is re-sent at least once a second. A `: ping` comment goes out about once a second.
  - At most 12 concurrent streams; more get HTTP 503.

```js
const es = new EventSource('/api/events?lite=1');
es.onmessage = e => { const s = JSON.parse(e.data); if (!s.paint) render(s); else movePlayheads(s); };
```

## Track, waveform and artwork

- **`/api/track/<id>`:** `deck` selects the medium when ids collide across players or slots. `key` is the expected `track_key`, and the server returns 404 if the cached entry has a different key. It returns 404 `{"error": "no_analysis"}` when nothing is known. The response includes metadata, `beats`, `cues` (with colour, text, hot cue number and loop end), `phrases`, `vocals`, and the detail and overview column counts.
- **`/api/waveform/<id>`:** `application/octet-stream`. The body is six blocks back to back, each with a 24-byte little-endian header:

| # | Magic | Contents |
|---|---|---|
| 1 | `PLWF` | RGB detail |
| 2 | `PLWF` | RGB overview (1600 columns) |
| 3 | `PLWB` | 3-band detail |
| 4 | `PLWB` | 3-band overview |
| 5 | `PLBC` | Blue detail |
| 6 | `PLBC` | Blue overview |

  `web/wavepack.js` is the reference decoder. 404 `{"error": "no_waveform"}` when there's no waveform.
- **`/api/artwork/<id>`:** `image/jpeg`, 404 `{"error": "no_artwork"}` when there's no artwork.

## Caching

Waveforms requested with `key` are served with `private, max-age=60` and an ETag. Artwork requested with `key` is `private, no-cache` with an ETag, because the art may upgrade to hi-res. Without `key`, and for the JSON API, responses are `no-store`. A matching `If-None-Match` returns 304.

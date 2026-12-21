# Architecture

How prolink-monitor is put together, for contributors. Full detail is in [docs/architecture.md](https://github.com/johnnycoombes/prolink-monitor/blob/main/docs/architecture.md).

**Invariant: read-only.** Nothing in the tree writes to a player, a USB stick, `export.pdb`, `exportLibrary.db` or `master.db`. Traffic towards players is limited to keep-alives (virtual device mode), dbserver *queries*, and NFS `MOUNT`/`LOOKUP`/`READ`/`GETATTR`. Model profiles can only switch requests *off*.

## Entry points

| File | Role |
|---|---|
| `desktop.py`, `gui/__main__.py`, `gui/app.py` | Desktop app (PySide6): single-instance check, update check, main window |
| `app.py` | `Monitor` (state, caches, library glue), HTTP `Handler`, port fallback (`open_http_server`), CLI |
| `monitor.py` | Console monitor |
| `probe.py` | Status-byte probe and `.plc` capture replay |

## Module map

- **`prolink/` (engine, no Qt):**
  - `proto.py`: packet constants and parsers
  - `link.py`: `SocketSource`, `ObserveSource`, `SnifferSource`, `Deck`, `ProLink`
  - `allinone.py`: all-in-one units, device-number choice, slot labels
  - `models.py`: model profiles
  - `link_timing.py`, `capture.py`, `playhead_smooth.py`
  - `nfs.py`, `library.py`, `pdb.py`, `onelibrary.py`
  - `anlz.py`, `anlz_resolve.py`
  - `remotedb.py`, `remotedb_client.py`, `db_recovery.py`, `library_tree.py`
  - artwork modules, `track_key.py`, `lru.py`
  - `mixstatus.py`, `audience_deck.py`, `session.py`
  - `web_server.py`: `PanelServer` and SSE
  - `wnp.py`, `loopback_audio.py`, and process plumbing
- **`gui/` (desktop shell):** `backend.py` (owns the `Monitor`, the HTTP server thread, the 20 Hz state timer and the paint timer), `main_window.py`, `pages.py`, `widgets.py`, `floating_now.py`, `overlay_now.py`, `overlay_url.py`, `settings.py`, `theme.py`, `icons.py`, `i18n.py`.
- **`web/` (browser clients):** `index.html` (web panel, full event stream), `overlay.html` (OBS overlay and floating window, lite event stream), `playhead.js`, `wavepack.js`, `spectrum.js`, and `wavepalette.json` (injected into the HTML so Qt and web share one palette).
- **`updater/`, `packaging/`, `scripts/`:** signed updates (tufup), the PyInstaller spec and bundle check, the TUF `root.json`, and screenshot and benchmark scripts.

## Threads

| Thread (name) | Work |
|---|---|
| Qt main | UI, 20 Hz state tick (cache-only reads), paint timer (`poll_hz`) |
| `prolink-link` ×3 | `recvfrom` on UDP 50000/50001/50002 |
| `prolink-announce` | Listen 3 s, pick a number, keep-alive every 1.5 s, move on conflict |
| `prolink-sniffer` | Reads tshark output |
| `prolink-track` | One per track change: resolve medium, ANLZ, metadata |
| `prolink-preload`, `prolink-dbserver` | Library preload; dbserver probing per host |
| `prolink-warm-*` (pool of 2) | Cache misses from the UI tick |
| `prolink-http`, `prolink-http-accept`, request threads | HTTP: at most 32 request threads and 12 SSE clients |
| `prolink-instance`, `prolink-instance-cmd` | Second-launch commands on 127.0.0.1:47331 |
| `wnp-remote`, `wnp-test` | What's Now Playing sends |
| `spectrum-loopback` | System-audio bins |

## Data flow

1. **Join.** `SocketSource` binds 50000–50002, listens for 3 s, picks a free device number, and broadcasts a keep-alive every 1.5 s. `ObserveSource` binds but never announces.
2. **Status.** `ProLink._on_packet` parses each datagram. Keep-alives fill the device list and the two-path detector. Beat and Absolute Position packets update the `Deck`. Status packets update the deck and link timing, and fire `on_track_change` when the track id changes.
3. **Metadata.** On a track change, the `Monitor` resolves the host and medium, asks dbserver for metadata when the profile allows, mounts NFS, reads `export.pdb` (and `exportLibrary.db` when it has the same id), chooses the ANLZ path, reads `.DAT`/`.EXT`/`.2EX`, and builds the waveform and metadata. If NFS gives nothing, it reads PWV5, PWV3, PWV7 and PQTZ over dbserver. Missing waveforms and grids are retried after 3, 8 and 20 s.
4. **Caches.** Waveforms and metadata use `BoundedLRU(50)` each. Artwork is 48 entries / 24 MB. Keys are `track_key` (device + export + PDB fingerprint + slot + id). Tracks on a deck are pinned.
5. **Output.** `Monitor.state()` builds a full snapshot from cache only, with no I/O, and `paint_state()` is the small per-frame subset. The desktop UI and the SSE streams share the most recent snapshot.

## Event stream

`/api/events` is Server-Sent Events. `serve_sse` loops at 30 Hz and sends a **state** frame every second tick (15 Hz), with **paint** frames in between.

| Frame | `paint` | Contents |
|---|---|---|
| Full state | `false` | Everything in `/api/state` |
| Lite state (`?lite=1`) | `false` | Only `t, paint, decks, display, spectrum, audience_deck, now_playing, pending, setlist, mix` |
| Paint | `true` | `t`, `decks` (position, speed, loop, flags), `audience_deck`, a `display` subset, and `spectrum` when loopback is used |

One encoded frame per kind per tick is shared by every client. Unchanged frames are skipped but re-sent at least every 1 s, and paint frames are always sent while any deck plays. A 13th concurrent stream gets 503.

## Playhead smoothing

The same rules apply in `prolink/playhead_smooth.py` (desktop) and `web/playhead.js` (web):

| Mode | Large error (≥ 80 ms) | Small error |
|---|---|---|
| `direct` | snap | snap |
| `normal` | ≤ 15 % of one packet's travel | ≤ 8 % |
| `strong` | ≤ 8 % | ≤ 4 % |

After 1 s without a packet, the needle holds. Seeks (a jump > 400 ms), pauses, reverses, loop wraps and track changes snap. In a loop, the position is folded into `[loop_start, loop_end]`. Absolute Position packets, when present, replace the beat-grid estimate.

## HTTP caching, web server and updates

- HTML, JS and JSON files in `web/` are served with `no-cache` and an ETag, and gzipped if over 1 KB. Waveforms and artwork requested with a `key` get an ETag, and everything else in the JSON API is `no-store`.
- `open_http_server` binds the requested port, then 8787, 8877, 9777, 18777, then any free port. On Windows it skips ports in the `netsh` excluded ranges. `PanelServer` closes the listen socket and every client socket on shutdown, so the same port can be rebound.
- The update system uses tufup and trusts only the bundled `root.json`. See [Building and Releasing](Building-and-Releasing).

# Settings

![Settings](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/desktop-settings.png)

The Settings page has these sections: **Connection, Display, Deck elements, Overlay, Session, What's Now Playing, Behaviour, Desktop**. Settings are saved to `settings.json`.

**Connect** and **Save & reconnect** stop the link and start it again, which also closes and reopens the web server on the same port. Changing the network interface does the same. A dbserver retry doesn't, and a player disappearing doesn't restart the web server by itself. **Health → Restart web server** rebinds the panel without dropping the link.

## Keys and defaults

| Key | Default | Meaning |
|---|---|---|
| `mode` | `auto` | `auto`, `vcdj`, `sniffer`, `observe` |
| `device_model` | `auto` | A key from the model table |
| `host` | empty | Player IP. Empty = auto-detect. |
| `number` | `5` | Device number. 0 = Auto. |
| `name` | `monitor` | Name announced on the link |
| `port` | `8777` | Web server port (tried first) |
| `http_bind` | `0.0.0.0` | `127.0.0.1` keeps the panel on this computer ("Allow phones on the same Wi-Fi" off) |
| `iface`, `tshark`, `cache` | empty | Capture interface, tshark path, cache folder |
| `local_music_root` | empty | Local mirror of the USB used for embedded covers |
| `hires_art_from_file` / `hires_art_max_mb` | on / `16` | Read the cover embedded in the audio file over NFS, capped (1–64 MB) |
| `max_decks` | `4` | 2 or 4 |
| `zoom_bars` / `zoom_bars_by_deck` | `4` / `{}` | Bars in the detail wave |
| `wave_zoom_seconds_by_deck` | `{}` | Wheel zoom per deck, 2–96 s. Cleared when a bar button is pressed. |
| `waveform_style` / `waveform_style_fallback` | `rgb` / `rgb` | `auto`, `rgb`, `3band`, `blue` |
| `waveform_palette` | `cdj3000` | or `beatlink` |
| `pwv7_order` / `pwv6_order` | `low_mid_high` | or `mid_high_low` |
| `show_phrases` / `show_vocals` / `show_next_cue` | on | Strips and countdown |
| `playhead_position` | `auto` | `auto`, `centre`, `left` |
| `playhead_smoothing` | `normal` | `direct`, `normal`, `strong` |
| `poll_hz` | `60` | Desktop paint rate |
| `show_empty_decks`, `deck_show_*` | on | Monitor layout |
| `overlay_layout` | `nowplaying` | `nowplaying`, `dual`, `minimal`, `setlist` |
| `overlay_now_style` / `overlay_now_pos` | `card` / `bl` | Style and position |
| `overlay_corner`, `overlay_decks` | `bl`, `1` | Other layouts |
| `overlay_waveform_style` | `rgb` | Overlay wave colour |
| `overlay_scale`, `overlay_accent` | `1`, empty | Size and accent |
| `overlay_show_tags` / `overlay_show_bpm` / `overlay_show_next` / `overlay_show_spectrum` | on | Overlay elements |
| `overlay_spectrum_audio` | off | Drive the visualiser from system audio (needs `soundcard`) |
| `overlay_playing_only`, `overlay_mix` | on | Overlay deck selection |
| `floating_now_topmost` / `floating_now_transparent` | on | Floating window |
| `session_autosave` / `session_autosave_dir` | off / empty | Session export on Stop |
| `wnp_enabled` / `wnp_host` / `wnp_port` / `wnp_secret` | off / `localhost` / `8899` / empty | What's Now Playing |
| `auto_connect`, `start_web_server` | on | Behaviour |
| `minimize_to_tray`, `close_to_tray`, `check_for_updates` | on | Desktop |

## Files and folders

| What | Windows / Linux | macOS |
|---|---|---|
| Settings, log, sessions, captures | `~/.prolink-monitor/` (`settings.json`, `prolink-monitor.log`, `sessions/`, `captures/`) | `~/Library/Application Support/Prolink Listener/` |
| Library cache | `~/.prolink-cache/` | `~/Library/Caches/Prolink Listener/` |

- `PROLINK_CONFIG_DIR` overrides the settings folder.
- The log rotates at about 1 MB and keeps three backups.
- `PROLINK_NFS_READ_SIZE` (2048–8192, default 4096) tunes the NFS read size.
- The first launch doesn't copy or reset the settings or cache folders, and updates leave them untouched.

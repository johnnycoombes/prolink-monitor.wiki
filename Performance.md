# Performance

From [doc/PERFORMANCE.md](https://github.com/johnnycoombes/prolink-monitor/blob/main/doc/PERFORMANCE.md): how Prolink Listener stays smooth, what still costs CPU, and when a native (C++ / pybind11) path is worth it.

## Rates

| Path | Rate | Notes |
|---|---|---|
| Absolute Position packets | ~33 Hz | Playhead source of truth |
| Desktop paint timer | up to 60 Hz | Playhead and waveform scroll only |
| Desktop state poll | 20 Hz | Metadata, library, devices |
| Web SSE | see note | Split in `Handler._events` |
| Web `requestAnimationFrame` | display refresh | Interpolates between SSE frames |

*Note:* PERFORMANCE.md lists the web SSE rate as "60 Hz paint + ~15 Hz full state". The architecture and API docs describe paint frames at about 30 Hz with state frames at about 15 Hz.

Waveform detail strips are **scroll-cached**: only the newly exposed edge is peak-picked. The overview and detail use recycled offscreen surfaces, so a playing deck doesn't allocate every frame.

## Hot paths

1. **Peak-pick paint:** every scrolled pixel scans track columns and may draw 3-band fills (`gui/widgets.py`, `web/index.html`).
2. **Full `Monitor.state()`:** JSON of decks, mix and session, about 15 Hz over SSE.
3. **Track load:** the NFS fetch of ANLZ, plus pure-Python `waveform_levels` / `downsample`. This is a burst on load, then cached.
4. **Sniffer mode:** hex-decoding of every UDP payload from tshark text.

Library PDB totals are cached until the media set or fingerprint changes. `state()` never loads metadata, so NFS stays off the hot path.

## Already done

- SSE split into `paint_state()` and the full `state()` at about 15 Hz
- No NFS inside `state()` enrichment
- Cached library counts
- Recycled scroll buffers (Qt and web)
- Skipping Qt `update()` when the playhead hasn't moved about 4 ms and the play state is unchanged

## Further work suggested

- Draw web detail cues live (like Monitor), so the scroll edge paint skips cue loops.
- A binary sniffer or pcap-ng path instead of hex fields.
- Optionally lower the default `poll_hz` to 30 on constrained laptops.

For a native module, PERFORMANCE.md suggests extracting `waveform_levels` / `downsample` and the peak-pick column painter into a small pybind11 or Cython extension, with a pure-Python fallback. It advises against a full C++ / Qt rewrite unless product goals demand it.

## How to profile

```bash
# Desktop paint + state
python -m cProfile -o /tmp/pl.prof desktop.py
# Or sample with py-spy while decks are playing
py-spy record -o /tmp/pl.svg -- python desktop.py
```

Watch `Handler._events`, `Monitor.state`, `WaveformView._draw_detail_range` and `anlz.waveform_levels`.

# Testing

The tests are in `tests/` and run with `pytest`. The architecture notes count 58 files and about 550 tests.

```bash
pip install -r requirements.txt pytest "tufup>=0.10,<0.11" packaging
python -m pytest -q
```

For headless runs, set `QT_QPA_PLATFORM=offscreen`.

The tests are offline. They use packet bytes, ANLZ fixtures (`tests/fixtures/anlz`), fake monitors and Qt offscreen. They cover:

- protocol parsing and per-model behaviour (`test_xz_*`, `test_az_anlz`, `test_blt_findings`, `test_source_slots`)
- playhead and loops
- waveform decoding and zoom
- library and dbserver
- artwork
- SSE and web performance (`test_web_perf_1021`, `test_web_reconnect`)
- Health layout
- the floating window
- updates, What's Now Playing and sessions

`conftest.py` stops pytest collecting imported helpers, and exits before Qt's atexit handler on CI.

## CI

The **Tests** workflow runs on pull requests and pushes to `main`, on Ubuntu, Windows and macOS (Apple Silicon), with Python 3.12 and 3.14. On Linux it installs the Qt libraries needed for offscreen tests. If pytest crashes with a Qt WebEngine crash exit code, CI retries it up to 3 times. A real assertion failure (exit 1) isn't retried.

The release builds also check that the frozen Windows and macOS apps can open OneLibrary. See [Building and Releasing](Building-and-Releasing).

# Getting Started

The computer and the player need to be on the same network.

## Download

Download from the [Releases](https://github.com/johnnycoombes/prolink-monitor/releases) page, and pick a versioned release. Ignore the release named `updates`: it holds signed metadata for the in-app updater, not an installer.

| Platform | File | Notes |
|---|---|---|
| Windows 10/11 (64-bit) | `ProlinkListener-<version>-win64.zip` | Folder build. Updates itself. |
| macOS, Apple Silicon | `ProlinkListener-<version>-macos-arm64.dmg` (or `.zip`) | Not signed or notarised. Doesn't update itself. |
| macOS, Intel | `ProlinkListener-<version>-macos-x86_64.dmg` (or `.zip`) | Same as arm64. Tested less, so treat it as best effort. |

### Windows

You don't need Python for this.

1. Download `ProlinkListener-<version>-win64.zip`.
2. Extract the zip to a folder you'll keep, for example `C:\Users\<you>\Prolink Listener`. Don't run it from inside the zip.
3. Run `ProlinkListener.exe`.
4. If Windows Firewall asks, allow **private networks**. Phones and the TV or tablet panel need that.

The zip bundles `pyrekordbox` and `sqlcipher3`, so OneLibrary (`exportLibrary.db`) opens without extra installs. Npcap is only needed for Passive capture.

### macOS (12 or later)

1. Download the dmg for your Mac.
2. Open the dmg and drag **ProlinkListener** into **Applications**.
3. The app isn't signed or notarised, so Gatekeeper blocks the first launch. Either:
   - in Finder, right-click ProlinkListener → **Open**, then **Open** again (on macOS 15 and later, try once, then **System Settings → Privacy & Security → Open Anyway**); or
   - remove the quarantine flag once:
     ```bash
     xattr -dr com.apple.quarantine /Applications/ProlinkListener.app
     ```
4. When macOS asks whether Prolink Listener may **find devices on your local network**, choose **Allow**. Without it, no player shows up. If the macOS firewall is on, allow incoming connections too, so phones can open the web panel.

## Run from source

Python 3.10 or newer. CI uses 3.12 and 3.14, and the Windows package is built with 3.14.

```bash
pip install -r requirements.txt              # PySide6, PySide6-Addons, Pillow, mutagen
python desktop.py                            # or: python -m gui
```

Optional extras:

```bash
pip install "tufup>=0.10,<0.11"              # the update check
pip install -r requirements-onelibrary.txt   # OneLibrary / exportLibrary.db (pyrekordbox from GitHub)
pip install soundcard                        # overlay bar visualiser from system audio
```

Other entry points:

| Command | What it runs |
|---|---|
| `python app.py` | Web panel and HTTP API only, with no desktop window |
| `python monitor.py` | Console monitor |
| `python probe.py` | Prints status bytes that change (`--all` keeps noisy fields) |
| `python probe.py --replay file.plc` | Replays a Health capture. Sends nothing. |

`app.py` flags: `--host`, `--mode auto|vcdj|sniffer|observe`, `--port` (8777), `--http-host` (`0.0.0.0`), `--number` (5; `0` = automatic), `--model` (a model-profile key, default `auto`), `--name` (`monitor`), `--tshark`, `--iface`, `--cache`, `--no-open`.

## First run

1. Connect the computer to the same network as the players, then start the app.
2. **Connect** runs automatically (`auto_connect`, on by default). The app listens for about 3 s, notes every device number in use, then announces itself as device **5** (or the next free number).
3. Load a track. The title, waveform, cues and artwork appear on **Monitor** within a second or two. The first NFS read of a large `export.pdb` can take longer.
4. If nothing shows, open **Health**. It says which packets arrive and why the library is or isn't available.

### One copy at a time

Only one copy runs at a time. A second launch asks the first one (on `127.0.0.1:47331`) to come forward, including when it was hidden to the tray. Extra flags on the second launch:

| Flag | What the running copy does |
|---|---|
| (none) | Show the window |
| `--open-panel` or `--open-web` | Show the window and open the web panel |
| `--open-overlay` | Show the window and open the overlay |

While connected, closing or minimising the window hides it to the tray (`close_to_tray`, `minimize_to_tray`, both on by default). Quit from the tray menu or **File → Exit**.

## Connecting

### Network path

| Path | Recommended for | Notes |
|---|---|---|
| **Ethernet to the LINK/LAN port**, or a switch shared with the players | Everything (XDJ-AZ, XDJ-XZ, CDJs) | Use **Virtual device** mode. |
| **USB-B cable** (the unit's built-in USB network adapter) | XDJ-XZ only, when no LINK port is free | **Experimental and unreliable**, because this hardware family's USB adapter drops out. Use **Observe only**. |

Don't connect both at once. A unit reachable over two paths delivers every packet twice, and Health warns *seen on more than one network path*. Disable the USB network adapter in that case.

### Modes (Settings → Connection → Mode)

| Mode | Key | What it does | Needs |
|---|---|---|---|
| Auto | `auto` | Virtual device if UDP 50002 is free, otherwise Passive capture | — |
| Virtual device | `vcdj` | Binds UDP 50000–50002, announces a device number, receives status by unicast, and opens dbserver sessions | rekordbox closed |
| Passive capture | `sniffer` | Reads packets with `tshark` without binding the ports | Npcap or tshark, and another program (rekordbox) already linked |
| Observe only (USB link, experimental) | `observe` | Binds UDP 50000–50002 but **never announces** and never opens dbserver. Tracks come from NFS only. It picks the USB or link-local adapter when no host is set, and falls back to tshark if the ports are taken. | XDJ-XZ USB-B |

### Device model and device number

- **Device model:** *Auto-detect* (default) picks a profile from the names devices announce. You can also fix it to one model. A profile only **skips** requests a model can't answer; it never sends anything extra. See [Supported Hardware](Supported-Hardware).
- **Device number:** `number` defaults to **5** (range 0–15), and **0 = Auto**. A number another device announces, or claims in a final-stage claim, is never used. The Auto order is 5, 6, 4, 3, 7, 8, 13, 14, 15, or 3, 4 first when an XDJ-XZ is seen. Numbers 9–12, 17, 25 and 33–47 are never taken automatically.

## Updates

| Build | Behaviour |
|---|---|
| Windows zip | A couple of seconds after start, it checks for a newer **signed** release ([tufup](https://github.com/dennisvang/tufup)). **Yes** downloads it, replaces the app files and restarts. Settings and cache are untouched. |
| macOS | Same check. **Yes** opens the Releases page, and you replace the app manually. |
| Source checkout | Same check. **Yes** opens the Releases page, and it never overwrites the checkout. |

Only updates signed for the `root.json` inside the app are accepted. Turn the check off with **Settings → Desktop → Check for updates when the app starts**. Problems are logged to `update.log` in the settings folder.

See [Settings](Settings) for where settings, logs and the cache are kept.

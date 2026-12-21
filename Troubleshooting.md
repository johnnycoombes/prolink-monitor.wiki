# Troubleshooting

**Firewall.** Allow inbound UDP **50000–50002** (Pro DJ Link) and TCP on the web port. NFS uses UDP **111** (portmapper) plus the mount and NFS ports the player returns. dbserver uses TCP **12523** for port discovery, then the port the player returns. The last two are outbound from this computer. On Windows, accept the private-network prompt. On macOS, allow Local Network access.

**"could not open UDP port 50000".** rekordbox (or another Pro DJ Link app) holds 50000–50002 exclusively. Close it, or use Passive capture with Npcap/tshark. Point Settings at `tshark` if it isn't on `PATH`. Passive mode goes quiet when nothing else is linked to the player. On macOS, Passive capture needs Wireshark's `tshark` and its ChmodBPF helper.

**`PermissionError: [WinError 10013]` on the web port.** Hyper-V, WSL or another reservation often owns it. Check with `netsh interface ipv4 show excludedportrange protocol=tcp`. If 8777 is inside an excluded range, it's excluded, not merely busy, and won't show up in `netstat`. Health and the log name that range, and the app binds the next fallback outside it. To choose a port, use `python app.py --port 18777` or set **Web server port** in Settings.

**No decks.** The player must be on and on the same subnet, and the device number must be free. In Passive mode, another program must be linked. Several virtual adapters (Hyper-V, VMware) can make auto-detect pick the wrong interface, so set **Player address** (`--host`). For "could not find interface", pass `--iface` with a number from `tshark -D`.

**Two network paths.** If Health warns *seen on more than one network path*, disable the USB network adapter or unplug one path.

**XDJ-XZ: keep-alives but no status.** Health warns after 15 s. Use the LINK port with Virtual device, and check for a number clash or a second path.

**Title but no waveform.** The stick must be inserted and carry rekordbox analysis (`PIONEER/USBANLZ/...`). Health → ANLZ path shows what was resolved. NFS must be reachable, so check NFS latency and timeouts on Health. As a last resort, the app reads the main ANLZ tags over dbserver.

**Library empty or "dbserver" errors.** Health's library line names the failure: port discovery (TCP 12523), client number, or rejected setup. The same text is in the log. The NFS copy is used meanwhile. A `pyrekordbox.db6` deprecation warning isn't an error.

**Web panel not reachable.** Check Health → Web server for the port that listened (8787 if 8777 failed). Use **Restart web server** after a reconnect instead of starting a second copy.

**The web panel doesn't load after a reconnect.** This was fixed in 1.0.1. If a page is still stuck, open **Health** and press **Restart web server**, or Connect again.

**Two copies.** A second double-click should bring the first window forward, including from the tray. If you still see two `ProlinkListener.exe` processes, quit both from the tray (or Task Manager) and start once. The instance port is `127.0.0.1:47331`, which isn't the web panel.

**Waveforms look wrong in 3-band (kicks not blue).** Try **Settings → Display → 3-Band byte order** = *Mid, high, low*.

**macOS blocks the first launch.** The app isn't signed or notarised. See [Getting Started](Getting-Started).

**Sending a report.** Health → **Capture** (a `.plc` file), **Export XZ probe report**, and Library → **Diagnostics** are all read-only JSON or packet files you can attach to an issue.

## FAQ

- **Does it change anything on my player or USB?** No. It's read-only by design: no database writes, no library edits, no remote control.
- **Can I run it alongside rekordbox?** Yes, in Passive capture mode (Npcap/tshark). Or close rekordbox to use Virtual device mode.
- **Why device number 5?** It's outside the decks of a typical 4-deck setup and the XDJ-AZ's 1–4/33. Auto picks a free number if 5 is taken.
- **Does it need internet?** No, except for the update check.
- **Is there audio?** No. Pro DJ Link carries no audio. The overlay visualiser is driven by the analysis, or by system audio if you enable it.
- **Which players are verified?** The user guide's FAQ says the XDJ-AZ. See [Supported Hardware](Supported-Hardware).

# Prolink Listener (prolink-monitor)

**prolink-monitor** is a live Pro DJ Link monitor. It joins the booth network as a virtual player, reads the library and analysis from the player while the set is running, and draws decks, waveforms and artwork on this computer. The desktop app is called **Prolink Listener**.

It's read-only towards the player and the USB stick. It never writes a Rekordbox database or sends library edits, and a packet capture only records what already arrived.

This is a fork of [fidow/prolink-monitor](https://github.com/fidow/prolink-monitor). The latest release is **1.0.24** ([Releases](https://github.com/johnnycoombes/prolink-monitor/releases)).

![Monitor](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/monitor.png)

*The Monitor page of 1.0.22 on Windows, with an XDJ-AZ and decks 1 and 2 playing.*

## Pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Installing on Windows and macOS, running from source, first run, connecting, updates |
| [Desktop App](Desktop-App) | The sidebar pages: Monitor, Devices, Health, Session |
| [Web Panel and Overlays](Web-Panel-and-Overlays) | The browser panel, the OBS overlay layouts and URL parameters |
| [Floating Now Playing](Floating-Now-Playing) | The floating overlay window and What's Now Playing |
| [Library](Library) | The playlist tree, dbserver, OneLibrary and diagnostics |
| [Settings](Settings) | Settings sections, keys and defaults, files and folders |
| [Supported Hardware](Supported-Hardware) | XDJ-AZ, XDJ-XZ, Opus Quad, CDJ-3000 family and the model profiles |
| [Pro DJ Link Protocol](Pro-DJ-Link-Protocol) | Ports, packets, device numbers, dbserver, NFS and ANLZ tags |
| [Architecture](Architecture) | Modules, threads, data flow, event stream and caching |
| [HTTP and SSE API](HTTP-and-SSE-API) | Every endpoint of the built-in web server |
| [Performance](Performance) | Hot paths, what's already optimised, and profiling |
| [Building and Releasing](Building-and-Releasing) | CI, release builds and signed TUF updates |
| [Testing](Testing) | The pytest suite |
| [Troubleshooting](Troubleshooting) | Firewall, ports, Npcap, no decks, library and waveform problems |
| [Changelog](Changelog) | Release summary, linking to `CHANGELOG.md` |
| [Licences and Third-Party](Licences-and-Third-Party) | Credits and third-party notices |

## Full documentation in the repository

- [User guide](https://github.com/johnnycoombes/prolink-monitor/blob/main/docs/user-guide.md)
- [Architecture](https://github.com/johnnycoombes/prolink-monitor/blob/main/docs/architecture.md)
- [Protocol notes](https://github.com/johnnycoombes/prolink-monitor/blob/main/docs/protocol.md)
- [HTTP API](https://github.com/johnnycoombes/prolink-monitor/blob/main/docs/api.md)
- [Changelog](https://github.com/johnnycoombes/prolink-monitor/blob/main/CHANGELOG.md)

## Support

If Prolink Listener is useful to you, you can support its development on Ko-fi: [ko-fi.com/johnnycoombes](https://ko-fi.com/johnnycoombes) ☕

Independent project. Not affiliated with or endorsed by AlphaTheta or Pioneer DJ.

# Floating Now Playing

## Floating overlay

![Floating window](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/doc/floating-now.png)

The floating overlay is a frameless, always-on-top window that shows the same now-playing overlay as the OBS page (`float=1&embed=1`). It's transparent by default.

- Drag the strip along the top, or **Alt+drag** anywhere on the page, including the waveform. The strip is a dark bar with a grip. It brightens when the pointer is on it, and stays visible when the window is transparent.
- The card and the strip styles remember their own positions. Panel and Bar share the wide window's saved place.
- It reloads when the web server comes back after a reconnect, so a reconnect doesn't leave a blank frame.
- Open it from the **Overlay** page.

| Card | Panel |
|---|---|
| ![Floating card](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/docs/screenshots/floating-now-card.png) | ![Floating panel](https://raw.githubusercontent.com/johnnycoombes/prolink-monitor/main/docs/screenshots/floating-now-panel.png) |

### Settings

| Key | Default | Meaning |
|---|---|---|
| `floating_now_topmost` | on | The floating window stays above other windows. |
| `floating_now_transparent` | on | Transparent floating background. |

See [Settings](Settings) for the overlay style and layout settings the floating window shares with the OBS overlay.

## What's Now Playing

What's Now Playing output is off by default. Under **Settings → What's Now Playing** you can set:

- enable (`wnp_enabled`)
- host (`wnp_host`, default `localhost`)
- port (`wnp_port`, default **8899**)
- an optional shared secret (`wnp_secret`)

The audience track (the master on-air deck) is sent once per change with `POST /v1/remoteinput`, with the secret in the `X-WNP-Client-Auth` header. No cover art is sent, because that app's remote input drops image data. **Test** checks `/v1/status`. If What's Now Playing is closed, the app keeps running and Health shows the error. Nothing is written to the player.

In [What's Now Playing](https://github.com/whatsnowplaying/whats-now-playing), set **Core Settings → Source → Remote**, and keep **Output & Display → Web Server** enabled.

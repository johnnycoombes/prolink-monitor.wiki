# Pro DJ Link Protocol

What prolink-monitor sends, listens for and decodes. Offsets are byte offsets into the UDP payload, as used in `prolink/proto.py` (multi-byte fields are big-endian). This describes this code; it isn't a full protocol reference.

The field reference for Pro DJ Link, dbserver, `export.pdb` and the ANLZ files is Deep Symmetry's [DJ Link Ecosystem Analysis](https://djl-analysis.deepsymmetry.org/).

**Read-only.** The only packets this app originates on the link are keep-alives (in virtual device mode). Everything else is a read-only query: dbserver menu, metadata, art and ANLZ-tag requests, and NFS v2 reads. It never sends remote-control, load, sync or fader commands, and never writes to media or databases.

## Ports

| Port | Proto | Direction | Used for |
|---|---|---|---|
| 50000 | UDP | in / out (broadcast) | Keep-alives (`0x06`), number claims (`0x00`, `0x02`, `0x04`), number-in-use (`0x08`) |
| 50001 | UDP | in | Beat (`0x28`), Absolute Position (`0x0b`), Channels On-Air (`0x03`) |
| 50002 | UDP | in (unicast to announced devices) | CDJ status (`0x0a`), mixer status (`0x29`) |
| 50004 | UDP | not bound | Mixer clock (`0x20`). Part of the spec, but not bound or parsed by the app. |
| 12523 | TCP | out | dbserver port discovery (`RemoteDBServer` query) |
| *returned* | TCP | out | dbserver session (often 1051, but not always) |
| 111 | UDP | out | ONC-RPC portmapper |
| *returned* | UDP | out | MOUNT v1 and NFS v2 |

Listening sockets bind to `0.0.0.0` on every platform, because on macOS an interface-bound socket misses broadcasts.

## Packet header

Every packet starts with the 10-byte magic `Qspt1WmJOL`, and byte `0x0a` is the packet type. Packets shorter than `0x24` bytes, or without the magic, are ignored. Devices named `TCS-SHOWKONTROL…` are ignored.

## Keep-alive (type `0x06`, UDP 50000)

Parsed fields:

| Offset | Field |
|---|---|
| `0x0c` | Device name (20 bytes, ASCII) |
| `0x21` | Device type |
| `0x24` | Device number |
| `0x26`–`0x2b` | MAC |
| `0x2c`–`0x2f` | IPv4 |
| `0x30` | Peer count (devices it sees, itself included) |

The app builds a `0x36`-byte keep-alive and sends it every 1.5 s to the subnet broadcast and `255.255.255.255`, each address once.

## Device-number claim

1. The app listens for 3 s (`DISCOVERY_WINDOW`) and records the numbers heard in keep-alives, claims and in-use packets.
2. `choose_device_number` keeps a set number (default 5) if it's free and not reserved. Otherwise it takes the first free number from `AUTO_ORDER = 5, 6, 4, 3, 7, 8, 13, 14, 15`.
3. If a final-stage claim or a "number in use" packet names our number, the app marks it taken, picks another and notes "moved from #n".

- Claim stages are recognised but never counted as devices, so there are no ghost decks. Only a final claim (`0x04`) reserves its number.
- **XDJ-XZ:** if an XZ has announced, the order is `XZ_AUTO_ORDER = 3, 4, 5, 6, 7, 8, 13, 14, 15`.
- **Reserved:** 0, 17 (rekordbox), 25, 9–12 (Opus Quad deck numbers) and 33–47 (mixers).
- **Opus Quad:** decks reported as 9–12 are mapped to 1–4.
- **Observe only** never announces, so it never claims.
- **dbserver client number:** a number not used by any deck or mixer at the target IP, taken from 4 down to 1 when ours would collide.

## CDJ status (type `0x0a`, UDP 50002)

Parsed when the packet is at least `0xa7` bytes:

| Offset | Size | Field |
|---|---|---|
| `0x0b` | 20 | Device name |
| `0x21` | 1 | Device number |
| `0x28` | 1 | Loaded-from device |
| `0x29` | 1 | Slot |
| `0x2a` | 1 | Track type: 0 unknown, 1 rekordbox, 2 file, 5 CD, 6 streaming |
| `0x2c` | 4 | Track id (rekordbox id) |
| `0x30` | 4 | Track number |
| `0x6c` / `0x70` | 4 / 4 | USB / SD state: 0 loaded, 2 stopping, 3 unmounting, 4 no media |
| `0x78` | 4 | Play state |
| `0x7c` | 4 | Firmware string |
| `0x88` | 2 | Flags: `0x08` on air, `0x10` sync, `0x20` master, `0x40` playing |
| `0x8c` | 4 | Physical pitch (`0x100000` = 1.0) |
| `0x92` | 2 | Track BPM × 100 (`0xffff` = none) |
| `0x98` | 4 | Effective pitch (`0x100000` = 1.0) |
| `0xa0` | 4 | Beat number in the grid (`0xffffffff` = none) |
| `0xa4` | 2 | Beats to next cue (`0x1ff` = none) |
| `0xa6` | 1 | Beat within bar (1–4) |
| `0xd0` | 4 | Settings block marker `12 34 56 78` (when present) |
| `0xda` | 1 | Waveform colour: 01 blue, 03 RGB, 04 3-band |
| `0xdd` | 1 | Waveform position: 01 centre, 02 left |
| `0x1b6` / `0x1be` | 4 / 4 | Active loop start / end (CDJ-3000, `0x200`-byte packets) |

- **Slots (`0x29`):** 0 empty, 1 CD, 2 SD, 3 USB, 4 rekordbox, 5 and 8 streaming (unspecified service), 6 Streaming Direct Play, 7 USB 2, 9 Beatport LINK.
- **Play states (`0x78`):** `00` no track, `02` loading, `03` playing, `04` looping, `05` paused, `06` cued, `07` cue play, `08` cue scratch, `09` searching, `0e` unplayable, `11` end of track, `12` emergency loop. `03`, `04`, `07` and `12` count as playing.
- Loop bounds are decoded with the documented CDJ-3000 scaling when plausible, otherwise as raw milliseconds, otherwise ignored.
- Fader, volume and EQ aren't on the link.

## Beat, Absolute Position, On-Air and mixer status

- **Beat (type `0x28`, UDP 50001):** device `0x21`, next-beat, second-beat and next-bar times at `0x24`, pitch `0x54`, BPM × 100 `0x5a`, beat within bar `0x5c`.
- **Absolute Position (type `0x0b`, UDP 50001):** CDJ-3000 class, about 30 Hz. Track length at `0x24` (seconds on CDJ-3000; some AZ builds send ms), playhead ms `0x28`, pitch % × 100 `0x2c`, effective BPM × 10 `0x38`. When present, it drives the playhead (`position_source = "exact"`). Otherwise the beat grid does (`"beat_grid"`).
- **Channels On-Air (type `0x03`, UDP 50001):** channels 1–4 at `0x24`–`0x27`, and 5–6 at `0x2d`–`0x2e` on six-channel packets. Exposed as `mixer_on_air`. On an XDJ-AZ, this packet appears only in Pro DJ Link mode.
- **Mixer status (type `0x29`, UDP 50002):** decoded **only for the XDJ-XZ**. Flags `0x27` (`0x20` = tempo master), pitch `0x28`, BPM × 100 `0x2e`, tempo-master handoff `0x36`. Other mixers' status isn't parsed.

## dbserver (TCP)

The read-only client is in `prolink/remotedb.py` and `remotedb_client.py`.

1. Port discovery on TCP 12523. The returned port is cached per IP for 2 minutes.
2. Connect, greeting, then setup (`0x0000`) with our client number.
3. Requests used:

| Type | Request |
|---|---|
| `0x1000` | Root menu (playlist tree, folder by folder, 64 rows per render) |
| `0x1105` | Playlist or folder contents |
| `0x1012` | History menu |
| `0x1004` | Track menu |
| `0x2002` | rekordbox metadata (title, artist, album, …) |
| `0x2202` | Generic metadata (unanalysed files, CDs) |
| `0x2003` | Album art |
| `0x2c04` | One ANLZ tag (fallback: PWV5/EXT, PWV3/EXT, PWV7/2EX, PQTZ/DAT) |
| `0x3000` | Render menu |

Dropped sessions reconnect with backoff and a fresh handshake. Models without dbserver (Opus Quad, XDJ-RR, DJM, and profiles with `dbserver=False`) are never asked, and Observe only never opens a session.

## NFS and files

`prolink/nfs.py` is a minimal ONC-RPC client: portmap → MOUNT v1 (`EXPORT`, `MNT`) → NFS v2 (`LOOKUP`, `GETATTR`, `READ`), all over UDP. Reads are 4 KB by default (`PROLINK_NFS_READ_SIZE`, 2–8 KB), serial, with adaptive timeouts. File names are UTF-16LE when the export uses it (the AZ does).

Exports by slot: `/B/` = SD, `/C/` = USB, `/D/` or names containing `usb2` = USB 2 (unconfirmed).

| Path | Use |
|---|---|
| `PIONEER/rekordbox/export.pdb` | Track rows, ANLZ path, artwork path, playlists (fallback) |
| `PIONEER/rekordbox/exportLibrary.db` | OneLibrary (optional, SQLCipher via pyrekordbox), used when it has the same id |
| `PIONEER/USBANLZ/…/ANLZ0000.DAT`, `.EXT`, `.2EX` | Analysis |
| `PIONEER/Artwork/…` | Thumbnails |
| The audio file (tag region only) | Hi-res embedded cover (capped read) |

## ANLZ tags

Parsed in `prolink/anlz.py`:

| Tag | File | Used for |
|---|---|---|
| `PQTZ` | `.DAT` | Beat grid |
| `PPTH` | `.DAT` | Audio file path |
| `PCOB` | `.DAT`, `.EXT` | Cues and loops |
| `PCO2` | `.EXT` | Cues with colour and comment (`0,0,0` = no colour, so the memory cue is red) |
| `PSSI` | `.EXT` | Phrases |
| `PWAV`, `PWV2` | `.DAT` | Monochrome previews (parsed) |
| `PWV3` | `.EXT` | Blue detail waveform |
| `PWV4` | `.EXT` | Colour preview (parsed; the overview is built from the detail instead) |
| `PWV5` | `.EXT` | RGB detail waveform |
| `PWV6` | `.2EX` | 3-band overview |
| `PWV7` | `.2EX` | 3-band detail |
| `PWVC` | `.2EX` | Vocal thresholds |

Detail columns are 150 per second, and the overview sent to clients is 1600 columns. The 3-band byte order defaults to low, mid, high, and can be set to mid, high, low.

## Model profiles and known limitations

See [Supported Hardware](Supported-Hardware) for the model table. Other known limitations from the protocol notes:

- The mixer clock (`0x20`, port 50004) and non-XZ mixer status aren't decoded.
- The second-USB NFS export name on all-in-ones is inferred.
- Virtual device mode can't share UDP 50000–50002 with rekordbox.

# Supported Hardware

Field offsets, NFS and waveform decoding were checked against an **AlphaTheta XDJ-AZ, firmware 1.30**, on Windows 11. The desktop shell has also been run on Linux without live gear. Anything else below is what the code expects from public packet layouts, and is marked where this project hasn't confirmed it on hardware.

## XDJ-AZ (verified)

- The AZ uses player numbers 1–4 and 33 (the mixer section). rekordbox uses 17. This app announces as device **5** by default.
- **2-deck and 4-deck.** While Utility → PRO DJ LINK is on, the AZ sends a Channels On-Air packet (type `0x03` on UDP 50001), and Health calls that **Pro DJ Link**. When that packet goes quiet, Health calls it **4-deck**. With no AZ on the network, the line stays blank. The Monitor page has two layouts: decks **1–2**, or **3–1–2–4**.
- **Source slots** in the status packet: 0 empty, 1 CD, 2 SD, 3 USB, 4 rekordbox, 6 Streaming Direct Play, 7 USB 2 (AZ 4-deck), 9 Beatport LINK. Bytes 5 and 8 are only documented as a streaming service. They aren't labelled Apple Music, TIDAL or SoundCloud.
- **OneLibrary:** the status track id is the rekordbox id. See [Library](Library).
- **Unverified on the AZ:** Absolute Position packets (type `0x0b`), and the settings block at `0xD0` (waveform colour at `0xDA`, playhead at `0xDD`). Some AZ builds put the track length in milliseconds in the Absolute Position packet, while CDJ-3000 uses seconds. Auto playhead falls back to **Left** for an AZ (and for Opus Quad) when that byte is missing.
- Use the LAN port with Virtual device mode.

## XDJ-XZ (not yet tested on hardware)

The XZ shows decks 1 and 2 and its mixer (33) on one IP. It has a dbserver and serves its media over NFS. It has two USB ports and no SD slot: it reports USB 1 as "SD" and USB 2 as "USB", and the app labels them USB 1 and USB 2. The NFS exports still follow the reported slot, `/B/` and `/C/`.

1. **LINK port over Ethernet (recommended).** Set **Mode → Virtual device**, **Device number → Auto**, and **Device model → XDJ-XZ** or Auto-detect. Health → Device number shows which number was taken (never 1, 2 or 33).
2. **USB-B cable, Observe only (experimental, unreliable).** The XZ's built-in USB network adapter is known to drop the connection from time to time. Plug in the USB-B port, wait for a new wired adapter (normally `169.254.x.x`), set **Mode → Observe only (USB link, experimental)**, leave **Interface** empty and press Apply. If Health says *keep-alives arrive but no player status packets*, use the LINK port.

If the USB cable is also plugged in for audio while the LINK port is used, every packet arrives twice. Health warns *seen on more than one network path*. Disable the USB network adapter in that case.

Known gaps: the XZ sends no media-slot broadcasts, so slots are learned from status packets, and whether status reaches a computer that doesn't announce itself is unknown. Mixer status (type `0x29`) is decoded only for the XDJ-XZ. The XZ has no master level, meters or Beat FX over the link.

Please export a probe report (Health → **Export XZ probe report**) whatever the result.

## Opus Quad (limited)

The Opus Quad has no dbserver and no beat packets. Decks reported as 9–12 are shown as 1–4. Use one USB at a time, because it doesn't report which USB a track came from. Its track IDs (Device Library Plus) can drift from the USB's `export.pdb` IDs as the collection is edited, so a track can be misidentified.

## rekordbox on the same network

rekordbox holds UDP 50000–50002, so use Passive capture or close rekordbox.

## CDJ-3000 family

- Absolute Position is the documented precise playhead: type `0x0b` on UDP 50001. The README says this project hasn't re-checked that on a CDJ-3000 in the booth.
- The factory playhead default in the code is **Centre**. CDJ-2000NXS2 and XDJ-XZ have no such setting and are always centred.
- Long status packets (512 bytes) carry the loop that's actually playing. Shorter packets leave the loop fields at zero.
- The sequence counter at bytes `0xC8`–`0xCB` usually stays zero, so Health's sequence-hole column stays blank until that counter is seen stepping by one.

## Device model profiles

`prolink/models.py` holds a profile per model. A profile records the deck count, the device numbers the model uses, whether it's an all-in-one, whether it runs dbserver, serves NFS, and sends beat and precise-position packets, which waveform colours it stores, and how a laptop connects. Auto-detect uses the announced names, preferring an all-in-one or player, then a mixer, with rekordbox last. Matching is by announced name, longest key first, so CDJ-3000X isn't read as CDJ-3000.

| Key | Name | Kind | Decks | Numbers | dbserver | NFS | Beats | Abs. position | Waveforms | Mode | Verified |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `xdj-az` | XDJ-AZ | all-in-one | 4 | 1–4, 33 | ✓ | ✓ | ✓ | ✓ | blue, rgb, 3band | vcdj | ✓ |
| `xdj-xz` | XDJ-XZ | all-in-one | 2 | 1, 2, 33 | ✓ | ✓ | ✓ | — | blue, rgb | vcdj | — |
| `cdj-3000x` | CDJ-3000X | player | 1 | 1–4 | ✓ | ✓ | ✓ | ✓ | blue, rgb, 3band | vcdj | — |
| `cdj-3000` | CDJ-3000 | player | 1 | 1–4 | ✓ | ✓ | ✓ | ✓ | blue, rgb, 3band | vcdj | ✓ |
| `cdj-2000nxs2` | CDJ-2000NXS2 | player | 1 | 1–4 | ✓ | ✓ | ✓ | — | blue, rgb | vcdj | — |
| `cdj-2000nxs` | CDJ-2000NXS | player | 1 | 1–4 | ✓ | ✓ | ✓ | — | blue | vcdj | — |
| `cdj-2000` | CDJ-2000 | player | 1 | 1–4 | ✓ | ✓ | ✓ | — | blue | vcdj | — |
| `cdj-900nxs` | CDJ-900NXS | player | 1 | 1–4 | ✓ | ✓ | ✓ | — | blue | vcdj | — |
| `cdj-900` | CDJ-900 | player | 1 | 1–4 | ✓ | ✓ | ✓ | — | blue | vcdj | — |
| `xdj-1000mk2` | XDJ-1000MK2 | player | 1 | 1–4 | ✓ | ✓ | ✓ | — | blue, rgb | vcdj | — |
| `xdj-1000` | XDJ-1000 | player | 1 | 1–4 | ✓ | ✓ | ✓ | — | blue | vcdj | — |
| `xdj-700` | XDJ-700 | player | 1 | 1–4 | ✓ | ✓ | ✓ | — | blue | vcdj | — |
| `xdj-rx3` | XDJ-RX3 | all-in-one | 2 | 1, 2, 33 | ✓ | ✓ | ✓ | — | blue, rgb | vcdj | — |
| `xdj-rx2` | XDJ-RX2 | all-in-one | 2 | 1, 2, 33 | ✓ | ✓ | ✓ | — | blue, rgb | vcdj | — |
| `xdj-rx` | XDJ-RX | all-in-one | 2 | 1, 2, 33 | ✓ | ✓ | ✓ | — | blue | vcdj | — |
| `xdj-rr` | XDJ-RR | all-in-one | 2 | 1, 2, 33 | — | — | ✓ | — | blue | sniffer | — |
| `opus-quad` | OPUS-QUAD | all-in-one | 4 | 9–12, 33 | — | ✓ | — | — | blue, rgb, 3band | observe | — |
| `omnis-duo` | OMNIS-DUO | all-in-one | 2 | 1, 2, 33 | ✓ | ✓ | ✓ | — | blue, rgb, 3band | observe | — |
| `djm` | DJM mixer | mixer | 0 | 33 | — | — | ✓ | — | — | vcdj | — |
| `rekordbox` | rekordbox | software | 0 | 17 | ✓ | — | — | — | — | sniffer | — |
| `generic` | Unknown model | player | 1 | 1–4 | ✓ | ✓ | ✓ | — | blue | vcdj | — |

A profile only switches off requests a model can't answer (for example dbserver on the Opus Quad). It never sends anything extra. An unknown name gets the generic profile with everything allowed, so missing features simply stay empty. OMNIS-DUO decks share one player number. The XDJ-RR has no media sharing over the link.

**Note:** the protocol notes mark both the XDJ-AZ and the CDJ-3000 as verified in this table, but their "Known limitations" section and the user guide's FAQ say the XDJ-AZ is the only verified player. The README also says Absolute Position hasn't been re-checked on a CDJ-3000 in the booth.

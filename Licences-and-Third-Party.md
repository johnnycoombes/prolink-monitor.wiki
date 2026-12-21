# Licences and Third-Party

## Project licence

This repository has **no top-level `LICENSE` file**, and GitHub doesn't detect a licence for it. The only licence file in the tree is [`LICENSES/THIRD_PARTY.md`](https://github.com/johnnycoombes/prolink-monitor/blob/main/LICENSES/THIRD_PARTY.md). This fork comes from [fidow/prolink-monitor](https://github.com/fidow/prolink-monitor).

## Third-party components

| Component | Licence | Use |
|---|---|---|
| [Phosphor Icons](https://github.com/phosphor-icons/core) | MIT | The SVG icons in `assets/icons/` and the copies inlined in the web pages. Licence text in `LICENSES/THIRD_PARTY.md`. |
| [SuperTimecodeConverter](https://github.com/fiverecords/SuperTimecodeConverter) | MIT | Ideas for the XZ dbserver client number, number-claim stages, macOS socket binding and keep-alive targets (re-implemented, no code copied). |
| [chrisle/alphatheta-connect](https://github.com/chrisle/alphatheta-connect) | MIT | Ideas for the dbserver reconnect backoff, the header-only NFS artwork read (`prolink/art_header.py`) and the PWVC vocal test. |
| [evanpurkhiser/prolink-connect](https://github.com/evanpurkhiser/prolink-connect) | MIT | SmartTiming now-playing and setlist rules in `prolink/mixstatus.py`. |
| [tufup](https://github.com/dennisvang/tufup) and [The Update Framework](https://theupdateframework.io/) | MIT | Signed auto-update. |
| [soundcard](https://github.com/bastibe/SoundCard) | MIT | Optional, for WASAPI loopback on the overlay visualiser. |
| [pyrekordbox](https://github.com/dylanljones/pyrekordbox) | MIT | OneLibrary. Included in the Windows zip. |
| SQLAlchemy 1.4 dialect | MIT | `prolink/pysqlcipher_dialect.py` is a small adaptation of it. |

## Reference only (no GPL or EPL source included)

- **Deep Symmetry's [DJ Link Ecosystem Analysis](https://djl-analysis.deepsymmetry.org/)** (from dysentery and crate-digger, Eclipse Public License) is the field reference for the packets, `export.pdb` and the analysis files.
- **[Beat Link](https://github.com/Deep-Symmetry/beat-link)** (EPL) was a reference for RGB, 3-band and blue column layout, the optional `mid_high_low` byte order and its band scales, and the "Beat Link" palette.
- **[rbxport](https://github.com/chrisle/rbxport)** (GPL-2.0-or-later) provided the evidence for the default low, mid, high byte order of PWV6 and PWV7, and the PWV6 stack scales.
- **[OneLibraryCompanion](https://github.com/hdelplan/OneLibraryCompanion)** (GPL-3.0) was a reference for the CDJ-3000 3-band palette, the mask fill, the PWV7 low, mid, high reading, and stacking PWV6 from the bottom.

`LICENSES/THIRD_PARTY.md` states that no source from these projects is included or translated in this tree.

## Credits

Fork of [fidow/prolink-monitor](https://github.com/fidow/prolink-monitor) by [@fidow](https://github.com/fidow). The Pro DJ Link engine, NFS library access, web panel, console monitor and protocol probe started there.

Reverse engineering by [@henrybetts](https://github.com/henrybetts) and [@flesniak](https://github.com/flesniak), which the Deep Symmetry work builds on.

Independent project. Not affiliated with or endorsed by AlphaTheta or Pioneer DJ.

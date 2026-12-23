# NoSignal

**Offline-first 3D topographic mapping and verified peer-to-peer archive transport.**

NoSignal is the umbrella organization behind **[NoSignalMaps](https://nosignalmaps.com)** and **[NoSignalMesh](https://nosignalmesh.org)** — open-source tools built for backcountry hikers, overlanders, mariners, amateur radio / EmComm operators, search-and-rescue volunteers, and off-grid field teams operating without cellular or internet connectivity.

---

## Core Projects

| Project | Domain | Summary |
| --- | --- | --- |
| **NoSignalMaps** (`nosignalmaps`) | [nosignalmaps.com](https://nosignalmaps.com) | Offline 3D mapping platform delivering `0.1 m` vertical-step lossless WebP Terrain-RGB, `1 m` bare-earth USGS 3DEP LiDAR micro-terrain where available, modular immutable OpenZIM 6.2 packs (`TerraZIM`, `StreetZIM`, `MarineZIM`, `ImageryZIM`, `HamZIM`), byte-range sliceable `.zim.idx` sidecars, and an air-gapped MapLibre GL JS WebGL2 field viewer. |
| **NoSignalMesh** (`nosignalmesh`) | [nosignalmesh.org](https://nosignalmesh.org) | Format-agnostic Iroh QUIC + `16 KiB` BLAKE3/BAO peer-to-peer transport and single-binary Rust edge node (`nosignalmesh-node`) with `iroh-gossip` discovery, embedded `redb` RRD metrics, and a built-in air-gapped control console. |

---

## Design Principles

- **Air-gapped by default:** Zero external CDN, font, or telemetry dependencies at runtime.
- **Modular & deduplicated:** Each map concern ships as an independent, immutable OpenZIM 6.2 archive composed dynamically at runtime without duplicate tile storage.
- **Cryptographically verified:** Every archive and `16 KiB` piece is BLAKE3-verified; release binaries ship with published SHA-256 checksums.
- **Runs on modest hardware:** Static musl Linux binaries, macOS, and Windows builds designed to run cleanly on Raspberry Pi SBCs, home servers, and field laptops.

---

> Repositories for `nosignalmaps` and `nosignalmesh` are currently being staged ahead of public release. Follow updates at [nosignalmaps.com](https://nosignalmaps.com) and [nosignalmesh.org](https://nosignalmesh.org).

<div align="center">

# FaberH3

**Native 64-bit Vulkan Halo 3 PC wrapper & launcher for [FaberOnline](https://github.com/SutlabSol/FaberSuite) (`Suite\FaberH3\FaberH3.exe`).**

[![Latest Release](https://img.shields.io/github/v/release/SutlabSol/FaberH3?label=release&color=2ea44f)](https://github.com/SutlabSol/FaberH3/releases/latest)
[![Platform: Windows x64](https://img.shields.io/badge/Platform-Windows%20x64-0078D6)](#installation)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

</div>

---

## Overview

**FaberH3** integrates the native 64-bit Vulkan Halo 3 PC engine (`halo3_probe.exe`) into **FaberOnline** (`FaberOnline.exe`) with one-click GitHub installation, Steam Workshop (`976730`) discovery, `halostats.cc` identity/achievement sync via **`FaberOnlineLite64.dll`**, and CGNAT-friendly multiplayer (`game_id=3`, `FaberTunnel`).

## Features

- **PC Enhanced & Authentic Xbox 360 Modes:** Launch in high-FPS Vulkan PC Enhanced mode or Authentic Xbox 360 mode (`640p Pure` or `HD 360`).
- **24–32 Player Big Team / Sandbox + 31 Bots:** Widened player/peer/networking tables (`HALO3_MAX_PLAYERS=16|24|32`, default `32`; Start Menu **Max Lobby Players** selector) and 31 distinct bot callsigns. Forced to `16` players in Authentic Xbox 360 Pure mode (`HALO3_XBOX360_PURE=1`).
- **Layer 1 `Select Map -> XBOX | MCC` Picker:** Browse installed Xbox 360 maps alongside local Steam MCC Halo 3 maps and Steam Workshop (`976730`) mods using an async `IFileOpenDialog` folder picker (`PORT_HOST_IMPORT`), launching matched retail MCC scenarios straight into the lobby.
- **Layer 2+ MCC v13 Runtime & Probe Inspector:** 64-bit tag arena loader (`address_token << 2` fixup), `port_texture_convert_linear_pc` linear BC1/BC7/RGBA8 PC texture conversion, safe `'daeh'`/v13 cache guard, live `H3SP` v2 `rmt2` shader-pack template remapper, `shared.map` secondary resource streaming, 9-group v11/v13 schema delta audit, and external FMOD FSB5/Vorbis sample indexing.
- **3D Armor Shoulder Emblems & `[Alt+F1]` Overlay:** Direct IPC to FaberOnline's curved 360 overlay (`Local\FaberOnline_OverlayEmblem_<pid>`, `_OverlayServiceRecord_<pid>`, `_OverlayGuide_<pid>`).
- **Native Server Browser & Bot NavMeshes:** Ships prebuilt multiplayer `.nav` meshes (`navmeshes/`) and `h3botnav.dll` alongside `shaderpack.exe`, `xex2pe.exe`, `xiso.exe`, and `extract-odst-dlc.exe`.

## Bring Your Own Game Data

No copyrighted game files ship in this repository or its releases. Supply your own legally owned **Halo 3 Xbox 360 disc image** (`.iso`), optional **ODST Disc 2 DLC**, or local **Steam MCC** install:

- Xbox 360 files: `GAME MAPS\halo3_xbox360\` (`default.xex` + `maps\`)
- Steam MCC subpath: `<MCC>\halo3\maps`
- Steam Workshop (`976730`): auto-detected by FaberOnline (`HALO_FABER_WORKSHOP_DIR`)

## Installation

Install automatically from **FaberOnline** (click **INSTALL EDITION** on the **HALO 3** card), or extract `FaberH3-v*-windows-x64.zip` from [Releases](https://github.com/SutlabSol/FaberH3/releases/latest) into `<FaberOnline>\Suite\FaberH3\`.

## Launch Gate

`FaberH3.exe` expects to be launched by `FaberOnline.exe` (`HALO_EXTERNAL_LAUNCHPAD=1` + live `HALO_FABERLIVE_OVERLAY_PID`). Running standalone exits with code `78` and redirects to `FaberOnline.exe --launch faberh3`.

## Building & Packaging

```powershell
$env:PATH = "C:\Program Files\LLVM\bin;$env:PATH"
python build.py         # Compile FaberH3.exe launcher + copy banner.jpg + write version.txt
python build.py --zip   # Also package dist/FaberH3-v<ver>-windows-x64.zip + dist/SHA256SUMS.txt
```

## License & Credits

See [`LICENSE`](LICENSE) (MIT) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for upstream engine (`summers-aaron/halo-3`) and `FaberOnlineLite64.dll` (`AGPL-3.0-or-later`) notices. Unofficial fan project, not affiliated with Microsoft, Halo Studios, or Bungie.

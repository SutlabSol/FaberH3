# FaberH3 (HALO 3)

Sister repository for **HALO 3** inside **FaberOnline Suite** (`Suite\FaberH3\FaberH3.exe`).

- **Branch:** `testing`
- **Master Server `game_id`:** `3`
- **Architecture:** `x86_64-pc-windows-msvc`
- **Xbox / 360 Disc Dir:** `GAME MAPS\halo3_xbox360\` (`default.xex` + `maps\`)
- **Steam MCC Subpath:** `<MCC>\halo3\maps`
- **Upstream Target:** Future OpenCommunityEdition/OpenH3 (AGPL-3.0) or isolated summers-aaron/halo-3 (MIT Amended)
- **Planned Scope:** Target: 4K/240 FPS Vulkan, Forge/Theater, Steam MCC + X360 ISO, game_id=3, CGNAT FaberTunnel

## Build

```powershell
$env:PATH = "C:\Program Files\LLVM\bin;$env:PATH"
python build.py
```

## Launch Gate

Requires launching from `FaberOnline.exe` (`HALO_EXTERNAL_LAUNCHPAD=1` + live `HALO_FABERLIVE_OVERLAY_PID`). Standalone execution exits with code `78` and redirects to `FaberOnline.exe --launch faberh3`.

# Third-Party Notices (`FaberH3`)

This file documents the upstream code, libraries, and license boundaries for **FaberH3**.

- **FaberH3 Launcher & Integration Wrapper (`src/launcher_main.c`, `build.py`, `patches/`)**:
  Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- **Upstream Halo 3 PC Engine (`external/halo-3`, `summers-aaron/halo-3`)**:
  Licensed separately under its upstream **MIT License (Amended)** terms. See `external/halo-3/LICENSE`.
- **FaberOnline Lite x64 Runtime (`FaberOnlineLite64.dll`)**:
  Loaded dynamically across the frozen ABI v1 boundary from `%LOCALAPPDATA%\FaberOnline\runtime\` or `<exe_dir>\FaberOnlineLite64.dll`. Source is published under **GNU AGPL-3.0-or-later** in [`SutlabSol/FaberSuite`](https://github.com/SutlabSol/FaberSuite).
- **Trademarks & Game Data**:
  *Halo* and *Halo 3* are trademarks of Microsoft Corporation. No retail game files, `.map` archives, Xbox 360 `.iso`/`.xex` files, or copyrighted audio/textures are included in this repository or its releases.

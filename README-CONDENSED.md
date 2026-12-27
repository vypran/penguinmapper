# kdmapper — condensed

- VS2022 solution (`kdmapper.sln`), Release x64 build → `release/kdmapper.exe`.
- Usage: no args (uses `kernel-mode.sys` next to exe); drag & drop a `.sys` onto the exe or pass its path as arg; `--auto`; `--ud` or `KDMAPPER_UD=1` for evasion mode.
- Changes vs original: removed `.vs`, `*.user`, stale `build\`, scratch scripts; added drag-and-drop driver path (`get_driver_path_argument`); added UD mode (`mapper::evasion_mode`): skips trace cleanup, kernel pattern scanning, and kernel header zeroing.
- Release folder: exe + sln + cleaned source.
- Stability build: CI hook permanently disabled; trace cleanup opt-in via `--clean` (default off); valid service key fields; safe stale-driver unload (no kernel R/W cleanup); pointer/bounds/loop guards; unique temp name; `--auto`/`--ud`/`--clean` in any order; no console pause when stdin is not a console.
- Spoofer uses this build with: `kdmapper.exe --auto <driver.sys>`.

# kdmapper

**1/1/27** included source is **not** updated

A Windows kernel-mode driver mapper. The tool loads a vulnerable kernel driver through the service mechanism (temp file + `HKLM\SYSTEM\CurrentControlSet\Services` registry entry + `NtLoadDriver`), then maps the driver image into kernel memory (kernel pool allocation by default), resolves its imports, repairs relocations/security cookie, and invokes its `DriverEntry`.

## Repository layout

- `kdmapper.sln` — Visual Studio 2022 solution (Debug/Release, x86/x64)
- `kdmapper/` — project
  - `kernel_mapper.cxx` — main entry point
  - `impl/include.hxx` — global flags (`logs_enabled`, `evasion_mode`) and shared includes
  - `workspace/framework/` — `mapper` (PE mapping, relocation delta fix, import resolution), `portable_executable` (PE/reloc/import parsing), `util` (logging, file IO, NTSTATUS formatting)
  - `workspace/intel/` — `driver` (NAL device ioctls, kernel export resolution, pool allocate/free, trace cleanup) and `service` (registry service start/stop via `NtLoadDriver`/`NtUnloadDriver`)
  - `dependencies/` — channel protocol, `sk_crypt` string obfuscation, embedded driver resource, nt structures
- `release/` — release output: `kdmapper.exe`, `kdmapper.sln`, and a copy of the cleaned source.

## Build

Requires Visual Studio 2022 (v143 toolset), x64. Open `kdmapper.sln`, build `Release|x64`. Output goes to `build\` (or use the `release\` folder).

## Usage

- No args: the driver is taken from `kernel-mode.sys` next to the exe.
- Drag & drop a `.sys` file onto `kdmapper.exe`, or pass the path: `kdmapper.exe C:\path\to\driver.sys`
- `--auto`: auto mode (no `std::cin.get()` pauses).
- `--ud`, or env `KDMAPPER_UD=1`: evasion (UD) mode.

## Changes vs original kdmapper

1. **Local/VS file cleanup** — removed `.vs`, `kdmapper.user`, `kdmapper.vcxproj.user`, stale `build\` output, and scratch build scripts.
2. **Drag-and-drop driver path support** — new `get_driver_path_argument()` in `kernel_mapper.cxx`: if `argv[1]` is an existing file, it is used as the driver to map (covers dropping a `.sys` onto the exe).
3. **UD mode (evasion)** — new global `mapper::evasion_mode` (set via `--ud` or `KDMAPPER_UD=1`):
   - trace cleanup skipped: `perform_load_trace_cleanup()` returns immediately; the "Cleaning driver traces" log and its `cache_trace_cleanup_context()` / `perform_load_trace_cleanup()` calls in `main` are skipped in UD mode.
   - kernel pattern scanning disabled: `find_pattern()`, `find_pattern_kernel()`, `find_pattern_in_section_kernel()` return `0` immediately in UD mode (disables pattern-based kernel function resolution: independent-pages allocation, PiDDB/Wdfilter/hash-bucket cleanup, etc.).
   - mapped image headers are no longer zeroed in the kernel (`destroy_header` forced off in UD mode).
4. **Release folder** — contains the Release x64 `kdmapper.exe`, `kdmapper.sln`, and a copy of the cleaned source.

Not removed (would require dropping existing functionality): service-based driver load, manual PE mapping into kernel pool memory, and the `call_kfc` jmp-stub kernel call mechanism.

## Stability fixes (penguin build)

1. **ci.dll inline hook permanently disabled** (`perform_load_trace_cleanup` never calls `clear_ci_cache_lookaside_list`; the function is now a no-op). The old `48 31 C0 C3` write tripped PatchGuard 0x109.
2. **Kernel trace cleanup is now opt-in** (`--clean`, off by default). Default mapping skips cache_trace_cleanup_context, PiDDB/hash-bucket/MmUnloaded/WdFilter cleanup and all kernel pattern scans; mapping uses safe export-based pool allocation + relocations/imports + stack-cookie fix + DriverEntry only. Header zeroing still runs by default.
3. **Service registry keys fixed**: ImagePath REG_EXPAND_SZ now includes the NUL terminator, and Start (3) / ErrorControl (1) are written. Registry keys are removed on failure/unload; on unload failure the key/file are kept for a retry instead of being lost.
4. **Stale vulnerable driver handling** no longer does kernel R/W cleanup or CI hooks. It only stops/deletes temp-path services through NtUnloadDriver; if `\\.\Nal` persists it aborts cleanly and asks for a reboot (no risky second load).
5. **Removed `DefineDosDevice(DDD_REMOVE_DEFINITION, Nal)`** from unload (never hide a still-loaded driver from the next run).
6. **Cleanup hardening**: kernel pointer validation, UTF-16 length bounds, 4096-iteration loop caps in WdFilter/PiDDB/hash-bucket walks; `find_pattern` bounds/underflow check; `get_kernel_module_address` allocation checks; `call_kfc` restores NtAddAtom with a retry.
7. **Unique random temp name** checked against existing temp files and service keys; module address/export/RtlAdjustPrivilege return checks; NtAddAtom hook sanity check before writing.
8. **CLI**: flags (`--auto`, `--ud`, `--clean`) accepted in any order, driver path (`*.sys`) accepted anywhere; auto-pause is disabled automatically when stdin is not a console (Spoofer invokes `kdmapper.exe --auto <driver>`).

See [README-CONDENSED.md](README-CONDENSED.md) for the condensed version.

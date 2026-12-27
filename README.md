kdmapper fork
made to be UD
**heavily vibecoded**


changes (1.1)

changelog

2026-12-27 — stability build (penguin)

Build output: Release|x64 → build/kdmapper.exe (copied to release/kdmapper.exe). SHA-256: 159C74980AFDDD440F2E66C30FD4E6A57195142A23677FD19DBAAA89EDFD741B (222,720 bytes).

Fixed / hardened

- ci.dll inline hook permanently disabled. clear_ci_cache_lookaside_list() is now a no-op and perform_load_trace_cleanup() never invokes the CI patch. The old 48 31 C0 C3 write in ci.dll was a PatchGuard 0x109 (CRITICAL_STRUCTURE_CORRUPTION) trigger.
- Kernel trace cleanup is now opt-in via --clean (off by default). The default mapping path skips cache_trace_cleanup_context(), all kernel pattern scans, and the PiDDB / hash-bucket / MmUnloaded / WdFilter / ExpCov trace rewrites. Default mapping now only: loads embedded iqvw64e.sys through the temp service, allocates non-paged pool, applies relocations, resolves imports, fixes the stack cookie, zeroes the mapped PE header region, calls DriverEntry, then unloads iqvw64e.sys.
- Service registry key fixes:
  - ImagePath (REG_EXPAND_SZ) now includes the terminating NUL.
  - Sets Start = 3 (demand start) and ErrorControl = 1.
  - Creates the key non-volatile via RegCreateKeyExW.
  - Deletes the service key on load failure and after successful unload; on NtUnloadDriver failure the key is kept so a later stale-cleanup pass can retry.
- Safer stale vulnerable-driver handling. If \\.\Nal is already present, cleanup no longer performs kernel R/W trace cleanup, CI hooks, or cached handle-path walking. It only stops/deletes temp-path services through NtUnloadDriver; if \\.\Nal remains it aborts cleanly and reports that a reboot is required.
- Removed DefineDosDeviceW(DDD_REMOVE_DEFINITION, L"Nal") from unload. A still-loaded driver can no longer be hidden from the next mapper run.
- Unload safety: the temp driver file is only overwritten (bounded 4 KiB random) and removed after a successful NtUnloadDriver. On failure the temp file and service key are preserved for retry.
- Cleanup loop hardening:
  - Kernel-pointer validation for list/table pointers before reads/writes.
  - UTF-16 length bounds before allocating/reading UNICODE_STRING data.
  - 4096-iteration caps in WdFilter list walk, PiDDB AVL walk and hash-bucket list walk.
  - Bounds/underflow check in find_pattern.
  - Allocation checks in get_kernel_module_address and the export reader.
  - call_kfc restores the original NtAddAtom bytes and retries once if the restore write fails.
- Unique temp/service name generation: 14–23 character random name checked against existing %TEMP% files and existing HKLM\SYSTEM\CurrentControlSet\Services\<name> keys.
- Fixed wide-to-char service-name conversion used by stale cleanup.
- CLI improvements:
  - --auto, --ud, --clean are accepted in any order.
  - The driver path (.sys/existing file) is accepted anywhere in argv.
  - Console pauses are automatically disabled when stdin is not an interactive console (e.g., when launched by Spoofer with redirected/NUL stdin).
  - --auto behaves as before; --ud / KDMAPPER_UD=1 still enables evasion mode (no cleanup, pattern scanning disabled, headers not stripped); --clean enables the optional trace cleanup.

Unchanged

- Service-based load of the embedded standard Intel iqvw64e.sys v1.03.0.7 (SHA-256 4429F32DB1CC70567919D7D47B844A91CF1329A6CD116F582305F3B7B60CD60B).
- Manual PE mapping into kernel pool with relocation/import resolution and call_kfc (NtAddAtom jmp-stub) kernel call mechanism.
- Default allocation mode: non-paged pool (allocate_pool).
- Default driver file fallback: kernel-mode.sys next to kdmapper.exe.
  
changes (1.0)

1. Removed .vs, kdmapper.user, kdmapper.vcxproj.user, stale build\ output, and my scratch build scripts.
2. Drag-and-drop driver support: get_driver_path_argument() in kernel_mapper.cxx — if argv[1] is an existing file (drop a .sys onto the exe), that path is used as the driver to map; otherwise falls back to <exe dir>\kernel-mode.sys.
3. UD mode (unchanged from previous round, still active): --ud or KDMAPPER_UD=1 sets mapper::evasion_mode, which skips trace cleanup (perform_load_trace_cleanup early-returns, "Cleaning driver traces" logging/calls skipped in main), disables kernel pattern scanning (find_pattern, find_pattern_kernel, find_pattern_in_section_kernel return 0 immediately), and forces destroy_header off (no kernel header zeroing).
4. Both readmes are included in the release folder.

usage: figure it out bro. i like being useful, but its a f*cking mapper 😭

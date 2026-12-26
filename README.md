kdmapper fork
made to be UD
**heavily vibecoded**

changes (1.0) **likely buggy**

1. Removed .vs, kdmapper.user, kdmapper.vcxproj.user, stale build\ output, and my scratch build scripts.
2. Drag-and-drop driver support: get_driver_path_argument() in kernel_mapper.cxx — if argv[1] is an existing file (drop a .sys onto the exe), that path is used as the driver to map; otherwise falls back to <exe dir>\kernel-mode.sys.
3. UD mode (unchanged from previous round, still active): --ud or KDMAPPER_UD=1 sets mapper::evasion_mode, which skips trace cleanup (perform_load_trace_cleanup early-returns, "Cleaning driver traces" logging/calls skipped in main), disables kernel pattern scanning (find_pattern, find_pattern_kernel, find_pattern_in_section_kernel return 0 immediately), and forces destroy_header off (no kernel header zeroing).
4. Both readmes are included in the release folder.

usage: figure it out bro. i like being useful, but its a f*cking mapper 😭

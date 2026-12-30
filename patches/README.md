# radamsaport patches

## zos.patch (auto-applied by zopen-build at clone time)
Adds two new files to the radamsa source tree:
- `zos_force.h` — force-included by clang (`-include`) when compiling both
  `ol-0.2.2.c` (the Owl Lisp bootstrap compiler, downloaded at build time
  from https://haltp.org/files/ol-0.2.2.c.gz) and the generated
  `radamsa.c`. Provides: socket headers (`sys/socket.h`, `netinet/in.h`,
  `arpa/inet.h`, `netdb.h` — transitively included on Linux/glibc, absent
  from the generated include list), feature macros, POSIX constants
  missing from z/OS LE (`O_DIRECTORY`, `CLOCK_PROCESS_CPUTIME_ID`,
  `CLOCK_THREAD_CPUTIME_ID`, `AT_SYMLINK_NOFOLLOW`, `AT_FDCWD`), and
  prototypes for the shim functions.
- `zos_shims.c` — compiled alongside both C files: `strnlen` (not in z/OS
  LE libc) and the `fstatat`/`fchmodat`/`fchownat` family (z/OS LE has no
  `*at()` calls; the shims fall back to `stat`/`chmod`/`chown`, ignoring
  the nofollow flag).

## runtime-patches/stat-zos.patch (applied by buildenv mid-build)
The Owl Lisp runtime scaffold (shared by `ol-0.2.2.c` and the generated
`radamsa.c`) reads nanosecond stat members (`st_ctim/st_mtim/st_atim`)
which z/OS does not have. This 3-line patch maps them to second
resolution (`st_ctime/st_mtime/st_atime`). It lives in `runtime-patches/`
(not `patches/`) because it must be applied to files that only exist
mid-build — the framework auto-applies `patches/*.patch` to the pristine
cloned tree and a failing patch aborts the build. Applied by
`zopen_build()` to both files.

## Build chain (fully from source, on z/OS)
1. curl ol-0.2.2.c.gz -> gunzip -> stat patch -> clang (-include
   zos_force.h, zos_shims.c) -> `bin/ol` (Owl Lisp 0.2.2)
2. git clone owl-lisp/hex (build dep of radamsa)
3. `bin/ol -O1 -o radamsa.c rad/main.scm` (generation happens ON z/OS)
4. stat patch radamsa.c -> clang -O3 -> `bin/radamsa`

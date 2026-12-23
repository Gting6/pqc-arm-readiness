# sntrup761 constant-time check on aarch64 (2026-12-22)

Preliminary run of liboqs's constant-time tooling (Valgrind with the variable-latency patches) on
sntrup761, on aarch64 Linux. Upstream CI runs this tooling on x86 only.

**Setup:** see [ENV.md](ENV.md). 2 compilers × 2 builds (generic, auto) × 6 optimization levels = 24 runs.

**Result:** gcc 12/12 PASS, clang 12/12 FAIL with 1 warning each ([matrix.txt](matrix.txt), raw logs in `logs/`).

**What the clang warning is (initial reading):** the same branch every time, the rejection loop in
`KeyGen` that redraws `g` when it is not invertible (`sntrup761.c`, around line 1985). That branch is
already listed as a known false positive upstream, but the suppression matches on a source line number,
and under clang the reported location does not match it (at -O2 the branch is inlined and reported at
line 0). So this looks like a fragile suppression rather than a new leak. Not yet done: a MemorySanitizer
cross-check, and the reason the -O0 build also fails to match.

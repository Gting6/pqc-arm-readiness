# Environment (2026-12-22)
- Host: Apple M2 (MacBook), Docker Desktop 24.0.2, container arch aarch64
- Image: openquantumsafe/ci-ubuntu-latest:latest (same image as liboqs ct-tooling CI)
- Compilers: gcc 15.2.0 (Ubuntu 15.2.0-16ubuntu1), clang 21.1.8 (Ubuntu 21.1.8-6ubuntu1)
- Valgrind: /opt/valgrind_varlat (Kyberslash varlat patches, per liboqs tests/ct_tooling)
- liboqs: tag 0.17.0, commit 53cad902c0e2b9104de2497c0cf2c86d1f6a2b83
- Command: tests/ct_tooling/ct_test.sh valgrind-varlat <gcc|clang> <generic|auto> <-O0..-Ofast> sntrup761

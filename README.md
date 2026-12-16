# pqc-arm-readiness

A personal research project on how ready post-quantum cryptography (PQC) implementations are for Arm servers.
It looks at three questions for the PQC schemes in open-source libraries such as
[liboqs](https://github.com/open-quantum-safe/liboqs):

1. **Correctness of constant-time behavior:** do the implementations pass constant-time analysis
   (e.g. liboqs's Valgrind-Varlat / MemorySanitizer tooling), including on aarch64?
2. **Performance and resource use:** how do they perform on Arm server CPUs (e.g. AWS Graviton)?
3. **Coverage:** which schemes have Arm-optimized implementations, and where are the gaps?

This is a performance and resource-efficiency evaluation of PQC implementations, building on my earlier work on
vectorized polynomial multiplication for NTRU Prime on Armv8-A Neon
(Hwang, Liu, Yang, ACNS 2024; [ePrint 2023/1580](https://eprint.iacr.org/2023/1580)).

**Status:** started 2026-12-15. Early stage: literature review and tooling setup. Results here are preliminary.

This is an independent, personal project, done on personal time and equipment. It is not affiliated with or
endorsed by any employer.

## Layout

| Path | Contents |
|---|---|
| `notes/` | Dated reading notes, one per paper or document: summary, key idea, critique, open questions |
| `bench/` | Scripts, raw outputs and environment details for every measurement |
| `ACTIVITY.md` | Dated list of public outputs (notes, issues, pull requests, write-ups) |

## License

Text and notes: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: MIT, unless stated otherwise.

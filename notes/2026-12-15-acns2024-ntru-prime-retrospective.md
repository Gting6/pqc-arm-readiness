# Retrospective: Algorithmic Views of Vectorized Polynomial Multipliers – NTRU Prime (ACNS 2024)

- **Paper:** V. Hwang, C.-T. Liu, B.-Y. Yang. ACNS 2024, LNCS 14584, pp. 24–46.
  [doi:10.1007/978-3-031-54773-7_2](https://doi.org/10.1007/978-3-031-54773-7_2),
  [ePrint 2023/1580](https://eprint.iacr.org/2023/1580)
- **Code:** <https://github.com/vector-polymul-ntru-ntrup/NTRU_Prime> (CC0)
- **Note date:** 2026-12-15. I am a coauthor of this paper. This note re-reads it about three years later, with a
  reviewer's eye, and checks how it stands against later work.

## 1. Summary

NTRU Prime (sntrup761, ntrulpr761) multiplies polynomials in Z_4591[x]/⟨x^761 − x − 1⟩. This ring has no natural
NTT: 4591 − 1 = 2 · 3³ · 5 · 17, so there is no large power-of-two root of unity. The previous fastest vectorized
"big by big" multiplier [BBCT22, AVX2] computed the product in Z_4591[x]/⟨(x^1024 + 1)(x^512 − 1)⟩ with Schönhage and
Nussbaumer, which double the coefficient count and end in 768 size-8 negacyclic base multiplications.

The paper shows how to keep vectorization-friendliness without that doubling, on Armv8.0-A Neon (Cortex-A72,
Raspberry Pi 4):

| Multiplier | Ring | Base multiplications | Cycles (A72) |
|---|---|---|---|
| Good–Thomas ("big by small") | Z[x]/⟨x^1536 − 1⟩, 32-bit NTT-friendly modulus | — | 47,696 |
| Good–Schönhage–Bruun | Z_4591[x]/⟨x^1536 − 1⟩ | 384 size-8, trinomial moduli | 50,398 |
| Good–Rader–Bruun | Z_4591[x]/⟨x^1632 − 1⟩, 1632 = 17 · 3 · 2 · 16 | 96 + 96 size-8, 6 size-16 | **39,788** |

Scheme level (Cortex-A72, cycles): sntrup761 keygen / encaps / decaps = 6.33M / 148k / 158k, versus 274M / 29.8M /
90.0M for the reference code. ntrulpr761 is 2.98× / 2.79× / 3.07× faster than the previous Neon implementation
[Haa21]. Sorting network, encode/decode and both inversions were vectorized as well.

## 2. Key technical ideas

- **Good–Thomas instead of Cooley–Tukey for the radix-3 part.** With ω₃ ∈ Z_4591, Z[x]/⟨x^1536 − 1⟩ is mapped to a
  multi-dimensional ring through x ~ uw, u³ = 1, w^32 = 1, so twiddles are powers of ω₃ or of the symbolic root x²,
  never their products. The Good–Thomas and Schönhage permutations are merged into one index map
  `out[i][j][k] = in[(16(64i + 33j) mod 96) + k]`, which is free at load time.
- **Bruun's FFT instead of Nussbaumer.** Since 4591 ≡ 3 (mod 4), x^32 + 1 splits into trinomials
  x^8 ± αx^4 + 1 over F_4591 (α ∈ {58, 2116}) [BGM93]. This halves the number of base multiplications compared to
  Nussbaumer, at the cost of slightly more expensive butterflies and trinomial base multiplications.
- **Rader's FFT for radix 17.** 17 is a Fermat prime dividing q − 1, so a size-17 DFT becomes a size-16 cyclic
  convolution. Combined with Good–Thomas over 102 = 17 · 3 · 2, the whole transform needs no extension or change of
  the coefficient ring.
- **Barrett mla / mls.** New multiply-accumulate variants of Barrett multiplication fold the following add or
  subtract into `mla`/`mls`, saving one instruction per butterfly.
- **A formal notion of "vectorization friendly"**: homomorphisms of the form g ⊗ id_v composed with diagonal or
  cyclic/negacyclic shift maps, which need no permutations.

## 3. Critique

**Strengths**
- The design space is laid out cleanly (Tables 1 and 2 in the paper): each FFT is chosen for a stated algebraic
  reason, not by trial and error.
- Good–Rader–Bruun needs no coefficient-ring extension, which is a genuinely different route from Schönhage and
  Nussbaumer.
- Detailed per-subroutine cycle tables make the cost model checkable.
- The full scheme is vectorized, not only the multiplier.

**Weaknesses and what a reviewer would question**
1. **The 6.1× headline uses a weak baseline.** It compares Good–Thomas with [Haa21], whose base multiplications are
   scalar C with the `%` operator. The Neon-to-Neon gain between our own designs is much smaller (47,696 → 39,788,
   about 1.2×). The paper says this in Section 5.2, but the abstract does not.
2. **Keygen is dominated by inversion, not multiplication.** Rq reciprocal takes 5.81M of the 6.33M keygen cycles
   (about 92%). The fast constant-time GCD [BY19] is explicitly left as future work, so the multiplier work barely
   moves sntrup761 keygen.
3. **One microarchitecture.** The cost model is built around the Cortex-A72 (3-wide dispatch, multiplies only on F0,
   shifts only on F1). Wider out-of-order cores such as Neoverse V1/V2 (AWS Graviton3/4) or Apple M have more SIMD
   pipes, so the ranking of the three multipliers may not carry over. ACNS only reports the A72.
4. **Constant-time is argued, not tested.** The claim is "no input-dependent branches", plus trust in Arm's
   documentation of instruction timing. The paper notes that DIT did not cover the multiplications it uses. No
   tool-based check (ctgrind, Valgrind with variable-latency detection, MemSan) is reported.
5. **Correctness by test vectors only.** Lazy reductions make overflow bugs plausible and hard to hit with tests.
   Later work on the same ring used formal verification (CryptoLine) for exactly this reason (see Section 5).
6. **Compiler sensitivity is not studied.** Numbers are for GCC 11.2 only, with intrinsics. Compilers can change
   both speed and constant-time behavior.

## 4. Open problems and what I could do in 1–4 weeks

- **Measure on Arm server cores (1–2 weeks).** Run the three multipliers and the full KEM on Graviton (Neoverse).
  Does Good–Rader–Bruun still win on a wider core? The code reads the PMU cycle counter directly, which will likely
  need replacing (e.g. `clock_gettime` or `perf`) on EC2.
- **Tool-based constant-time check (1 week).** Run Valgrind-Varlat and MemSan on the Neon sntrup761 code, especially
  the vectorized inversion and the encode/decode paths, and at several optimization levels.
- **Check current Arm DIT coverage (hours).** Whether newer architecture versions list the relevant SIMD
  multiplications as data-independent-time.

## 5. Where the paper stands now (checked 2026-12-15)

It is **no longer the fastest** sntrup761 multiplier on Neon. It is the base that later work built on.

| Work | Idea | Polymul cycles, Cortex-A72 |
|---|---|---|
| This paper (ACNS 2024) | Good–Rader–Bruun | 39,788 |
| Hwang, ACISP 2024 ([ePrint 2023/604](https://eprint.iacr.org/2023/604)) | Truncated Rader's FFT in place of Rader | 30,912 (1.29×); Apple M1 Pro 6,697 (1.36×) |
| Chiu, Yang, Wang, "A New Trick for Polynomial Multiplication", TCHES 2025(4) ([doi:10.46586/tches.v2025.i4.795-816](https://doi.org/10.46586/tches.v2025.i4.795-816)); first in Chiu's NTU master's thesis 2025 ([doi:10.6342/NTU202501941](https://tdr.lib.ntu.edu.tw/retrieve/f51eeee4-9e4c-4855-9bd2-cf910c1b3d7d/ntu-113-2.pdf)) | CRT using a monomial factor x^m; binary formally verified with CryptoLine | 26,772 vs. 31,987 for ACISP in their own measurement (1.19×); 1.30× on A53, 1.24× on A76 |

- ACISP 2024 also reports 1.99–2.16× over [BBCT22] on AVX2 (Haswell 12,760 vs. 25,356 cycles), and full-scheme Neon
  gains of 6.6% (encaps) and 15.1% (decaps) on A72 over this paper.
- Keygen inversion: "Jumping for Bernstein–Yang Inversion" ([ePrint 2024/644](https://eprint.iacr.org/2024/644))
  targets Neon inversion for sntrup761 and reports up to 64% lower keygen time (from the abstract; full paper not
  read yet).
- Update 2026-12-23: the thesis result is published at TCHES 2025(4) (pages 795–816); earlier this note said the venue was unverified.
- Context: OpenSSH 10.0 (April 2025) made the ML-KEM hybrid its default key exchange. sntrup761 is still supported
  but no longer the default, which lowers the deployment weight of this line of work.

## 6. Relevance to this project

- Weakness 4 is the center of this project: the paper's constant-time argument is exactly the kind of claim that
  liboqs's new constant-time tooling can test. The first planned target is NTRU Prime in liboqs
  ([#2691](https://github.com/open-quantum-safe/liboqs/issues/2691)).
- Weakness 3 motivates the Graviton measurements: results from a 2015-era mobile core may not hold on current Arm
  server cores.

## Questions to think about

1. On a core with several multiply-capable SIMD pipes, does the trade "fewer base multiplications, more expensive
   butterflies" (Bruun over Nussbaumer) still pay off?
2. The monomial-factor trick (Chiu et al., TCHES 2025) and truncated Rader (ACISP 2024) attack different parts of the transform.
   Are they composable?
3. If a constant-time tool flags a Neon multiply on secret data, is that a real risk on any shipping Arm server core,
   or a limitation of the tool's model?

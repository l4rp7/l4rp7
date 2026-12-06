<p align="center">
  <img src="./assets/banner.png" alt="Shlok Bendkule — Open-Problem Mathematics & AI Systems" width="100%" />
</p>

<h1 align="center">Shlok Bendkule</h1>

<p align="center">
  <strong>Independent Researcher</strong> &nbsp;·&nbsp; Open-Problem Mathematics &nbsp;·&nbsp; Discrete Geometry &amp; Combinatorics &nbsp;·&nbsp; Fast Matrix Multiplication &nbsp;·&nbsp; Lean 4 &nbsp;·&nbsp; Rust AI Systems
</p>

<p align="center">
  <a href="https://l4rp7.github.io/">
    <img src="https://img.shields.io/badge/Research_Portfolio-l4rp7.github.io-38bdf8?style=flat-square" alt="Shlok Bendkule Research Portfolio" />
  </a>
  <a href="https://doi.org/10.5281/zenodo.24713498">
    <img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24713498.svg" alt="DOI 10.5281/zenodo.24713498" />
  </a>
  <a href="https://orcid.org/0009-0004-8376-4387">
    <img src="https://img.shields.io/badge/ORCID-0009--0004--8376--4387-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID 0009-0004-8376-4387" />
  </a>
  <a href="https://erich-friedman.github.io/packing/cubincub/">
    <img src="https://img.shields.io/badge/Cubes_in_Cubes-Live_Credited-0D1117?style=flat-square&color=5CCFE6&labelColor=161B22" alt="Erich Friedman Cubes in Cubes" />
  </a>
  <a href="https://oeis.org/A212334">
    <img src="https://img.shields.io/badge/OEIS-A212334_%26_A189202_Live-0D1117?style=flat-square&color=5CCFE6&labelColor=161B22" alt="OEIS A212334 and A189202" />
  </a>
  <a href="https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7">
    <img src="https://img.shields.io/badge/Lean_4_DeepMind_PRs-16_upstream-0D1117?style=flat-square&color=D98A4E&labelColor=161B22" alt="google-deepmind/formal-conjectures PRs" />
  </a>
  <a href="https://github.com/l4rp7/vexil">
    <img src="https://img.shields.io/badge/Vexil-v0.9.0-0D1117?style=flat-square&logo=rust&logoColor=D98A4E&labelColor=161B22" alt="Vexil v0.9.0" />
  </a>
</p>

---

**Shlok Bendkule** (`l4rp7`) is an independent researcher working on **original open-problem mathematics** (discrete geometry, additive combinatorics, Ramsey theory, fast matrix multiplication, coding theory, sphere/circle packing, covering designs, graph theory, and OEIS conjectures), **Lean 4 formalizations**, and **zero-dependency Rust AI systems**.

### Original Open-Problem Records — Shlok Bendkule (Verified Dec 2026)

Strictly original, independently verified records and conjecture resolutions (kept separate from Lean 4 formalizations below):

| Domain | Problem / Registry | Verified Original Records (Shlok Bendkule) | Links |
| :--- | :--- | :--- | :--- |
| **Discrete Geometry** | **Erich Friedman *Cubes in Cubes*** | Live-credited `n = 35, 36, 77–86, 146–156, 247–258, 389–397, 561–584`, plus newly verified `n = 748–751` ($s = 4+4\sqrt{2}$) and `n = 793–820` ($s = 9+2\sqrt{2}/3$) | [Erich Friedman Live](https://erich-friedman.github.io/packing/cubincub/) · [Preprint PDF](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_Cubes_in_Cubes_Quadratic_Packing.pdf) |
| **Number Theory** | **OEIS (Accepted Live)** | **`A212334`** (Peter Bala conjecture) and **`A189202`** (Vladimir Shevelev conjecture) accepted live on OEIS | [OEIS A212334](https://oeis.org/A212334) · [OEIS A189202](https://oeis.org/A189202) · [Proofs](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/OEIS_Comments_Dec2026.md) |
| **Additive Combinatorics** | **Van der Waerden Numbers** | **$W(3,8) \ge 494{,}286$** (+107.3% over 19-yr 2007 record), **$W(3,7) \ge 70{,}361$** (+44.1% over 15-yr 2011 record), **$W(8,4) \ge 14{,}504$**, **$W(9,4) \ge 29{,}602$**, **$W(10,4) \ge 48{,}903$** | [`leaps-in-bounds` PR #242](https://github.com/daniel-munro/leaps-in-bounds/pull/242) · [`ramsey_vdw_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/ramsey_vdw_dec2026) |
| **Ramsey Theory** | **Classical Ramsey** | **$R(7,15) \ge 589$** (+36 over previous 553 bound, 588-vertex 274-regular circulant graph) | [`leaps-in-bounds` PR #241](https://github.com/daniel-munro/leaps-in-bounds/pull/241) · [`ramsey_vdw_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/ramsey_vdw_dec2026) |
| **Algebraic Complexity** | **Fast Matrix Multiplication** | **19 exact rank records** (including **6 new $\mathbb{Q}$ records saving 375 multiplications**), 0 errors across Brent tensor equations | [`fmm_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/fmm_dec2026) · [Verifier](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/fmm_dec2026/verify_fmm_records.py) |
| **Coding Theory** | **CodeTables.de ($\text{GF}(5)$)** | **$[84, 9, 55]_5$**, **$[83, 9, 54]_5$**, and **$[80, 9, 52]_5$** (exhaustive minimum-distance verification over all $5^9$ codewords) | [Magma Code](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/codetables_gf5_84_9_55.magma) · [Verifier](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_codetables_gf5_84_9_55.py) |
| **Packing Geometry** | **Packomania** | **`crc_700`** ($N = 50, 63, 67$) and **6D `hsp6`** ($N = 151$), verified to 65-digit `mpmath` precision | [Coordinates](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/packomania_crc700_N50_N63_N67.txt) · [Verifier](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_packomania_crc700.py) |
| **Combinatorial Designs** | **La Jolla Covering Repository (LJCR)** | **$C(45, 14, 3) \le 58$** (improving 59 → 58; `0 / 14,190` uncovered triples) | [Blocks](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/ljcr_C_45_14_3_b58.txt) · [Verifier](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_ljcr_C_45_14_3_b58.py) |
| **Graph Theory** | ***Written on the Wall II* (Graffiti.pc)** | **Conjectures 290, 432b, and 241** resolved | [#290 PDF](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_WOWII_Conjecture_290_LaTeX.pdf) · [#432b PDF](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_WOWII_Conjecture_432b_LaTeX.pdf) · [Archive](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026) |

---

### Lean 4 Formalizations (Separate from Original Open-Problem Records)

- **65 Kernel-Verified Theorems (`0 sorry`)** — Formalized in Lean 4.33.1 / Mathlib with standard axioms only (`[propext, Classical.choice, Quot.sound]`), archived on Zenodo ([`10.5281/zenodo.24713498`](https://doi.org/10.5281/zenodo.24713498)) under ORCID [`0009-0004-8376-4387`](https://orcid.org/0009-0004-8376-4387).
- **16 Upstream PRs to [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7)** — Covering Erdős problems, OEIS sequences, arXiv papers, and classical results.
- **Standalone Proof & Witness Archive ([`l4rp7/formal-conjectures-proofs`](https://github.com/l4rp7/formal-conjectures-proofs))** — Full reproducible Lean 4 proofs, Ramsey/VdW & FMM witnesses, SAT/exact verifiers, and open-problem resolutions.

### AI Systems & Compilers

- **[Vexil v0.9.0 (`l4rp7/vexil`)](https://github.com/l4rp7/vexil)** — AI-native programming language and compiler built from **13 zero-dependency Rust crates** with a self-hosting lexer, parser, and C11 codegen backend (`74/74` Rust tests, `29/29` E2E tests, **100% 30-case Oracle Eval @ `0.71 ms`**).
- **[`ternary-rust-lab` (`l4rp7/ternary-rust-lab`)](https://github.com/l4rp7/ternary-rust-lab)** — Pure-Rust 1.58-bit ternary training and inference engine using hand-written **AVX2/FMA** add/sub kernels hitting **`11,098 tok/s`** and a **`6.05×` STE speedup**, with packed 2-bit `.t158` serialization (`0.00e0` `.fp32` parity).

---

<p align="center">
  <sub>Shlok Bendkule (l4rp7) · <a href="https://l4rp7.github.io/">l4rp7.github.io</a> · <a href="https://orcid.org/0009-0004-8376-4387">ORCID</a> · <a href="https://doi.org/10.5281/zenodo.24713498">Zenodo</a></sub>
</p>

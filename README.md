<p align="center">
  <img src="./assets/banner.png" alt="Shlok Bendkule — Systems & Formal Mathematics" width="100%" />
</p>

<h1 align="center">Shlok Bendkule</h1>

<p align="center">
  <strong>Independent Researcher</strong> &nbsp;·&nbsp; Lean 4 Formal Mathematics &nbsp;·&nbsp; Ramsey &amp; Fast Matrix Multiplication &nbsp;·&nbsp; Discrete Geometry &amp; Coding Theory &nbsp;·&nbsp; AI Systems &amp; Compilers
</p>

<p align="center">
  <a href="https://l4rp7.github.io/">
    <img src="https://img.shields.io/badge/Research_Portfolio-l4rp7.github.io-38bdf8?style=flat-square" alt="Research Portfolio" />
  </a>
  <a href="https://doi.org/10.5281/zenodo.24713498">
    <img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24713498.svg" alt="DOI 10.5281/zenodo.24713498" />
  </a>
  <a href="https://orcid.org/0009-0004-8376-4387">
    <img src="https://img.shields.io/badge/ORCID-0009--0004--8376--4387-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID 0009-0004-8376-4387" />
  </a>
  <a href="https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7">
    <img src="https://img.shields.io/badge/DeepMind%20PRs-16%20upstream-0D1117?style=flat-square&color=D98A4E&labelColor=161B22" alt="google-deepmind/formal-conjectures PRs" />
  </a>
  <a href="https://github.com/l4rp7/vexil">
    <img src="https://img.shields.io/badge/Vexil-v0.9.0-0D1117?style=flat-square&logo=rust&logoColor=D98A4E&labelColor=161B22" alt="Vexil v0.9.0" />
  </a>
  <a href="https://github.com/l4rp7/ternary-rust-lab">
    <img src="https://img.shields.io/badge/Rust-ternary--rust--lab-0D1117?style=flat-square&logo=rust&logoColor=D98A4E&labelColor=161B22" alt="ternary-rust-lab" />
  </a>
  <a href="https://oeis.org/search?q=Shlok+Bendkule">
    <img src="https://img.shields.io/badge/OEIS-7%20Conjectures%20Resolved-0D1117?style=flat-square&color=5CCFE6&labelColor=161B22" alt="OEIS" />
  </a>
</p>

---

Independent researcher working across **Lean 4 formal verification**, **open problems in Ramsey theory, fast matrix multiplication, discrete geometry, coding theory, combinatorial designs, graph theory, and number theory**, and **low-level AI systems & compilers** in zero-dependency Rust.

### Research & Systems Overview (Release `v1.4.0` · Dec 2026)

| Track | Primary Work | Stack | Verified Milestones |
| :--- | :--- | :--- | :--- |
| **Ramsey & Van der Waerden** | [`leaps-in-bounds` PR #241](https://github.com/daniel-munro/leaps-in-bounds/pull/241) · [PR #242](https://github.com/daniel-munro/leaps-in-bounds/pull/242) · [`ramsey_vdw_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/ramsey_vdw_dec2026) | `Graph6` `Exact Verifier` | **4 world records**: $R(7,15) \ge 589$ (+36), $W(8,4) \ge 14{,}504$ (+2,636 / +22.2%), $W(9,4) \ge 29{,}602$ (+108), $W(10,4) \ge 48{,}903$ (+3) |
| **Fast Matrix Multiplication** | [`fmm_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/fmm_dec2026) · [`verify_fmm_records.py`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/fmm_dec2026/verify_fmm_records.py) | `2-adic Hensel` `Brent Tensors` | **13 world records** (191.1M Brent eqs, 0 errors): $\langle 6,16,25 \rangle : 1496$ ($\mathbb{Q}$), 9 over $\mathbb{Z}_T$, $\langle 6,10,25 \rangle : 960$ ($\mathbb{Z}[1/2]$), 2 over $\mathbb{F}_2$ |
| **Formal Mathematics** | [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7) · [`formal-conjectures-proofs`](https://github.com/l4rp7/formal-conjectures-proofs/releases/tag/v1.4.0) | `Lean 4` `Mathlib` | **65 verified theorems** (`0 sorry`), **16 upstream DeepMind PRs**, Zenodo [`10.5281/zenodo.24713498`](https://doi.org/10.5281/zenodo.24713498) |
| **Discrete Geometry** | [*Cubes in Cubes*](https://erich-friedman.github.io/packing/cubincub/) · [Unified Preprint](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_Cubes_in_Cubes_Quadratic_Packing.pdf) · **Packomania (`crc_700`)** | `SAT` `mpmath` `Exact Geometry` | **5 live cube-packing records** (`n=35..258`) + `n=397, 584` scaling · **3 live `crc_700` circle records** (`N=50, 63, 67`, 65-digit verified) |
| **Coding Theory & Designs** | **CodeTables.de ($\mathbb{F}_5$)** · **La Jolla Covering Repository (LJCR)** | `Magma` `Exhaustive Verifiers` | **2 live $\mathbb{F}_5$ code records** (`[84, 9, 55]_5`, `[83, 9, 54]_5`) · **LJCR** $C(45, 14, 3) \le 58$ (`0 / 14,190` uncovered triples) |
| **Graph Theory** | *Written on the Wall II* (Graffiti.pc) · [`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026) | `Lean 4` `Graph Theory` | **2 open conjectures proved**: Conjecture 290 (2007) & Conjecture 432b (2010, verified across 31,826 graphs) |
| **Number Theory (OEIS)** | [`OEIS`](https://oeis.org/search?q=Shlok+Bendkule) · [`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026) | `Lean 4` `OEIS` | **7 open conjectures resolved**: `A189202`, `A228885`, `A074216`, `A060264`, `A059442` (disproved), `A239455`, `A179929` |
| **Compilers & AI Systems** | [`l4rp7/vexil`](https://github.com/l4rp7/vexil) · [`l4rp7/ternary-rust-lab`](https://github.com/l4rp7/ternary-rust-lab) | `Rust` `C11` `AVX2/FMA` | **Vexil v0.9.0** (13 zero-dep crates, 100% Oracle Eval @ `0.71 ms`) · **ternary-rust-lab** (`11,098 tok/s`, `6.05×` STE speedup) |

---

### Ramsey Theory & Van der Waerden World Records (Release `v1.4.0`)

Four new lower-bound records archived in [`ramsey_vdw_dec2026/`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/ramsey_vdw_dec2026) with exact witnesses and independent verifier ([`verify_ramsey_vdw.py`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/ramsey_vdw_dec2026/verify_ramsey_vdw.py)):

- **$R(7, 15) \ge 589$** (beats `553` by **+36**) — 588-vertex 274-regular circulant graph ([`leaps-in-bounds` PR #241](https://github.com/daniel-munro/leaps-in-bounds/pull/241)).
- **$W(8, 4) \ge 14{,}504$** (beats `11,868` by **+2,636, +22.2%**), **$W(9, 4) \ge 29{,}602$** (+108), and **$W(10, 4) \ge 48{,}903$** (+3) — 0 monochromatic 4-APs ([`leaps-in-bounds` PR #242](https://github.com/daniel-munro/leaps-in-bounds/pull/242)).

### Fast Matrix Multiplication World Records (Release `v1.4.0`)

Thirteen exact bilinear matrix multiplication schemes archived in [`fmm_dec2026/`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/fmm_dec2026) and exhaustively verified with 0 errors across all 191,100,616 Brent tensor equations ([`verify_fmm_records.py`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/fmm_dec2026/verify_fmm_records.py)):

- **Characteristic-0 ($\mathbb{Q}$ via 2-adic Hensel lift)**: $\langle 6, 16, 25 \rangle : 1496$ (&minus;2).
- **Characteristic-0 ($\mathbb{Z}_T = \{-1, 0, 1\}$, 9 records)**: $\langle 4, 15, 23 \rangle : 905$ (&minus;7), $\langle 4, 18, 23 \rangle : 1075$ (&minus;9), $\langle 4, 21, 26 \rangle : 1415$ (&minus;7), $\langle 10, 17, 30 \rangle : 3065$ (&minus;16), $\langle 10, 18, 29 \rangle : 3100$ (&minus;20), $\langle 10, 18, 31 \rangle : 3300$ (&minus;20), $\langle 10, 21, 23 \rangle : 2885$ (&minus;23), $\langle 10, 19, 27 \rangle : 3075$ (&minus;29), $\langle 10, 19, 30 \rangle : 3400$ (&minus;32).
- **Characteristic-0 ($\mathbb{Z}[1/2]$)**: $\langle 6, 10, 25 \rangle : 960$ (&minus;6).
- **Finite field ($\mathbb{F}_2$)**: $\langle 8, 8, 12 \rangle : 500$ (&minus;4) and $\langle 10, 16, 16 \rangle : 1555$ (&minus;5).

### Formal Mathematics (Lean 4)

- **65 Kernel-Verified Theorems (`0 sorry`)** — Formalized in Lean 4 / Mathlib with standard axioms only (`[propext, Classical.choice, Quot.sound]`), archived on Zenodo ([`10.5281/zenodo.24713498`](https://doi.org/10.5281/zenodo.24713498)) under ORCID [`0009-0004-8376-4387`](https://orcid.org/0009-0004-8376-4387).
- **16 Upstream PRs to [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7)** — Spanning Erdős problems, OEIS conjectures, arXiv open problems, graph theory, and classical theorems.
- **Standalone Proof Archive ([`l4rp7/formal-conjectures-proofs` · Release `v1.4.0`](https://github.com/l4rp7/formal-conjectures-proofs/releases/tag/v1.4.0))** — Full reproducible Lean 4 proofs, Ramsey/VdW & FMM witnesses, SAT/exact verifiers, and open-problem resolutions ([`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026)).

### Discrete Geometry — *Cubes in Cubes* & Unified Preprint (Live-Credited Dec 2026)

5 exact SAT-verified world records live-credited on Erich Friedman's [*Cubes in Cubes*](https://erich-friedman.github.io/packing/cubincub/) archive, plus quadratic scaling packings `n = 397, 584` and the unified preprint ([`2026_Cubes_in_Cubes_Quadratic_Packing.pdf`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_Cubes_in_Cubes_Quadratic_Packing.pdf)):

| Unit Cubes $n$ | Container Side Length $s(n)$ | Result |
| :--- | :--- | :--- |
| `n = 35` | `3.88758888` | Tightened world record |
| `n = 36` | `3 + 2√2/3` | Exact SAT-verified world record |
| `n = 86` | `4 + 2√2/3` | Exact SAT-verified world record |
| `n = 156` | `5 + 2√2/3` | Exact SAT-verified world record |
| `n = 258` | `6 + 2√2/3` | Exact SAT-verified world record |
| `n = 397` (`m = 7`) | `7 + 2√2/3` | Exact SAT-verified quadratic packing ([verifier](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_397_cubes_exact.py)) |
| `n = 584` (`m = 8`) | `8 + 2√2/3` | Exact SAT-verified quadratic packing ([verifier](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_584_cubes_exact.py)) |

- **Quadratic Scaling Construction:** $m^3 + 6\lfloor(m-1)^2/4\rfloor$ unit cubes in side length $m + 2\sqrt{2}/3$.

### Circle Packing, Coding Theory & Combinatorial Designs (Release `v1.3.0`)

- **Packomania (`crc_700`)** — **3 new live records** ($N = 50, 63, 67$) independently verified to 65-digit `mpmath` precision ([`packomania_crc700_N50_N63_N67.txt`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/packomania_crc700_N50_N63_N67.txt) · [`verify_packomania_crc700.py`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_packomania_crc700.py)).
- **CodeTables.de ($\mathbb{F}_5$)** — **2 new live lower-bound records** ($[84, 9, 55]_5$ and $[83, 9, 54]_5$), confirmed by exhaustive minimum-distance verification ([`codetables_gf5_84_9_55.magma`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/codetables_gf5_84_9_55.magma) · [`verify_codetables_gf5_84_9_55.py`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_codetables_gf5_84_9_55.py)).
- **La Jolla Covering Repository (LJCR)** — **$C(45, 14, 3) \le 58$** (`0 / 14,190` uncovered triples, improving the LJCR upper bound from `59`) ([`ljcr_C_45_14_3_b58.txt`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/ljcr_C_45_14_3_b58.txt) · [`verify_ljcr_C_45_14_3_b58.py`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_ljcr_C_45_14_3_b58.py)).

### Graph Theory — *Written on the Wall II* (Graffiti.pc)

2 open conjectures from DeLaViña's *Written on the Wall II* proved ([`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026)):

- **Conjecture 290 (2007)** — Proved $\gamma_t(G) \le k \cdot \Delta(G)$ ([`#290 PDF`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_WOWII_Conjecture_290_LaTeX.pdf)).
- **Conjecture 432b (2010)** — Proved independent domination bound, computationally verified across `31,826` graphs ([`#432b PDF`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_WOWII_Conjecture_432b_LaTeX.pdf)).

### Number Theory & Combinatorics (OEIS)

7 open OEIS conjectures resolved ([`OEIS_Comments_Dec2026.md`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/OEIS_Comments_Dec2026.md)):

- [`A189202`](https://oeis.org/A189202) · [`A228885`](https://oeis.org/A228885) · [`A074216`](https://oeis.org/A074216) · [`A060264`](https://oeis.org/A060264) · [`A059442`](https://oeis.org/A059442) *(disproved)* · [`A239455`](https://oeis.org/A239455) · [`A179929`](https://oeis.org/A179929)

### AI Systems & Compilers

- **[Vexil v0.9.0 (`l4rp7/vexil`)](https://github.com/l4rp7/vexil)** — AI-native programming language and compiler built from **13 zero-dependency Rust crates** with a self-hosting lexer, parser, and C11 codegen backend. Green CI with `74/74` Rust unit tests, `29/29` E2E tests, and **100% 30-case Oracle Eval @ `0.71 ms`**.
- **[`ternary-rust-lab` (`l4rp7/ternary-rust-lab`)](https://github.com/l4rp7/ternary-rust-lab)** — Pure-Rust 1.58-bit ternary training and inference engine using hand-written **AVX2/FMA** add/sub kernels hitting **`11,098 tok/s`** and a **`6.05×` STE speedup**, with packed 2-bit `.t158` serialization (`0.00e0` `.fp32` parity) and looped `TernaryWaveLoop` / `NS-MoE-RSI` research.

---

<p align="center">
  <sub>Lean 4 · Rust · C11 · AVX2/FMA · SAT · Formal Systems · <a href="https://l4rp7.github.io/">l4rp7.github.io</a></sub>
</p>

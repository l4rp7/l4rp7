<p align="center">
  <img src="./assets/banner.png" alt="Shlok Bendkule — Systems & Formal Mathematics" width="100%" />
</p>

<h1 align="center">Shlok Bendkule</h1>

<p align="center">
  <strong>Independent Researcher</strong> &nbsp;·&nbsp; Lean 4 Formal Mathematics &nbsp;·&nbsp; Discrete Geometry &amp; Graph Theory &nbsp;·&nbsp; AI Systems &amp; Compilers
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

Independent researcher working across **Lean 4 formal verification**, **open problems in discrete geometry, graph theory, and number theory**, and **low-level AI systems & compilers** in zero-dependency Rust.

### Research & Systems Overview (Dec 2026)

| Track | Primary Work | Stack | Verified Milestones |
| :--- | :--- | :--- | :--- |
| **Formal Mathematics** | [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7) · [`formal-conjectures-proofs`](https://github.com/l4rp7/formal-conjectures-proofs) | `Lean 4` `Mathlib` | **65 verified theorems** (`0 sorry`), **16 upstream DeepMind PRs**, Zenodo [`10.5281/zenodo.24713498`](https://doi.org/10.5281/zenodo.24713498) |
| **Discrete Geometry** | [*Cubes in Cubes*](https://erich-friedman.github.io/packing/cubincub/) · [`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026) | `SAT` `Exact Geometry` | **5 exact SAT-verified world records** (live-credited Dec 2026) + quadratic scaling family `m³ + 6⌊(m−1)²/4⌋` |
| **Graph Theory** | *Written on the Wall II* (Graffiti.pc) · [`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026) | `Lean 4` `Graph Theory` | **2 open conjectures proved**: Conjecture 290 (2007) & Conjecture 432b (2010, verified across 31,826 graphs) |
| **Number Theory (OEIS)** | [`OEIS`](https://oeis.org/search?q=Shlok+Bendkule) · [`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026) | `Lean 4` `OEIS` | **7 open conjectures resolved**: `A189202`, `A228885`, `A074216`, `A060264`, `A059442` (disproved), `A239455`, `A179929` |
| **Compilers & AI Systems** | [`l4rp7/vexil`](https://github.com/l4rp7/vexil) · [`l4rp7/ternary-rust-lab`](https://github.com/l4rp7/ternary-rust-lab) | `Rust` `C11` `AVX2/FMA` | **Vexil v0.9.0** (13 zero-dep crates, 100% Oracle Eval @ `0.71 ms`) · **ternary-rust-lab** (`11,098 tok/s`, `6.05×` STE speedup) |

---

### Formal Mathematics (Lean 4)

- **65 Kernel-Verified Theorems (`0 sorry`)** — Formalized in Lean 4 / Mathlib with standard axioms only (`[propext, Classical.choice, Quot.sound]`), archived on Zenodo ([`10.5281/zenodo.24713498`](https://doi.org/10.5281/zenodo.24713498)) under ORCID [`0009-0004-8376-4387`](https://orcid.org/0009-0004-8376-4387).
- **16 Upstream PRs to [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7)** — Spanning Erdős problems, OEIS conjectures, arXiv open problems, graph theory, and classical theorems.
- **Standalone Proof Archive ([`l4rp7/formal-conjectures-proofs`](https://github.com/l4rp7/formal-conjectures-proofs))** — Full reproducible Lean 4 proofs, SAT witnesses, and open-problem resolutions ([`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026)).

### Discrete Geometry — *Cubes in Cubes* (Live-Credited Dec 2026)

5 exact SAT-verified world records live-credited on Erich Friedman's [*Cubes in Cubes*](https://erich-friedman.github.io/packing/cubincub/) archive (proofs & witnesses in [`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026)):

| Unit Cubes $n$ | Container Side Length $s(n)$ | Result |
| :--- | :--- | :--- |
| `n = 35` | `3.88758888` | Tightened world record |
| `n = 36` | `3 + 2√2/3` | Exact SAT-verified world record |
| `n = 86` | `4 + 2√2/3` | Exact SAT-verified world record |
| `n = 156` | `5 + 2√2/3` | Exact SAT-verified world record |
| `n = 258` | `6 + 2√2/3` | Exact SAT-verified world record |

- **Quadratic Scaling Construction:** $m^3 + 6\lfloor(m-1)^2/4\rfloor$ unit cubes in side length $m + 2\sqrt{2}/3$ — yielding `397` for `m = 7` and `584` for `m = 8`.

### Graph Theory — *Written on the Wall II* (Graffiti.pc)

2 open conjectures from DeLaViña's *Written on the Wall II* proved ([`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026)):

- **Conjecture 290 (2007)** — Proved $\gamma_t(G) \le k \cdot \Delta(G)$.
- **Conjecture 432b (2010)** — Proved independent domination bound, computationally verified across `31,826` graphs.

### Number Theory & Combinatorics (OEIS)

7 open OEIS conjectures resolved ([`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026)):

- [`A189202`](https://oeis.org/A189202) · [`A228885`](https://oeis.org/A228885) · [`A074216`](https://oeis.org/A074216) · [`A060264`](https://oeis.org/A060264) · [`A059442`](https://oeis.org/A059442) *(disproved)* · [`A239455`](https://oeis.org/A239455) · [`A179929`](https://oeis.org/A179929)

### AI Systems & Compilers

- **[Vexil v0.9.0 (`l4rp7/vexil`)](https://github.com/l4rp7/vexil)** — AI-native programming language and compiler built from **13 zero-dependency Rust crates** with a self-hosting lexer, parser, and C11 codegen backend. Green CI with `74/74` Rust unit tests, `29/29` E2E tests, and **100% 30-case Oracle Eval @ `0.71 ms`**.
- **[`ternary-rust-lab` (`l4rp7/ternary-rust-lab`)](https://github.com/l4rp7/ternary-rust-lab)** — Pure-Rust 1.58-bit ternary training and inference engine using hand-written **AVX2/FMA** add/sub kernels hitting **`11,098 tok/s`** and a **`6.05×` STE speedup**, with packed 2-bit `.t158` serialization (`0.00e0` `.fp32` parity) and looped `TernaryWaveLoop` / `NS-MoE-RSI` research.

---

<p align="center">
  <sub>Lean 4 · Rust · C11 · AVX2/FMA · SAT · Formal Systems · <a href="https://l4rp7.github.io/">l4rp7.github.io</a></sub>
</p>

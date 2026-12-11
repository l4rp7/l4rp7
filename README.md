<p align="center">
  <img src="./assets/banner.png" alt="Shlok Bendkule — Systems & Formal Mathematics" width="100%" />
</p>

<h1 align="center">Shlok Bendkule</h1>

<p align="center">
  <strong>AI Systems &amp; Formal Verification Researcher</strong> &nbsp;·&nbsp; Local Recursive Self-Improvement &nbsp;·&nbsp; LLM Reasoning &nbsp;·&nbsp; Lean 4 &amp; Open-Problem Mathematics &nbsp;·&nbsp; Zero-Dependency Rust
</p>

<p align="center">
  <a href="https://l4rp7.github.io/">
    <img src="https://img.shields.io/badge/Research_Portfolio-l4rp7.github.io-38bdf8?style=flat-square" alt="Research Portfolio" />
  </a>
  <a href="https://doi.org/10.5281/zenodo.24713497">
    <img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24713497.svg" alt="DOI 10.5281/zenodo.24713497" />
  </a>
  <a href="https://aixiv.online/abs/2612.02722">
    <img src="https://img.shields.io/badge/aiXiv-2612.02722-B91C1C?style=flat-square" alt="aiXiv:2612.02722" />
  </a>
  <a href="https://orcid.org/0009-0004-8376-4387">
    <img src="https://img.shields.io/badge/ORCID-0009--0004--8376--4387-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID 0009-0004-8376-4387" />
  </a>
  <a href="https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7">
    <img src="https://img.shields.io/badge/DeepMind%20PRs-16%20upstream-0D1117?style=flat-square&color=D98A4E&labelColor=161B22" alt="google-deepmind/formal-conjectures PRs" />
  </a>
  <a href="https://github.com/l4rp7/vexil">
    <img src="https://img.shields.io/badge/Vexil-v0.9.1-0D1117?style=flat-square&logo=rust&logoColor=D98A4E&labelColor=161B22" alt="Vexil v0.9.1" />
  </a>
  <a href="https://github.com/l4rp7/ternary-rust-lab">
    <img src="https://img.shields.io/badge/Rust-ternary--rust--lab-0D1117?style=flat-square&logo=rust&logoColor=D98A4E&labelColor=161B22" alt="ternary-rust-lab" />
  </a>
  <a href="https://oeis.org/search?q=Shlok+Bendkule">
    <img src="https://img.shields.io/badge/OEIS-A212334%20%7C%20A189202%20%7C%20A086766%20LIVE-0D1117?style=flat-square&color=5CCFE6&labelColor=161B22" alt="OEIS Live Proofs" />
  </a>
</p>

---

Independent researcher working across **Lean 4 formal verification**, **open problems in Ramsey theory, fast matrix multiplication, discrete geometry, coding theory, combinatorial designs, graph theory, and number theory**, and **low-level AI systems & compilers** in zero-dependency Rust.

### AI Systems, Reasoning & Compilers

| Project | Role | Stack | Verified Highlights |
| :--- | :--- | :--- | :--- |
| **[`ns-rsi` (`v0.5.1`)](https://github.com/l4rp7/ns-rsi)** · [DOI](https://doi.org/10.5281/zenodo.25083205) | Local Recursive Self-Improvement Daemon | `Python` `PyTorch` `GGUF` `LoRA` | **2&times; held-out `Pass@4` (12.50% vs. 6.25%)** on `Qwen2.5-1.5B-Instruct` with `9.58e-14` null-space residual, `<5ms` Shadow-Adapter hot-swap, and pure-Python GGUF v3 export (`ollama` / `llama.cpp`) |
| **[`cognitive-debiasing`](https://github.com/l4rp7/cognitive-debiasing)** | Zero-Bloat LLM Reasoning Skill | `SKILL.md` `AGENTS.md` `.cursorrules` | **~180-token silent skill** neutralizing sycophancy, anchoring, sunk-cost loops, and framing bias with **25–30% shorter replies** and zero psychology jargon |
| **[`eidolyn` (`v0.1.0`)](https://github.com/l4rp7/eidolyn)** · [DOI](https://doi.org/10.5281/zenodo.25083226) | Local AI Game NPC Runtime | `Rust` `Gemma 4 E2B` `Kokoro-82M` | `~1.9 GB` VRAM local NPC sidecar for Unity, Unreal & Godot with 5W spatial episodic memory and zero-VRAM `40 fps` lip-sync |
| **[`ternary-rust-lab` (`v0.2.0`)](https://github.com/l4rp7/ternary-rust-lab)** · [DOI](https://doi.org/10.5281/zenodo.25083207) | 1.58-Bit Ternary Neural Engine | `Rust` `AVX2/FMA` | Hand-written SIMD add/sub kernels hitting **`11,098 tok/s`** and **`6.05&times;` STE speedup** with exact `.fp32` parity |
| **[`vexil` (`v0.9.1`)](https://github.com/l4rp7/vexil)** · [DOI](https://doi.org/10.5281/zenodo.25083221) | AI-Native Systems Language & Compiler | `Rust` `C11` `WASM 2.0` | **13 zero-dependency crates**, self-hosting lexer/parser, **100% 30-case Oracle Eval @ `0.71 ms`** |
| **[`pq-lattice-rs` (`v0.1.0`)](https://github.com/l4rp7/pq-lattice-rs)** · [DOI](https://doi.org/10.5281/zenodo.25083212) | Post-Quantum Crypto Crate | `Rust` `AVX2` | Zero-dependency pure-Rust NIST FIPS 204 **ML-DSA-65** & integer-only **FN-DSA / Falcon-512** verification and SIMD NTT benchmarks |
| **[`crlem-v2` (`v0.3.1-alpha`)](https://github.com/l4rp7/crlem-v2)** | $E_8$ Lattice Episodic Memory | `Python` `PyTorch` `CSR` | Training-free exact 3-probe $E_8$ Gosset lattice memory targeting `10M` tokens in `1.491 GiB` VRAM *(CPU-verified core; T4 GPU receipts pending)* |

---

### Research & Systems Overview (Release `v1.6.0` · Dec 11, 2026)

| Track | Primary Work | Stack | Verified Milestones |
| :--- | :--- | :--- | :--- |
| **Erdős Problem #301** | [`erdos-301/`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/erdos-301) · [DOI `v1.6.0`](https://doi.org/10.5281/zenodo.25083203) | `C++ / Python` `Exact Verifier` | **New world-record asymptotic upper bound**: $f(N) \le (192041/244608 + o(1))N \approx 0.78509697\,N$ on $M = 1{,}441{,}440$ (dual-verified) |
| **Ramsey & Van der Waerden** | [`ramsey_vdw_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/ramsey_vdw_dec2026) · [`leaps-in-bounds` #241](https://github.com/daniel-munro/leaps-in-bounds/pull/241) · [#242](https://github.com/daniel-munro/leaps-in-bounds/pull/242) | `Graph6` `C++ / Python Verifiers` | **7 world records**: $W(3,8)\ge 494{,}286$ (+107.3%), $W(3,7)\ge 70{,}361$ (+44.1%), $R(6,14)\ge 339$ (+5 / +45 lit.), $R(7,15)\ge 589$ (+36), $W(8..10,4)$ |
| **Fast Matrix Multiplication** | [`fmm_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/fmm_dec2026) · [`verify_fmm_records_l4rp7.py`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/fmm_dec2026/verify_fmm_records_l4rp7.py) | `LITA` `3-Prime CRT` `2-adic Hensel` | **19 world records**: **6 new $\mathbb{Q}$ records** (up to **&minus;102** on $\langle 18,20,20\rangle : 3892$) + 13 `v1.4.0` records ($\mathbb{Q}, \mathbb{Z}_T, \mathbb{Z}[1/2], \mathbb{F}_2$) |
| **Formal Mathematics** | [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7) · [`formal-conjectures-proofs` `v1.6.0`](https://github.com/l4rp7/formal-conjectures-proofs/releases/tag/v1.6.0) · [`frontier-math-harness` DOI](https://doi.org/10.5281/zenodo.25083216) | `Lean 4` `Mathlib` | **65 verified theorems** (`0 sorry`), **16 upstream DeepMind PRs**, Zenodo [`10.5281/zenodo.24713497`](https://doi.org/10.5281/zenodo.24713497) |
| **Discrete Geometry** | [*Cubes in Cubes*](https://erich-friedman.github.io/packing/cubincub/) · [Unified Preprint](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_Cubes_in_Cubes_Quadratic_Packing.pdf) · **Packomania (`hsp6` & `crc_700`)** | `SAT` `Q(√2)` `mpmath 65d` | **Cubes in Cubes `n=35..820`** (new **`n=748–751`** at $4+4\sqrt{2}$ & **`n=820`** at $9+2\sqrt{2}/3$) · **4 Packomania records** (new 6D **`hsp6 N=151`** + `crc_700 N=50,63,67`) |
| **Coding Theory & Designs** | **CodeTables.de ($\mathbb{F}_5$)** · **La Jolla Covering Repository (LJCR)** | `Quasi-Cyclic` `C++ / Python` | **3 $\mathbb{F}_5$ code records** (new **`[80,9,52]_5`**, 18.5-yr-old bound + `[84,9,55]_5`, `[83,9,54]_5`) · **2 LJCR records** (new **`C(28,13,4)≤53`** + `C(45,14,3)≤58`) |
| **Graph Theory** | *Written on the Wall II* (Graffiti.pc) · [`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026) | `Graph Theory` `Exact Verifier` | **3 open conjectures proved**: **Conjecture 241** (2007, open 19+ yrs), **Conjecture 290** (2007) & **Conjecture 432b** (2010, 31,826 graphs verified) |
| **Number Theory (OEIS)** | [`OEIS`](https://oeis.org/search?q=Shlok+Bendkule) · [`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026) | `Lean 4` `OEIS` | **ACCEPTED & LIVE on OEIS**: [`A212334`](https://oeis.org/A212334), [`A189202`](https://oeis.org/A189202), [`A086766`](https://oeis.org/A086766) · plus `A228885`, `A074216`, `A060264`, `A059442` (disproved), `A239455`, `A179929` |
| **Compilers & AI Systems** | [`l4rp7/vexil`](https://github.com/l4rp7/vexil) · [`l4rp7/ternary-rust-lab`](https://github.com/l4rp7/ternary-rust-lab) | `Rust` `C11` `AVX2/FMA` | **Vexil v0.9.0** (13 zero-dep crates, 100% Oracle Eval @ `0.71 ms`) · **ternary-rust-lab** (`11,098 tok/s`, `6.05×` STE speedup) |

---

### Ramsey Theory & Van der Waerden World Records (Release `v1.5.0`)

Seven lower-bound world records archived in [`ramsey_vdw_dec2026/`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/ramsey_vdw_dec2026) with exact witnesses and independent Python/C++ verifiers:

- **$W(3, 8) \ge 494{,}286$** *(new in `v1.5.0`)* — beats the 19-year-old Herwig et al. (2007) record of `238,401` by **+255,885 (+107.3%, >2×)** via a non-algebraic $q = 43$ polychromatic block product.
- **$W(3, 7) \ge 70{,}361$** *(new in `v1.5.0`)* — beats the 15-year-old SAT@Delft (2011) record of `48,812` by **+21,549 (+44.1%)** via a $q = 19$ polychromatic block product + greedy extension.
- **$R(6, 14) \ge 339$** *(new in `v1.5.0`)* — beats `leaps-in-bounds` `334` by **+5** and literature `294` by **+45**; dual-verified on all 338 vertices by independent Tomita BBMC and Bron–Kerbosch C++ checkers.
- **$R(7, 15) \ge 589$** (+36, [`leaps-in-bounds` PR #241](https://github.com/daniel-munro/leaps-in-bounds/pull/241)), **$W(8, 4) \ge 14{,}504$** (+2,636 / +22.2%), **$W(9, 4) \ge 29{,}602$** (+108), and **$W(10, 4) \ge 48{,}903$** (+3, [`leaps-in-bounds` PR #242](https://github.com/daniel-munro/leaps-in-bounds/pull/242)).

### Fast Matrix Multiplication World Records (Release `v1.5.0`)

Nineteen exact bilinear matrix multiplication schemes archived in [`fmm_dec2026/`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/fmm_dec2026) and exhaustively verified with 0 errors across all exact Brent tensor equations:

- **Characteristic-0 ($\mathbb{Q}$ via LITA Oblique Hyperplane Projection Deletion — 6 new records in `v1.5.0`, 3-prime CRT verified by [`verify_fmm_records_l4rp7.py`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/fmm_dec2026/verify_fmm_records_l4rp7.py))**: $\langle 17, 17, 18 \rangle : 2950$ (**&minus;62**), $\langle 17, 18, 18 \rangle : 2986$ (**&minus;45**), $\langle 18, 19, 20 \rangle : 3852$ (**&minus;26**), $\langle 18, 20, 20 \rangle : 3892$ (**&minus;102**), $\langle 19, 19, 20 \rangle : 3904$ (**&minus;90**), $\langle 19, 20, 20 \rangle : 3944$ (**&minus;50**).
- **Characteristic-0 ($\mathbb{Q}$ via 2-adic Hensel lift)**: $\langle 6, 16, 25 \rangle : 1496$ (&minus;2).
- **Characteristic-0 ($\mathbb{Z}_T = \{-1, 0, 1\}$, 9 records)**: $\langle 4, 15, 23 \rangle : 905$ (&minus;7), $\langle 4, 18, 23 \rangle : 1075$ (&minus;9), $\langle 4, 21, 26 \rangle : 1415$ (&minus;7), $\langle 10, 17, 30 \rangle : 3065$ (&minus;16), $\langle 10, 18, 29 \rangle : 3100$ (&minus;20), $\langle 10, 18, 31 \rangle : 3300$ (&minus;20), $\langle 10, 21, 23 \rangle : 2885$ (&minus;23), $\langle 10, 19, 27 \rangle : 3075$ (&minus;29), $\langle 10, 19, 30 \rangle : 3400$ (&minus;32).
- **Characteristic-0 ($\mathbb{Z}[1/2]$)**: $\langle 6, 10, 25 \rangle : 960$ (&minus;6).
- **Finite field ($\mathbb{F}_2$)**: $\langle 8, 8, 12 \rangle : 500$ (&minus;4) and $\langle 10, 16, 16 \rangle : 1555$ (&minus;5).

### Formal Mathematics (Lean 4)

- **65 Kernel-Verified Theorems (`0 sorry`)** — Formalized in Lean 4 / Mathlib with standard axioms only (`[propext, Classical.choice, Quot.sound]`), archived on Zenodo ([`10.5281/zenodo.24713497`](https://doi.org/10.5281/zenodo.24713497)) under ORCID [`0009-0004-8376-4387`](https://orcid.org/0009-0004-8376-4387).
- **16 Upstream PRs to [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7)** — Spanning Erdős problems, OEIS conjectures, arXiv open problems, graph theory, and classical theorems.
- **Standalone Proof Archive ([`l4rp7/formal-conjectures-proofs` · Release `v1.6.0`](https://github.com/l4rp7/formal-conjectures-proofs/releases/tag/v1.6.0))** — Full reproducible Lean 4 proofs, Ramsey/VdW & FMM witnesses, SAT/exact verifiers, and open-problem resolutions ([`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026)).

### Discrete Geometry — *Cubes in Cubes* & Unified Preprint (Dec 2026)

Exact SAT-verified world records on Erich Friedman's [*Cubes in Cubes*](https://erich-friedman.github.io/packing/cubincub/) archive, plus new `v1.5.0` records **`n = 748–751`** ($s = 4 + 4\sqrt{2}$) and **`n = 820`** ($m = 9$) and the unified preprint ([`2026_Cubes_in_Cubes_Quadratic_Packing.pdf`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_Cubes_in_Cubes_Quadratic_Packing.pdf)):

| Unit Cubes $n$ | Container Side Length $s(n)$ | Result |
| :--- | :--- | :--- |
| `n = 35` | `3.88758888` | Tightened world record (live-credited) |
| `n = 36, 86, 156, 258` | `m + 2√2/3` (`m = 3..6`) | Exact SAT-verified world records (live-credited) |
| `n = 397, 584` | `7 + 2√2/3`, `8 + 2√2/3` | Exact $\mathbb{Q}(\sqrt{2})$ quadratic-family packings (`m = 7, 8`) |
| **`n = 748–751`** *(new)* | **`4 + 4√2 ≈ 9.656854`** | **4 new world records** — beats `9 + 1/√2` by `0.05025` ([verifier](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/cubincub_751_s_4plus4sqrt2_verifier.py)) |
| **`n = 820`** *(new)* | **`9 + 2√2/3 ≈ 9.942809`** | Exact $\mathbb{Q}(\sqrt{2})$ recursive L-shell packing (`m = 9`, [verifier](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_s9_plus_2sqrt2_over_3.py)) |

- **Quadratic Scaling Construction:** $m^3 + 6\lfloor(m-1)^2/4\rfloor$ unit cubes in side length $m + 2\sqrt{2}/3$.

### Sphere/Circle Packing, Coding Theory & Combinatorial Designs (Release `v1.5.0`)

- **Packomania (`hsp6` & `crc_700`)** — **New 6D hypersphere record `hsp6 N = 151`** ($r = 0.296553738962\ldots$, $\Delta r = +2.47 \times 10^{-5}$, 65-digit `mpmath` verified: [`hsp6_151_record_shlok_l4rp7.txt`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/hsp6_151_record_shlok_l4rp7.txt) · [`verifier`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_hsp6_151_65digit_shlok_l4rp7.py)) plus **3 live `crc_700` records** ($N = 50, 63, 67$).
- **CodeTables.de ($\mathbb{F}_5$)** — **New record `[80, 9, 52]_5`** ($A_{52} = 520$, quasi-cyclic index 4 / co-index 20, breaking an 18.5-year-old bound: [`summary`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/proof_summary_80_9_52_F5.md) · [`verifier`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_80_9_52_F5.py)), joining live **`[84, 9, 55]_5`** & **`[83, 9, 54]_5`**.
- **La Jolla Covering Repository (LJCR)** — **New record $C(28, 13, 4) \le 53$** (beats Fadlaoui 2008 bound `54`, `0 / 20,475` uncovered 4-tuples: [`blocks`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/C_28_13_4_B53_blocks.txt) · [`verifier`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_C_28_13_4_B53.py)), joining **$C(45, 14, 3) \le 58$**.

### Graph Theory — *Written on the Wall II* (Graffiti.pc)

3 open conjectures from DeLaViña's *Written on the Wall II* proved ([`open_resolutions_dec2026`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026)):

- **Conjecture 241 (2007, new in `v1.5.0`)** — Proved after 19+ years via a strictly stronger general closed-neighborhood component lower bound for $\gamma_t(G)$ ([`#241 Proof`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/WOWII_Conjecture_241_Proof_Shlok_l4rp7.md) · [`verifier`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/verify_wowii_241.py)).
- **Conjecture 290 (2007)** — Proved $\gamma_t(G) \le k \cdot \Delta(G)$ ([`#290 PDF`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_WOWII_Conjecture_290_LaTeX.pdf)).
- **Conjecture 432b (2010)** — Proved independent domination bound, computationally verified across `31,826` graphs ([`#432b PDF`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/2026_WOWII_Conjecture_432b_LaTeX.pdf)).

### Number Theory & Combinatorics (OEIS)

- **ACCEPTED & LIVE on OEIS**: Shlok Bendkule's proofs on [**`A212334`**](https://oeis.org/A212334), [**`A189202`**](https://oeis.org/A189202), and [**`A086766`**](https://oeis.org/A086766) are now **accepted and live on OEIS**.
- Additional Dec 2026 open OEIS conjecture resolutions ([`OEIS_Comments_Dec2026.md`](https://github.com/l4rp7/formal-conjectures-proofs/blob/main/open_resolutions_dec2026/OEIS_Comments_Dec2026.md)): [`A228885`](https://oeis.org/A228885) · [`A074216`](https://oeis.org/A074216) · [`A060264`](https://oeis.org/A060264) · [`A059442`](https://oeis.org/A059442) *(disproved)* · [`A239455`](https://oeis.org/A239455) · [`A179929`](https://oeis.org/A179929).

### AI Systems & Compilers

- **[Vexil v0.9.0 (`l4rp7/vexil`)](https://github.com/l4rp7/vexil)** — AI-native programming language and compiler built from **13 zero-dependency Rust crates** with a self-hosting lexer, parser, and C11 codegen backend. Green CI with `74/74` Rust unit tests, `29/29` E2E tests, and **100% 30-case Oracle Eval @ `0.71 ms`**.
- **[`ternary-rust-lab` (`l4rp7/ternary-rust-lab`)](https://github.com/l4rp7/ternary-rust-lab)** — Pure-Rust 1.58-bit ternary training and inference engine using hand-written **AVX2/FMA** add/sub kernels hitting **`11,098 tok/s`** and a **`6.05×` STE speedup**, with packed 2-bit `.t158` serialization (`0.00e0` `.fp32` parity) and looped `TernaryWaveLoop` / `NS-MoE-RSI` research.

---

<p align="center">
  <sub>Lean 4 · Rust · C11 · AVX2/FMA · SAT · Formal Systems · <a href="https://l4rp7.github.io/">l4rp7.github.io</a></sub>
</p>

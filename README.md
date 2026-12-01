<p align="center">
  <img src="./assets/banner.png" alt="Shlok Bendkule — Systems & Formal Mathematics" width="100%" />
</p>

<h1 align="center">Shlok Bendkule</h1>

<p align="center">
  <strong>Self-taught AI Engineer</strong> &nbsp;·&nbsp; Low-Level Systems &nbsp;·&nbsp; Lean 4 Formal Verification
</p>

<p align="center">
  <a href="https://github.com/l4rp7/ternary-rust-lab">
    <img src="https://img.shields.io/badge/Rust-ternary--rust--lab-0D1117?style=flat-square&logo=rust&logoColor=D98A4E&labelColor=161B22" alt="ternary-rust-lab" />
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24713498.svg)](https://doi.org/10.5281/zenodo.24713498) [![Research Portfolio](https://img.shields.io/badge/Research_Portfolio-l4rp7.github.io-38bdf8?style=flat-square)](https://l4rp7.github.io/) [![ORCID](https://img.shields.io/badge/ORCID-0009-0004-8376-4387-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0004-8376-4387)
  </a>
  <a href="https://github.com/l4rp7/formal-conjectures-proofs">
    <img src="https://img.shields.io/badge/Lean%204-formal--conjectures--proofs-0D1117?style=flat-square&color=5CCFE6&labelColor=161B22" alt="formal-conjectures-proofs" />
  </a>
  <a href="https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7">
    <img src="https://img.shields.io/badge/DeepMind%20PRs-17%20open-0D1117?style=flat-square&color=D98A4E&labelColor=161B22" alt="google-deepmind/formal-conjectures PRs" />
  </a>
  <a href="https://oeis.org/search?q=Shlok+Bendkule">
    <img src="https://img.shields.io/badge/OEIS-Number%20Theory-0D1117?style=flat-square&color=5CCFE6&labelColor=161B22" alt="OEIS" />
  </a>
</p>

---

Building experimental AI architectures, **Recursive Self-Improvement (RSI)** loops, and deterministic **agentic verification harnesses** from scratch on CPU/edge hardware and constrained GPUs — alongside a side track in **Lean 4** formal verification and computational number theory.

### Research Tracks

| Track | Primary Work | Stack | Focus |
| :--- | :--- | :--- | :--- |
| **Ternary Systems** | [`l4rp7/ternary-rust-lab`](https://github.com/l4rp7/ternary-rust-lab) | `Rust` `AVX2/FMA` | Pure-Rust 1.58-bit ternary training & inference, SIMD add/sub kernels, `TernaryWaveLoop` |
| **RSI & Harnesses** | Continual adaptation & verification loops | `Rust` `Python` | `NS-MoE-RSI`, `RI-TSL` sign-locking, deterministic test/keep/revert & paired A/B harnesses |
| **Formal Verification** | [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7) | `Lean 4` `Mathlib` | 17 open Lean 4 PRs (`0 sorry`, `0 warnings`, standard axioms only) |
| **Proofs & OEIS** | [`l4rp7/formal-conjectures-proofs`](https://github.com/l4rp7/formal-conjectures-proofs) | `Lean 4` `OEIS` | Standalone kernel-verified proof archive & OEIS conjecture drafts |

---

### AI Engineering & Custom Architectures

- **Pure-Rust 1.58-Bit Ternary Engine ([`ternary-rust-lab`](https://github.com/l4rp7/ternary-rust-lab))** — Zero-Python training and inference stack using hand-written AVX2/FMA add/sub ternary kernels (zero floating-point weight multiplies), packed 2-bit `.t158` serialization (`0.00e0` `.fp32` parity), and `12/12` finite-difference gradient checks.
- **Looped & Wave-Loop Architectures (`TernaryWaveLoop`)** — Combines a depth-conditioned **Ternary Anchored Loop-Stability Gate (`TALSG`)**, causal depthwise ternary short-conv, and Dead-Zone Revival (`DZR`) for latent-depth computation at sub-1M parameter scale (`21.67` held-out vs. `4.17` matched `BaselineBitNetSlim` control, `2,347 tok/s` on 2-core CPU).
- **Recursive Self-Improvement & Continual Weight Adaptation** — Closed-loop self-improvement harnesses with locked held-out benchmarks, strict retention guardrails (`retention_nll` and `RI-TSL` ternary sign-locks), deterministic keep/revert rollbacks, and Null-Space & Plastic-Expert Rewriting (`NS-MoE-RSI`).
- **Deterministic Agentic Verification Harnesses** — Automated test/keep/revert loops, paired A/B evaluation harnesses, and role-symmetric contrastive verification to mitigate self-blindness in LLM code and math verification without model retraining.

### Formal Verification & Computational Number Theory

- **[`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/pulls/l4rp7)** — 17 open Lean 4 pull requests (`0 sorry`, `0 warnings`, standard axioms `[propext, Classical.choice, Quot.sound]`):
  - **Erdős Problems:** [`#8618`](https://github.com/google-deepmind/formal-conjectures/pull/8618), [`#8620`](https://github.com/google-deepmind/formal-conjectures/pull/8620), [`#8621`](https://github.com/google-deepmind/formal-conjectures/pull/8621), [`#8622`](https://github.com/google-deepmind/formal-conjectures/pull/8622), [`#8639`](https://github.com/google-deepmind/formal-conjectures/pull/8639), [`#8642`](https://github.com/google-deepmind/formal-conjectures/pull/8642), [`#8644`](https://github.com/google-deepmind/formal-conjectures/pull/8644), [`#8655`](https://github.com/google-deepmind/formal-conjectures/pull/8655)
  - **OEIS Conjectures:** [`#8598`](https://github.com/google-deepmind/formal-conjectures/pull/8598) (`A189409`), [`#8637`](https://github.com/google-deepmind/formal-conjectures/pull/8637) (`A105751`), [`#8691`](https://github.com/google-deepmind/formal-conjectures/pull/8691) (`A206911`)
  - **arXiv, Graph Theory & Classical Theorems:** [`#8617`](https://github.com/google-deepmind/formal-conjectures/pull/8617), [`#8636`](https://github.com/google-deepmind/formal-conjectures/pull/8636), [`#8641`](https://github.com/google-deepmind/formal-conjectures/pull/8641), [`#8645`](https://github.com/google-deepmind/formal-conjectures/pull/8645), [`#8656`](https://github.com/google-deepmind/formal-conjectures/pull/8656), [`#8692`](https://github.com/google-deepmind/formal-conjectures/pull/8692)
- **Standalone Proof Archive ([`formal-conjectures-proofs`](https://github.com/l4rp7/formal-conjectures-proofs))** — Kernel-verified Lean 4 proofs and disproofs (`OEIS_189286`, `OEIS_189409`, `OEIS_212334`, `OEIS_86766`, and standalone conjecture formalizations).
- **OEIS Contributions** — Proposed drafts under Shlok Bendkule for [`A086766`](https://oeis.org/A086766) (counterexample at `n = 104040`) and [`A212334`](https://oeis.org/A212334) (proof of `a(p) ≡ 1 (mod p⁵)` for primes `p ≥ 5`), plus counterexample `n = 9` for [`A189409`](https://oeis.org/A189409).

---

<p align="center">
  <sub>Rust · Lean 4 · Python · AVX2/FMA · Formal Systems</sub>
</p>

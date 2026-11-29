# Shlok Bendkule (`l4rp7`)

Self-taught AI Engineer working on **Recursive Self-Improvement (RSI)**, **Agentic Harness Engineering**, and **Custom AI Architectures** — building and testing experimental models and verification loops from scratch on CPU/edge hardware and constrained GPUs.

## Primary Focus — AI Engineering & Custom Architectures

### Recursive Self-Improvement (RSI) & Continual Weight Adaptation
- **Verified RSI Loops:** Closed-loop self-improvement harnesses with locked held-out benchmarks, strict retention guardrails (`retention_nll` and ternary sign-locks), and deterministic keep/revert rollbacks.
- **Null-Space & Plastic-Expert Rewriting (`NS-MoE-RSI`):** Continual weight adaptation for looped MoE transformers that freezes retention-critical experts while selectively updating plastic experts to prevent catastrophic forgetting.
- **Retention-Importance Ternary Sign-Lock (`RI-TSL`):** Gradient-sensitivity sign-locking for discrete ternary weights during distillation, non-gradient weight surgery, and multi-generation RSI.

### Custom AI Architectures & Low-Level Systems
- **Pure-Rust 1.58-Bit Ternary Engine ([`l4rp7/ternary-rust-lab`](https://github.com/l4rp7/ternary-rust-lab)):** Zero-Python training and inference stack in Rust using hand-written AVX2/FMA add/sub ternary kernels (zero floating-point weight multiplies), packed 2-bit `.t158` serialization (`0.00e0` `.fp32` parity), and `12/12` finite-difference gradient checks.
- **Looped & Wave-Loop Architectures:** Built `TernaryWaveLoop` in [`l4rp7/ternary-rust-lab`](https://github.com/l4rp7/ternary-rust-lab) — combining a depth-conditioned **Ternary Anchored Loop-Stability Gate (`TALSG`)**, causal depthwise ternary short-conv, and Dead-Zone Revival (`DZR`) for latent-depth computation at sub-1M parameter scale (`21.67` held-out vs. `4.17` matched `BaselineBitNetSlim` control, `2,347 tok/s` on 2-core CPU).
### Agentic Harness Engineering
- **Deterministic Verification Harnesses:** Automated test/keep/revert loops, paired A/B evaluation harnesses, and role-symmetric contrastive verification to mitigate self-blindness in LLM code and math verification without model retraining.

## Side Quest — Formal Verification & Experimental Math

Outside of AI engineering, I work on Lean 4 formal verification and computational number theory:

- **`google-deepmind/formal-conjectures` (Lean 4):** Pull requests `#8598`, `#8617`, `#8618`, `#8620`, `#8621`, and `#8622` (zero `sorry`, zero warnings, standard axioms only).
- **Standalone Proof Archive:** `l4rp7/formal-conjectures-proofs` (`OEIS_189286`, `OEIS_189409`, `OEIS_212334`, `OEIS_86766`).
- **OEIS Submissions:** Proposed drafts under Shlok Bendkule for `A189409` (counterexample at `n = 9`), `A086766` (counterexample at `n = 104040`), and `A212334` (proof of `a(p) ≡ 1 (mod p⁵)` for primes `p >= 5`).

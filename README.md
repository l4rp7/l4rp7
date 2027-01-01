<p align="center">
  <img src="./assets/banner.png" alt="Shlok Bendkule — Systems &amp; Formal Mathematics" width="100%" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/l4rp7-ascii-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/l4rp7-ascii-light.svg" />
    <img src="./assets/l4rp7-ascii-dark.svg" alt="L4RP7" width="380" />
  </picture>
</p>

<h1 align="center">Shlok Bendkule</h1>

<p align="center">
  <strong>Systems Engineering, Local AI Runtimes &amp; Formal Verification</strong>
</p>

<p align="center">
  <a href="https://l4rp7.github.io/"><img src="https://img.shields.io/badge/Portfolio-l4rp7.github.io-0f172a?style=flat-square" alt="Portfolio" /></a>
  <a href="https://orcid.org/0009-0004-8376-4387"><img src="https://img.shields.io/badge/ORCID-0009--0004--8376--4387-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://crates.io/crates/vexil_cli"><img src="https://img.shields.io/badge/crates.io-vexil_v4.4.3-D98A4E?style=flat-square&logo=rust&logoColor=white" alt="Vexil on crates.io" /></a>
  <a href="https://pypi.org/project/libliving/"><img src="https://img.shields.io/badge/PyPI-libliving_v1.1.1-3776AB?style=flat-square&logo=python&logoColor=white" alt="libliving on PyPI" /></a>
  <a href="https://doi.org/10.5281/zenodo.24713497"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24713497.svg" alt="Zenodo DOI" /></a>
</p>

I build zero-dependency Rust compilers and systems software, local AI runtimes, and machine-checked proofs in Lean 4.

### Production Software & Libraries

| Project | Install / Links | What It Does |
| :--- | :--- | :--- |
| **[`vexil`](https://github.com/l4rp7/vexil)** (`v4.4.3`) | `cargo install vexil_cli` · [crates.io](https://crates.io/crates/vexil_cli) · [Docs](https://l4rp7.github.io/vexil/) | Zero-dependency Rust systems &amp; scientific verification language (`13` crates on crates.io, C11/WASI backends, interval-arithmetic kernel, SHA-256 lockfiles, MCP tool server). |
| **[`libliving`](https://github.com/l4rp7/libliving)** (`v1.1.1`) | `pip install libliving` · [PyPI](https://pypi.org/project/libliving/) | Read-write GGUF weight container in C11 and Python with crash-safe LoRA/delta WAL, DAG branches, and fused SIMD GEMV kernels. |
| **[`pq-lattice-rs`](https://github.com/l4rp7/pq-lattice-rs)** (`v0.2.0`) | `cargo add pq-lattice-rs` · [crates.io](https://crates.io/crates/pq-lattice-rs) | Pure-Rust, zero-dependency post-quantum cryptography crate (ML-KEM-768, ML-DSA-65, Keccak, Falcon-512) verified against `195/195` NIST ACVP test vectors. |
| **[`eidolyn`](https://github.com/l4rp7/eidolyn)** (`v0.2.0`) | `cargo install sidecar-daemon` · [crates.io](https://crates.io/crates/sidecar-daemon) | Local Rust AI NPC sidecar for Unity, Unreal, and Godot (`~1.9 GB` VRAM, spatial episodic memory, local TTS, lip-sync). |
| **[`gui-owl-local`](https://github.com/l4rp7/gui-owl-local)** | [Repo](https://github.com/l4rp7/gui-owl-local) | Local desktop computer-use agent runtime built on GUI-Owl-1.5-4B with sandboxed Win32 execution. |
| **[`ternary-rust-lab`](https://github.com/l4rp7/ternary-rust-lab)** | [Repo](https://github.com/l4rp7/ternary-rust-lab) | Hand-written AVX2/FMA SIMD kernels in pure Rust for 1.58-bit ternary neural network inference. |

### Formal Verification & Published Research

| Project | Links | Scope |
| :--- | :--- | :--- |
| **[`formal-conjectures-proofs`](https://github.com/l4rp7/formal-conjectures-proofs)** | [v1.16.0](https://github.com/l4rp7/formal-conjectures-proofs/releases/tag/v1.16.0) · [OEIS](https://oeis.org/search?q=Shlok+Bendkule) · [aiXiv](https://aixiv.online/abs/2612.03871) | Zero-sorry Lean 4 proofs of open mathematical conjectures (Kourovka Notebook, MathOverflow, additive combinatorics, partitions, OEIS, Graffiti.pc/WOW-II) alongside certified combinatorial, sorting-network (`27` SorterHunter records), Van der Waerden ([`leaps-in-bounds#478`](https://github.com/daniel-munro/leaps-in-bounds/pull/478)), and fast matrix multiplication records. |
| **[`verified-science-proofs`](https://github.com/l4rp7/verified-science-proofs)** (`v0.6.0`) | [v0.6.0](https://github.com/l4rp7/verified-science-proofs/releases/tag/v0.6.0) | Triple-oracle computer-assisted proofs (Vexil interval kernel + 60–65-digit `mpmath.iv` + Lean 4; `151` kernel rules, `174` Lean theorems, `12` full preprints) across 12 domains: mechanical metamaterials, computational neuroscience, active matter patterns, quantum optics, nonlinear control, epidemiology, paleoclimate, quantum information, non-Hermitian photonics, chemical reaction networks, celestial mechanics, and power grids. |
| **[`crlem-v2`](https://github.com/l4rp7/crlem-v2)** &amp; **[`clo-memory`](https://github.com/l4rp7/clo-memory)** | [Zenodo (`crlem-v2`)](https://doi.org/10.5281/zenodo.25227643) · [Zenodo (`clo-memory`)](https://doi.org/10.5281/zenodo.25244750) | Training-free $E_8$ lattice and causal latent octree sparse-KV memory architectures for 10M–50M token context windows on a single GPU. |
| **[`hybrid-blend`](https://github.com/l4rp7/hybrid-blend)** &amp; **[`ns-rsi`](https://github.com/l4rp7/ns-rsi)** | [Zenodo (`hybrid-blend`)](https://doi.org/10.5281/zenodo.25432029) · [Zenodo (`ns-rsi`)](https://doi.org/10.5281/zenodo.25083205) | Non-prefix KV cache composition for hybrid DeltaNet/Attention LLMs and null-space projection LoRA merging (`rsi.watch`). |
| **[`muse-glimmer-wsp`](https://github.com/l4rp7/muse-glimmer-wsp)** &amp; **[`lqg-ks-cosmogenesis`](https://github.com/l4rp7/lqg-ks-cosmogenesis)** | [Observatory](https://l4rp7.github.io/lqg-ks-cosmogenesis/) · [Zenodo](https://doi.org/10.5281/zenodo.25229543) | Zero-training weight-space quantization/steering on 30B models and a DOP853 Loop Quantum Cosmology simulator with interactive browser observatory. |

### Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/l4rp7/l4rp7/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/l4rp7/l4rp7/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/l4rp7/l4rp7/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</p>

### Contact

- **Web:** [l4rp7.github.io](https://l4rp7.github.io/) · **ORCID:** [`0009-0004-8376-4387`](https://orcid.org/0009-0004-8376-4387)
- **Email:** [shlokbendkule@gmail.com](mailto:shlokbendkule@gmail.com) · **X:** [`@L4RP7`](https://x.com/L4RP7)

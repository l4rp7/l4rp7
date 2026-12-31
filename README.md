<p align="center">
  <img src="./assets/banner.png" alt="Shlok Bendkule — Systems &amp; Formal Mathematics" width="100%" />
</p>

<h1 align="center">Shlok Bendkule</h1>

<p align="center">
  <strong>AI Systems &amp; Formal Verification Researcher</strong> &nbsp;&middot;&nbsp; Local Recursive Self-Improvement &nbsp;&middot;&nbsp; Weight-Space Programming &amp; Memory &nbsp;&middot;&nbsp; Lean 4 &amp; Open-Problem Mathematics &nbsp;&middot;&nbsp; Zero-Dependency Rust
</p>

<p align="center">
  <a href="https://l4rp7.github.io/">
    <img src="https://img.shields.io/badge/Research_Portfolio-l4rp7.github.io-38bdf8?style=flat-square" alt="Research Portfolio" />
  </a>
  <a href="https://doi.org/10.5281/zenodo.24713497">
    <img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24713497.svg" alt="DOI 10.5281/zenodo.24713497" />
  </a>
  <a href="https://orcid.org/0009-0004-8376-4387">
    <img src="https://img.shields.io/badge/ORCID-0009--0004--8376--4387-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID 0009-0004-8376-4387" />
  </a>
  <a href="https://github.com/l4rp7/vexil/releases/tag/v2.0.0">
    <img src="https://img.shields.io/badge/Vexil-v2.0.0-0D1117?style=flat-square&logo=rust&logoColor=D98A4E&labelColor=161B22" alt="Vexil v2.0.0" />
  </a>
  <a href="https://pypi.org/project/libliving/">
    <img src="https://img.shields.io/badge/PyPI-libliving_v1.1.1-3776AB?style=flat-square&logo=python&logoColor=white" alt="libliving v1.1.1" />
  </a>
  <a href="https://github.com/l4rp7/verified-science-proofs">
    <img src="https://img.shields.io/badge/Verified_Science-v0.2.0_(6_Domains)-0EA5E9?style=flat-square" alt="verified-science-proofs" />
  </a>
  <a href="https://github.com/l4rp7/formal-conjectures-proofs/releases/tag/v1.14.0">
    <img src="https://img.shields.io/badge/Lean_4_Proofs-v1.14.0-059669?style=flat-square" alt="formal-conjectures-proofs v1.14.0" />
  </a>
  <a href="https://github.com/daniel-munro/leaps-in-bounds/pull/478">
    <img src="https://img.shields.io/badge/leaps--in--bounds-PR_%23478_MERGED-059669?style=flat-square" alt="leaps-in-bounds PR #478 MERGED" />
  </a>
  <a href="https://oeis.org/search?q=Shlok+Bendkule">
    <img src="https://img.shields.io/badge/OEIS-A212334%20%7C%20A189202%20%7C%20A086766%20LIVE-0D1117?style=flat-square&color=5CCFE6&labelColor=161B22" alt="OEIS Live Proofs" />
  </a>
</p>

Independent researcher working across **Lean 4 formal verification**, **open problems in number theory, Ramsey/Van der Waerden theory, fast matrix multiplication, discrete geometry, coding theory, and graph theory**, and **low-level AI systems, weight-space programming, continual memory, and zero-dependency Rust compilers**.

### AI Systems, Weight-Space Programming, Memory &amp; Compilers

| Project | Role | Stack | Verified Highlights |
| :--- | :--- | :--- | :--- |
| **[`vexil` (`v2.0.0`)](https://github.com/l4rp7/vexil)** · [crates.io](https://crates.io/crates/vexil_cli) · [Showcase](https://l4rp7.github.io/vexil/) | AI-Native Systems Language &amp; Compiler | `Rust` `C11` `WASI` `MCP` | **13/13 zero-dependency Rust crates on crates.io**, `170/170` tests (`0` warnings), `25,000`-input fuzzer (`0` panics), C11 ASan+UBSan &amp; WASI Preview 1 parity, interval prover certs &amp; 5 dogfood apps |
| **[`libliving` (`v1.1.1`)](https://github.com/l4rp7/libliving)** · [PyPI](https://pypi.org/project/libliving/) | Living-GGUF Read-Write Weight Standard | `C11` `Python` `GGUF` `LoRA` | Universal read-write AI weight format (`pip install libliving` with bundled manylinux native `.so`), `140/140` ASan+UBSan PASS, 28 golden vectors, BF16/DAG/compact + PEFT &amp; `llama.cpp` LoRA bridges |
| **[`muse-glimmer-wsp` (`v1.2.0`)](https://github.com/l4rp7/muse-glimmer-wsp)** | Zero-Training Weight-Space Programming | `Python` `PyTorch` `INT4` | Phases 1&ndash;7 on Muse-Glimmer-1.5-30B: `52/52` Perm-G256-WSP + PQ-BA-WSC (`+5.910%` mean / `+15.221%` max INT4 MSE), `599 KB` behavioral delta (`+11.11 pp` 3-seed avg@3); listed in `Awesome-Weight-Space-Programming` |
| **[`crlem-v2` (`v0.4.0`)](https://github.com/l4rp7/crlem-v2)** · [Zenodo](https://doi.org/10.5281/zenodo.25227643) · [Figshare](https://doi.org/10.6084/m9.figshare.35324677) | $E_8$ Lattice Episodic Memory | `Python` `PyTorch` `CSR` | Training-free dual-channel Exact 6P-$E_8$ + Sparse memory hitting **`85.9%` R@8 / `56.6%` EM @ `10M` tokens** in **`1.220 GiB` VRAM** on a single Tesla T4 |
| **[`clo-memory` (`v0.3.0`)](https://github.com/l4rp7/clo-memory)** · [Zenodo](https://doi.org/10.5281/zenodo.25244750) · [Figshare](https://doi.org/10.6084/m9.figshare.35326216) | Causal Latent Octree + Sparse-KV | `Python` `PyTorch` `.clo` | Training-free prefill-labeled sparse-KV &amp; `.clo` binary memory achieving **`745,056&times;` compression @ `50M` tokens** (`1.311 MB`) and `100.0%` 3-step accuracy |
| **[`hybrid-blend` (`v1.0.0`)](https://github.com/l4rp7/hybrid-blend)** · [Zenodo](https://doi.org/10.5281/zenodo.25432029) · [Figshare](https://doi.org/10.6084/m9.figshare.35443105.v1) | Hybrid Weight &amp; Inference Blending | `Python` `PyTorch` `HF` | Published across GitHub, Zenodo, Figshare, Hugging Face (`L4rp7/hybrid-blend`), and Software Heritage |
| **[`continual-wsp-lora` (`v1.0.0`)](https://github.com/l4rp7/continual-wsp-lora)** | Continual Multi-LoRA + Closed-Form WSP | `Python` `PyTorch` `LoRA` | Multi-LoRA Bank + Post-Hoc Closed-Form WSP (`ALTER-R`) + atomic 1-step preemptible training + RoVeRSI rolling gate |
| **[`gui-owl-local` (`v0.1.0-gui-owl`)](https://github.com/l4rp7/gui-owl-local)** | Local Desktop GUI Agent Runtime | `Python` `Vision` | Local DeskDive `v0.5.2` fork with 6 V3 subsystems and Wave 2 adversarial audit hardening |
| **[`ns-rsi` (`v0.7.1`)](https://github.com/l4rp7/ns-rsi)** · [Zenodo](https://doi.org/10.5281/zenodo.25083205) · [Figshare](https://doi.org/10.6084/m9.figshare.35308015) | Null-Space Recursive Self-Improvement | `Python` `PyTorch` `GGUF` | Frequent-Directions null-space projection, SLR-Merge, R3-LoRA, pure-Python GGUF v3 export (`96` tests passing, indexed on [`rsi.watch`](https://rsi.watch/)) |
| **[`pq-lattice-rs` (`v0.2.0`)](https://github.com/l4rp7/pq-lattice-rs)** · [crates.io](https://crates.io/crates/pq-lattice-rs) · [Figshare](https://doi.org/10.6084/m9.figshare.35306332) | Post-Quantum Crypto Crate | `Rust` `AVX2` | Zero-dependency pure-Rust **ML-KEM-768** (FIPS 203), **ML-DSA-65** (FIPS 204), Keccak (FIPS 202) &amp; Falcon-512 verified on **`195/195` official NIST ACVP KATs** |
| **[`eidolyn` (`v0.2.0`)](https://github.com/l4rp7/eidolyn)** · [crates.io](https://crates.io/crates/sidecar-daemon) | Local AI Game NPC Runtime | `Rust` `Unity` `UE5` `Godot` | **5/5 crates LIVE on crates.io**, `~1.9 GB` VRAM local NPC sidecar with 5W spatial episodic memory (`2.97 µs` 64-NPC tick) |
| **[`lqg-ks-cosmogenesis` (`v1.0.0`)](https://github.com/l4rp7/lqg-ks-cosmogenesis)** · [Observatory](https://l4rp7.github.io/lqg-ks-cosmogenesis/) | Loop Quantum Cosmology Simulator | `Python` `JS` `DOP853` | Exact DOP853 bounce simulator, 37-mode Mukhanov&ndash;Sasaki solver &amp; zero-backend browser observatory ([Zenodo](https://doi.org/10.5281/zenodo.25229543) · [Figshare](https://doi.org/10.6084/m9.figshare.35325388)) |
| **[`ternary-rust-lab` (`v0.2.1`)](https://github.com/l4rp7/ternary-rust-lab)** · **[`cognitive-debiasing`](https://github.com/l4rp7/cognitive-debiasing)** | 1.58-Bit Ternary Engine &amp; Reasoning Skill | `Rust` `AVX2` `SKILL.md` | Hand-written AVX2/FMA ternary kernels (`11,098 tok/s`, `6.05&times;` STE speedup) + ~180-token silent cognitive debiasing skill |

### Formal Mathematics &amp; Open-Problem Resolutions (Release [`v1.14.0`](https://github.com/l4rp7/formal-conjectures-proofs/releases/tag/v1.14.0) · Dec 30, 2026)

| Track | Primary Work | Stack | Verified Milestones |
| :--- | :--- | :--- | :--- |
| **Triple-Oracle Verified Science (`v0.2.0`)** | [`verified-science-proofs`](https://github.com/l4rp7/verified-science-proofs) | `Vexil v4.3.0` `mpmath.iv` `Lean 4.33.1` | **6 certified domains (76 kernel rules)**: **Saltzman–Maasch 3D Paleoclimate Bautin** ($l_2<0$, exact $3\times 3$ Lyapunov $P,Q\succ 0$, 17 Lean 4 thms) &middot; **Low-Noise Depolarizing Quantum Capacity** ($0<q_s<q_c<q_b<q_{\mathrm{hash}}<1/4$ + 5-qubit superadditivity) &middot; **Non-Hermitian Photonic EP Restoration** (6 Krawczyk boxes, Petermann blowup, 13 Lean 4 thms) &middot; **Class 3 CRN Bautin** ($l_2<0$, 11 Lean 4 thms) &middot; **Albouy–Cabral–Santos Problem 14** (`1+6,1+7,1+8`, 11 classes, 23 Lean 4 thms) &middot; **5-Bus Lossy $K_5$ Power-Flow** (10 equilibria, 5 Lean 4 thms) |
| **Dec 29&ndash;30 Non-OEIS Lean 4 Proofs** | [`formal-conjectures-proofs` `v1.12.0`&ndash;`v1.14.0`](https://github.com/l4rp7/formal-conjectures-proofs/releases/tag/v1.14.0) | `Pure Lean 4.33.1` | **8 new zero-dependency kernel-verified modules (`0 sorry`, standard axioms only)**: **MathOverflow #512655** (Keccak $\chi$ cyclic trace hyperplane theorem for all odd $n \ge 1$, 1,997 lines), **MathOverflow #516405** (Apollonian networks $\theta_2(G_m)/2^{m/2} \to \sqrt{2}$), **MathOverflow #488758 / Math.SE #5127941** (finite pointed magmas), **Graffiti.pc #174 / WOW-II #174** (infinite counterexample family), **MO #513835**, **MO #506902**, **MO #506166**, and **DeVos $\mathbb{Z}_p$ ($n=2$)** |
| **Dec 27&ndash;28 Lean 4 Conjecture Proofs** | [`formal-conjectures-proofs` `v1.9.0`&ndash;`v1.11.0`](https://github.com/l4rp7/formal-conjectures-proofs/releases/tag/v1.14.0) · [`wowii-343-total-domination-lean4`](https://github.com/l4rp7/wowii-343-total-domination-lean4) | `Pure Lean 4.33.1 / 4.36.0` | **7 new kernel-verified modules (`0 sorry`, standard axioms only)**: **WOW-II #343** (open since 2009, Palomar Registry), **OEIS A068991** (Cloitre 2003), **OEIS A088827/A191432** (Rascoe 2022), **OEIS A367467/A367832/A328987** (Scheuerle 2023 + Barker/Spezia refutations), **OEIS A394815**, **OEIS A014865** (Dale 2020), and **Erdős #635 ($t=2$)** |
| **Erdős Problems &amp; aiXiv Preprints** | [aiXiv `2612.03871`](https://aixiv.online/abs/2612.03871) · [`2612.03872`](https://aixiv.online/abs/2612.03872) · [`2612.03873`](https://aixiv.online/abs/2612.03873) · [`2612.02722`](https://aixiv.online/abs/2612.02722) | `Lean 4` `SAT/MILP` `C++` | **4 publicly listed aiXiv preprints** covering Erdős `#169` ($f(4)>4.441$, $f(6),f(8),f(9)$), `#153` ($\liminf > 28$), `#1011` (`63/75` orders closed), `#301` (`f(N) <= 0.785097 N`), `#796` (`A401834`), and `#7` (`A399152`) |
| **Ramsey, Van der Waerden &amp; Sorting** | [`leaps-in-bounds` PR #478 (**MERGED**)](https://github.com/daniel-munro/leaps-in-bounds/pull/478) · [`SorterHunter` PR #26](https://github.com/bertdobbelaere/SorterHunter/pull/26) | `C++` `CaDiCaL` `Graph6` | **15 Ramsey/VdW records + 2 recurrence certificates** ($W(3,8)\ge 494{,}286$, $W(3,7)\ge 70{,}361$, $R(6,14)\ge 339$, $R(7,15)\ge 589$) &middot; **27 accepted Low-Avg-Swaps sorting networks** |
| **Fast Matrix Multiplication** | [`fmm_dec2026/`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/fmm_dec2026) | `LITA` `3-Prime CRT` | **19 exact bilinear FMM world records** across $\mathbb{Q}$ (up to &minus;102 on $\langle 18,20,20
angle:3892$), $\mathbb{Z}_T$, $\mathbb{Z}[1/2]$, and $\mathbb{F}_2$ |
| **Discrete Geometry, Codes &amp; Designs** | [*Cubes in Cubes*](https://erich-friedman.github.io/packing/cubincub/) · **Packomania** · **CodeTables.de** · **LJCR** | `SAT` `Q(√2)` `mpmath 65d` | **9 Cubes in Cubes records** (`n=35..820`), **12 Packomania records** (`hsp6 N=151` + `crc`), **9 CodeTables records** ($\mathbb{F}_4, \mathbb{F}_5$), **7 LJCR covering-design records** |
| **Graph Theory &amp; OEIS** | [`OEIS`](https://oeis.org/search?q=Shlok+Bendkule) · [`open_resolutions_dec2026/`](https://github.com/l4rp7/formal-conjectures-proofs/tree/main/open_resolutions_dec2026) | `Lean 4` `OEIS` | **4 Written on the Wall II proofs** (`#241`, `#290`, `#343`, `#432b`) &middot; **LIVE on OEIS**: [`A212334`](https://oeis.org/A212334), [`A189202`](https://oeis.org/A189202), [`A086766`](https://oeis.org/A086766) + 12 additional proved/refuted OEIS conjectures |

### Links &amp; Contact

- **Portfolio &amp; Unified Discovery Hub:** [l4rp7.github.io](https://l4rp7.github.io/) ([`llms.txt`](https://l4rp7.github.io/llms.txt))
- **ORCID:** [`0009-0004-8376-4387`](https://orcid.org/0009-0004-8376-4387) &middot; **Zenodo Concept DOI:** [`10.5281/zenodo.24713497`](https://doi.org/10.5281/zenodo.24713497)
- **Contact:** [shlokbendkule@gmail.com](mailto:shlokbendkule@gmail.com) &middot; X [`@L4RP7`](https://x.com/L4RP7) &middot; Instagram [`@L4RP7_`](https://www.instagram.com/L4RP7_/)

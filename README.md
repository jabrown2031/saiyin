# Project Saiyin: Tunnel-Coupled Recirculating Fusion Architecture (TCRFA)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/github/1511876971.svg)](https://doi.org/10.5281/zenodo.25642648)

An open-science conceptual design proposal and phased validation roadmap for a hybrid magnetic fusion reactor architecture (**TCRFA**).

**Live Web Whitepaper:** [project-saiyin.html](https://jabrown2031.github.io/saiyin/project-saiyin.html)  
**Markdown Source Draft:** [`whitepaper.md`](./whitepaper.md)

> **Disclaimer:** This is a pre-laboratory, conceptual physics and engineering synthesis written by an independent contributor (`jabrown2031`). It does not claim to solve commercial fusion or replace peer-reviewed plasma simulation and experimental validation.

---

## Core Architecture

Project Saiyin synthesizes four established plasma-physics mechanisms into a single closed-loop system:

1. **Same-Plane, Tunnel-Coupled Collision Throat** — Co-planar merging of counter-directed plasma streams (**Side A** and **Side B**) inside a high-field magnetic channel to spike local number density ($n$) and fusion reaction rate ($R \propto n^2 \langle \sigma v \rangle$).
2. **Wide Twisted Magnetic Capture Mouth** — A full-bore helically twisted magnetic field immediately downstream of the collision zone to intercept exiting plasma vectors without wall contact while canceling toroidal $\nabla B$ and curvature drifts.
3. **Pulsed Traveling-Wave (Peristaltic) Compression** — Sequentially pulsed coils drive axial momentum past static mirror resistance, progressively re-compress/re-heat the plasma, and capture expansion energy inductively into capacitor banks.
4. **Passive Outer-Curve Magnetic Window** — A tuned magnetic-rigidity ($B\rho = p/q$) barrier in the widest, coolest, directed-flow arc to retain hydrogen fuel while venting helium ash (`He²⁺` / `He⁺` / neutral `He`).

---

## Phased Validation Roadmap

| Phase | Objective | Key Deliverable / Falsification Metric |
| :--- | :--- | :--- |
| **Phase 0: Modeling & Simulation** | MHD and PIC modeling of the coupled throat, helical capture mouth, and traveling-wave coil sequence. | Quantify X-point leak fraction, mirror bounce loss, and net inductive recovery vs. coil overhead. |
| **Phase 1: Cold-Plasma Testbed** | Scaled non-fusion toroidal loop with wide helical capture, pulsed coils, and an outer-curve magnetic window ($\text{H}/\text{He}$). | Demonstrate directed pumping through the throat and measure empirical $\text{He}/\text{H}$ separation ratio. |
| **Phase 2: Coupled-Throat Compression** | High-field pulsed compression with counter-directed Side A / Side B packets (trace $\text{D–D}$). | Verify peak $n$, $T$, and post-collision inductive recovery efficiency ($\eta_{\text{rec}}$). |
| **Phase 3: Breakeven Pilot Assessment** | Scale magnetic fields and repetition rates; evaluate low-neutron fuel transition path (D–³He / p–¹¹B). | Independent techno-economic and wall-plug power balance ($Q_e > 1$). |

---

## Repository Structure

```text
saiyin/
├── index.html           # Root redirect to project-saiyin.html for GitHub Pages
├── project-saiyin.html  # Standalone whitepaper with inline SVG diagrams & BibTeX copy
├── whitepaper.md        # Original markdown conceptual draft
├── CITATION.cff         # Machine-readable citation metadata (CFF 1.2.0)
├── LICENSE              # Creative Commons Attribution 4.0 International (CC BY 4.0)
└── README.md            # Repository overview, roadmap, and BibTeX citation
```

---

## Citation

If you critique, simulate, adapt, or build upon this conceptual architecture, please credit `jabrown2031` under CC BY 4.0:

```bibtex
@misc{project_saiyin_2026,
  author       = {jabrown2031},
  title        = {Project Saiyin: Tunnel-Coupled Recirculating Fusion Architecture (TCRFA)},
  year         = {2026},
  month        = dec,
  version      = {1.0.0},
  publisher    = {GitHub / Zenodo},
  doi          = {10.5281/zenodo.25642648},
  url          = {https://github.com/jabrown2031/saiyin}
}
```

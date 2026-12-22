# Adaptive-VitiSpray — Traceable Selective Spraying for Vineyards

> 🌐 **Versión en español:** [README.md](README.md)  
> 🔒 **Intellectual Property:** This repository is a **public technical showcase** containing architecture diagrams, visual evidence, and verified engineering metrics. The full source code, trained weights, simulation worlds, and Simulink models are kept in a **private repository** with all rights reserved ([see NOTICE](NOTICE)).

![3D Simulated Vineyard Environment in Webots — Adaptive-VitiSpray](assets/01_webots_3d_environment.jpg)

---

## Overview

**Adaptive-VitiSpray** is a Mechatronics Engineering Capstone Project (Universidad Nacional de Cuyo, Mendoza, Argentina) focused on **traceable selective spraying** for grapevine leaves showing symptoms compatible with powdery mildew (*Erysiphe necator*).

The system integrates five modular, independently audited subsystems into an end-to-end causal pipeline:

1. **Computer Vision (YOLOv11s):** curated and leakage-audited foliar symptom detection evaluated on public field sources and an external holdout set.
2. **Traceable 2D Localization:** pinhole projection onto row canopy coordinates `(x, y)` strictly tied to each captured frame's pose and timestamp (verified for both `LEFT` and `RIGHT` lateral cameras).
3. **Spatial Clustering & Wind-Coupled Treatment Maps:** conservative finite-emission advection–diffusion prescription evaluated with observed vineyard wind data (COVIAR) across a synthetic `9.8 ha` parcel (`242` canopy faces).
4. **Progressive Explorer–Applicator Coordination (Webots + Independent Auditors):** strict separation between certified observation, causal authorization, `ETA` multi-street task dispatch, `OFF` headland yielding, and effective `ON` traversal accounting.
5. **Speed-Proportional Dynamic Flow Control (`FF+P`):** MATLAB/Simulink control benchmark (`FF`, `FF+P`, `FF+PI`, `FF+PD`, `FF+PID`) coupled with 3-nozzle footprint projection in Webots.

---

## System Architecture

![Progressive Coordination System Architecture](assets/02_system_architecture.png)

A core engineering principle of the project is **end-to-end causal traceability**:
- No detection uses future vehicle poses or simulator ground truth.
- Treatment credit is granted exclusively for positive forward traversal with authorized `ON` actuation—never for dispatch orders or `OFF` transit.
- Independent software auditors reconstruct every mission directly from raw execution traces.

---

## Key Verified Results (Image Benchmarks & Simulation)

| Subsystem | Benchmark / Environment | Verified Outcome |
|---|---|---|
| **Computer Vision (`YOLO11s`)** | Common `TEST` split (Portugal + Atlantide, leakage-free) | `Control_workers2` selected for Precision/Recall balance after dataset deduplication and split-leakage auditing. |
| **2D Localization (`LEFT` / `RIGHT`)** | Webots live camera bank with real photo panels | Centimeter-scale nominal localization accuracy; horizontal sign conventions verified on both lateral cameras (`r > 0.996`). |
| **Live Multi-Street Mission (`COR010`)** | Webots (3 streets, 4 faces, 2 agents, `4,865` frames) | **`100%`** coverage of final selection (`15.964 m` `ON`, `0 m` pending), **`25.552 s` active `ON`** vs `73.846 s` continuous (**`-65.4%`** simulated active `ON` time), with `126` strict concurrent perception witnesses during `ON`. |
| **Parcel Scale (`9.8 ha`, 242 faces)** | `540 + 72` maps under observed COVIAR wind | Under dispersed foci (`T = 2 s`), modeled `ON` time decreases by **`62.0%`** (`255 foci/ha`), **`38.8%`** (`510 foci/ha`), and **`22.3%`** (`816 foci/ha`); under clustered patterns, modeled reduction stays at **`88.6%–91.7%`**. |
| **Architecture Comparison (`1` vs `2` Cameras)** | Ideal offline bank (`10` maps, `100%` coverage, `120` audited traces) | Upgrading from 1 to 2 simultaneous cameras cuts survey time from **`251.52 s` to `191.76 s`** (`INDEPENDENT`) / **`192.08 s`** (`SHARED`, `-24%` scout path); 2-agent progressive coordination stays fastest on `8/10` maps, while single-pass with return outperforms two-pass (1 vehicle) on all `9/9` non-empty maps. |
| **Dynamic Flow Control (`FF+P`)** | MATLAB/Simulink + `1 ms` sampled Webots integration | **`FF+P`** reduces `ON`-phase tracking deficit (`J_ON`) by **`54.6%–79.7%`** vs pure feedforward on an equivalent first-order plant, verified with volume balance and 3-nozzle wall projection. |

---

## Visual Highlights

| Multi-Street Live Mission (`COR010`) | 9.8 ha Wind-Coupled Prescription |
|---|---|
| ![Multi-street mission](assets/04_multistreet_coordination_cor010.png) | ![9.8 ha parcel prescription](assets/05_parcel_9p8ha_wind_prescription.png) |

| Dynamic Flow Projection (Webots) | 1-Camera vs 2-Camera Architecture Benchmark |
|---|---|
| ![Flow projection](assets/06_flow_control_projection_webots.png) | ![Architecture comparison](assets/07_architecture_comparison_1cam_vs_2cam.png) |

---

## Scope & Scientific Boundaries

- All metrics come from **annotated image benchmarks, mathematical verification, and integrated simulation** (Webots, Simulink, and deterministic offline banks).
- No claims are made regarding physical field efficacy, calibrated conidial dispersion, or real-world chemical savings prior to physical vineyard trials.

---

## Author & Inquiries

**Nicolás Sorrentino** — Mechatronics Engineering, Universidad Nacional de Cuyo (Mendoza, Argentina).  
For technical inquiries, R&D collaboration, licensing, or private demonstrations of the full system, please reach out via LinkedIn.

> © 2026 Nicolás Sorrentino. All rights reserved. See [NOTICE](NOTICE).

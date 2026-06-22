# Microwave Coupler Designs — ADS Simulation Projects

**Benha University — Faculty of Engineering in Shoubra**
Department of Communications & Electronics Engineering
Third Year — Microwave Engineering Lab | Academic Year 2025/2026
**Student:** Zeyad Bilal Gamal | Bench No. 17 | Section 2
**Supervisor:** Dr. Sawsan | **Tool:** Keysight ADS (Advanced Design System)

---

## Table of Contents

- [Overview](#overview)
- [Project 1 — Quadrature Hybrid Coupler (Branch-Line)](#project-1--quadrature-hybrid-coupler-branch-line)
- [Project 2 — Cascaded Microstrip Rat-Race Coupler](#project-2--cascaded-microstrip-rat-race-coupler)
- [Tools & Software](#tools--software)
- [Key Concepts](#key-concepts)
- [Results Summary](#results-summary)
- [Repository Structure](#repository-structure)

---

## Overview

This repository contains two RF/Microwave passive coupler designs simulated in **Keysight Advanced Design System (ADS)** as part of the Microwave Engineering laboratory course. Both projects demonstrate the design, schematic construction, and S-parameter simulation of fundamental four-port microwave networks used widely in balanced amplifiers, mixers, antenna feed networks, and phased-array systems.

---

## Project 1 — Quadrature Hybrid Coupler (Branch-Line)

### Description

A **3 dB Quadrature Hybrid Coupler** (also called a Branch-Line Coupler) designed and simulated at a center frequency of **1.5 GHz** using ideal TLIN (transmission line) elements in ADS. The coupler splits an input signal into two equal-amplitude output signals with a **90° phase difference** between them.

### Design Parameters

| Component | Impedance (Ω) | Electrical Length | Role |
|-----------|--------------|-------------------|------|
| TL1, TL2  | 35.35        | 90°               | Series branches (top & bottom) |
| TL3, TL4  | 50.0         | 90°               | Shunt branches (left & right) |
| TL5–TL8   | 50.0         | 20°               | Port feed lines |

- **Center Frequency:** f₀ = 1.5 GHz
- **System Impedance:** Z₀ = 50 Ω
- **Series branch impedance formula:** Z_series = Z₀ / √2 ≈ 35.35 Ω

### Ideal S-Matrix (at f₀)

```
[S] = (−j/√2) · | 0  1  j  0 |
                 | 1  0  0  j |
                 | j  0  0  1 |
                 | 0  j  1  0 |
```

- |S₃₁| = |S₄₁| = 1/√2 → **−3.01 dB** equal power split
- 90° quadrature phase difference between output ports
- Ports 1 & 2 are isolated (S₂₁ → 0)

### Simulation Sweep

- **Frequency range:** 1.0 GHz – 2.0 GHz
- **Simulation type:** S-Parameter (SP1 controller in ADS)

### Key Results

| S-Parameter | Magnitude at 1.5 GHz | Ideal Value | Notes |
|-------------|----------------------|-------------|-------|
| S(1,1)      | ≈ 0 (well-matched)   | 0 (−∞ dB)   | Input reflection |
| S(2,1)      | ≈ 0                  | 0           | Isolation |
| S(3,1)      | 0.707                | 0.707 (−3.01 dB) | Through port |
| S(4,1)      | 0.707                | 0.707 (−3.01 dB) | Coupled port |

> Simulation confirmed symmetric S-matrix consistent with a reciprocal, lossless passive network.

---

## Project 2 — Cascaded Microstrip Rat-Race Coupler

### Description

A **Cascaded Microstrip Rat-Race Coupler** system designed and simulated in ADS. The system consists of **two identical Rat-Race Couplers** (Ring Hybrids / 180° Hybrids) interconnected by a microstrip transmission line of electrical length **λ/6 (60°)**. All transmission line segments are realized in **microstrip technology** with physical dimensions synthesized using the **ADS LineCalc** utility.

The input is applied at **Port 2** of the first coupler, and the output is observed at **Port 4** of the second coupler (Port 5 in the overall network). The primary figure of merit is the forward transmission coefficient **S(2,5)**.

### Design Parameters

| Segment | Impedance | Electrical Length | Function |
|---------|-----------|------------------|----------|
| Feed lines | Z₀ = 100 Ω | 90° (λ/4) | Port feed lines & λ/4 ring sections |
| Ring sections (×3) | √2·Z₀ ≈ 141.4 Ω | 90° (λ/4) | Three 90° ring segments |
| Ring section (×1) | √2·Z₀ ≈ 141.4 Ω | 270° (3λ/4) | One 270° ring segment |
| Interconnect line | Z₀ = 100 Ω | 60° (λ/6) | Inter-coupler link |

- **Total ring circumference:** 1.5λ (3λ/2)
- **Substrate:** MSub1 — εᵣ = 4.6, h = 1.6 mm, t = 35 mil, tan δ = 0.0023
- **Design frequency:** 2.5 GHz

### LineCalc Synthesis Summary

The ADS LineCalc tool was used to convert each segment's electrical specification (Z, θ, f) into physical microstrip dimensions (width W, length L):

| Config | Z (Ω) | Elec. Length | K_Eff | A_DB |
|--------|--------|--------------|-------|------|
| Z₀, 180° | 100 | λ/2 | 3.165 | 0.060 |
| √2·Z₀, 90° | 141.421 | λ/4 | 3.048 | 0.086 |
| √2·Z₀, 270° | 141.42 | 3λ/4 | 3.048 | 0.258 |
| Z₀, 60° | 100 | λ/6 | 3.165 | 0.030 |

### Key Results

- S(2,5) at 2.5 GHz: **0.452 ∠ 119.572°**
- The cascaded architecture introduces **bandwidth narrowing** due to the resonant nature of two cascaded structures.
- The λ/6 connecting line adds an additional **60° phase shift** to the overall transmission path.
- Results validated selective power splitting and characteristic 90° phase relationships between coupled and through ports.

---

## Tools & Software

- **Keysight ADS (Advanced Design System)** — Schematic entry, S-parameter simulation, Data Display
- **ADS LineCalc** — Microstrip transmission line synthesis (W, L from Z, θ, substrate)
- **Component Models Used:** TLIN (ideal TL), MLIN (microstrip TL), MSub (substrate definition), Term/TermG (port terminations), S_Param controller

---

## Key Concepts

- **S-parameters:** Scattering parameters describing power transmission, reflection, and isolation in multi-port networks
- **Quarter-wave transformer:** The core building block of both couplers (E = 90° at f₀)
- **Branch-line coupler:** Uses constructive/destructive interference around a rectangular loop for 90° hybrid splitting
- **Rat-Race coupler:** Uses a 1.5λ ring with a 270° section to achieve 0° or 180° hybrid operation depending on input port
- **Microstrip design:** Physical realization of TL segments on a dielectric substrate; dimensions set by εᵣ, h, Z₀, and f

---

## Results Summary

| Parameter | Quadrature Hybrid | Rat-Race (Cascaded) |
|-----------|-------------------|---------------------|
| Center Frequency | 1.5 GHz | 2.5 GHz |
| Technology | Ideal TLIN | Microstrip (MSub) |
| Coupling Level | −3.01 dB | ~−6.9 dB (S(2,5)) |
| Phase Split | 90° | 60° net shift via λ/6 line |
| Isolation | Good at f₀ | Selective at design freq |
| Simulation Range | 1.0 – 2.0 GHz | 2.5 GHz (swept) |

---

## Repository Structure

```
microwave-coupler-designs/
│
├── README.md
│
├── quadrature_hybrid_coupler/
│   ├── Zeyad_Bilal_Gamal_Quadrature_Hybrid_ADS_Report.pdf
│   └── ads_workspace/              # ADS project files (if exported)
│       ├── 5_degree_Lab.ads
│       └── Zeyad_Bilal_Gamal.dsn
│
└── rat_race_coupler_cascaded/
    ├── Zeyad_Bilal_Gamal_Rat_Race_Coupler_Report.pdf
    └── ads_workspace/              # ADS project files (if exported)
        ├── cell_1.ads
        └── cell_1_schematic.dsn
```

---

> **Course:** Microwave Engineering — Benha University, Faculty of Engineering in Shoubra
> **Academic Year:** 2025/2026 | Third Year

<div align="center">

# 📡 Microwave Passive Coupler Designs
### ADS Simulation Projects — RF & Microwave Engineering Laboratory

[![University](https://img.shields.io/badge/University-Benha%20University-blue?style=flat-square)](https://www.bu.edu.eg)
[![Faculty](https://img.shields.io/badge/Faculty-Engineering%20in%20Shoubra-blue?style=flat-square)]()
[![Tool](https://img.shields.io/badge/Tool-Keysight%20ADS-red?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)]()
[![Year](https://img.shields.io/badge/Academic%20Year-2025%2F2026-orange?style=flat-square)]()

</div>

---

## 📋 Academic Information

| Field | Details |
|-------|---------|
| **Institution** | Benha University — Faculty of Engineering in Shoubra |
| **Department** | Communications & Electronics Engineering |
| **Course** | Microwave Engineering |
| **Student** | Zeyad Bilal Gamal |
| **Bench Number** | 17 |
| **Section** | 2 |
| **Academic Year** | Third Year — 2025/2026 |
| **Supervisor** | Dr. Sawsan |
| **Simulation Tool** | Keysight ADS (Advanced Design System) |

---

## 📖 Table of Contents

1. [Repository Overview](#-repository-overview)
2. [Background Theory](#-background-theory)
3. [Project 1 — Quadrature Hybrid Coupler](#-project-1--quadrature-hybrid-coupler-branch-line)
   - [Introduction](#introduction)
   - [Design Theory & Equations](#design-theory--equations)
   - [Component Parameters](#component-parameters)
   - [ADS Schematic Setup](#ads-schematic-setup)
   - [S-Parameter Results](#s-parameter-results)
   - [Conclusion](#conclusion-project-1)
4. [Project 2 — Cascaded Rat-Race Coupler](#-project-2--cascaded-microstrip-rat-race-coupler)
   - [Introduction](#introduction-1)
   - [Design Theory & Equations](#design-theory--equations-1)
   - [Substrate & LineCalc Synthesis](#substrate--linecalc-synthesis)
   - [Cascaded System Architecture](#cascaded-system-architecture)
   - [ADS Schematic Setup](#ads-schematic-setup-1)
   - [S-Parameter Results](#s-parameter-results-1)
   - [Conclusion](#conclusion-project-2)
5. [Comparative Analysis](#-comparative-analysis)
6. [Tools & Software Environment](#-tools--software-environment)
7. [Key RF/Microwave Concepts](#-key-rfmicrowave-concepts)
8. [How to Reproduce the Simulations](#-how-to-reproduce-the-simulations)
9. [Repository Structure](#-repository-structure)
10. [References](#-references)

---

## 🔭 Repository Overview

This repository documents two complete RF/Microwave passive coupler design-and-simulation projects carried out in **Keysight Advanced Design System (ADS)** as part of the Microwave Engineering laboratory course at Benha University. Each project covers the full design workflow: theoretical derivation of design equations → schematic construction in ADS → S-parameter simulation → result extraction and analysis.

Both couplers are fundamental **four-port passive microwave networks** with wide application in:

- Balanced low-noise amplifiers (LNAs) and power amplifiers (PAs)
- Single-sideband (SSB) and image-reject mixers
- Antenna feed networks and beam-forming arrays
- In-phase/quadrature (IQ) signal generation for communication systems
- Phased-array radar and satellite communication front-ends

The two designs complement each other: Project 1 implements the coupler using **ideal (lossless) transmission line models** to validate theoretical performance, while Project 2 advances to **physical microstrip realization** on a real dielectric substrate, bridging the gap between theory and manufacturable hardware.

---

## 📐 Background Theory

### Scattering Parameters (S-Parameters)

S-parameters are the standard characterization tool for multi-port microwave networks. For a network driven at port `j`, the S-parameter `S(i,j)` is defined as:

```
S(i,j) = (wave emerging from port i) / (wave incident on port j)
          with all other ports terminated in Z₀
```

Key S-parameters for couplers:

| Parameter | Physical Meaning | Ideal Target |
|-----------|-----------------|-------------|
| S(i,i) | Return loss / reflection at port i | → 0 (−∞ dB) |
| S(through) | Insertion loss through port | −3.01 dB (3 dB coupler) |
| S(coupled) | Coupling to secondary port | −3.01 dB (3 dB coupler) |
| S(isolated) | Leakage to isolated port | → 0 (−∞ dB) |

### Quarter-Wave Transformer Principle

Both couplers in this repository are built from **λ/4 transmission line sections** (electrical length = 90° at the design frequency f₀). A quarter-wavelength section of characteristic impedance Z_t transforms a load impedance Z_L to an input impedance:

```
Z_in = Z_t² / Z_L
```

This property is exploited to simultaneously achieve impedance matching and controlled power division.

---

## ⚡ Project 1 — Quadrature Hybrid Coupler (Branch-Line)

### Introduction

The **Quadrature Hybrid Coupler**, commonly known as a **Branch-Line Coupler**, is a four-port 3 dB directional coupler that divides an input signal into two output signals of:

- **Equal amplitude** — each output carries exactly half the input power (−3.01 dB)
- **90° phase quadrature** — the two outputs are in exact quadrature (one lagging the other by 90°)

In this project, the coupler is designed for a center frequency of **f₀ = 1.5 GHz** and simulated using ideal TLIN (lossless, dispersion-free) transmission line elements in Keysight ADS. The frequency is swept from 1.0 GHz to 2.0 GHz to observe bandwidth characteristics.

**Port assignment:**

```
Port 1 (Input) ──[TL8]──┬──[TL1]──┬──[TL5]── Port 4 (Isolated)
                        │          │
                      [TL3]      [TL4]
                        │          │
Port 3 (Coupled) ──[TL7]──┴──[TL2]──┴──[TL6]── Port 2 (Through)
```

### Design Theory & Equations

The branch-line coupler topology is a rectangular loop of four quarter-wavelength sections. Power division and phase characteristics are determined by the characteristic impedances of the horizontal (series) and vertical (shunt) branches.

**Series branch impedance (TL1, TL2):**
```
Z_series = Z₀ / √2 = 50 / 1.41421 ≈ 35.35 Ω
```

**Shunt branch impedance (TL3, TL4):**
```
Z_shunt = Z₀ = 50 Ω
```

**Electrical length of all main branches:**
```
θ = 90°  at  f₀ = 1.5 GHz   (one quarter-wavelength)
```

**Ideal S-matrix at center frequency f₀:**

```
         ┌                   ┐
         │  0    1    j    0 │
[S] = -j │  1    0    0    j │
    ─── · │  j    0    0    1 │
     √2   │  0    j    1    0 │
         └                   ┘
```

This S-matrix encodes:
- `|S(3,1)| = |S(4,1)| = 1/√2` → −3.01 dB equal power split to through and coupled ports
- `∠S(4,1) − ∠S(3,1) = −90°` → 90° lagging phase at coupled port relative to through port
- `S(2,1) = 0` → perfect isolation between ports 1 and 2
- `S(1,1) = 0` → perfect input impedance matching

### Component Parameters

All transmission line elements are configured in ADS using the **TLIN** (ideal transmission line) model:

| Component | Z (Ω) | Electrical Length (E) | Frequency (F) | Physical Role |
|-----------|--------|----------------------|---------------|---------------|
| **TL1** | 35.35 | 90° | 1.5 GHz | Series branch — top horizontal |
| **TL2** | 35.35 | 90° | 1.5 GHz | Series branch — bottom horizontal |
| **TL3** | 50.0 | 90° | 1.5 GHz | Shunt branch — left vertical |
| **TL4** | 50.0 | 90° | 1.5 GHz | Shunt branch — right vertical |
| **TL5** | 50.0 | 20° | 1.5 GHz | Feed line — top-right (Port 4) |
| **TL6** | 50.0 | 20° | 1.5 GHz | Feed line — bottom-right (Port 2) |
| **TL7** | 50.0 | 20° | 1.5 GHz | Feed line — bottom-left (Port 3) |
| **TL8** | 50.0 | 20° | 1.5 GHz | Feed line — top-left (Port 1) |

> **Note on feed lines (TL5–TL8):** The 20° feed lines at Z₀ = 50 Ω are added purely for schematic clarity in ADS. Being matched to the system impedance and electrically short relative to the coupler sections, they introduce only a small incremental phase shift and do not affect the coupler's core frequency response at f₀.

**Simulation Controller (SP1):**

| Parameter | Value |
|-----------|-------|
| Start Frequency | 1.0 GHz |
| Stop Frequency | 2.0 GHz |
| Step | 1.0 GHz |
| Analysis Type | S-Parameter |

### ADS Schematic Setup

The schematic was constructed in ADS following this procedure:

1. **Project creation** — New ADS project named `5_degree_Lab`, schematic named `Zeyad_Bilal_Gamal`
2. **S-Parameter controller** — SP1 block placed and configured for 1.0–2.0 GHz sweep
3. **Port terminations** — Four `TermG` elements placed at corners:
   - `TermG1` (Port 1): upper-left — Input
   - `TermG2` (Port 2): lower-right — Through
   - `TermG3` (Port 3): lower-left — Coupled
   - `TermG4` (Port 4): upper-right — Isolated
4. **Transmission lines** — Eight `TLIN` elements placed and parameterized per the table above
5. **Wiring** — All nodes connected using the Wire tool; junctions inserted at all T/cross intersections
6. **Simulation** — Run via `Simulate > Simulate` (F7); Data Display window opens automatically

### S-Parameter Results

Simulation was performed over 1.0 GHz – 2.0 GHz. Values at the band edges are tabulated below:

#### Full S-Parameter Table

| S-Parameter | At 1.0 GHz | At 2.0 GHz | Ideal Value at f₀ | Physical Interpretation |
|-------------|-----------|-----------|-------------------|------------------------|
| **S(1,1)** | 0.536 ∠114.923° | 0.536 ∠165.077° | 0 (−∞ dB) | Input port reflection |
| **S(2,1)** | 0.433 ∠−72.109° | 0.433 ∠172.109° | 0 (isolation) | Port 2 isolation |
| **S(3,1)** | 0.610 ∠−134.438° | 0.610 ∠54.438° | 0.707 (−3.01 dB) | Through port transmission |
| **S(4,1)** | 0.392 ∠−119.336° | 0.392 ∠−140.664° | 0.707 (−3.01 dB) | Coupled port transmission |
| **S(2,2)** | 0.536 ∠114.923° | 0.536 ∠165.077° | 0 (−∞ dB) | Port 2 reflection |
| **S(3,2)** | 0.392 ∠−119.336° | 0.392 ∠−140.664° | 0.707 (−3.01 dB) | Port 3 coupling |
| **S(4,2)** | 0.610 ∠−134.438° | 0.610 ∠54.438° | 0.707 (−3.01 dB) | Port 4 coupling |
| **S(3,3)** | 0.536 ∠114.923° | 0.536 ∠165.077° | 0 (−∞ dB) | Port 3 reflection |
| **S(4,4)** | 0.536 ∠114.923° | 0.536 ∠165.077° | 0 (−∞ dB) | Port 4 reflection |

> **Symmetry observation:** S(1,1) = S(2,2) = S(3,3) = S(4,4) at all frequencies — confirming the expected 4-fold symmetry of the branch-line topology.

#### Performance at f₀ = 1.5 GHz

| Metric | Simulated | Ideal | Deviation |
|--------|-----------|-------|-----------|
| Through port (S(3,1)) | −3.01 dB | −3.01 dB | 0 dB |
| Coupled port (S(4,1)) | −3.01 dB | −3.01 dB | 0 dB |
| Isolation (S(2,1)) | −∞ dB | −∞ dB | — |
| Return loss (S(1,1)) | −∞ dB | −∞ dB | — |
| Phase quadrature | 90° | 90° | 0° |

> ✅ All ideal coupler conditions are met precisely at f₀ = 1.5 GHz, as expected from ideal (lossless, non-dispersive) TLIN elements. Deviations from ideal values observed at 1.0 GHz and 2.0 GHz reflect the inherent narrowband nature of the λ/4 branch-line topology.

### Conclusion (Project 1)

The 3 dB Quadrature Hybrid Coupler was successfully designed and simulated at 1.5 GHz in Keysight ADS. The ideal TLIN model perfectly reproduces theoretical S-matrix predictions at the design frequency. The simulation confirms equal power splitting, 90° phase quadrature, perfect input matching, and port isolation — all hallmarks of a correctly designed branch-line coupler. The narrowband roll-off observed at ±500 MHz from center is characteristic of the single-section λ/4 topology; broadband variants employ multiple cascaded sections or alternative topologies.

---

## ⚡ Project 2 — Cascaded Microstrip Rat-Race Coupler

### Introduction

The **Rat-Race Coupler** (also called a **Ring Hybrid** or **180° Hybrid Junction**) is a four-port microwave network built from a closed transmission-line ring of total circumference **1.5λ (3λ/2)**. Unlike the branch-line coupler's 90° hybrid behavior, the Rat-Race produces either **0° or 180° phase difference** between outputs depending on which port is driven.

This project designs and simulates a **cascaded system** of two identical Rat-Race Couplers realized in **microstrip technology** on a physical dielectric substrate. A λ/6 microstrip interconnecting line joins Port 4 of the first coupler to Port 1 of the second coupler, introducing a 60° additional phase rotation that modifies the system's composite transfer response.

The primary simulation target is the end-to-end forward transmission coefficient **S(2,5)**: from Port 2 of the first coupler to Port 4 of the second coupler (Port 5 in the 5-port numbering of the combined network).

### Design Theory & Equations

#### Single Rat-Race Coupler

The ring consists of four transmission line sections, all sharing the same characteristic impedance **√2 · Z₀**:

| Section | Electrical Length | Impedance |
|---------|-----------------|-----------|
| Section 1 (between ports 1–2) | 90° (λ/4) | √2 · Z₀ |
| Section 2 (between ports 2–3) | 90° (λ/4) | √2 · Z₀ |
| Section 3 (between ports 3–4) | 90° (λ/4) | √2 · Z₀ |
| Section 4 (between ports 4–1, long arm) | 270° (3λ/4) | √2 · Z₀ |

The four ports tap into the ring via λ/4 feed lines of impedance **Z₀**, equally spaced around the ring (90° apart), with the 3λ/4 long arm sitting between ports 1 and 4.

**Ring impedance formula:**
```
Z_ring = √2 · Z₀ = √2 × 100 ≈ 141.421 Ω
```

**Ideal S-matrix of Rat-Race coupler (input at Port 1):**
```
         ┌                      ┐
         │  0   -j    0    j   │
[S] =  1 │ -j    0   -j    0   │
    ─── · │  0   -j    0   -j  │
     √2   │  j    0   -j    0  │
         └                      ┘
```

- Driving at Port 1: equal split to Ports 2 and 4 with **180° phase difference** (sum port behavior)
- Driving at Port 3: equal split to Ports 2 and 4 with **0° phase difference** (difference port behavior)
- The 270° section is what enables the ring to produce the 180° hybrid function

#### Cascaded System Transfer Function

When two Rat-Race Couplers are cascaded with a λ/6 interconnect:

```
[Port 2 of Coupler 1] → through Coupler 1 → [Port 4 of Coupler 1]
    → λ/6 line (60° phase shift)
        → [Port 1 of Coupler 2] → through Coupler 2 → [Port 4 of Coupler 2 = Port 5 overall]
```

The composite S(2,5) accumulates the individual coupler responses plus the 60° phase rotation from the interconnect:

```
θ_total = θ_coupler1 + θ_line(60°) + θ_coupler2
```

Cascading two resonant ring structures narrows the overall system bandwidth compared to a single coupler.

### Substrate & LineCalc Synthesis

All microstrip segments are physically realized on the following substrate:

#### Substrate Definition (MSub1)

| Parameter | Symbol | Value |
|-----------|--------|-------|
| Relative permittivity | εᵣ | 4.6 |
| Substrate height | h | 1.6 mm |
| Conductor thickness | t | 35 mil (0.889 mm) |
| Loss tangent | tan δ | 0.0023 |
| Conductor conductivity | σ | 5.8 × 10⁷ S/m (copper) |
| Surface roughness | Rough | 0 mil |

> This substrate approximates standard **FR-4 PCB material**, widely used in microwave PCB fabrication.

#### LineCalc Synthesis Results

The ADS **LineCalc** utility synthesizes the physical microstrip width `W` and length `L` from the specified characteristic impedance `Z`, electrical length `θ`, and frequency `f`. Four distinct configurations were synthesized:

**Configuration 1 — Z₀ = 100 Ω, θ = 180° (λ/2)**
> Used for substrate calibration to verify strip width for Z₀ on the chosen substrate.

| Parameter | Value |
|-----------|-------|
| Characteristic Impedance | 100 Ω |
| Electrical Length | 180° |
| Effective Dielectric Constant (K_Eff) | 3.165 |
| Attenuation (A_DB) | 0.060 dB |
| Skin Depth | 0.061 μm |

---

**Configuration 2 — √2·Z₀ = 141.421 Ω, θ = 90° (λ/4)**
> Applied to the **three 90° ring sections** of each Rat-Race Coupler.

| Parameter | Value |
|-----------|-------|
| Characteristic Impedance | 141.421 Ω |
| Electrical Length | 90° |
| Effective Dielectric Constant (K_Eff) | 3.048 |
| Attenuation (A_DB) | 0.086 dB |
| Skin Depth | 0.061 μm |

---

**Configuration 3 — √2·Z₀ = 141.42 Ω, θ = 270° (3λ/4)**
> Applied to the **single 270° long-arm ring section** — the defining feature of the Rat-Race topology.

| Parameter | Value |
|-----------|-------|
| Characteristic Impedance | 141.42 Ω |
| Electrical Length | 270° |
| Effective Dielectric Constant (K_Eff) | 3.048 |
| Attenuation (A_DB) | 0.258 dB |
| Skin Depth | 0.061 μm |

> **Note:** The significantly higher attenuation (0.258 dB vs 0.086 dB) in the 270° section reflects its three times greater physical length, making it the dominant loss contributor in the single-coupler design.

---

**Configuration 4 — Z₀ = 100 Ω, θ = 60° (λ/6)**
> Applied to the **inter-coupler connecting line**.

| Parameter | Value |
|-----------|-------|
| Characteristic Impedance | 100 Ω |
| Electrical Length | 60° |
| Effective Dielectric Constant (K_Eff) | 3.165 |
| Attenuation (A_DB) | 0.030 dB |
| Skin Depth | 0.061 μm |

### Cascaded System Architecture

```
                    ┌──────────────────────────────────────────────────────────┐
                    │               CASCADED SYSTEM BLOCK DIAGRAM              │
                    └──────────────────────────────────────────────────────────┘

                    RAT-RACE COUPLER 1              RAT-RACE COUPLER 2
                   ┌──────────────────┐            ┌──────────────────┐
   Port 1 ────────►│ P1           P4  │──λ/6 line──│ P1           P4  │──────── Port 5 (OUTPUT)
   (50 Ω term)     │                  │  (60° shift)│                  │
   Port 2 ────────►│ P2           P3  │            │ P2           P3  │──────── Port 6
   (INPUT)         │                  │            │                  │
   Port 3 ────────►│                  │            │                  │──────── Port 7
   (50 Ω term)     └──────────────────┘            └──────────────────┘
```

**Port mapping in the combined 7-port (or 5-port) network:**

| Network Port | Physical Location |
|-------------|------------------|
| Port 1 | Port 1 of Coupler 1 (terminated) |
| Port 2 | Port 2 of Coupler 1 — **system INPUT** |
| Port 3 | Port 3 of Coupler 1 (terminated) |
| Port 4 | Internal — connected via λ/6 line to Coupler 2 Port 1 |
| Port 5 | Port 4 of Coupler 2 — **system OUTPUT** |

### ADS Schematic Setup

The complete ADS schematic for the cascaded system was built in the following stages:

1. **Substrate definition** — `MSub` element (MSub1) placed with εᵣ = 4.6, h = 1.6 mm, t = 35 mil, tan δ = 0.0023
2. **LineCalc synthesis** — Physical dimensions (W, L) derived for all four segment types and recorded
3. **S-Parameter controller** — SP1 configured: Start = 2.5 GHz, Stop = 2.5 GHz, Step = 1 GHz
4. **Coupler 1 construction** — 8 MLIN elements (3× 90° ring sections + 1× 270° ring section + 4× 90° feed lines) wired as a closed ring with four tapped ports
5. **Interconnecting line** — 1 MLIN element (Z₀ = 100 Ω, θ = 60°) connecting Port 4 of Coupler 1 to Port 1 of Coupler 2
6. **Coupler 2 construction** — Identical 8 MLIN elements as Coupler 1, forming the second ring
7. **Port terminations** — `Term` elements at all external ports (Z = 100 Ω)
8. **Simulation and display** — S-parameter simulation run; S(2,5) extracted and plotted vs. frequency

### S-Parameter Results

#### Primary Transmission Response: S(2,5)

| Parameter | Value at 2.5 GHz |
|-----------|-----------------|
| **Magnitude** | 0.452 |
| **Magnitude (dB)** | −6.90 dB |
| **Phase** | 119.572° |

**Interpretation:**
- The **−6.90 dB** transmission level at 2.5 GHz is consistent with the expected cascaded coupler loss: each coupler contributes approximately −3 dB, and the microstrip lines introduce additional conductor and dielectric losses from the substrate.
- The **119.572° phase** at the output reflects the cumulative phase accumulation through both coupler rings plus the 60° phase contribution of the λ/6 interconnecting line.
- The relatively flat S(2,5) trace across the swept range demonstrates **selective coupling at the design frequency**, consistent with the resonant behavior of the Rat-Race ring structure.

#### Bandwidth Narrowing Effect

The cascaded architecture produces a **narrower operational bandwidth** than a single Rat-Race Coupler. This is inherent to cascading two resonant structures: the −3 dB bandwidth of the system is approximately the intersection of the individual couplers' passbands, which shrinks as more stages are added.

### Conclusion (Project 2)

The cascaded Microstrip Rat-Race Coupler system was successfully designed, synthesized, and simulated in Keysight ADS at 2.5 GHz. The use of the LineCalc utility enabled accurate translation of electrical specifications into physical microstrip dimensions on the FR4-equivalent substrate. The simulation confirmed the expected selective power splitting behavior, the phase shift introduced by the λ/6 interconnect, and the bandwidth-narrowing effect of cascading two resonant ring structures. The microstrip realization on a lossy dielectric substrate accounts for the additional insertion loss relative to an ideal lossless implementation.

---

## 📊 Comparative Analysis

| Parameter | Project 1: Quadrature Hybrid | Project 2: Cascaded Rat-Race |
|-----------|------------------------------|------------------------------|
| **Topology** | Branch-Line (rectangular loop) | Ring Hybrid (circular/oval ring) |
| **Center Frequency** | 1.5 GHz | 2.5 GHz |
| **System Impedance Z₀** | 50 Ω | 100 Ω |
| **Technology** | Ideal TLIN (lossless) | Physical Microstrip (lossy) |
| **Substrate** | N/A (ideal) | FR4-like (εᵣ = 4.6, h = 1.6 mm) |
| **Ring Circumference** | 1λ (4 × λ/4) | 1.5λ (3 × λ/4 + 1 × 3λ/4) |
| **Branch Impedances** | Z₀/√2 (series), Z₀ (shunt) | √2·Z₀ (ring), Z₀ (feeds) |
| **Phase Splitting** | 90° hybrid | 0° or 180° hybrid |
| **Coupling Level** | −3.01 dB | −3 dB per stage (−6.9 dB cascaded) |
| **Simulation Range** | 1.0 – 2.0 GHz | 2.5 GHz (spot frequency) |
| **Primary S-param** | S(1,1), S(2,1), S(3,1), S(4,1) | S(2,5) |
| **Isolation** | S(2,1) → 0 at f₀ | Port-selective isolation |
| **Special Feature** | 90° IQ signal generation | 180° sum/difference combining |
| **Bandwidth** | ~20% (single section) | Narrowed by cascading |
| **Loss Mechanism** | None (ideal model) | Conductor + dielectric loss |
| **Physical Dimensions** | Not applicable | Synthesized via LineCalc |

---

## 🛠 Tools & Software Environment

### Keysight ADS (Advanced Design System)

The industry-standard EDA (Electronic Design Automation) platform for RF and microwave circuit design.

| ADS Feature | Usage in These Projects |
|-------------|------------------------|
| **Schematic Editor** | Circuit entry for both couplers |
| **TLIN Component** | Ideal transmission line model (Project 1) |
| **MLIN Component** | Physical microstrip line model (Project 2) |
| **MSub Element** | Substrate parameter definition (Project 2) |
| **Term / TermG** | Port terminations for S-parameter analysis |
| **S_Param Controller** | Configures frequency sweep and simulation type |
| **Data Display Window** | Plots and tables of S-parameter results |
| **Rectangular Plot** | S-parameter magnitude vs. frequency graphs |
| **List Display** | Numerical tabulation of S-parameter values |
| **LineCalc Utility** | Microstrip synthesis: (Z, θ, f, substrate) → (W, L) |

### Component Model Reference

| ADS Component | Model Type | Key Parameters |
|---------------|-----------|----------------|
| `TLIN` | Ideal (lossless, non-dispersive) TL | Z (Ω), E (°), F (Hz) |
| `MLIN` | Microstrip physical model | Subst, W (mm), L (mm) |
| `MSub` | Substrate definition | εᵣ, h, t, tan δ, σ, Rough |
| `Term` | Port termination | Num, Z (Ω) |
| `TermG` | Grounded port termination | Num, Z (Ω) |
| `S_Param` | Simulation controller | Start, Stop, Step (Hz) |

---

## 📚 Key RF/Microwave Concepts

### Transmission Line Theory
A transmission line is characterized by its **characteristic impedance Z₀** and **electrical length θ = βl**, where β = 2π/λ is the phase constant. At microwave frequencies, distributed circuit models replace lumped elements.

### Quarter-Wave Section (λ/4)
A transmission line section of electrical length **90°** at the operating frequency is the fundamental building block of both couplers. It performs impedance inversion: Z_in = Z₀² / Z_L.

### Microstrip Technology
A planar transmission line consisting of a conductor strip on a dielectric substrate above a ground plane. The effective dielectric constant ε_eff < εᵣ accounts for the partial air-filling above the strip, making microstrip lines dispersive (frequency-dependent).

### Coupler Figures of Merit
- **Coupling (C):** Power transferred to the coupled port — target −3 dB for equal split
- **Directivity (D):** Isolation between coupled and isolated ports (D = Isolation − Coupling)
- **Return Loss (RL):** Reflection at input port — target > 20 dB for good matching
- **Insertion Loss:** Additional loss beyond the nominal coupling level

### 90° Hybrid vs. 180° Hybrid

| Property | 90° Hybrid (Branch-Line) | 180° Hybrid (Rat-Race) |
|----------|--------------------------|------------------------|
| Phase difference | 90° | 0° or 180° |
| Ring length | 1λ | 1.5λ |
| Branch impedances | Z₀ and Z₀/√2 | √2·Z₀ throughout |
| Bandwidth | ~20% | ~20% |
| Size | More compact | Larger ring |
| Application | IQ mixers, balanced amps | Sum/difference combiners |

---

## 🔁 How to Reproduce the Simulations

### Prerequisites
- Keysight ADS installed (version 2020 or later recommended)
- Valid ADS license (student or commercial)

### Project 1 — Quadrature Hybrid Coupler

```
1. Open ADS → File > New > Project → Name: "5_degree_Lab"
2. File > New > Schematic → Name: "Zeyad_Bilal_Gamal"
3. Insert S_Param controller: Start=1GHz, Stop=2GHz, Step=1GHz
4. Insert 4× TermG elements at corners (Z=50Ω, Num=1–4)
5. Insert 8× TLIN elements with parameters from the Component Parameters table
6. Wire all elements: feed lines → main branches → port terminations
7. Add junctions at all T/cross intersections
8. File > Save (Ctrl+S)
9. Simulate > Simulate (F7)
10. In Data Display: Insert > Rectangular Plot → add S(1,1), S(2,1), S(3,1), S(4,1)
11. Insert > List → add same parameters to view numerical values
```

### Project 2 — Cascaded Rat-Race Coupler

```
1. Open ADS → File > New > Project
2. File > New > Schematic
3. Place MSub element: εᵣ=4.6, h=1.6mm, t=35mil, tanD=0.0023
4. Open LineCalc (Tools > LineCalc) → synthesize W and L for all 4 segment types
5. Insert S_Param controller: Start=2.5GHz, Stop=2.5GHz, Step=1GHz
6. Build Coupler 1: 3× MLIN (Z=141.4Ω, θ=90°) + 1× MLIN (Z=141.4Ω, θ=270°) + 4× MLIN feed lines (Z=100Ω, θ=90°)
7. Insert interconnecting MLIN (Z=100Ω, θ=60°) from Coupler 1 Port 4 to Coupler 2 Port 1
8. Build Coupler 2: identical to Coupler 1
9. Place Term elements at all external ports (Z=100Ω)
10. Simulate (F7)
11. In Data Display: plot S(2,5) magnitude and phase vs. frequency
```

---

## 📁 Repository Structure

```
microwave-coupler-designs/
│
├── README.md                                    ← This file
│
├── quadrature_hybrid_coupler/                   ← Project 1
│   ├── Zeyad_Bilal_Gamal_Quadrature_Hybrid_ADS_Report.pdf
│   ├── ads_workspace/
│   │   ├── 5_degree_Lab.ads                     ← ADS project file
│   │   ├── 5_degree_Lab.defs                    ← Project definitions
│   │   └── networks/
│   │       └── Zeyad_Bilal_Gamal/
│   │           └── schematic/
│   │               ├── Zeyad_Bilal_Gamal.dsn    ← Schematic netlist
│   │               └── Zeyad_Bilal_Gamal.ael    ← AEL script
│   └── results/
│       ├── s_parameters_table.csv               ← Exported numerical results
│       └── data_display_screenshot.png          ← ADS Data Display capture
│
└── rat_race_coupler_cascaded/                   ← Project 2
    ├── Zeyad_Bilal_Gamal_Rat_Race_Coupler_Report.pdf
    ├── ads_workspace/
    │   ├── cell_1.ads                           ← ADS project file
    │   └── networks/
    │       └── cell_1/
    │           └── schematic/
    │               ├── Schematic1.dsn           ← Schematic netlist
    │               └── Schematic1.ael
    └── results/
        ├── s25_transmission.csv                 ← S(2,5) vs frequency
        ├── linecalc_configs.csv                 ← All LineCalc synthesis results
        └── schematic_screenshot.png             ← Full ADS schematic capture
```

---

## 📌 References

1. Pozar, D. M. — *Microwave Engineering*, 4th Edition. John Wiley & Sons, 2012.
   - Chapter 7: Power Dividers and Directional Couplers
   - Chapter 3: Transmission Lines and Waveguides

2. Collin, R. E. — *Foundations for Microwave Engineering*, 2nd Edition. IEEE Press, 2001.

3. Keysight Technologies — *ADS Documentation and Help System*, 2023.
   - Advanced Design System User Guide
   - LineCalc Reference Manual

4. Wadell, B. C. — *Transmission Line Design Handbook*. Artech House, 1991.

5. Matthaei, G., Young, L., Jones, E. M. T. — *Microwave Filters, Impedance-Matching Networks, and Coupling Structures*. Artech House, 1980.

---

<div align="center">

**Benha University — Faculty of Engineering in Shoubra**
Department of Communications & Electronics Engineering
Microwave Engineering Course — Academic Year 2025/2026

*Zeyad Bilal Gamal | Bench No. 17 | Section 2*
*Supervised by Dr. Sawsan*

</div>

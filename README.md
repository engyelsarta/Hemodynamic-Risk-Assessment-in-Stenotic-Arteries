# Hemodynamic Risk Assessment in Stenotic Arteries
**SBEG201 – Biotransport | Systems and Biomedical Engineering Dept.**

A Computational Fluid Dynamics (CFD) study simulating blood flow through stenotic arteries using ANSYS Fluent, comparing Newtonian and Non-Newtonian blood rheology across varying stenosis severities.

---

## Project Overview

This project investigates how arterial blockages (stenosis) affect blood pressure and flow behavior using CFD simulation. We selected the **Common Femoral Artery (CFA)** as the study vessel due to its clinical relevance in Peripheral Arterial Disease (PAD). Four simulation models were developed — three geometric variants under Newtonian blood assumptions, and one Non-Newtonian model for rheological comparison.

---

## Artery & Simulation Parameters

| Parameter | Value | Source |
|---|---|---|
| Artery | Common Femoral Artery (CFA) | — |
| Diameter | 6.9 mm | Schnyder et al., 2001 |
| Length | 43.3 mm | Schnyder et al., 2001 |
| Inlet velocity | 0.153 m/s | Cho & Kensey, 1991 |
| Volumetric flow rate | 344 ml/min | Cho & Kensey, 1991 |
| Newtonian viscosity (µ) | 0.0035 kg/m·s | — |
| Flow regime | Steady, laminar | — |
| Solver | Pressure-based (ANSYS Fluent) | — |

### Non-Newtonian Viscosity: Carreau–Yasuda Model

$$\eta(\dot{\gamma}) = \eta_\infty + (\eta_0 - \eta_\infty)\left[1 + (\lambda\dot{\gamma})^a\right]^{(n-1)/a}$$

| Coefficient | Value |
|---|---|
| η₀ (zero-shear viscosity) | 0.056 Pa·s |
| η∞ (infinite-shear viscosity) | 0.00345 Pa·s |
| λ (relaxation time) | 1.902 s |
| a (Yasuda parameter) | 1.25 |
| n (power-law index) | 0.22 |

---

## Models

| Model | Description | Stenosis | Rheology |
|---|---|---|---|
| Model 1 | Healthy artery | 0% | Newtonian |
| Model 2 | Moderate stenosis | 50% area reduction | Newtonian |
| Model 3 | Severe stenosis | 75% area reduction | Newtonian |
| Model 4 | Severe stenosis | 75% area reduction | Non-Newtonian (Carreau–Yasuda) |

Stenosis geometry was implemented using a **smooth cosine-shaped profile** to ensure biological realism.

---

## Geometry & Meshing

- **Approach:** Axisymmetric 2D profile revolved to 3D fluid domain
- **Method:** MultiZone sweep with hexahedral elements
- **Global element size:** 0.3 mm; body sizing 0.2 mm
- **Stenosis wall face sizing:** 5×10⁻² mm (local refinement)
- **Inflation layers:** 8 layers, first-layer thickness 5×10⁻³ mm, growth rate 1.2
- **Cell limit:** Within ANSYS Student 512,000-cell constraint

<img width="824" height="466" alt="e645d4c8-73b3-4e36-ae53-1bc8386cd142" src="https://github.com/user-attachments/assets/ba686aae-6fc3-494c-a064-da3481f7e67c" />
<img width="1217" height="756" alt="Screenshot 2026-05-21 004830" src="https://github.com/user-attachments/assets/72181472-32ac-410f-9b41-5f386059816e" />

---

## Results

### Part 1: Geometric Analysis (Young's Curve)

| Model | Stenosis (%) | ΔP (Pa) |
|---|---|---|
| Healthy | 0 | 15.20 |
| Moderate | 50 | 27.99 |
| Severe | 75 | 84.58 |

The pressure drop–stenosis relationship is **strongly non-linear**, consistent with Young's Curve. From 0–50% stenosis the curve is relatively flat; beyond ~60–70% it spikes exponentially. This reflects Poiseuille's Law, where resistance scales with the **fourth power of the radius** — small geometric changes in severe stenosis produce massive hemodynamic consequences.

**Clinical implication:** Patients with up to 50% blockage are often asymptomatic. The sudden exponential increase beyond the critical threshold explains why stable patients can transition rapidly to critical ischemia without gradual warning symptoms.

<img width="690" height="470" alt="WhatsApp Image 2026-05-21 at 12 52 54 AM" src="https://github.com/user-attachments/assets/3c5bd425-7c3f-48be-bb7d-2fbc22b1c264" />

---

### Part 2: Rheological Comparison (Model 3 vs. Model 4)

#### Recirculation Zone
The Non-Newtonian model produces a **longer post-stenotic recirculation zone**. Shear-thinning reduces local viscosity at the high-shear stenosis throat, allowing the central jet to extend further downstream before reattaching to the arterial wall. The Newtonian model's constant viscosity artificially increases jet resistance, causing premature reattachment.

#### Wall Shear Stress (WSS)

| Model | Peak WSS (Pa) |
|---|---|
| Newtonian (Model 3) | 89.35 |
| Non-Newtonian (Model 4) | 89.43 |

The difference is ~0.1%. At the stenosis throat, extremely high shear rates push Non-Newtonian viscosity toward its infinite-shear limit (η∞), producing near-Newtonian behavior locally. However, the Newtonian model **underestimates** stress in adjacent low-shear regions.

**Clinical implication:** Low-WSS regions (recirculation zones) are "atheroprone" — stagnant, swirling flow increases lipid residence time, promotes endothelial dysfunction, and accelerates secondary plaque deposition, creating a vicious cycle of disease progression.


<img width="1206" height="449" alt="Velocity streamlines" src="https://github.com/user-attachments/assets/16a8c107-bfd8-446f-9722-a308c368085e" />

<img width="1206" height="449" alt="Velocity pathlines" src="https://github.com/user-attachments/assets/74c34739-5d2b-4fd1-bf75-be1b41c0b209" />

<img width="451" height="297" alt="Screenshot 2026-05-21 005740" src="https://github.com/user-attachments/assets/c58bb427-5e40-472d-8c02-cda13e341ed9" />

---

## Assumptions & Limitations

- Flow assumed **steady and non-pulsatile** (ignores cardiac cycle effects)
- Artery walls assumed **rigid** (no fluid-structure interaction)
- Geometry is **axisymmetric** (ignores patient-specific curvature and branching)
- Inlet velocity is **uniform** (no patient-specific Womersley profile)
- Laminar flow assumption for Model 4 masks turbulent transition effects

---

## Why Simple Math Fails

The Bernoulli equation assumes inviscid, incompressible, steady flow along a streamline — conditions that break down in diseased arteries. Viscous losses, flow separation, recirculation, and non-Newtonian rheology all contribute to pressure drop in ways Bernoulli cannot capture. CFD resolves the full Navier–Stokes equations and allows local viscosity to vary with shear rate, making it far more representative of real hemodynamic conditions.

---

## References

1. Nichols, W. W., O'Rourke, M. F., & Vlachopoulos, C. — *McDonald's Blood Flow in Arteries*, 6th ed., Hodder Arnold, 2011.
2. Ku, D. N. — "Blood flow in arteries," *Annual Review of Fluid Mechanics*, vol. 29, pp. 399–434, 1997.
3. Schnyder, G. et al. — "Common femoral artery anatomy," *Catheterization and Cardiovascular Interventions*, vol. 53, no. 3, pp. 289–295, 2001.
4. Cho, Y. I., & Kensey, K. R. — "Effects of the non-Newtonian viscosity of blood," *Biorheology*, vol. 28, pp. 241–262, 1991.

---

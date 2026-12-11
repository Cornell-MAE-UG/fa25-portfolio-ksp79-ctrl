---
layout: project
title: 3270TorqueWrench
description: Class project
technologies:
fontsize: 11pt
geometry: margin=1in
papersize: letter
pagestyle: empty
header-includes:
  - \pagenumbering{gobble}
image: /assets/images/cad_iso.png
---
<style>
.wrench img { max-width: 600px; width: 100%; height: auto; display: block; margin: 1em auto; }
</style>

<div class="wrench" markdown="1">
  
# MAE 3270 Design Project: 3/8 in Drive Torque Wrench (600 in-lbf)

*Worked: Alone.*

**Goal:** Design a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. Requirements: at least 1 in handle deflection at 600 in-lbf; safety factor 2 against yield/brittle failure; safety factor 2 against crack growth from a 0.04 in crack; fatigue safety factor 1.5 for 10^5 cycles of fully reversed torque; plus low cost, good machinability, low weight, recyclable, corrosion resistant.

---

## 1. The Baseline Design

### 1.1 Results

Baseline: M42 steel, L = 16 in, b = 0.5 in (thickness), h = 0.45 in (width).

| | Hand calculation | FEM (Ansys) |
|---|---|---|
| Maximum normal stress | 35.56 ksi | 96.2 ksi (at the drive/handle junction) |
| Load-point deflection | 0.421 in | 0.467 in |

FEM model: static structural, Ansys Workbench 2026 R1. Material M42 (E = 32e6 psi, nu = 0.29). Fixed support on the outer faces of the upper 0.4 in of the drive; lateral force F = T/L = 37.5 lbf at the handle end. Mesh: 4,669 nodes, 1,623 elements

![Baseline FEM normal stress]({{ "/assets/images/baseline_stress.png" | relative_url }})
![Baseline FEM deflection]({{ "/assets/images/baseline_deflection.png" | relative_url }})
![Baseline mesh]({{ "/assets/images/baseline_mesh.png" | relative_url }})
![Baseline stress probes along the handle]({{ "/assets/images/baseline_probes.png" | relative_url }})
![Baseline loads and boundary conditions]({{ "/assets/images/baseline_bc.png" | relative_url }})

### 1.2 Questions

**1. How do the FEM and hand-calculated maximum normal stresses compare?**
The FEM maximum (96.2 ksi) is about 2.7 times the hand-calculated value (35.56 ksi). Beam theory gives the nominal bending stress sigma = M(h/2)/I of a uniform rectangular cantilever. The FEM model includes the drive and the abrupt change in geometry where the handle meets it, which creates a local stress concentration that beam theory cannot capture. Away from the drive the FEM stresses follow the beam-theory trend: the probes at 2.9, 6.0 and 10.6 in from the drive end read 33.6, 26.7 and 16.3 ksi, falling linearly with distance as the bending moment does, and extrapolating back toward the drive gives a value close to the 35.56 ksi hand calculation. The 96 ksi peak is local to the junction (a sharp inside corner, so it also depends on the mesh).

**2. How do the FEM and hand-calculated displacements compare?**
The FEM deflection (0.467 in) is about 11% larger than the hand calculation (0.421 in). The hand calculation assumes an ideal cantilever that is rigidly clamped at the handle root. In the FEM the load path goes through the drive, which is only clamped at its upper 0.4 in, and the joint between the drive and the handle is not perfectly rigid, so the structure is slightly more compliant. Shear deformation, which beam theory ignores, adds a small amount as well.

---

## 2. My Design

### 2.1 Results

**Design summary:** Ti-6Al-4V (annealed) tapered handle, constant thickness b = 1.15 in, width tapering linearly from 0.50 in at the drive to 0.15 in at the tip, with a 3/8 in square drive (two blocks, 0.1 in and 0.4 in tall) and a [FILLET RADIUS] in fillet where the drive meets the handle. The load point is L = 22.19 in from the drive center, so the load for a 600 in-lbf torque is F = T/L = 27.04 lbf.

**Hand Calculations**

![Hand calculation, page 1]({{ "/assets/images/hand_calc_1.png" | relative_url }})

**CAD model (Autodesk Fusion):**

![CAD isometric view]({{ "/assets/images/cad_iso.png" | relative_url }})
![CAD top view with dimensions]({{ "/assets/images/cad_top_dims.png" | relative_url }})
![CAD side view with dimensions]({{ "/assets/images/cad_side_dims.png" | relative_url }})

Key dimensions: overall handle length 23.19 in (22.19 in from the drive center to the load point, plus a 1.00 in stub behind it); width 0.50 in at the drive tapering to 0.15 in at the tip; thickness 1.15 in. Drive: 0.375 in x 0.375 in square, 0.5 in tall in total (0.1 in + 0.4 in), centered across the handle width. Fillet radius [FILLET RADIUS] in at the base of the drive.

**Material: Ti-6Al-4V, annealed** (Granta EduPack, minimum of each range used)

| Property | Value |
|---|---|
| Young's modulus E | 16 x 10^6 psi |
| Poisson's ratio | 0.34 |
| Tensile strength | 125 ksi |
| Yield strength | 114 ksi |
| Fracture toughness K_IC | 76.4 ksi sqrt(in) |
| Fatigue strength (10^5 cycles, R = -1) | 60.2 ksi |
| Density | 0.159 lb/in^3 |
| Price | $10.8 to $12.4 per lb |

![Granta fatigue strength at 1e5 cycles]({{ "/assets/images/granta_fatigue.png" | relative_url }})
![Granta recycling and end of life]({{ "/assets/images/granta_recycling.png" | relative_url }})

**Why this material and shape:** The baseline fails on crack growth (safety factor 1.06). Ti-6Al-4V has high strength and fracture toughness, and its low modulus (half that of steel) lets the handle deflect over 1 inch while staying strong. A longer handle (22.19 in) lowers the load for the same torque (F = T/L), and the taper puts material where the bending moment is largest (at the drive) and removes it near the tip, where it adds weight but little strength. A fillet at the drive reduces the local stress concentration that the baseline FEM showed.

**Hand calculation.**

*Load:* F = T / L = 600 / 22.19 = 27.04 lbf.

*Geometry (x measured from the tip):* h(x) = h_t + k x, with h_t = 0.15 in, h_r = 0.50 in and k = (h_r - h_t) / L = (0.50 - 0.15) / 22.19 = 0.015773.
I(x) = b h(x)^3 / 12. At the root, I_r = 1.15 (0.50)^3 / 12 = 0.011979 in^4.

*Bending stress:* sigma(x) = M(x) (h/2) / I = 6 F x / (b h^2).

- At the root: sigma = 600 (0.25) / 0.011979 = 12.5 ksi.
- The maximum along the length occurs where h = 2 k x, i.e. at x = h_t / k = 9.51 in from the tip, where h = 0.30 in and M = 257 in-lbf: sigma_max = 6 (27.04)(9.51) / (1.15 x 0.30^2) = **14.9 ksi** (nominal).

*Deflection at the load point:* delta = integral from 0 to L of F x^2 / (E I(x)) dx. With u = h_t + k x this integrates to

delta = [12 F / (E b k^3)] [ ln u + 2 h_t / u - h_t^2 / (2 u^2) ], evaluated from u = 0.15 to u = 0.50.

The bracket equals 0.2590 and the prefactor equals 4.494, so delta = **1.16 in**.

*Crack growth:* K = 1.12 sigma sqrt(pi a) = 1.12 (14.9) sqrt(pi x 0.04) = 5.92 ksi sqrt(in).

*Sensitivity:* delta / T = 1.16 / 600 = 0.0019 in per in-lbf.

| Requirement | Hand (nominal 14.9 ksi) | FEM peak (42.3 ksi) | Needed |
|---|---|---|---|
| Deflection | 1.16 in | 1.25 in | at least 1 in |
| Static safety factor, tensile (125 ksi) | 8.4 | 2.96 | at least 2 |
| Static safety factor, yield (114 ksi) | 7.6 | 2.70 | at least 2 |
| Crack growth safety factor (76.4 / K) | 12.9 | 4.55 | at least 2 |
| Fatigue safety factor (60.2 / sigma) | 4.0 | 1.42 | at least 1.5 |

The strength, crack growth and deflection requirements are met on both the hand and the FEM numbers. Fatigue is met on the nominal stress (as in the baseline reference outputs) but, based on the FEM peak at the drive fillet, it is 1.42, which is slightly below 1.5. That peak is a local concentration (about 3.4 times the nominal bending stress at the junction, 12.5 ksi), and a larger fillet or slightly more thickness would raise the fatigue safety factor above 1.5.

**Loads and boundary conditions (FEM):** Fixed support on the outer faces of the upper 0.4 in drive block (as the handout specifies), and a 27.04 lbf lateral force across the width on the end face of the handle, so that the moment at the drive is 600 in-lbf. Bonded contact connects the upper drive block to the handle body.

![Loads and boundary conditions]({{ "/assets/images/bc_diagram.png" | relative_url }})

**Mesh:** [NODES] nodes, [ELEMENTS] elements (tetrahedral handle with refinement at the drive fillet; hex drive blocks).

![Mesh]({{ "/assets/images/mesh.png" | relative_url }})

**FEM contour plots:**

![Normal stress contour]({{ "/assets/images/stress_contour.png" | relative_url }})
![Total deformation contour]({{ "/assets/images/deformation_contour.png" | relative_url }})

**FEM results:**

| | Hand calculation | FEM |
|---|---|---|
| Maximum normal stress | 14.9 ksi (nominal, along the handle) | 42.3 ksi (local peak at the drive fillet) |
| Load-point deflection | 1.16 in | 1.2515 in |

Sensitivity: 1.2515 in / 600 in-lbf = 0.0021 in per in-lbf of torque (hand: 0.0019).

The FEM deflection is about 7.5% higher than the hand calculation, for the same reason as in the baseline: the drive and the joints are not perfectly rigid. The FEM maximum stress is a local concentration where the drive meets the handle. The tension (42,268 psi) and compression (-42,257 psi) peaks are equal and opposite, as expected for bending. The peak is below the yield strength (114 ksi), and the strength safety factor based on it is 2.96.

**Weight, cost, and other factors** (weight = density x volume; the handle is tapered, so L x b x h does not apply):
Volume = 1.15 [ (0.50 + 0.15)/2 x 22.19 + 1.00 x 0.50 ] + 0.375^2 x 0.5 = 8.94 in^3.

| | Baseline (M42 steel) | My design (Ti-6Al-4V) |
|---|---|---|
| Weight | 1.04 lb | 1.42 lb |
| Material cost | $6.26 | about $16.5 (range $15.3 to $17.6 at $10.8 to $12.4 per lb) |
| Recyclable | yes | yes (about 49% recycled content in current supply) |
| Fresh-water corrosion resistance | acceptable | excellent |
| Machinability | average | poor (low recommended machining speed, 38 sfm); the drive can gall, which anodizing helps with |

This design fixes the crack-growth failure of the baseline and meets the deflection and strength requirements, at the cost of a heavier (about 37% more) and more expensive wrench than the baseline, because the long, thick handle holds the stress down. Machining the taper and the fillet in titanium is the main manufacturing challenge.

---

### 2.2 Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**
Manufacturing cost beyond raw material (machining time, tooling wear on titanium, scrap, finishing and anodizing), supply and price volatility of titanium, accuracy and repeatability of the torque reading over many cycles (calibration drift, hysteresis), user safety (overload and how the tool fails), compliance with torque-tool standards such as ISO 6789, ergonomics and grip comfort, readability of the scale, packaging and shipping, warranty and service, the environmental footprint of making the metal, and how the product looks and feels to a customer.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**
Detailed mechanism and indicator design, tolerancing and GD&T, calibration and metrology methods, fatigue and fracture testing, design for manufacturing for titanium parts, process selection and cost estimation, relevant standards and certification, supply-chain and quality management, and more advanced FEM skills such as mesh convergence studies, fillets, and contact modeling. This project showed me that the FEM peak stress depends on the mesh and the fillet, so I would also need to learn how to judge when an FEM result is converged.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**
I would talk to experienced engineers and machinists, and ask suppliers and metrology labs for guidance. I would read the actual standards (ISO, ASTM, ASME), handbooks, and journal papers, take targeted courses or training, and test physical prototypes. Internships, mentors, professional societies, and visiting a manufacturing facility are ways to learn what is not written down.

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**
Materials, tools, software, standards, and manufacturing methods keep changing, and real products need knowledge that no single course covers. I plan to keep learning on the job by asking questions and seeking mentors, take on projects that stretch my skills, read standards and technical papers, and build projects of my own so that I keep applying what I learn.
</div>

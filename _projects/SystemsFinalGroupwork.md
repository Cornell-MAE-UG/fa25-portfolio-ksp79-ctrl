---
layout: project
title: Sassy Satellites, Hubble Telescope Attitude Control
description: MAE 3260 final group project
technologies: System Dynamics, State-Space Modeling, Bode Plots, Passive Damper Design, Feedback Control
fontsize: 11pt
geometry: margin=1in
papersize: letter
pagestyle: empty
header-includes: -\pagenumbering{gobble}
image: /assets/images/systems_step_response.png
---

## Final Project Report

[Download the final project report (PDF)]({{ "/assets/images/Systems_Final_Report.pdf" | relative_url }})

<object data="{{ '/assets/images/Systems_Final_Report.pdf' | relative_url }}" type="application/pdf" width="100%" height="900px" aria-label="MAE 3260 final project report">
  <p>Your browser can't show the PDF here. <a href="{{ '/assets/images/Systems_Final_Report.pdf' | relative_url }}">Download the report (PDF)</a>.</p>
</object>

## Overview

For the MAE 3260 final group project, our team ("Sassy Satellites": Kevin, Ilana and Tien) explored the attitude control system of the Hubble Space Telescope. We looked at how the telescope turns toward targets and holds its pointing accuracy while vibrations and disturbance torques act on it, including vibration from its solar arrays and from its spinning reaction wheels. We modeled a flexible solar array and used Bode plots to study its resonance, designed a spring and damper system to reduce vibration from a reaction wheel, and designed a feedback controller that points the telescope and holds it on target.

## Team and Roles

- **Kevin:** Flexible solar array model (two-inertia model, state-space form, Bode analysis, passive damper design).
- **Ilana:** Spring and damper isolation for the reaction wheel.
- **Tien:** Feedback pointing controller for the pitch axis.

## My Contribution: Flexible Solar Array and Passive Damper

The original Hubble solar arrays flexed when the telescope moved between sunlight and Earth's shadow, which disturbed the telescope's pointing. NASA identified the main flexible modes near 0.1 and 0.6 Hz, and I modeled the lower one at 0.1 Hz. This models the original flexible arrays, not Hubble's current rigid arrays.

I represented the telescope body (inertia J_b) and the solar array (effective inertia J_p) as two rotating masses joined by a torsional spring k and a damper c, with equal and opposite thermal torques acting on them. From the two equations of motion I wrote the state-space model (states are the two angles and their rates, input is the torque, output is the body angle) and the transfer function G(s) = [J_p/(J_b + J_p)] / (μs² + cs + k), where μ = J_b·J_p/(J_b + J_p) is the reduced inertia.

| Parameter | Value |
|---|---|
| Total inertia J_b + J_p | 77,076 kg·m² (published Hubble pitch inertia) |
| Effective array inertia J_p | 2,000 kg·m² (assumed), so J_b = 75,076 kg·m² |
| Natural frequency | 0.10 Hz (NASA report), reduced inertia μ = 1,948.1 kg·m² |
| Spring stiffness k | 769.1 N·m/rad |
| Input and targets | 0.10 N·m step; 2% settling at most 30 s; normalized resonance peak at most 3 (assumed) |

I compared three damping ratios. The published baseline (ζ = 0.005) rings for a very long time, so I increased damping until both targets were met.

| Damping ratio ζ | Damper c (N·m·s/rad) | Resonance peak | 2% settling time (s) |
|---|---|---|---|
| 0.005 (baseline) | 12.2 | 100.0 | 1,245 |
| 0.10 | 244.8 | 5.03 | 62.3 |
| **0.25 (selected)** | **612.0** | **2.07** | **25.1** |

**Result:** A damping ratio of 0.25 (c = 612 N·m·s/rad) cuts the resonance peak from 100 to 2.07 (40.0 to 6.30 dB) and the settling time from about 1,245 s to 25.1 s, which meets both targets. The damper does not change the static angle (0.696 arcsec), because a damper produces no torque at zero relative velocity, so feedback control is still needed to remove that offset.

**Limits of the model:** It uses only one flexible mode and ignores the higher modes, nonlinear friction and closed-loop pointing dynamics. The inertia split and the design targets are assumptions, not flight values, so the result does not show that Hubble's pointing requirement is met.

## What My Teammates Did

- **Reaction wheel isolator (Ilana):** Modeled the wheel as a mass on a spring and damper and derived the force transmitted to the telescope, G(s) = (bs + k)/(ms² + bs + k). With requirements of at most 10 micrometers of static deflection per newton, a resonance force ratio of at most 3, and a ratio of at most 0.1 from 50 to 200 Hz, she found a stiffness of at least 100,000 N/m and a damping ratio of at least 0.179, then compared three valid spring and damper combinations on Bode plots.
- **Pointing controller (Tien):** Designed a PID controller for one reaction wheel about the pitch axis, using the same 77,076 kg·m² inertia. The chosen design (ζ = 0.8, natural frequency 0.25 rad/s) gives a 10 s rise time, a 15.8 s settling time and about 1.5% overshoot, and the integral term drives the steady-state error from a 0.01 N·m disturbance to zero.

## What I Learned

- A flexible structure acts like a second mass on a spring. Its resonance shows up as a sharp peak on a Bode plot and as long-lasting ringing in the step response, and the damping ratio controls both.
- Passive damping can tame a resonance cheaply, but a damper does not fix a static offset, so passive design and feedback control have to be used together.
- Simple models depend on their assumptions. Being clear about which numbers came from published sources and which were assumed is part of an honest analysis.

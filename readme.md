# QuantaRiSE QHTP 2026 — IIT Delhi (NRF & CARE)
**5-Day Hands-On Training on Quantum-Enabled Semiconductor Device Fabrication**  
**Dates:** December 14–18, 2026 | **Organizers:** QMD Foundation (National Quantum Mission) & IIT Delhi (CARE / NRF)

## Overview
Complete fabrication workflow, mask layout, cleanroom processing photos, electrical characterization curves, and QTCAD simulation notes from designing, fabricating, and probing a **Ti/Ag MOS capacitor / contact array** inside IIT Delhi's **Class 100 / Class 1000 cleanrooms** and Nanoscale Research Facility (NRF), alongside a reference **GaAs Schottky diode**.

---

## 1. Mask Design (CleWin)
- **Layout:** 2-layer capacitor array mask designed in **CleWin** (`01_Mask_Design_CleWin`, `02_Mask_design_CleWin_Practice`).
- **Process Steps:** Contact pads and multi-size square patterns prepared for direct-write / mask-aligner lithography.

| CleWin Mask Design | CleWin Practice Layout |
| :---: | :---: |
| ![CleWin Mask Design](01_Mask_Design_CleWin.jpeg) | ![CleWin Practice](02_Mask_design_CleWin_Practice.jpeg) |

---

## 2. Cleanroom Fabrication (Class 1000 & Class 100 Yellow Room)
- **Wafer Cleaning:** Standard **Acetone → IPA → 4N DI Water** wet cleaning; **HF** native-oxide removal demonstration & safety protocols.
- **Photolithography:** Vacuum-chuck spin coating with **S18-series positive photoresist** (overcut vs. undercut discussion for lift-off), alignment, and exposure in Class 100 yellow room.
- **Metallization & Lift-Off:** **Ti/Ag e-beam evaporation** (Class 1000; Ti used for O₂-affinity adhesion) followed by Class 100 photoresist stripping / lift-off.

| Spin Coating (S18 PR) | E-Beam Evaporation (Ti/Ag) | Lift-Off Pattern |
| :---: | :---: | :---: |
| ![Spin Coating](03_Cleanroom_Fabrication_spincoating_positivepr_S18.jpeg) | ![Ti-Ag Deposition](Wafer_Ti-Ag_deposition_EBV.jpeg) | ![Lift-Off](lift-off.jpeg) |

---

## 3. Electrical Characterization Results (NRF Probe Station)
Located in `characterization results/`:
- **GaAs Schottky Diode (Reference):** Measured C–V and I–V (round contact) characteristics.
- **Fabricated Ti/Ag Silicon Sample:** Measured linear I–V and log-scale I–V characteristics.
- **Other Lab Modules:** Raman spectroscopy verification & mapping discussion; circuit lab thermal chamber (−40 °C to +125 °C, FPGA-controlled), KiCad ADC PCB, pseudo-random/Hadamard DSO bandwidth-extension, and SPAD quenching/pulse-stretching concepts.

| GaAs Schottky Diode (C–V) | GaAs Schottky Diode (I–V) |
| :---: | :---: |
| ![GaAs C-V](characterization%20results/cv_gaas_schottky_diode.jpeg) | ![GaAs I-V](characterization%20results/iv_gaas_schottky_diode_round_contact.jpeg) |

| Ti/Ag Si Sample (I–V) | Ti/Ag Si Sample (Log I–V) |
| :---: | :---: |
| ![Ti-Ag I-V](characterization%20results/iv_ti_ag_si_sample.jpeg) | ![Ti-Ag Log I-V](characterization%20results/iv_log_ti_ag_si_sample.jpeg) |

---

## 4. QTCAD Simulation
Located in `qtcad_results/`:
- Pre-growth quantum device modeling demo with **QTCAD** (Impulse Technology) covering superconducting and ion-trap qubit solvers.

---

## 5. Agenda & Certificate
- **Program Schedule:** [Hands-On Agenda.pdf](Hands-On%20Agenda.pdf)
- **Certificate:** ![Participation Certificate](participation%20certificate.jpeg)

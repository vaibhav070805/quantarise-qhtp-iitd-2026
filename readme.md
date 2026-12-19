# QuantaRiSE QHTP 2026 — IIT Delhi (NRF & CARE)
**5-Day Hands-On Training on Quantum-Enabled Semiconductor Device Fabrication**  
**Dates:** December 14–18, 2026 | **Organizers:** QMD Foundation (National Quantum Mission) & IIT Delhi (CARE / NRF)

## Overview
Complete fabrication workflow, mask layout, cleanroom processing photos, electrical characterization curves, and QTCAD simulation notes from designing, fabricating, and probing a **Ti/Ag MOS capacitor / contact array** inside IIT Delhi's **Class 100 / Class 1000 cleanrooms** and Nanoscale Research Facility (NRF), alongside a reference **GaAs Schottky diode**.

---

## 1. Mask Design (CleWin)
- **Layout:** 2-layer capacitor array mask designed in **CleWin** (`01_Mask_Design_CleWin`, `02_Mask_design_CleWin_Practice`).
- **Process Steps:** Contact pads and multi-size square patterns prepared for direct-write / mask-aligner lithography.

| Spin Coating (S18 PR) | E-Beam Evaporation (Ti/Ag) | Lift-Off Pattern |
| :---: | :---: | :---: |
| ![Spin Coating](03_Cleanroom_Fabrication_spincoating_positivepr_S18.jpeg) | ![Ti-Ag Deposition](Wafer_Ti-Ag_deposition_EBV.jpeg) | ![Lift-Off](lift-off.jpeg) |

---

## 2. Cleanroom Fabrication (Class 1000 & Class 100 Yellow Room)
- **Wafer Cleaning:** Standard **Acetone → IPA → 4N DI Water** wet cleaning; **HF** native-oxide removal demonstration & safety protocols.
- **Photolithography:** Vacuum-chuck spin coating with **S18-series positive photoresist** (overcut vs. undercut discussion for lift-off), alignment, and exposure in Class 100 yellow room (`03_Cleanroom_Fabrication_spincoating_positivepr_S18`).
- **Metallization & Lift-Off:** **Ti/Ag e-beam evaporation** (Class 1000; Ti used for $\text{O}_2$-affinity adhesion) followed by Class 100 photoresist stripping / lift-off (`setup_metallization`, `Wafer_Ti-Ag_deposition_EBV`, `lift-off`).

| Spin Coating (S18 PR) | E-Beam Evaporation (Ti/Ag) | Lift-Off Pattern |
| :---: | :---: | :---: |
| ![Spin Coating](03_Cleanroom_Fabrication_spincoating_positivepr_S18.jpg) | ![Ti-Ag Deposition](Wafer_Ti-Ag_deposition_EBV.jpg) | ![Lift-Off](lift-off.jpg) |

---

## 3. Electrical Characterization Results (NRF Probe Station)
Located in `characterization results/`:
- **GaAs Schottky Diode (Reference):** Measured $C\text{--}V$ and $I\text{--}V$ (round contact) characteristics.
- **Fabricated Ti/Ag Silicon Sample:** Measured linear $I\text{--}V$ and log-scale $I\text{--}V$ characteristics.
- **Other Lab Modules:** Raman spectroscopy verification & mapping discussion; circuit lab thermal chamber (−40 °C to +125 °C, FPGA-controlled), KiCad ADC PCB, pseudo-random/Hadamard DSO bandwidth-extension, and SPAD quenching/pulse-stretching concepts.

---

## 4. QTCAD Simulation
Located in `qtcad_results/`:
- Pre-growth quantum device modeling demo with **QTCAD** (Impulse Technology) covering superconducting and ion-trap qubit solvers.

---

## 5. Agenda & Certificate
- **Program Schedule:** `Hands-On Agenda.pdf`
- **Certificate:** `participation certificate`

# POL-E — Teleoperated Rock-Picking Agricultural Robot

**Polytechnique Montréal · GNG1103 · March 2023**

> A Bluetooth-teleoperated tracked robot that autonomously navigates agricultural fields and collects surface rocks using an auger-driven scoop system.

---

![POL-E front view](Final_Product_Front.jpg)

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Robot Concept](#robot-concept)
- [Mechanical Design](#mechanical-design)
- [Engineering Analysis](#engineering-analysis)
- [Bill of Materials](#bill-of-materials)
- [Demo](#demo)
- [Files](#files)
- [Authors](#authors)

---

## Problem Statement

Surface rocks in agricultural fields damage farm equipment (plows, seeders, harvesters) and must be removed manually — a slow, physically demanding task. **POL-E** automates collection via remote operation, keeping the operator out of the field while the robot navigates and picks up rocks autonomously.

---

## Robot Concept

| Parameter | Value |
|---|---|
| Total mass | 1.2 kg |
| Overall dimensions | 203 mm × 293 mm × 360 mm (W×D×H) |
| Locomotion | Differential tank tracks (2 motorized + 2 passive wheels) |
| Picking mechanism | Auger (vis sans fin) + articulated scoop (fourche élévatrice) |
| Control | Bluetooth teleoperation (Arduino UNO + HC-05) |
| Power | 6 V DC |
| Drive electronics | L298N dual H-bridge motor driver |

The robot went through a **functional white prototype** → **final yellow laser-cut version** (WALL-E-inspired aesthetic with hexagonal cutout panels for weight reduction).

| Prototype | Final Design |
|---|---|
| ![Prototype assembly](Prototype_Assembly.jpg) | ![Final design side](Final_Design_Side.jpg) |

---

## Mechanical Design

### Auger Lifting System

The vertical translation of the scoop is driven by a **3/8"-16 steel threaded rod** (vis sans fin) coupled directly to a 6 V DC motor. An **aluminium guide rod** (tige guide) prevents the lifting platform from rotating, converting motor rotation into pure vertical travel.

- Thread: 3/8"-16 UNC (steel)  
- Lift range: full rod travel (~200 mm)  
- Coupling: standard rigid shaft coupling  
- Guide: 2 mm aluminium guide rod in a ball bearing (roulement à bille)

### Scoop — Fourche Élévatrice

L-shaped scoop 3D-printed in **PLA**, pivoting on a Ø 8 mm axle, articulated by two servomotors through a push-rod linkage (poussoir mâle / poussoir femelle).

- Arm length: 102 mm  
- Wall thickness: 2 mm  
- Tip angle: 30° chamfer for ground engagement  
- Mass: 15 g (scoop) + 150 g total moving assembly  

### Lifting Platform — Plateforme de Levage

Octagonal platform laser-cut and bent from **2 mm aluminium sheet**, riding on the auger nut.

- Footprint: 130 × 82 mm  
- Depth: 35 mm  
- Mass: 70 g  

### Chassis & Housing

- **Boîtier:** laser-cut acrylic box 150 × 220 mm, hexagonal cutout pattern  
- **Tracks:** HDPE chenilles on 2 motorized + 2 passive HDPE wheels  
- **Pivot mâle:** 3D-printed PLA bracket 40 × 40 mm (servo attachment point)

---

## Engineering Analysis

### Static Stress Analysis — Lifting Fork (RDM)

The critical structural member is the PLA fork under worst-case rock loading.

**Material properties (PLA):**
- Young's modulus: E = 3.6 GPa  
- Yield strength: Sy = 49.5 MPa  

**Loads:**
- Heaviest rock: m_rock = 200 g  
- Fork assembly: m_fork = 150 g  
- Fork arm length: L = 102 mm, at 15° from horizontal  

**Free-body diagram — cantilever beam model:**

![FBD and hypotheses](RDM_Fork_FBD_Hypotheses.jpg)

**Equilibrium (fixed support reactions):**

| Quantity | Formula | Result |
|---|---|---|
| Vertical reaction Fiy | g(m_rock + m_fork) | **3.434 N** |
| Bending moment Mi | g·L·cos15°·(m_rock + m_fork/2) | **0.266 N·m** |

**Critical cross-section (20 mm × 2 mm thin wall):**

| Stress type | Value |
|---|---|
| Normal stress σx (bending) | 25.35 MPa |
| Shear stress τxy | 0.125 MPa |
| Max principal stress σmax | 25.35 MPa |
| **Safety factor Fs** | **1.95 > 1 ✓** |

The fork is safe with ~2× margin against yielding.

**Detailed calculations:**

| Page | Content |
|---|---|
| ![Inputs & DCL](RDM_Fork_Inputs_DCL.jpg) | Material data, loads, FBD |
| ![Normal stress](RDM_Fork_Normal_Stress.jpg) | Bending moment → σx = 25.35 MPa |
| ![Shear & Fs](RDM_Fork_Shear_Safety_Factor.jpg) | Shear stress, principal stresses, Fs = 1.95 |

---

## Bill of Materials

| # | Description | Qty | Material | Process |
|---|---|---|---|---|
| 1 | Boîtier (housing) | 1 | Acrylic | Laser cut |
| 2 | Chenilles (tracks) | 2 | HDPE | Standard |
| 3 | Roues motorisées | 2 | HDPE | Standard |
| 4 | Vis sans fin 3/8"-16 | 1 | Steel | Standard |
| 5 | Écrou 3/8" | 1 | Steel | Standard |
| 6 | Fourche élévatrice | 1 | PLA | 3D print |
| 7 | Servomoteur | 2 | — | Standard |
| 8 | Poussoir mâle | 1 | PLA | 3D print |
| 9 | Plateforme de levage | 1 | Aluminium | Laser cut + bend |
| 10 | Poussoir femelle | 1 | PLA | 3D print |
| 11 | Arduino UNO | 1 | — | Standard |
| 12 | L298N motor driver | 1 | — | Standard |
| 13 | Capteur Bluetooth | 1 | — | Standard |
| 14 | Moteur 6V | 1 | — | Standard |
| 15 | Pivot mâle | 1 | PLA | 3D print |
| 16 | Accouplement | 1 | — | Standard |
| 17 | Tige guide | 1 | Aluminium | Standard |
| 18 | Roues non motorisées | 2 | — | Standard |
| 19 | Roulement à bille | 1 | — | Standard |

---

## Demo

![POL-E picking up a rock](demo_rock_collection.gif)

### Final Product Test

▶ [Test_Final_Product.mp4](Test_Final_Product.mp4)

### Sub-system Tests

| Test | File |
|---|---|
| Auger vertical travel | [Test_Auger.mp4](Test_Auger.mp4) |
| Servo articulation | [Test_Servo_Motor.mp4](Test_Servo_Motor.mp4) |
| Mobility + collection (run 1) | [Test_Mobility_Collection_1.mp4](Test_Mobility_Collection_1.mp4) |
| Mobility + collection (run 2) | [Test_Mobility_Collection_2.mp4](Test_Mobility_Collection_2.mp4) |
| Displacement + collection | [Test_Displacement_Collection.mp4](Test_Displacement_Collection.mp4) |

---

## Files

```
Projet2/
├── POL-E.pdf                          # Full project report
├── Engineering_Drawings.pdf           # All 6 SolidWorks 2D drawings
├── Lab_Characterization.pdf           # Lab characterization report
├── Accouplement-vis.catpart           # CATIA coupling part file
│
├── Final_Product_Front.jpg            # Robot — front view
├── Final_Design_Side.jpg              # Robot — side view
├── Prototype_Assembly.jpg             # Intermediate prototype
├── Housing_CAD_Drawing.png            # Boîtier CAD detail
├── Test_Servo_Photo.jpg               # Servo test setup
│
├── RDM_Fork_FBD_Hypotheses.jpg        # Analysis: FBD and hypotheses
├── RDM_Fork_Inputs_DCL.jpg            # Analysis: material data + DCL
├── RDM_Fork_Normal_Stress.jpg         # Analysis: bending stress calculation
├── RDM_Fork_Shear_Safety_Factor.jpg   # Analysis: shear stress + safety factor
│
├── Test_Auger.mp4
├── Test_Servo_Motor.mp4
├── Test_Mobility_Collection_1.mp4
├── Test_Mobility_Collection_2.mp4
├── Test_Displacement_Collection.mp4
└── Test_Final_Product.mp4
```

---

## Authors

**Amaury Tchoupe** — Polytechnique Montréal, 2023

| Contribution | Detail |
|---|---|
| Engineering analysis | Static RDM (stress & safety factor) |
| Electronics | Arduino wiring, L298N driver, Bluetooth integration |
| Firmware | Arduino teleoperation code |
| CAD | Partial SolidWorks/CATIA modelling |

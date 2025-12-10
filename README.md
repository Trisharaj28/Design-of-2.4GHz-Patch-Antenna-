# 📡 Design and Analysis of 2.4 GHz Koch Fractal Patch Antenna for Military Missile System Application

This project presents the design, simulation, and analysis of a *2.4 GHz coaxial-fed Koch fractal microstrip patch antenna, developed using **ANSYS HFSS. The antenna is optimized for **military missile telemetry and communication*, where lightweight structure, compact form factor, and reliable radiation performance are essential.

The fractal geometry helps achieve miniaturization while maintaining a strong resonant response and stable radiation characteristics.

---

## 🎯 Project Objectives
- Design a compact microstrip antenna resonating near *2.4 GHz*
- Utilize *Koch fractal patch geometry* to enhance electrical length and compactness
- Achieve excellent impedance matching:
  - *Return Loss (S11) < –10 dB*
  - *VSWR < 2*
- Analyze antenna performance using HFSS:
  - S-parameters  
  - VSWR  
  - Far-field radiation pattern  
  - Gain and directivity  
- Validate suitability for *missile communication systems*

---

## 🛠 Tools & Technologies
- *ANSYS HFSS* — 3D EM modeling & simulation  
- *Microwave Engineering Concepts*  
- *Coaxial Feed Technique*  
- *Koch Fractal Patch Geometry*

---

## 📐 Antenna Design Summary

| Parameter | Value |
|----------|--------|
| *Antenna Type* | Koch Fractal Microstrip Patch Antenna |
| *Operating Frequency* | 2.4 GHz |
| *Feed Type* | Coaxial Probe Feed |
| *Substrate Material* | FR-4 (Common for academic projects) |
| *Dielectric Constant (εr)* | 4.4 |
| *Substrate Thickness* | 1.6 mm |
| *Ground Plane* | Full ground |
| *Patch Geometry* | Koch-based fractal boundary |

(If you want, I can update these values exactly after you share your dimensions.)

---

## 📊 HFSS Simulation Results

### ✔ 1. *Return Loss (S11)*
- Achieved *S11 = –25.9491 dB* at *2.3668 GHz*
- Indicates excellent impedance matching  
- Very low reflected power

![Return Loss](Results/Return_Loss.png)

---

### ✔ 2. *VSWR*
- Achieved *VSWR = 1.1071*
- Ideal matching (VSWR = 1 is perfect)

![VSWR](Results/VSWR.png)

---

### ✔ 3. *Resonant Frequency*
- *Resonant Frequency = 2.3668 GHz*
- Close to the target *2.4 GHz ISM band*

---

### ✔ 4. *Radiation Pattern*
- Stable directional radiation pattern  
- Suitable for missile telemetry systems  
- Add your radiation pattern images here once exported from HFSS

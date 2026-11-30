# 5-DOF Robotic Manipulator (RA-1) — CAD & Kinematic Simulation

A 5-Degree-of-Freedom (5-DOF) articulated robotic arm equipped with a two-jaw parallel gripper, modeled and kinematically simulated in **FreeCAD**. This repository contains the complete 3D CAD assemblies, interactive joint motion simulation, technical report, engineering renders, and demonstration video.

---

## 📐 Component & Joint Architecture
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/6d4b2281-d07c-479e-b843-67d432a56cd7" />
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/fa025d07-daf4-4118-a382-ebf4e31406c1" />


---

## 🎥 Simulation Demo


https://github.com/user-attachments/assets/e2f7efdd-527f-4f75-8f1f-8a559b933195


---

## ✨ Key Features

- **5-DOF Articulated Architecture:** Full multi-axis articulation covering base rotation, shoulder pitch, elbow pitch, wrist pitch, and wrist roll, paired with a two-jaw parallel gripper.
- **Modular 3D CAD Assembly:** Detailed mechanical design built in FreeCAD, structured for inspection, modification, or 3D printing.
- **Interactive Kinematic Simulation:** Supports both automated motion playback and manual joint-by-joint actuation inside FreeCAD.
- **Complete Engineering Documentation:** Includes a technical report and multi-view PDF engineering renders.

---

## ⚙️ Joint & Kinematic Breakdown

| Axis | Joint / Component | Motion Type | Function |
| :--- | :--- | :--- | :--- |
| **DOF 1** | Base & Waist Joint | Rotational (Yaw) | 360° horizontal rotation of the manipulator |
| **DOF 2** | Shoulder Joint | Rotational (Pitch) | Primary vertical lift of the upper arm link |
| **DOF 3** | Elbow Joint | Rotational (Pitch) | Secondary vertical extension of the forearm link |
| **DOF 4** | Wrist Pitch Joint | Rotational (Pitch) | Vertical orientation of the end effector |
| **DOF 5** | Wrist Roll Joint | Rotational (Roll) | Axial rotation of the gripper assembly |
| **End Effector** | 2-Jaw Parallel Gripper | Linear / Actuated | Object grasping and manipulation |

---

## 📁 Repository Structure

```text
freecad-5dof-robotic-arm-sim/
├── cad/
│   ├── R.A -1.FCStd                        # Primary 3D mechanical assembly
│   └── Robotic_Arm_Simulation.FCStd        # Kinematic simulation assembly
├── docs/
│   ├── Robotic_Manipulator_Technical_Report.docx
│   ├── r.a.image.pdf
│   ├── r.a.image2.pdf
│   └── r.a.image.3.pdf
├── media/
│   └── simulation_demo.mp4                 # Screen recording of kinematic playback
└── README.md
```

---

## 🛠️ Software Requirements

- **FreeCAD** (v1.1 or newer recommended)

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Naman182005/freecad-5dof-robotic-arm-sim.git](https://github.com/Naman182005/freecad-5dof-robotic-arm-sim.git)
   cd freecad-5dof-robotic-arm-sim
   ```

2. **Open the CAD or Simulation files:**
   - Launch **FreeCAD**.
   - Open `cad/R.A -1.FCStd` to inspect the 3D mechanical assembly and individual components.
   - Open `cad/Robotic_Arm_Simulation.FCStd` to test joint actuation and run the kinematic simulation.

3. **Review Documentation:**
   - Open `docs/Robotic_Manipulator_Technical_Report.docx` for design specifications and analysis.
   - Check the PDF files in `docs/` for orthographic and isometric renders.

---

## 👤 Author

**Naman Mishra**  
GitHub: [@Naman182005](https://github.com/Naman182005)

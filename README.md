# Pelton-Wheel-Automation

## 🌀 Pelton Wheel Automation with Python & SolidWorks API

### Overview

This project automates the **3D modeling of a Pelton Wheel** in **SolidWorks** using **Python and COM automation**.
By entering a few dimensional parameters (like wheel diameter, bucket width, etc.),
the script dynamically builds the full Pelton wheel model — from sketching and lofting
to mirroring, shell creation, and circular patterning of buckets.

It’s a bridge between **mechanical design** and **programmatic CAD automation**,
showcasing how SolidWorks can be driven entirely from Python.

---

### Key Features

*  **Fully parametric modeling:** User defines all major dimensions.
*  **Automatic geometry creation:** Ellipse, loft, shell, and bucket pattern generated procedurally.
*  **Smart feature control:** Creates axes, planes, and circular patterns automatically.
*  **Motion-ready design:** Axis and rotation prepared for motion simulation.
*  **Python + SolidWorks API integration:** Uses `pywin32` to communicate with SolidWorks.

---

###  Requirements

| Component          | Version/Tool                        |
| ------------------ | ----------------------------------- |
| **Python**         | 3.8+                                |
| **SolidWorks**     | 2018 or newer                       |
| **Libraries**      | `pywin32`, `pythoncom`, `time`      |
| **IDE (optional)** | PyCharm, VS Code, or any Python IDE |

---

###  Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/<your-username>/pelton-wheel-automation.git
   cd pelton-wheel-automation
   ```

2. Install dependencies:

   ```bash
   pip install pywin32
   ```

3. Open SolidWorks manually **or** let the script launch it automatically.

---

###  Usage

Run the script directly:

```bash
python peltonWheel.py
```

Then enter the parameters as prompted:

```
Enter number of buckets: 15
Enter wheel diameter (mm): 300
Enter bucket width (mm): 100
Enter bucket length (mm): 70
Enter bucket depth (mm): 20
Enter bucket thickness (mm): 2
Enter wheel thickness (mm): 20
```

 The script will:

* Launch SolidWorks
* Create a new part
* Generate the Pelton wheel
* Apply axis, bucket pattern, and shell operations
* Prepare for motion animation

---

###  Example Output

```
 SolidWorks launched.
 New part created.
 Top Plane selected.
 Sketch started.
 Loft and Shell features generated successfully.
 Axis1 created.
 Circular pattern of buckets completed.
 Pelton wheel model ready!
```

---

###  Conceptual Insight

The Pelton wheel is a **tangential-flow impulse turbine**,
used for high-head, low-flow hydroelectric applications.
This automation demonstrates how *mechanical principles*
can be translated into *computational geometry* and *CAD scripting.*

---

###  Learning Outcomes

* SolidWorks API fundamentals (`ModelDoc2`, `FeatureManager`, `MotionStudyManager`)
* Python automation with `pywin32`
* CAD geometry construction logic
* Parametric & procedural modeling
* Design for simulation readiness

---

### Demo
![Pelton Wheel Automation Demo](media/demo.gif)

---

###  Author

**Arafat**
🎓 Mechanical Engineering Student
💡 Focus: CAD Automation, SolidWorks API, ANSYS scripting, and Computational Design

---

### 🏁 Future Improvements

* Integrate **automatic motion study creation**
* Add **GUI interface** for parameter entry
* Export **mass properties & inertia reports**
* Generate **simulation-ready STL automatically**

---

### 🪪 License

This project is open-source under the **MIT License**.
Feel free to use, modify, and share with proper credit.

---


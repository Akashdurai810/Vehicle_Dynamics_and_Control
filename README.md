# 🚗 Vehicle Dynamics and Control
### KFT11030 — Path Following Control Algorithm
**Westsächsische Hochschule Zwickau (WHZ)**
*Automatisiertes Fahren und Fahrerassistenzsysteme*
Supervisor: **Prof. Dr.-Ing. Rick Voßwinkel**

---

## 📌 Project Overview

This project focuses on the **design and implementation of a path following control algorithm** for an automated vehicle, developed as part of the KFT11030 Vehicle Dynamics Control course. The algorithm is implemented and validated within a MATLAB/Simulink simulation environment using a US Highway scenario.

The core control strategy adopted is a **Cascaded PID Controller**, which governs the vehicle's steering, throttle, and braking to follow a predefined reference path accurately and safely.

---

## 👥 Team Members

| Name | Institution |
|------|-------------|
| Akashdurai Sangili | Westsächsische Hochschule Zwickau |
| Rahul Kosanam | Westsächsische Hochschule Zwickau |
| Dileep Rao Chilla | Westsächsische Hochschule Zwickau |

---

## 🎯 Objectives

1. **Problem Understanding** — Study the simulation environment, vehicle dynamics, and path-following constraints
2. **Algorithm Design** — Design a Cascaded PID controller for lateral and longitudinal control
3. **Simulation Integration** — Integrate the controller into the MATLAB/Simulink environment
4. **Parameter Tuning** — Optimize control gains, lookahead distances, and related parameters
5. **Testing & Evaluation** — Validate the algorithm across various highway scenarios
6. **Performance Analysis** — Assess tracking accuracy, robustness, and computational efficiency

---

## 🏗️ Repository Structure

```
Vehicle_Dynamics_and_Control/
│
├── simulation/                   # MATLAB/Simulink model files
│   ├── stanleyHighway.slx        # Main Simulink model
│   ├── stanleyHighway2021.slx    # MATLAB 2021 compatible version
│   ├── USHighway.mat             # US Highway scenario data
│   └── velocityProfile.mlx      # Velocity profile live script
│
├── src/
│   └── cascaded_pid/             # Cascaded PID controller source
│
├── scripts/                      # Setup and utility MATLAB scripts
│   ├── setUpModel.m              # Model initialization script
│   └── radius.m                  # Radius of curvature calculation
│
├── results/
│   └── figures/                  # Simulation output plots and figures
│
├── docs/                         # Documentation and reports
│
└── README.md
```

---

## 🔧 Control Architecture

The implemented control strategy uses a **Cascaded PID Controller**:

- **Outer Loop (Lateral Control):** Computes the heading error and cross-track error relative to the reference path
- **Inner Loop (Steering Control):** Translates the lateral error into a steering angle command
- **Longitudinal Control:** Regulates vehicle speed based on a reference velocity profile derived from path curvature

The reference path is loaded from `USHighway.mat`, processed in `setUpModel.m` to generate waypoints, orientation angles (θ), curvature, and distance vectors used by the Simulink lookup tables.

---

## 🚀 Getting Started

### Prerequisites

- MATLAB R2021b or later (R2023b recommended)
- Simulink
- Automated Driving Toolbox
- Model Predictive Control Toolbox *(optional)*

### Running the Simulation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Vehicle_Dynamics_and_Control.git
   cd Vehicle_Dynamics_and_Control
   ```

2. Open MATLAB and navigate to the project root.

3. Run the setup script:
   ```matlab
   run('scripts/setUpModel.m')
   ```

4. Open and run the Simulink model:
   ```matlab
   open('simulation/stanleyHighway.slx')
   ```

---

## 📊 Performance Criteria

| Metric | Description |
|--------|-------------|
| Cross-Track Error (CTE) | Lateral deviation from reference path |
| Heading Error | Angular deviation from reference orientation |
| Speed Tracking Error | Difference between actual and reference velocity |
| Computational Time | Real-time performance within simulation |

---

## 📄 License

This project is developed for academic purposes at Westsächsische Hochschule Zwickau. All rights reserved by the authors.

---

## 📬 Contact

For questions regarding this project, please contact the supervising professor:
**Prof. Dr.-Ing. Rick Voßwinkel** — Westsächsische Hochschule Zwickau

![Yuncong Huang — Power & Energy Systems, Optimization, Data & Machine Learning](assets/profile-banner-waving.svg)

I’m an M.S. Electrical and Computer Engineering student at **The University of Texas at Austin**, specializing in **Power Electronics and Power Systems (PEPS)**. My engineering work spans distribution-grid restoration, load and price forecasting, and power-electronics modeling and validation.

## Research & Engineering

### [Post-Disaster Grid Restoration](https://github.com/okabe520/post-disaster-grid-restoration)

Undergraduate thesis project on using dynamic prices to coordinate mobile storage and EV fleets after a disaster. I built a MATLAB–Python closed loop that connects multi-agent reinforcement learning, hourly feeder dispatch, and NSGA-III price search. The repository includes IEEE 33-bus typhoon and IEEE 69-bus cold-snap case studies, pretrained policies, and saved results.

### [VelaGrid — Residential Thermal Flexibility & Virtual Power Plant](https://github.com/okabe520/cold-snap-heat-pump-vpp/tree/research/individual-comfort-preferences)

- Harnessed building thermal inertia to cut heating electricity use by 5% across 180 homes in a cold-snap simulation, with only 0.39°C average indoor temperature deviation.
- Eliminated 44 kW of in-event load rebound with an aggregate power cap in network-constrained dispatch, increasing customer compensation by just 0.12%.

### [MIND Research — Neural Recommendation Optimization](https://github.com/okabe520/MIND-Research/tree/main/CEP%20Research)

- Improved all four UniTRec ranking metrics without retraining through lightweight reranking, achieving up to a 0.196-percentage-point gain in nDCG@10.

### [Electricity Forecasting](https://github.com/okabe520/electricity-forecasting)

Load and price forecasting on the Spanish electricity market with separate evaluation protocols for each target.

- **Load:** 16.1% lower MAE on the 24-hour output task versus a locally retrained implementation of a published clustered LSTM.
- **Price:** 15.5% lower MAE on the rolling one-hour-ahead task versus a reconstructed CatBoost level baseline under the same input set and tuning budget.

### [Siemens SIMOTICS | Regenerative Braking](https://github.com/okabe520/simotics-regenerative-braking)

Reproduced a DC-link overvoltage trip before a high-inertia load stopped in a switching-level Simulink drive model. Voltage feedback kept the drive online through a controlled stop and cut stopping time from **2.49 s to 1.90 s** on the same brake hardware. [Waveforms and reproduction steps](https://github.com/okabe520/simotics-regenerative-braking#readme)

### [DC Motor Control](https://github.com/okabe520/DC-Motor)

STM32F407 coursework firmware covering complementary PWM, ADC sensing, UART telemetry, and experimental PID logic. This embedded lab is a separate project from the hand-wound motor hardware build on my résumé.

## Personal & Creative Projects

### [Smart Planner](https://github.com/okabe520/smart-planner)

An offline-first planner for Web/PWA and Android. It schedules tasks around deadlines, dependencies and fixed events, then previews changes when the plan needs to move. The scheduler is checked against exact solutions on 21 small cases. [Web app](https://okabe520.github.io/smart-planner/) · [Android APK](https://github.com/okabe520/smart-planner/releases/download/v1.0.0/Smart-Planner-v1.0.0.apk).

### [Personal Inventory Manager](https://github.com/okabe520/personal-inventory-manager)

A self-hosted tool for cataloging collections, listing items for sale, and tracking completed sales. It supports search, pricing, and a mobile-friendly interface.

### [GameTierList](https://github.com/okabe520/GameTierList)

An annual game-ranking community for friends. Build a five-tier board with cover search, keep each year with automatic cloud saving, and share selected rankings with signed-in members.

### [Retro Video FX](https://github.com/okabe520/retro-video-fx)

A local Python and OpenCV tool for configurable retro video effects, with both a command-line workflow and a Tkinter interface.

## Tools I work with

[![MATLAB, Python, PyTorch, scikit-learn, C, Flask and Git](https://skillicons.dev/icons?i=matlab,py,pytorch,sklearn,c,flask,git&perline=7)](https://github.com/tandpfun/skill-icons)

| Area | Tools |
| --- | --- |
| Power, optimization & simulation | MATLAB, Simulink, YALMIP, Gurobi |
| Data & machine learning | Python, pandas, scikit-learn, PyTorch, CatBoost, LightGBM |
| Control & embedded | C, STM32, Keil MDK, ESP32 |
| Software & creative tools | Flask, OpenCV, Tkinter, Git |

Away from the grid, I enjoy gaming, anime, and learning Japanese.

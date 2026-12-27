# UConn ECE 3101: Signals & Systems — Interactive Web Demos

Browser-based interactive visual laboratories for **ECE 3101 (Signals & Systems)** at the Department of Electrical and Computer Engineering, University of Connecticut. Designed for live classroom projection, weekly 50-minute active discussion sessions, and self-paced student exploration—with zero installation required.

**Live Portal:** https://liangzh-uconn.github.io/ece3101-demos/

---

## Live Interactive Demonstrations (11 Live — All 7 Modules Complete)

| Module | Demo | Live Link | Course Alignment |
| :--- | :--- | :--- | :--- |
| **Module 1** | Time-Domain Signal Transformation Sandbox (`A x(at - b)`, even/odd decomposition, energy scaling) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m1-signal-transforms.html) | Weeks 1–2 (`L01–L04`, W01 Discussion) |
| **Module 2** | Physical System Simulator: ZIR, ZSR & Total Response (RLC damping & superposition) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m2-rlc-simulation) | Weeks 3–4 (`L05–L06, L08`) |
| **Module 2** | Characteristic Roots & Stability Lab (v1) (`λ`-plane & BIBO/internal stability) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m2-roots-stability.html) | Week 3 (`L06`, W03 Discussion) |
| **Module 2** | Convolution Explorer (`y(t) = x(t) * h(t)`, width property & audio RIR) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m2-convolution.html) | Week 4 (`L07–L08`, W04 Discussion) |
| **Module 3** | Fourier Series Synthesizer & Web Audio Lab (`C_n` / <code>&#124;D_n&#124;</code>, Parseval, Gibbs & phase randomization) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m3-fourier-series.html) | Weeks 5–6 (`L10–L11`, W05 Discussion) |
| **Module 4** | Sampling & Aliasing Simulator (Nyquist rate, spectral replication `X_s(ω)`, audio & STFT) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m4-sampling-aliasing.html) | Week 10 (`L16–L17`, W10 Discussion, Lab 3) |
| **Module 5** | Poles, Zeros & Stability Lab (v2) (`H(s)`, zero `z_1`, feedback gain `K`, PI control & `e_ss`) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m5-roots-stability.html) | Weeks 11–12 (`L19–L20`, W12 Discussion, Lab 4) |
| **Module 5** | Magnetic Levitation: Linearization, Saturation & Poles (linear vs. nonlinear, 1.25× current limit & PI mapping) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m5-maglev.html) | Week 12 (`L20`, Lab 4 Classroom Demo) |
| **Module 5** | Inverted Pendulum: State Feedback, Pole Scale & Force Limit (4-state cart-pole, pole scale `α` & 3.5 N limit) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m5-invtpen) | Week 12 (`L20`, Lab 4 Extension) |
| **Module 6** | Pole–Zero, Bode Plot & Filter Design Lab (Full) (`H(jω)`, Butterworth & 60 Hz ECG notch) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m6-pole-zero-bode.html) | Weeks 13–14 (`L21–L24`, W13–W14 Discussions, Lab 5) |
| **Module 7** | Discrete-Time Systems: `s ↔ z` Pole Bridge & Kaiser FIR Filter Lab (`p_i = e^{s_i T_s}`, unit circle & FIR vs. Butterworth IIR) | [Launch](https://liangzh-uconn.github.io/ece3101-demos/m7-discrete-fir.html) | Week 15 (`L25–L26`, W15 Discussion) |

---

## Course Notation Standard

All demonstrations follow a unified notation aligned with *Signal Processing and Linear Systems* (Lathi & Green, 2nd Ed.) and ECE 3101 lecture materials:
* **Continuous-Time Signals:** `x(t)`, `y(t)`, `h(t)`
* **Convolution:** `y(t) = x(t) * h(t)`
* **Normalized ODE:** `Q(D)y(t) = P(D)x(t)` (with leading coefficient `a_0 = 1`)
* **Characteristic Roots / Poles:** `λ_i -> p_i`
* **Frequency, Laplace & Z Domains:** `X(ω)`, `H(jω)`, `H(s)`, `H(z)`, sampling rate `F_s = 1/T_s`, `Ω = ωT_s`
* **Discrete-Time Signals:** `x[n]`, `y[n]`, `h[n]`

---

## Copyright & Usage Notice

**Copyright © 2026 Liang Zhang. All Rights Reserved.**

* **For Students:** Enrolled UConn ECE 3101 students are welcome to access and use all hosted web demos freely for lectures, discussion workshops, homework verification, and exam review. Course assignments and MATLAB Live Scripts (`.mlx`) are distributed separately via HuskyCT.
* **For External Users & Institutions:** This repository is made publicly accessible solely to support GitHub Pages hosting for classroom instruction. Copying, modifying, redistributing, re-hosting, or commercial use of any source files or instructional assets is prohibited without prior written permission from the author. See the [`LICENSE.txt`](./LICENSE.txt) file for full terms.

## Attribution & Contact

If you would like to reference these demonstrations in an educational talk or inquire about classroom adoption, please credit:

> Zhang, L. (2026). *UConn ECE 3101: Signals & Systems Interactive Web Demos*. Department of Electrical and Computer Engineering, University of Connecticut. https://liangzh-uconn.github.io/ece3101-demos/

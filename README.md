<div align="center">

<img src="./assets/banner.svg" width="100%" alt="77 GHz AUTOMOTIVE RADAR"/>

<a href="https://github.com/Ali-Tharwat8/Radar">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1100&color=38BDF8&center=true&vCenter=true&width=880&height=36&lines=77+GHz+Automotive+Band+%7C+PRI+2+%CE%BCs+%7C+2048+Pulses+%7C+SNR+-5+dB;Matched+Filter+Pulse+Compression+%2B+2D+Range-Doppler+FFT+Mapping;Multi-Target+Error+%3C+0.03+m+Range+%26+%3C+0.2+m%2Fs+Velocity" alt="Typing animation"/>
</a>

<br/>

<img src="https://img.shields.io/badge/Band-77%20GHz%20ADAS-38BDF8?style=for-the-badge" alt="77 GHz"/>
<img src="https://img.shields.io/badge/Python-NumPy%20%7C%20SciPy-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/DSP-Matched%20Filter%20%2B%202D%20FFT-818CF8?style=for-the-badge" alt="DSP"/>
<img src="https://img.shields.io/badge/SNR--5%20dB%20Validated-34D399?style=for-the-badge" alt="SNR"/>

<br/>

<table align="center">
<tr>
<td align="center"><h2>77 GHz</h2><sub>Automotive<br/>Carrier Band</sub></td>
<td align="center"><h2>299.8 m</h2><sub>Max Unambiguous<br/>Range (R_max)</sub></td>
<td align="center"><h2>&lt; 0.75 m</h2><sub>Range Resolution<br/>(Tp = 4.5 ns)</sub></td>
<td align="center"><h2>&lt; 0.5 m/s</h2><sub>Velocity Res.<br/>(2048 Pulses)</sub></td>
<td align="center"><h2>&lt; 0.02%</h2><sub>Range Error<br/>at -5 dB SNR</sub></td>
</tr>
</table>

<br/>

**[Overview](#overview) · [DSP Pipeline](#pipeline) · [Simulation Plots](#plots) · [System Parameters](#parameters) · [Target Results](#results) · [Key Formulas](#formulas) · [Quick Start](#quickstart) · [Contributors](#contributors)**

<br/>

<img src="./assets/radar-doppler-sim.svg" width="100%" alt="77 GHz ADAS Pulse-Doppler Radar Propagation and Range-Doppler Map Animation"/>

</div>

---

<a id="overview"></a>
## Overview

A complete **77 GHz automotive pulse-Doppler radar simulation** built in Python for **Advanced Driver Assistance Systems (ADAS)** target detection, range estimation, and radial velocity extraction under noisy conditions (**-5 dB SNR**). The pipeline synthesizes multi-target RF returns across **2,048 coherent pulses**, recovers weak echoes via **matched filtering**, and constructs a **2D Range-Doppler Map** separating approaching and receding vehicles with sub-decimeter precision.

---

<a id="pipeline"></a>
## Signal Processing Pipeline

```mermaid
flowchart LR
    TX["A. Pulse Waveform<br/>77 GHz · Tp=4.5 ns · PRI=2 μs"] --> CH["Multi-Target Channel<br/>Delay τ(R) + Doppler f_d(v)<br/>+ AWGN (-5 dB SNR)"]
    CH --> MF["B. Matched Filter<br/>Fast-Time Pulse Compression<br/>SNR Gain Recovery"]
    MF --> DOPP["C. Slow-Time Doppler FFT<br/>2048 Coherent Pulses<br/>Approaching vs Receding"]
    DOPP --> RDM["D. 2D Range-Doppler Map<br/>Peak Detection &amp; Parameter<br/>Extraction (R, v)"]

    style MF fill:#111B33,stroke:#818CF8,color:#FFFFFF
    style RDM fill:#064E3B,stroke:#34D399,color:#FFFFFF
    style TX fill:#0D1117,stroke:#38BDF8,color:#E2E8F0
```

---

<a id="plots"></a>
## Real Simulation Plots (`code.ipynb`)

Extracted directly from running the full **2,048-pulse, 77 GHz simulation at `-5 dB SNR`**:

| 2D Range-Doppler Map (2048 Integrated Pulses) | Doppler Velocity Spectrum (80 dB Target Peaks) |
| :---: | :---: |
| <img src="./assets/range-doppler-map.png" alt="2D Range-Doppler Map showing Target 1 at 50.0m/-20.0m/s and Target 2 at 135.0m/+35.2m/s" width="100%"/> | <img src="./assets/doppler-spectrum.png" alt="Doppler velocity spectrum peaks for approaching and receding targets" width="100%"/> |
| **Time vs. Frequency Domain Matched Filter** | **Raw Received Envelope at `-5 dB SNR` (Pre-Integration)** |
| <img src="./assets/matched-filter.png" alt="Time-domain and FFT frequency-domain matched filter comparison" width="100%"/> | <img src="./assets/noisy-envelope.png" alt="Noisy time-domain radar envelope at -5 dB SNR" width="100%"/> |

---

<a id="parameters"></a>
## System Parameters & Specifications

| Parameter | Value | Requirement / Role |
| :--- | :---: | :--- |
| **Carrier Frequency (`F_c`)** | `77 GHz` | Standard automotive ADAS radar band |
| **Pulse Repetition Interval (`PRI`)** | `2 μs` | Sets maximum unambiguous range `R_max = 299.8 m` (req `> 250 m`) |
| **Pulse Width (`T_p`)** | `4.5 ns` | Achieves fine range resolution `ΔR < 0.75 m` |
| **Coherent Pulses (`N`)** | `2,048` | Achieves velocity resolution `v_res < 0.5 m/s` |
| **Max Unambiguous Velocity (`v_max`)** | `486.7 m/s` | Covers realistic road range `-100` to `+100 m/s` without aliasing |
| **Sampling Points** | `1,000,000` | High-resolution time-domain waveform simulation |
| **Channel Noise (`SNR`)** | `-5 dB` | Sub-noise-floor echo recovery via matched filtering |

---

<a id="results"></a>
## Multi-Target Detection Benchmarks

Validated on a simultaneous two-vehicle highway scenario at `-5 dB` input SNR:

| Target | Ground Truth Range | Ground Truth Velocity | Detected Range | Detected Velocity | Error |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Target 1 (Approaching)** | `50.00 m` | `-20.00 m/s` | **`50.01 m`** | **`-19.96 m/s`** | `0.01 m` · `0.04 m/s` |
| **Target 2 (Receding)** | `135.00 m` | `+35.00 m/s` | **`135.03 m`** | **`+35.17 m/s`** | `0.03 m` · `0.17 m/s` |

> [!TIP]
> Overall accuracy achieves **< 0.03 m (< 0.02%) range error** and **< 0.2 m/s (< 1%) velocity error** even with received pulses buried below the `-5 dB` noise floor.

---

<a id="formulas"></a>
## Key Radar Equations

| Metric | Formula |
| :--- | :--- |
| **Maximum Unambiguous Range** | `R_max = (c × PRI) / 2` |
| **Maximum Unambiguous Velocity** | `v_max = (c × PRF) / (4 × F_c)` |
| **Range Resolution** | `ΔR = (c × T_p) / 2` |
| **Velocity Resolution** | `v_res = λ / (2 × N × PRI)` |

---

<a id="quickstart"></a>
## Quick Start & Artifacts

```bash
# Open the interactive simulation notebook
jupyter notebook code.ipynb
```

- [`code.ipynb`](./code.ipynb) — Full end-to-end simulation notebook generating TX/RX time-domain plots, range-time maps, noisy returns, Doppler spectra, and 2D Range-Doppler heatmaps.
- [`report.docx`](./report.docx) — Complete engineering report and mathematical derivations.

---

<a id="contributors"></a>
## Team & Contributors

<div align="center">
<table>
<tr>
<td align="center"><a href="https://github.com/Ali-Tharwat8"><img src="https://github.com/Ali-Tharwat8.png?size=96" width="64" height="64" alt="Ali Tharwat"/><br/><sub><b>Ali Tharwat</b></sub></a><br/><sub><code>@Ali-Tharwat8</code></sub></td>
<td align="center"><a href="https://github.com/abdulrhman-dev"><img src="https://github.com/abdulrhman-dev.png?size=96" width="64" height="64" alt="Abdelrahman Jalal"/><br/><sub><b>Abdelrahman Jalal</b></sub></a><br/><sub><code>@abdulrhman-dev</code></sub></td>
</tr>
</table>
</div>

---

<div align="center">
<sub>77 GHz ADAS Pulse-Doppler Radar Simulation · Signals &amp; Communications Engineering · Cairo University</sub>
</div>

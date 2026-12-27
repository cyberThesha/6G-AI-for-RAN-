# 6G AI-for-RAN Beamforming with NVIDIA Sionna (3GPP CDL-C, 28 GHz)

An industry-standard **6G AI-driven beamforming** simulation built with **NVIDIA Sionna** and **TensorFlow**, migrating from basic synthetic free-space channel models to a realistic **3GPP CDL-C urban multipath** channel at **28 GHz mmWave**.

## Overview

Traditional wireless towers waste energy by broadcasting signals omni-directionally. In 6G networks, AI-for-RAN enables dynamic beamforming to focus energy directly toward the user. This project trains a lightweight neural network to estimate the dominant Angle of Arrival (AoA) from noisy Channel State Information (CSI) generated via **NVIDIA Sionna** (`sionna.phy.channel`).

## Key Highlights & Results

* **Channel Standard:** 3GPP CDL-C (Cluster Delay Line - C) urban multipath environment
* **Carrier Frequency:** 28 GHz mmWave (6G / 5G-Advanced band)
* **Delay Spread & Mobility:** 100 ns delay spread, user speed 0–10 m/s
* **Antenna Array:** 8-element Uniform Linear Array (ULA) vs. Omni-directional baseline
* **Model Performance:**
  * Predicts the dominant path with minimal error (e.g., **-1.4°** predicted vs. **-1.5°** true dominant path — just **0.1°** off)
  * Achieves **~8x array gain** compared to traditional omni-directional broadcasting

## Simulation Output

![6G AI Beamforming Polar Plot](results/polar_beam_pattern.png)

*(Optional: Add your `beam_tracking.gif` or `energy_efficiency.png` here if uploading the synthetic baseline comparison.)*

## Repository Structure

```text
├── 6G_AI_Beamforming_Sionna.ipynb   # Main Google Colab notebook (Sionna + TensorFlow)
├── results/
│   └── polar_beam_pattern.png       # Output polar beam pattern plot
├── requirements.txt                 # Python dependencies
└── README.md                        # Project documentation

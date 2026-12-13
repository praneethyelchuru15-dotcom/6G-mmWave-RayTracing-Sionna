# 6G mmWave Urban Ray-Tracing & Custom Antenna Radiation Modeling (NVIDIA Sionna RT)

GPU-accelerated 3D electromagnetic ray-tracing and system-level propagation analysis at **28 GHz** using **NVIDIA Sionna RT (v2.2.1)**. This project evaluates how custom directional antenna radiation patterns impact spatial signal coverage and frequency-selective multipath fading in dense urban environments.

## Overview
Millimeter-wave (mmWave) and sub-THz 6G deployments rely heavily on high-gain directional antenna arrays to overcome severe free-space path loss and building blockage. Using Sionna's differentiable ray tracer (built on Mitsuba 3 and Dr.Jit), this workflow replaces default 3GPP antenna elements with a custom vertically polarized directional microstrip patch pattern (`PolarizedAntennaPattern`) to quantify spatial and frequency-domain channel behavior.

## Key Simulation Parameters & Results
* **Carrier Frequency:** 28 GHz (mmWave FR2)
* **Urban Environment:** 3D Munich City Scene (Line-of-Sight + up to 3 specular reflection bounces)
* **Transmitter Array:** $4 \times 4$ Planar Array ($0.5\lambda$ spacing) with custom directional patch pattern
* **Custom Element Metrics:**
  * **Directivity:** 10.0 dBi
  * **Peak Gain:** 6.99 dBi
  * **Radiation Efficiency:** 50.0%
* **Frequency-Domain Channel Analysis:** Evaluated Channel Frequency Response (CFR) across **1024 OFDM subcarriers** ($30\text{ kHz}$ spacing, $\approx 30.72\text{ MHz}$ bandwidth), capturing urban multipath constructive/destructive interference nulls between **+2.9 dB and -4.3 dB**.

## Repository Structure
* `NVIDIA_Sionna_6G_RayTracing.ipynb` — Complete Google Colab / Jupyter notebook covering scene setup, 3D ray-path solving, 2D radio map heatmaps, custom antenna registration, and OFDM subcarrier CFR plotting.
* `ray_paths_3d.png` — 3D visualization of Line-of-Sight and multi-bounce urban propagation paths.
* `radio_map_3gpp.png` — Baseline 2D path-gain coverage map using standard 3GPP antenna elements.
* `radio_map_custom_patch.png` — 2D path-gain coverage map demonstrating extended corridor penetration with the custom 6.99 dBi directional patch element.
* `channel_frequency_response.png` — 1024-subcarrier OFDM channel gain profile showing multipath frequency-selective fading.

## Quick Start (Google Colab / Python)
1. Install Sionna RT:
   ```bash
   pip install sionna-rt

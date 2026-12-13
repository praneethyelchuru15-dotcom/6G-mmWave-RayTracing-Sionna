# 6G mmWave Urban Ray-Tracing, HFSS Antenna Integration & Link-Level PHY Simulation (NVIDIA Sionna)

GPU-accelerated 3D electromagnetic ray-tracing, tabular far-field antenna integration, and end-to-end 6G physical-layer (PHY) link simulation at **28 GHz** using **NVIDIA Sionna (v2.2.1)**, **PyTorch**, **Dr.Jit**, and **Mitsuba 3**. This project evaluates how custom directional antenna radiation patterns impact spatial signal coverage, frequency-selective multipath fading, and Bit Error Rate (BER) performance in dense urban environments.

## Overview
Millimeter-wave (mmWave) and sub-THz 6G deployments rely heavily on high-gain directional antenna arrays to overcome severe free-space path loss and building blockage. Using Sionna's differentiable ray tracer (built on Mitsuba 3 and Dr.Jit), this workflow progresses from analytical directional patch modeling (`PolarizedAntennaPattern`) to GPU-interpolated tabular far-field radiation patterns (matching Ansys HFSS exports) and pipes the resulting 3D multipath channels directly into a 3GPP-compliant 5G/6G OFDM + LDPC transceiver.

## Key Simulation Parameters & Results

### Part 1: 28 GHz Urban Ray Tracing & Spatial Coverage (`NVIDIA_Sionna_6G_RayTracing.ipynb`)
- **Carrier Frequency:** 28 GHz (mmWave FR2)
- **Urban Environment:** 3D Munich City Scene (Line-of-Sight + up to 3 specular reflection bounces)
- **Transmitter Array:** $4 \times 4$ Planar Array ($0.5\lambda$ spacing) with custom directional patch pattern
- **Custom Element Metrics:**
  - **Directivity:** 10.0 dBi
  - **Peak Gain:** 6.99 dBi
  - **Radiation Efficiency:** 50.0%
- **Frequency-Domain Channel Analysis:** Evaluated Channel Frequency Response (CFR) across **1024 OFDM subcarriers** ($30\text{ kHz}$ spacing, $\approx 30.72\text{ MHz}$ bandwidth), capturing urban multipath constructive/destructive interference nulls between **+2.9 dB and -4.3 dB**.

| 3D Multipath Ray Tracing | 1024-Subcarrier Channel Frequency Response |
| :---: | :---: |
| ![3D Ray Paths](ray_paths_3d.png) | ![Channel Frequency Response](channel_frequency_response.png) |

| Radio Map (Standard 3GPP Pattern) | Radio Map (Custom Microstrip Patch Array) |
| :---: | :---: |
| ![3GPP Radio Map](radio_map_3gpp.png) | ![Custom Patch Radio Map](radio_map_custom_patch.png) |

### Part 2: HFSS Far-Field Pattern Integration & 6G Link-Level BER (`HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb`)
- **Tabular Far-Field Pattern Loader:** Implemented a custom GPU bilinear-interpolated `AntennaPattern` (`HFSSImportedPattern`) using Dr.Jit (`mi.TensorXf`) to ingest 3D far-field radiation tables (`Theta`, `Phi`, complex $E_\theta, E_\phi$ matching Ansys HFSS CSV exports) aligned along Sionna's $+X$ boresight.
- **Imported Antenna Metrics:**
  - **Directivity:** 9.79 dBi
  - **Peak Gain:** 8.86 dBi
  - **Radiation Efficiency:** 80.8%
- **3D Multipath Resolution:** Traced **13 active multipath components** at 28 GHz in the Munich urban canyon using a $4 \times 4$ planar array of the imported patch element.
- **End-to-End 6G Physical Layer (PHY):**
  - **Waveform & Modulation:** 1024-subcarrier OFDM resource grid ($30\text{ kHz}$ spacing, 14 OFDM symbols, cyclic prefix 72, Kronecker pilots) with **16-QAM** mapping.
  - **Channel Coding:** 3GPP-compliant 5G/6G **LDPC** encoder/decoder segmented into 4 codewords ($k = 6,144$ information bits, $n = 12,288$ coded bits per codeword, code rate $1/2$).
  - **Receiver & Performance:** Least-Squares (LS) channel estimation with **LMMSE** equalization, achieving error-free transmission (`BER < 1e-5`) at $E_b/N_0 = 8.0\text{ dB}$ compared to `12.4%` uncoded BER.

| Imported 28 GHz Patch Radiation Cuts | 28 GHz Ray-Traced 6G BER vs. $E_b/N_0$ |
| :---: | :---: |
| ![HFSS Polar Radiation Cuts](hfss_polar_radiation_cuts.png) | ![BER vs Eb/N0](ber_vs_snr_28ghz_ldpc.png) |

## Repository Structure
- `NVIDIA_Sionna_6G_RayTracing.ipynb` — Google Colab / Jupyter notebook covering scene setup, 3D ray-path solving, 2D radio map heatmaps, custom analytical antenna registration, and OFDM subcarrier CFR plotting.
- `HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb` — Google Colab / Jupyter notebook implementing the GPU bilinear-interpolated HFSS far-field CSV loader and end-to-end 1024-subcarrier OFDM + LDPC link-level BER simulation.
- `ray_paths_3d.png` — 3D visualization of Line-of-Sight and multi-bounce urban propagation paths.
- `radio_map_3gpp.png` — Baseline 2D path-gain coverage map using standard 3GPP antenna elements.
- `radio_map_custom_patch.png` — 2D path-gain coverage map demonstrating extended corridor penetration with the custom 6.99 dBi directional patch element.
- `channel_frequency_response.png` — 1024-subcarrier OFDM channel gain profile showing multipath frequency-selective fading.
- `hfss_polar_radiation_cuts.png` — Azimuth ($\theta = 90^\circ$) and Elevation ($\phi = 0^\circ$) polar radiation gain cuts (dBi) of the imported 28 GHz patch pattern.
- `ber_vs_snr_28ghz_ldpc.png` — Uncoded vs. 5G/6G LDPC-coded 16-QAM Bit Error Rate (BER) waterfall curve over the ray-traced 28 GHz channel.

## Quick Start (Google Colab / Python)
1. Open either notebook in **Google Colab** and select a **T4 GPU** runtime (**Runtime → Change runtime type → T4 GPU**).
2. Install NVIDIA Sionna (`v2.2.1+`):
   ```bash
   pip install --upgrade sionna pandas scipy

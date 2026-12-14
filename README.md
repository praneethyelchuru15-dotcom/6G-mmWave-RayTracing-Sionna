# 6G mmWave Ray Tracing, AI-RAN & System-Level Simulation (NVIDIA Sionna)

An end-to-end **28 GHz 6G wireless communication research portfolio** built with **NVIDIA Sionna 2.2.1**, **PyTorch**, and **Dr.Jit**—bridging full-wave antenna electromagnetic radiation patterns, 3D urban ray tracing (`sionna.rt`), high-mobility AI neural reception (`sionna.phy`), and multi-cell 3GPP network scheduling (`sionna.sys`).

---

## Repository Architecture

| Module | Notebook | Focus Area & Key Results | Key Artifacts |
| :--- | :--- | :--- | :--- |
| **1. 3D Urban Ray Tracing** | [`NVIDIA_Sionna_6G_RayTracing.ipynb`](./NVIDIA_Sionna_6G_RayTracing.ipynb) | Site-specific 28 GHz propagation modeling in Munich urban street canyons with directional microstrip patch arrays (`sionna.rt`). | `ray_paths_3d.png` |
| **2. HFSS-to-Sionna EM Pipeline** | [`HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb`](./HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb) | GPU bilinear-interpolated tabular far-field antenna loader (`Dr.Jit`) coupled with a 1024-subcarrier OFDM + 16-QAM + 5G/6G LDPC link (`sionna.phy`). | `hfss_polar_radiation_cuts.png`, `ber_vs_snr_28ghz_ldpc.png` |
| **3. AI-RAN Neural Receiver** | [`Sionna_6G_Doppler_AI_Neural_Receiver.ipynb`](./Sionna_6G_Doppler_AI_Neural_Receiver.ipynb) | 2D Residual Convolutional Neural Receiver (`PyTorch`) trained on 28 GHz channels at **120 km/h** vehicular speed (`[-1.68 kHz, +2.66 kHz]` Doppler spread), achieving error-free reception at **$E_b/N_0 = 8.0\text{ dB}$** while classical LS+LMMSE floors at $\text{BER} \approx 0.357$. | `neural_rx_doppler_28ghz.png` |
| **4. Multi-Cell 6G Network** | [`Sionna_6G_MultiCell_System_Simulation.ipynb`](./Sionna_6G_MultiCell_System_Simulation.ipynb) | 7-site (**21-sector**, **210-UE**) 3GPP UMa hexagonal deployment at 28 GHz (`100 MHz`, 273 PRBs). Proportional Fair scheduling yields **203.75 Mbps/sector** (**+52.4%** over Round-Robin). | 
| **5. 6G ISAC (Radar + Comm)** | [`Sionna_6G_ISAC_Radar_Comm.ipynb`](./Sionna_6G_ISAC_Radar_Comm.ipynb) | Joint monostatic 28 GHz OFDM radar & 16-QAM LDPC data link (`122.88 MHz` BW, `1.22 m` range resolution) detecting multi-target range-Doppler peaks under static clutter while achieving error-free comm at $E_b/N_0 = 6.0\text{ dB}$. | `isac_6g_range_doppler_comm.png` |`multicell_6g_scheduler_benchmark.png` |

---

## Key Technical Highlights

* **Electromagnetic-to-PHY Co-Simulation:** Supports direct ingestion of full-wave **Ansys HFSS** far-field exports (`rETheta`, `rEPhi`) into differentiable Dr.Jit ray tracing and 5G/6G NR physical-layer link simulations.
* **High-Mobility AI-Native Receiver:** Replaces separate pilot interpolation, channel estimation, equalization, and soft-demapping blocks with a joint time-frequency `NeuralReceiver2D` operating directly on post-FFT OFDM resource grids.
* **System-Level MAC Scheduling:** Evaluates wideband downlink SINR distributions and multi-slot PRB allocation trade-offs between Proportional Fair and Round-Robin schedulers under dense urban inter-cell interference.

---

## Environment & Reproducibility

* **Hardware:** NVIDIA Tesla T4 GPU (Kaggle / Linux CUDA)
* **Core Stack:** `sionna==2.2.1`, `sionna-rt`, `mitsuba==3.9.1`, `drjit==1.5.0`, `torch`, `numpy`, `matplotlib`

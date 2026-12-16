# 6G mmWave Ray Tracing, AI-RAN & Closed-Loop ISAC Simulation Suite

[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--8250--0563-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-8250-0563)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25304295.svg)](https://doi.org/10.5281/zenodo.25304295)
[![Sionna](https://img.shields.io/badge/NVIDIA%20Sionna-v2.2.1-76B900?logo=nvidia&logoColor=white)](https://github.com/NVlabs/sionna)
[![PyTorch](https://img.shields.io/badge/PyTorch-AI--RAN-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![TensorRT](https://img.shields.io/badge/TensorRT-11.5%20FP16-76B900?logo=nvidia&logoColor=white)](https://developer.nvidia.com/tensorrt)

> **Published Preprint:** *Bridging 6G Concepts to Reality: An End-to-End Digital Twin for AI-Native mmWave Sensing and Communication*  
> **DOI:** [`10.5281/zenodo.25304295`](https://doi.org/10.5281/zenodo.25304295)

An end-to-end **28 GHz 6G wireless research portfolio** built with **NVIDIA Sionna 2.2.1**, **Mitsuba 3 / Dr.Jit**, **PyTorch**, **TensorRT 11.5**, and **Ansys HFSS** far-field electromagnetic data. This repository bridges full-wave antenna physics and 3D urban canyon ray tracing with sub-millisecond TensorRT-accelerated AI-RAN receivers, closed-loop Integrated Sensing and Communication (ISAC), and 3GPP Release 19 self-healing air-interface guardrails.

---

## Repository Architecture & Modules

### Part I — Electromagnetic Ray Tracing, PHY & System-Level Foundations
| Module | Notebook | Technical Scope & Key Results | Output Artifact |
| :--- | :--- | :--- | :--- |
| **1. 3D Urban Canyon Ray Tracing (`sionna.rt`)** | [`NVIDIA_Sionna_6G_RayTracing.ipynb`](./NVIDIA_Sionna_6G_RayTracing.ipynb) | Site-specific 28 GHz mmWave propagation and directional microstrip patch coverage modeling across dense Munich urban street canyons. | `ray_paths_3d.png` |
| **2. HFSS-to-Sionna Antenna & PHY Pipeline (`Dr.Jit` + `sionna.phy`)** | [`HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb`](./HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb) | GPU bilinear-interpolated tabular far-field antenna loader (`rETheta`/`rEPhi` from `hfss_28ghz_farfield.csv`) integrated into a 1024-subcarrier OFDM + 16-QAM + 5G/6G LDPC link. | `hfss_polar_radiation_cuts.png`<br>`ber_vs_snr_28ghz_ldpc.png` |
| **3. High-Mobility AI Neural Receiver (`PyTorch` + `sionna.phy`)** | [`Sionna_6G_Doppler_AI_Neural_Receiver.ipynb`](./Sionna_6G_Doppler_AI_Neural_Receiver.ipynb) | 2D Residual Convolutional Neural Receiver (`NeuralReceiver2D`) operating on post-FFT OFDM grids at 28 GHz under **120 km/h** vehicular mobility (`[-1.68, +2.66] kHz` Doppler spread), achieving error-free reception at $E_b/N_0 = 8.0\text{ dB}$ vs. the classical LS+LMMSE error floor ($\text{BER} \approx 0.357$). | `neural_rx_doppler_28ghz.png` |
| **4. Multi-Cell 3GPP UMa System Simulation (`sionna.sys`)** | [`Sionna_6G_MultiCell_System_Simulation.ipynb`](./Sionna_6G_MultiCell_System_Simulation.ipynb) | 7-site (**21-sector**, **210-UE**) hexagonal 28 GHz urban macro benchmark (`100 MHz` BW, `273` PRBs, `30 kHz` SCS) demonstrating a **+52.4% sector throughput gain** (`203.75 Mbps/sector` vs. `133.73 Mbps/sector`) using Proportional Fair MAC scheduling over Round-Robin. | `multicell_6g_scheduler_benchmark.png` |
| **5. 6G ISAC: Joint Radar & OFDM Comm (`sionna.phy` + `PyTorch`)** | [`Sionna_6G_ISAC_Radar_Comm.ipynb`](./Sionna_6G_ISAC_Radar_Comm.ipynb) | Monostatic 28 GHz dual-function OFDM waveform (`122.88 MHz` BW, `1.22 m` range resolution, `4.69 m/s` velocity resolution) performing 2D Range-Doppler multi-target detection with MTI static clutter suppression alongside error-free 16-QAM LDPC data transmission at $E_b/N_0 = 6.0\text{ dB}$. | `isac_6g_range_doppler_comm.png` |

### Part II — AI-RAN Hardware Acceleration, Closed-Loop ISAC & 3GPP Rel-19 Guardrails
| Module | Notebook | Technical Scope & Key Results | Output Artifact |
| :--- | :--- | :--- | :--- |
| **6. Multi-Geometry Generalization & NeuralMTI (`Sionna 2.2.1`)** | [`01_Sionna_6G_MultiGeometry_NeuralRx_NeuralMTI.ipynb`](./01_Sionna_6G_MultiGeometry_NeuralRx_NeuralMTI.ipynb) | Pilot-anchored `NeuralReceiver2D` and deep clutter-suppressing `NeuralMTI` evaluated across unseen urban canyon geometries (`Etoile` & `Munich` scenes), maintaining robust BER and moving-target isolation under multi-wall static clutter. | `multigeom_neuralrx_neuralmti_benchmark.png` |
| **7. Sub-Millisecond TensorRT 11.5 ISAC dApp (`TensorRT` + `ONNX`)** | [`02_6G_TensorRT_ISAC_dApp_Kalman_Tracker.ipynb`](./02_6G_TensorRT_ISAC_dApp_Kalman_Tracker.ipynb) | Strongly-typed FP16 TensorRT 11.5 (`execute_async_v3`) acceleration cutting Batch=1 GPU inference latency by **4.52×** (`1,635.7 µs` $\rightarrow$ **`361.6 µs`**, beating the **500 µs** 6G slot budget) coupled with an 80-frame 2D Kalman multi-target tracker (`0.65 m` RMSE). | `tensorrt_isac_dapp_benchmark.png` |
| **8. Closed-Loop ISAC Beam Steering, Mahalanobis Gating & Coded BLER** | [`03_6G_ClosedLoop_ISAC_BeamSteering_Mahalanobis_LDPC.ipynb`](./03_6G_ClosedLoop_ISAC_BeamSteering_Mahalanobis_LDPC.ipynb) | Resolves crossing-target track hijacking via 2D Range–Doppler Mahalanobis gating (`1.75 m` / `2.03 m` RMSE, zero track swapping), evaluates 3GPP Rate-1/2 soft-FEC coded 16-QAM BLER, and achieves a **2.39× downlink spectral efficiency gain** (`6.62 bps/Hz` vs. `2.77 bps/Hz`) via Kalman-guided 16-element ULA beam steering. | `closed_loop_isac_mahalanobis_bler_benchmark.png` |
| **9. Self-Healing 6G AI-RAN: 16× AI-CSI, Blockage Foresight & Anti-Jamming** | [`04_6G_SelfHealing_ISAC_Blockage_Adversarial_Guard.ipynb`](./04_6G_SelfHealing_ISAC_Blockage_Adversarial_Guard.ipynb) | Tackles three 3GPP Release 19 challenges: **16× Massive MIMO AI-CSI compression** (`32,768` $\rightarrow$ `2,046` floats at **`-25.07 dB` unseen NMSE**), ISAC proactive blockage handover eliminating reactive Event A5 dropouts (**`0.0%` vs. `5.0%` outage**), and Doppler-invariant pilot validity guardrails slashing OOD jamming BER from **`0.2968` $\rightarrow$ `0.1105`**. | `self_healing_6g_isac_guardrail_benchmark.png` |

---

## Visual Benchmarks

### 1. 28 GHz Urban Canyon Ray Tracing & Coverage (`sionna.rt`)
![3D Ray Tracing Paths](ray_paths_3d.png)

### 2. Custom HFSS Far-Field Radiation Cuts & OFDM LDPC Link (`sionna.phy`)
| Custom 28 GHz Far-Field Pattern | 28 GHz OFDM + LDPC BER Performance |
| :---: | :---: |
| ![HFSS Polar Cuts](hfss_polar_radiation_cuts.png) | ![BER vs SNR](ber_vs_snr_28ghz_ldpc.png) |

### 3. AI-Native Neural Receiver at 120 km/h Vehicular Doppler (`PyTorch` + `sionna.phy`)
![Neural Receiver Doppler Benchmark](neural_rx_doppler_28ghz.png)

### 4. 21-Sector, 210-UE 3GPP UMa Multi-Cell Scheduler Benchmark (`sionna.sys`)
![Multi-Cell System Benchmark](multicell_6g_scheduler_benchmark.png)

### 5. 28 GHz Integrated Sensing and Communication (ISAC Range-Doppler + BER)
![6G ISAC Range-Doppler and Comm](isac_6g_range_doppler_comm.png)

### 6. Multi-Geometry Generalization & NeuralMTI Clutter Suppression
![Multi-Geometry NeuralRx and NeuralMTI Benchmark](multigeom_neuralrx_neuralmti_benchmark.png)

### 7. Sub-Millisecond TensorRT 11.5 FP16 ISAC dApp & 2D Kalman Tracker
![TensorRT ISAC dApp Benchmark](tensorrt_isac_dapp_benchmark.png)

### 8. Closed-Loop ISAC Beam Steering, Mahalanobis Gating & Coded BLER
![Closed-Loop ISAC Mahalanobis BLER Benchmark](closed_loop_isac_mahalanobis_bler_benchmark.png)

### 9. 3GPP Rel-19 AI-CSI Compression, Proactive Blockage Handover & Anti-Jamming Guardrail
![Self-Healing 6G ISAC Guardrail Benchmark](self_healing_6g_isac_guardrail_benchmark.png)

---

## Repository Contents

```text
6G-mmWave-RayTracing-Sionna/
├── NVIDIA_Sionna_6G_RayTracing.ipynb                          # Module 1: 3D Urban Canyon Ray Tracing
├── HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb                   # Module 2: Custom HFSS Antenna + OFDM PHY Link
├── Sionna_6G_Doppler_AI_Neural_Receiver.ipynb                 # Module 3: 120 km/h PyTorch Neural Receiver
├── Sionna_6G_MultiCell_System_Simulation.ipynb                # Module 4: 21-Sector 3GPP UMa System Simulation
├── Sionna_6G_ISAC_Radar_Comm.ipynb                            # Module 5: Joint 28 GHz Radar & OFDM Communication
├── 01_Sionna_6G_MultiGeometry_NeuralRx_NeuralMTI.ipynb        # Module 6: Multi-Geometry Generalization & NeuralMTI
├── 02_6G_TensorRT_ISAC_dApp_Kalman_Tracker.ipynb              # Module 7: TensorRT 11.5 FP16 dApp & Kalman Tracker
├── 03_6G_ClosedLoop_ISAC_BeamSteering_Mahalanobis_LDPC.ipynb  # Module 8: Mahalanobis Gating, Coded BLER & Beam Steering
├── 04_6G_SelfHealing_ISAC_Blockage_Adversarial_Guard.ipynb    # Module 9: 16x AI-CSI, Proactive HO & Anti-Jamming Guard
├── hfss_28ghz_farfield.csv                                    # Full-sphere 28 GHz far-field table (2,701 samples)
├── ray_paths_3d.png                                           # Module 1 visualization
├── hfss_polar_radiation_cuts.png                              # Module 2 antenna radiation cut plot
├── ber_vs_snr_28ghz_ldpc.png                                  # Module 2 BER curve
├── neural_rx_doppler_28ghz.png                                # Module 3 high-Doppler AI vs LMMSE benchmark
├── multicell_6g_scheduler_benchmark.png                       # Module 4 multi-cell SINR & MAC throughput benchmark
├── isac_6g_range_doppler_comm.png                             # Module 5 2D Range-Doppler map & comm BER plot
├── multigeom_neuralrx_neuralmti_benchmark.png                 # Module 6 multi-geometry generalization & NeuralMTI plot
├── tensorrt_isac_dapp_benchmark.png                           # Module 7 TensorRT 11.5 latency & Kalman tracking plot
├── closed_loop_isac_mahalanobis_bler_benchmark.png            # Module 8 coded BLER, Mahalanobis & beam steering plot
├── self_healing_6g_isac_guardrail_benchmark.png               # Module 9 16x AI-CSI, blockage HO & guardrail plot
└── README.md



📧 [praneethyelchuru15@gmail.com](mailto:praneethyelchuru15@gmail.com) | 🔗 [GitHub](https://github.com/praneethyelchuru15-dotcom) | 🆔 [ORCID: 0009-0005-8250-0563](https://orcid.org/0009-0005-8250-0563)

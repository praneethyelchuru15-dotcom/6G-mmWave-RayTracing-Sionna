# 6G mmWave Ray Tracing, AI-RAN & System-Level Simulation Suite

An end-to-end **28 GHz 6G wireless research portfolio** built with **NVIDIA Sionna 2.2.1**, **Mitsuba 3 / Dr.Jit**, **PyTorch**, and **Ansys HFSS** far-field electromagnetic data. This repository bridges full-wave antenna physics and 3D urban ray tracing with AI-native physical-layer receivers, multi-cell network scheduling, and Integrated Sensing and Communication (ISAC).

---

## Repository Architecture & Modules

| Module | Notebook | Technical Scope & Key Results | Output Artifact |
| :--- | :--- | :--- | :--- |
| **1. 3D Urban Canyon Ray Tracing (`sionna.rt`)** | [`NVIDIA_Sionna_6G_RayTracing.ipynb`](./NVIDIA_Sionna_6G_RayTracing.ipynb) | Site-specific 28 GHz mmWave propagation and directional microstrip patch coverage modeling across dense Munich urban street canyons. | `ray_paths_3d.png` |
| **2. HFSS-to-Sionna Antenna & PHY Pipeline (`Dr.Jit` + `sionna.phy`)** | [`HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb`](./HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb) | GPU bilinear-interpolated tabular far-field antenna loader (`rETheta`/`rEPhi` from `hfss_28ghz_farfield.csv`) integrated into a 1024-subcarrier OFDM + 16-QAM + 5G/6G LDPC link. | `hfss_polar_radiation_cuts.png`<br>`ber_vs_snr_28ghz_ldpc.png` |
| **3. High-Mobility AI Neural Receiver (`PyTorch` + `sionna.phy`)** | [`Sionna_6G_Doppler_AI_Neural_Receiver.ipynb`](./Sionna_6G_Doppler_AI_Neural_Receiver.ipynb) | 2D Residual Convolutional Neural Receiver (`NeuralReceiver2D`) operating on post-FFT OFDM grids at 28 GHz under **120 km/h** vehicular mobility (`[-1.68, +2.66] kHz` Doppler spread), achieving error-free reception at $E_b/N_0 = 8.0\text{ dB}$ vs. the classical LS+LMMSE error floor ($\text{BER} \approx 0.357$). | `neural_rx_doppler_28ghz.png` |
| **4. Multi-Cell 3GPP UMa System Simulation (`sionna.sys`)** | [`Sionna_6G_MultiCell_System_Simulation.ipynb`](./Sionna_6G_MultiCell_System_Simulation.ipynb) | 7-site (**21-sector**, **210-UE**) hexagonal 28 GHz urban macro benchmark (`100 MHz` BW, `273` PRBs, `30 kHz` SCS) demonstrating a **+52.4% sector throughput gain** (`203.75 Mbps/sector` vs. `133.73 Mbps/sector`) using Proportional Fair MAC scheduling over Round-Robin. | `multicell_6g_scheduler_benchmark.png` |
| **5. 6G ISAC: Joint Radar & OFDM Comm (`sionna.phy` + `PyTorch`)** | [`Sionna_6G_ISAC_Radar_Comm.ipynb`](./Sionna_6G_ISAC_Radar_Comm.ipynb) | Monostatic 28 GHz dual-function OFDM waveform (`122.88 MHz` BW, `1.22 m` range resolution, `4.69 m/s` velocity resolution) performing 2D Range-Doppler multi-target detection with MTI static clutter suppression alongside error-free 16-QAM LDPC data transmission at $E_b/N_0 = 6.0\text{ dB}$. | `isac_6g_range_doppler_comm.png` |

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

---

## Repository Contents

```text
6G-mmWave-RayTracing-Sionna/
├── NVIDIA_Sionna_6G_RayTracing.ipynb             # Module 1: 3D Urban Canyon Ray Tracing
├── HFSS_to_Sionna_RT_Antenna_Pipeline.ipynb      # Module 2: Custom HFSS Antenna + OFDM PHY Link
├── Sionna_6G_Doppler_AI_Neural_Receiver.ipynb    # Module 3: 120 km/h PyTorch Neural Receiver
├── Sionna_6G_MultiCell_System_Simulation.ipynb   # Module 4: 21-Sector 3GPP UMa System Simulation
├── Sionna_6G_ISAC_Radar_Comm.ipynb               # Module 5: Joint 28 GHz Radar & OFDM Communication
├── hfss_28ghz_farfield.csv                       # Full-sphere 28 GHz far-field table (2,701 samples)
├── ray_paths_3d.png                              # Module 1 visualization
├── hfss_polar_radiation_cuts.png                 # Module 2 antenna radiation cut plot
├── ber_vs_snr_28ghz_ldpc.png                     # Module 2 BER curve
├── neural_rx_doppler_28ghz.png                   # Module 3 high-Doppler AI vs LMMSE benchmark
├── multicell_6g_scheduler_benchmark.png          # Module 4 multi-cell SINR & MAC throughput benchmark
├── isac_6g_range_doppler_comm.png                # Module 5 2D Range-Doppler map & comm BER plot
└── README.md

AUTHOR
Yelchuru Venkata Praneeth
praneethyelchuru15@gmail.com
NVIDIA 6G Developer Program Member | Electronics & Communication Engineering (ECE)

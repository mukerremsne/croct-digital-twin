# Phase-Code Waveform Engineering and Noise-Robust Circular-Ranging OCT

**A Physics-Informed Computational Framework for Dual-PM PCML Design, CR-OCT Signal Reconstruction, and Tissue-Interface Visibility at 1060 nm**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mukerremsne/croct-digital-twin/blob/main/croct_1060nm_digital_twin.ipynb)

---

## 1. Overview & Scientific Motivation

Optical coherence tomography (OCT) reconstructs cross-sectional depth profiles of biological tissue from backscattered low-coherence light. Circular-ranging OCT (CR-OCT) uses discrete frequency-comb sources to fold extended optical ranging depths into a compact baseband acquisition bandwidth. Under realistic operating conditions, however, finite electro-optic (EO) bandwidth, modulator timing errors, chromatic dispersion, non-ideal I/Q demodulation, stochastic comb-line phase noise, and axial sample motion can degrade spectral selectivity, introduce complex-conjugate artefacts, and reduce the visibility of weak tissue interfaces.

This repository documents an independent computational research prototype structured around two related research questions:
1. **Module I — PCML Waveform Engineering:** *On the 80-GHz / 54-ps dual-phase-modulator (dual-PM) architecture, how do different phase-code designs trade off coherent carrier suppression, finite EO bandwidth requirements (10 GHz primary reference), and modulator timing tolerance?*
2. **Module II — 1060-nm CR-OCT Reconstruction:** *How do source- and receiver-side imperfections affect 1060-nm CR-OCT reconstruction, and within what simulated operating ranges can reference-free inverse reconstruction preserve both parameter accuracy and the visibility of weak tissue interfaces?*

The work is motivated by three converging directions in OCT research:
* **Electro-optic phase-code mode-locking (PCML):** Stepped frequency-comb generation via dual phase modulators and intracavity dispersion matching (Kim & Vakoc, 2020).
* **1060-nm PCML source development:** Extending PCML lasers to a 1060-nm central wavelength for biomedical imaging (Harper et al., 2025).
* **Resolution–SNR coupling in scattering tissue:** Quantifying signal-quality trade-offs in diffuse-scattering biological samples (Harper & Vakoc, 2022).

> **Modular Scope & Transparency**
> * **Two Separate Modules:** Module I (dual-PM phase-code filter study at 80 GHz FSR) and Module II (2D 1060-nm CR-OCT imaging simulator) share a research motivation but are currently implemented as separate modules rather than a dynamically coupled laser-cavity-to-imaging solver.
> * **Simulation Assumptions vs. Experimental Hardware:** All 1060-nm comb parameters (bandwidth, line count, FSR, noise levels) and synthetic tissue structures are explicit modelling assumptions for controlled benchmarking—not measured outputs of a proprietary laser, histologically validated mucosal tissue, or clinical OCT data.
> * **Uncompensated Perturbations:** Stochastic per-line comb phase jitter is included strictly as an uncompensated robustness stress test and is not estimated by the blind recovery pipeline.

---

## 2. Module I — Dual-PM PCML Waveform Engineering

### 2.1 Reference Architecture & Coherent Carrier Suppression Metric
The dual-PM filter study uses a common reference grid parameterised from Kim & Vakoc (2020):

| Parameter | Simulation Value |
| :--- | :---: |
| Free spectral range (FSR) | `80 GHz` |
| Adjacent comb-line group delay ($\tau_{\text{line}}$) | `54 ps` |
| Number of comb lines | `130` |
| Circular-ranging depth in air ($z_{\text{circ}}$) | `1.874 mm` |
| Primary EO RF bandwidth scenario | `10 GHz` |
| Secondary EO RF bandwidth scenario | `12 GHz` |

For a periodic applied phase waveform $\phi(t)$ of code duration $T_{\text{code}}$ and relative PM1–PM2 delay mismatch $\Delta\tau$, the model evaluates the coherent single-pass zero-frequency carrier amplitude:

$$H(\Delta\tau) = \frac{1}{T_{\text{code}}} \int_0^{T_{\text{code}}} \exp\left(i \left[\phi(t - \Delta\tau) - \phi(t)\right]\right) dt$$

Worst-case single-pass coherent carrier suppression compares the matched comb line against the strongest of the 129 unmatched comb lines:

$$\mathrm{CCS} = 20\log_{10}\vert{}H(0)\vert{} - \max_{m \neq 0} 20\log_{10}\vert{}H(m \tau_{\text{line}})\vert{}$$

Physically, this measures **coherent carrier selectivity in the ideal narrowband-etalon limit** (assuming an intracavity Fabry–Pérot etalon fully rejects modulated sidebands while transmitting the unshifted carrier). The dual-PM model evaluates coherent single-pass carrier transmission under an idealised phase-only transfer approximation with a 4th-order zero-phase Butterworth-like EO/AWG low-pass filter; it does not reproduce the complete experimental PCML cavity, Fabry–Pérot filtering arrangement, or time-dependent comb-line sequencing.

### 2.2 Three Waveform Designs (Unequal Natural Code Durations)

| Waveform Design | Frequency / Code Parameterisation | Natural Code Duration ($T_{\text{code}}$) | Role in Study |
| :--- | :--- | :---: | :--- |
| **2020 Ref. Up-Chirp** | Unidirectional linear up-chirp: `1.0–1.9 GHz` nominal target (`1.00 → 1.8848 GHz` effective for integer cycles), phase-continuous periodic wrap (not $C^1$-continuous at period boundary), $A = 2.4048\text{ rad}$ | `42.984 ns` | Literature-parameterised narrowband numerical reference |
| **Custom Wideband Chirp** | Symmetric $C^1$-continuous triangular sweep (`1.00 ↔ 12.07 GHz`), $A = 2.4048\text{ rad}$ | `13.770 ns` | Custom wideband alternative inspired by Kim & Vakoc (2020) |
| **Exploratory Binary M-Sequence** | 255-chip `{0, π}` maximal-length sequence, `18.5 GHz` chip rate ($\tau_{\text{chip}} = 54\text{ ps}$) | `13.770 ns` | Exploratory correlation-based alternative |

*Parameter & duration caveats:* The modulation depth $A = 2.4048\text{ rad}$ is a fixed simulation assumption applied to both sinusoidal waveform designs for controlled comparison; it is not a reported experimental parameter from Kim and Vakoc (2020). In addition, the three designs are evaluated on the matched 80-GHz / 54-ps grid at their respective natural code durations (`42.984 ns` vs. `13.770 ns`), reported explicitly rather than artificially equalised.

### 2.3 EO RF-Bandwidth Trade-Off (10 GHz Primary, 12 GHz Secondary)
Representative single-pass coherent carrier suppression across an EO RF bandwidth sweep from `4` to `40 GHz` ([`results_pcml_waveform_comparison.csv`](results_pcml_waveform_comparison.csv)):

| Phase-Code Waveform | Idealised (Infinite BW) | Primary @ 10 GHz EO BW | Secondary @ 12 GHz BW |
| :--- | :---: | :---: | :---: |
| **2020 Ref. Up-Chirp** (`42.984 ns`) | `3.31 dB` | **`3.31 dB`** | `3.31 dB` |
| **Custom Wideband Chirp** (`13.770 ns`) | `16.04 dB` | **`16.59 dB`** | `14.72 dB` |
| **255-Chip M-Sequence** (`13.770 ns`) | `48.13 dB` | **`17.76 dB`** | `18.53 dB` |

The binary m-sequence achieves the highest ideal theoretical suppression (`48.13 dB`), but finite 10-GHz EO bandwidth reduces its single-pass suppression by ~30 dB. The custom wideband chirp offers comparable 10-GHz suppression with much smaller bandwidth penalty, whereas the narrowband 2020 reference up-chirp remains virtually flat across 4–40 GHz.

> **Experimental Comparison Caveat:** Kim & Vakoc (2020) report experimental filter extinction `>3.5 dB` and laser spectral extinction `>25 dB`. The simulated `3.31 dB` reference up-chirp value is of comparable magnitude, but this is an indicative comparison only: the phase-only transfer model and idealised linear multi-pass cascade omit finite-finesse Fabry–Pérot etalon filtering, intracavity gain dynamics, third-order dispersion, polarisation drift, and RF amplifier distortion.

### 2.4 Dual PM1–PM2 Timing-Mismatch Analysis (@ 10 GHz Primary EO BW)
Two distinct metrics separate target-line insertion loss from worst-case spectral selectivity under relative timing offset $\Delta t$:

$$T_{\text{matched}}(\Delta t) = 20\log_{10}\vert{}H(\Delta t)\vert{}, \qquad S_{\text{net}}(\Delta t) = T_{\text{matched}}(\Delta t) - \max_{m \neq 0} T_m(\Delta t)$$

| Phase-Code Waveform | Matched Tx @ 10 ps | Net Selectivity @ 10 ps | Matched Tx @ 20 ps | Net Selectivity @ 20 ps |
| :--- | :---: | :---: | :---: | :---: |
| **2020 Ref. Up-Chirp** (`42.984 ns`) | `-0.11 dB` | `2.04 dB` | `-0.43 dB` | `0.83 dB` |
| **Custom Wideband Chirp** (`13.770 ns`) | `-1.59 dB` | **`14.97 dB`** | `-6.60 dB` | **`11.16 dB`** |
| **255-Chip M-Sequence** (`13.770 ns`) | `-0.85 dB` | `12.63 dB` | `-3.28 dB` | `5.37 dB` |

Although the custom wideband chirp incurs steeper matched-line loss than the binary m-sequence (Panel D), it preserves substantially higher **net worst-case selectivity** once $\vert{}\Delta t\vert{} \gtrsim 4\text{ ps}$ (Panel E). At the half-line-delay symmetry boundary $\Delta t = \pm\tau_{\text{line}}/2 = \pm 27\text{ ps}$, net selectivity converges identically to `0 dB` for all three designs (maximum absolute residual `1.11e-15 dB`).

![Six-Panel Three-Way PCML Waveform Comparison at 10 GHz](fig1_pcml_filter_verification.png)

*Six-panel overview: (A) filtered phase waveforms at 10 GHz BW; (B) comb-line coherent carrier transmission; (C) 4–40 GHz EO RF-bandwidth trade-off; (D) matched-line loss under timing mismatch; (E) net worst-case selectivity under timing mismatch; (F) idealised linear multi-pass suppression accumulation.*

---

## 3. Module II — 1060-nm CR-OCT Imaging Forward Model

### 3.1 Spectral Sampling & Circular Ranging

| Parameter | Simulation Value | Notes |
| :--- | :---: | :--- |
| Central wavelength ($\lambda_0$) | `1060 nm` | Motivated by Harper et al. (2025) |
| Gaussian spectral bandwidth ($\Delta\lambda_{\text{FWHM}}$) | `100 nm` | Explicit simulation assumption |
| Spectral comb samples ($M$) | `512` | Spanning $3 \Delta k_{\text{FWHM}}$ |
| Tissue refractive index ($n$) | `1.38` | Nominal biological tissue assumption |
| Derived comb spacing ($\text{FSR}$) | `~156.3 GHz` | Derived from $M$ and spectral span |
| Circular-ranging depth in tissue ($z_{\text{circ}}$) | `~0.695 mm` | Evaluated at $n = 1.38$ |
| Nominal axial PSF FWHM | `3.593 µm` | Coherence-limited Gaussian prediction |

Uniform wavenumber sampling, complex interferometric signal formation, and circular-ranging depth are formulated as:

$$k_m = k_0 + \left(m - \frac{M}{2}\right)\Delta k, \qquad s(k_m) = S(k_m)\sum_j r_j \exp\left[i 2 n k_m z_j(t_m)\right], \qquad z_{\text{circ}} = \frac{\pi}{n \Delta k} = \frac{c}{2 n \text{FSR}}$$

where $S(k_m)$ is the Gaussian source spectrum, $r_j$ is the complex reflectivity of scatterer $j$, and $z_j(t_m)$ is its axial position at sample time $t_m$.

### 3.2 Modelled System Imperfections & Synthetic Tissue Phantom

| Perturbation | Physical / Mathematical Role | Recovery Status |
| :--- | :--- | :--- |
| **I/Q gain imbalance ($\epsilon$)** | Unequal I/Q receiver-channel amplitudes; induces complex-conjugate leakage | Estimated |
| **I/Q quadrature phase error ($\phi_{\text{IQ}}$)** | Deviation from $90^\circ$ quadrature demodulation; drives conjugate ghosts | Estimated |
| **Quadratic dispersion ($\text{GDD}$)** | Spectral phase $\frac{1}{2}\text{GDD} \cdot c^2(k-k_0)^2$; broadens axial PSF | Estimated |
| **Axial sample motion ($\delta z$)** | Inter-A-scan tremor and within-sweep Doppler displacement | High-frequency component estimated |
| **Comb-line phase jitter ($\sigma_\phi$)** | Stochastic per-line spectral phase perturbations | Stress-tested, not compensated |
| **Receiver noise (SNR)** | Additive white Gaussian channel noise | Noise-floor baseline |

The 2D synthetic phantom models a stratified epithelial layer with an intact basement membrane ($x < 0.80\text{ mm}$) transitioning laterally into a disrupted, higher-attenuation margin proxy ($x > 0.80\text{ mm}$), incorporating Beer–Lambert-inspired round-trip attenuation, confocal axial roll-off, laterally correlated complex speckle, and sub-wavelength Fresnel interfaces evaluated directly in $k$-space. All structures are controlled mathematical test objects—not histologically validated mucosal tissue or clinical OCT data.

---

## 4. Exploratory Blind Reconstruction

The imaging module includes an exploratory inverse pipeline that operates solely on corrupted raw $(I, Q)$ interferograms without external calibration targets:
1. **Analytical Moment Initialisation:** Estimates initial I/Q gain and quadrature phase offsets from circular-symmetry signal statistics.
2. **Joint Entropy Optimisation:** Coarse-to-fine Nelder–Mead minimisation of normalised B-scan intensity Shannon entropy jointly refines $(\hat{\epsilon}, \hat{\phi}_{\text{IQ}}, \widehat{\text{GDD}})$.
3. **Motion Estimation:** Sub-pixel adjacent A-scan log-intensity cross-correlation combined with Savitzky–Golay trend separation isolates high-frequency apparent axial displacement from smooth anatomical curvature.
4. **Spectral-Domain Correction:** Applies estimated receiver, dispersion, and motion corrections in complex $k$-space prior to Fourier reconstruction.

Because reduced image entropy does not guarantee physically accurate parameter estimates, parameter recovery and image quality are evaluated separately against known synthetic ground truth.

---

## 5. Verification & Quantitative Results

### 5.1 Analytical and Numerical Consistency Checks (7/7 Passed)
All internal checks are consolidated in `run_physics_verification()` inside [`croct_1060nm_digital_twin.ipynb`](croct_1060nm_digital_twin.ipynb) ([`results_verification_summary.csv`](results_verification_summary.csv)):

| # | Consistency Check | Simulated Result | Analytical / Expected | Status |
| :---: | :--- | :---: | :---: | :---: |
| 1 | **Axial PSF FWHM** ($1060\text{ nm}, 100\text{ nm}, n=1.38$) | `3.601 µm` | `3.593 µm` | **PASS** |
| 2 | **Point-Reflector CCSR** ($\epsilon = 0.15, \phi_{\text{IQ}} = 12^\circ$) | `17.982 dB` | `17.982 dB` | **PASS** |
| 3 | **Multi-Point GDD Broadening** (`500 / 1500 / 2500 fs²`, $8\ln 2$ law) | Max rel. err `0.0175%` | Exact Gaussian broadening law | **PASS** |
| 4 | **Oracle Algebraic Invertibility** *(known params, zero noise — not blind)* | I/Q: `4.75e-17` <br> Joint: `1.04e-16` | `< 1e-12` | **PASS** |
| 5 | **CR-OCT Circular Wrap-Around & 80-GHz Depth** | Wrap err: `5.51e-13` <br> $z_{\text{circ}}(\text{air})$: `1.874 mm` | `< 1e-12` <br> `1.874 mm` | **PASS** |
| 6 | **Dual-PM Single-Tone Integrator & Ideal M-Seq** | Bessel $\vert H \vert$ err: `0.00e+00` <br> Ideal m-seq: `48.13 dB` | Exact $J_0(2A\sin(\pi f\Delta\tau))$ <br> $20\log_{10}(255) = 48.13\text{ dB}$ | **PASS** |
| 7 | **Half-Line-Delay Symmetry Check** *(all 3 waveforms at $\Delta t = \pm 27\text{ ps}$, 10 GHz BW)* | Max $\vert S_{\text{net}} \vert$: `1.11e-15 dB` | Exact `0.0 dB` boundary symmetry | **PASS** |

The multi-point dispersion test confirms the exact power-spectrum Gaussian broadening factor:

$$B = \sqrt{1 + \left(\frac{\mathrm{GDD} \cdot \Delta\omega_{\mathrm{FWHM}}^2}{8\ln 2}\right)^2}$$

*Verification scope note:* Check 6 verifies the numerical dual-PM integrator using a single-frequency sinusoidal test tone (Jacobi–Anger Bessel $J_0$ relation) alongside theoretical m-sequence sidelobe suppression; it is not an analytical proof of the complete chirped waveform. Together, Checks 1–7 establish internal analytical and numerical self-consistency rather than experimental validation of a physical OCT device.

### 5.2 Blind Parameter-Recovery Evaluation ($N = 15$ Trials)
Evaluated across **3 synthetic phantom geometries × 5 random hardware/motion draws** ([`results_parameter_recovery.csv`](results_parameter_recovery.csv)):

| Recovered Parameter | Tested Synthetic Range | Recovery Error (MAE / RMSE) |
| :--- | :---: | :---: |
| **I/Q gain imbalance ($\epsilon$)** | $[-0.22, +0.22]$ | `0.0025` MAE |
| **I/Q quadrature phase error ($\phi_{\text{IQ}}$)** | $[-20^\circ, +20^\circ]$ | `0.32°` MAE |
| **Chromatic dispersion ($\text{GDD}$)** | $[-2800, +2800]\text{ fs}^2$ | `7.3 fs²` MAE |
| **Apparent axial motion trajectory** | Bulk tremor + sweep Doppler | `1.88 ± 0.64 µm` RMSE |

![Blind Parameter Recovery](fig2_parameter_recovery.png)

### 5.3 Two-Dimensional Reconstruction & Monte Carlo Ablation ($N = 10$ Realisations)

![2D CR-OCT Recovery](fig3_2d_croct_recovery.png)

Four reconstruction stages are evaluated across ten independent synthetic realisations at $\epsilon = 0.18$, $\phi_{\text{IQ}} = 16^\circ$, $\text{GDD} = 2400\text{ fs}^2$, $9.5\text{ µm}$ tremor, and $\text{SNR} = 34\text{ dB}$ ([`results_ablation_mc.csv`](results_ablation_mc.csv)):

| Pipeline Stage | Tissue/Air RMS Contrast (dB) | Blind Surface RMSE (µm) | Guided Surface RMSE (µm) | Guided BM RMSE (µm) | Motion RMSE (µm) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Raw Corrupted CR-OCT** | $10.95 \pm 0.22$ | $18.86 \pm 0.27$ | $14.41 \pm 0.75$ | $16.85 \pm 0.43$ | $8.58 \pm 0.14$ |
| **+ I/Q Calibration Only** | $12.74 \pm 0.33$ | $23.75 \pm 0.56$ | $14.50 \pm 0.55$ | $16.83 \pm 0.53$ | $8.58 \pm 0.14$ |
| **+ Joint I/Q & GDD Opt.** | $28.97 \pm 0.12$ | $8.52 \pm 0.19$ | $8.60 \pm 0.15$ | $13.30 \pm 0.88$ | $8.58 \pm 0.14$ |
| **Full Blind Recovery (+ Motion)** | **$28.86 \pm 0.11$** | **$3.29 \pm 0.16$** | **$3.46 \pm 0.28$** | **$11.95 \pm 0.77$** | **$3.32 \pm 0.16$** |

*Metric separation:* Ground-truth-guided surface and basement-membrane (BM) peak errors use a $\pm 30\text{ µm}$ local window around the true interface and are reported separately from truly blind surface localisation.

### 5.4 Uncompensated Comb Phase-Jitter Stress Test
Stochastic per-line phase jitter is varied over $\sigma_\phi \in \{0, 0.05, 0.10, 0.20, 0.35, 0.50\}\text{ rad}$ with five realisations per level ([`results_phase_jitter_robustness.csv`](results_phase_jitter_robustness.csv)). Uncompensated phase jitter progressively reduces tissue-to-air RMS contrast from $\sim 36\text{ dB}$ downward while blind surface localisation remains stable across moderate jitter levels.

![Ablation and Jitter Stress Test](fig4_ablation_and_jitter.png)

### 5.5 Repeated Monte Carlo Operating-Tolerance Map (245 Runs, 95% CI)
A $7 \times 7$ grid sweeps axial motion tremor ($0\text{–}18\text{ µm}$, in $3\text{ µm}$ steps) against I/Q quadrature phase error ($0^\circ\text{–}24^\circ$) with five independent realisations per grid point ([`results_tolerance_map_ci.csv`](results_tolerance_map_ci.csv)). Within the tested grid, joint entropy calibration renders reconstruction largely invariant to static I/Q phase error; the mean ground-truth-guided surface-localisation RMSE remains below the nominal `3.59 µm` axial PSF FWHM at the **`6 µm`** motion grid point and exceeds that threshold at the next tested point (**`9 µm`**), reported with nominal Student-*t* 95% confidence intervals based on five realisations per point. This is a model-specific numerical observation in the synthetic phantom, not an experimentally established device tolerance.

![2D Operating Tolerance Map](fig5_tolerance_map_ci.png)

---

## 6. Model Limitations & Planned Next Stage

* **Idealised PCML Transfer:** Module I evaluates coherent single-pass phase-only transfer with an approximate EO low-pass filter and linear round-trip cascade; it does not model finite-finesse Fabry–Pérot etalon transfer functions, nonlinear multi-pass laser-cavity dynamics, third-order dispersion, polarisation drift, or RF amplifier distortion.
* **Decoupled Source & Imaging Modules:** Source-side comb-line sequencing and residual side-mode leakage from Module I are not yet dynamically propagated into the Module II 1060-nm interferometric forward model—this coupling is the primary planned next research stage.
* **Unequal Natural Code Durations:** The three PCML designs are compared at their natural code durations (`42.984 ns` vs. `13.770 ns`); equal-duration normalised comparisons remain future work.
* **Synthetic Tissue Physics:** Module II relies on assumed optical parameters and a first-order single-scattering Born approximation without multiple scattering, polarisation-mode dispersion, or measured biological tissue data.
* **Uncompensated Phase Jitter & Experimental Validation:** Per-line comb phase jitter is stress-tested rather than compensated, and the framework has not yet been tested against raw experimental interferograms from the 2025 1060-nm laser or open-access clinical OCT datasets.

---

## 7. Reproducibility

Python 3.10 or newer is recommended. Random seeds are specified across simulation routines to support reproducibility.

```bash
git clone [https://github.com/mukerremsne/croct-digital-twin.git](https://github.com/mukerremsne/croct-digital-twin.git)
cd croct-digital-twin
python -m pip install -r requirements.txt
jupyter notebook croct_1060nm_digital_twin.ipynb
```

Alternatively, launch the executed notebook directly via the **Open in Colab** badge at the top of this page. Running all cells top-to-bottom regenerates all checks, figures (written to `figures/`), and CSV tables (written to `results/`); pre-generated preview figures (`fig1`–`fig5`) and CSV snapshots (`results_*.csv`) are included at the repository root for direct GitHub rendering.

---

## 8. References

1. Kim, T. S., & Vakoc, B. J. (2020). Stepped frequency comb generation based on electro-optic phase-code mode-locking for moderate-speed circular-ranging OCT. *Biomedical Optics Express*, 11(7), 3534–3542. https://doi.org/10.1364/BOE.392359
2. Harper, D. J., & Vakoc, B. J. (2022). Relationship between axial resolution and signal-to-noise ratio in optical coherence tomography. *Optics Letters*, 47(6), 1517–1520. https://doi.org/10.1364/OL.449421
3. Harper, D. J., Park, H.-S., Kim, T. S., Yoon, Y.-C., Joo, J., Lippok, N., & Vakoc, B. J. (2025). Phase-Code Mode-Locked Laser at 1060 nm for Circular-Ranging Optical Coherence Tomography. *European Conferences on Biomedical Optics (ECBO) 2025*, paper W5D.1. https://doi.org/10.1364/ECBO.2025.W5D.1
4. Siddiqui, M., Nam, A. S., Tozburun, S., Lippok, N., Wieser, W., & Vakoc, B. J. (2018). High-speed optical coherence tomography by circular interferometric ranging. *Nature Photonics*, 12(2), 111–116. https://doi.org/10.1038/s41566-017-0088-x
5. Wojtkowski, M., Srinivasan, V., Ko, T., Fujimoto, J., Kowalczyk, A., & Duker, J. (2004). Ultrahigh-resolution, high-speed, Fourier domain optical coherence tomography and methods for dispersion compensation. *Optics Express*, 12(11), 2404–2422. https://doi.org/10.1364/OPEX.12.002404

---

*Additional bibliographic notes are listed in [`REFERENCES.md`](REFERENCES.md). This repository documents an independent computational research prototype in computational optics and biomedical imaging for research and educational purposes; it is not a clinical diagnostic method, a validated medical device, or a reproduction of proprietary experimental hardware.*

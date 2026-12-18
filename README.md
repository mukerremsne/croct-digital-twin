# Physics-Informed Modelling of Noise- and Motion-Robust Circular-Ranging OCT

**A PCML-Inspired Computational Framework for Studying Phase-Code Waveforms, Signal Reconstruction, and Tissue-Interface Visibility at 1060 nm**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mukerremsne/croct-digital-twin/blob/main/croct_1060nm_digital_twin.ipynb)

---

## 1. Overview & Scientific Motivation

Optical coherence tomography (OCT) reconstructs cross-sectional depth profiles of biological tissue via low-coherence interferometry. Circular-ranging OCT (CR-OCT) employs discrete frequency-comb sources to compress long optical ranging depths into baseband acquisition bandwidths. Under realistic measurement conditions, however, non-ideal I/Q demodulation, chromatic dispersion, stochastic comb-line phase noise, and axial sample motion can introduce complex-conjugate artefacts, broaden the axial point-spread function (PSF), and obscure weak tissue interfaces.

This repository presents a physics-informed computational research prototype motivated by three converging directions in OCT research:
* **Electro-optic phase-code mode-locking (PCML):** Generating stepped frequency-comb sources via dual electro-optic phase modulators and intracavity dispersion matching (Kim & Vakoc, 2020).
* **1060-nm PCML source development:** Extending PCML architectures to 1060 nm for biomedical imaging (Harper et al., 2025).
* **Resolution–SNR coupling in scattering tissue:** Quantifying fundamental signal-quality trade-offs in diffuse-scattering biological samples (Harper & Vakoc, 2022).

**Central Research Questions:**
1. *On the published 80 GHz / 54 ps dual-modulator PCML architecture, how do a Kim & Vakoc (2020) literature-parameterized reference chirp, a custom wideband chirped-sinusoid waveform, and an exploratory 255-chip binary maximal-length sequence (m-sequence) trade off under finite electro-optic RF bandwidth (10 GHz primary reference) and modulator timing mismatch?*
2. *In a 1060-nm CR-OCT imaging model, how do I/Q receiver imperfections, quadratic dispersion, comb phase jitter, and axial motion degrade reconstruction—and within what simulated operating ranges can reference-free inverse optimization recover both system parameters and weak tissue-interface visibility?*

> **Model Scope & Transparency**
> * **Three-Way Dual-PM PCML Waveform Study (80 GHz, 54 ps/line, 130 lines):** Evaluates coherent single-pass phase-only transmission across three designs on a matched simulation grid: (i) a **Kim & Vakoc (2020) reference chirp** (`1.00–1.88 GHz`, `42.98 ns`), (ii) **a custom chirped-sinusoid waveform inspired by the phase-code construction of Kim and Vakoc (2020)** (`1.00–12.07 GHz`, `13.77 ns`, $A = 2.4048\text{ rad}$), and (iii) an **exploratory 255-chip binary $\{0,\pi\}$ *m*-sequence** (`18.5 GHz` chip rate, `13.77 ns`), benchmarked primarily at the **10 GHz** electro-optic modulator bandwidth reported by Kim & Vakoc (2020) with **12 GHz** as a secondary scenario. This phase-only transfer model omits cavity third-order dispersion, polarization drift, and RF amplifier distortion and does not constitute experimental laser validation.
> * **1060-nm CR-OCT Imaging Model:** The 2D imaging simulator ($M = 512$ comb lines, $\Delta\lambda_{\text{FWHM}} = 100\text{ nm}$, derived $\text{FSR} \approx 156.3\text{ GHz}$) is motivated by the 1060-nm centre wavelength of Harper et al. (2025); spectral bandwidth, comb spacing, noise levels, and tissue parameters are explicitly defined simulation assumptions rather than measured outputs of a proprietary laser.
> * **Synthetic Tissue Test Object:** All layered and disrupted-margin tissue structures are mathematically generated test objects for controlled benchmarking—not histologically validated mucosal tissue or clinical OCT data.
> * **Uncompensated Perturbations:** Stochastic per-line comb phase jitter is included strictly as a robustness stress test and is **not** estimated or compensated by the blind recovery pipeline.

---

## 2. Computational Forward Model

### 2.1 Discrete Frequency-Comb Signal & Circular Ranging
The 1060-nm imaging model samples wavenumbers uniformly as:

$$k_m = k_0 + \left(m - \frac{M}{2}\right)\Delta k, \qquad m = 0, 1, \dots, M-1$$

with $\lambda_0 = 1060\text{ nm}$, $\Delta\lambda_{\text{FWHM}} = 100\text{ nm}$, $M = 512$ comb lines spanning $3\,\Delta k_{\text{FWHM}}$, and tissue refractive index $n = 1.38$. The complex interferometric signal is formulated as:

$$s(k_m) = S(k_m)\sum_j r_j \exp\left[i\,2n\,k_m\,z_j(t_m)\right]$$

Under Fourier reconstruction, the circular-ranging depth interval is:

$$z_{\text{circ}} = \frac{\pi}{n\,\Delta k} = \frac{c}{2n\,\text{FSR}} \approx 0.695\text{ mm}$$

### 2.2 Modelled System Imperfections & Synthetic Tissue Phantom

| Imperfection | Mathematical / Physical Role | Handled by Blind Recovery? |
| :--- | :--- | :---: |
| **I/Q gain imbalance ($\epsilon$)** | Unequal I/Q channel amplitude response; induces complex-conjugate leakage | Yes |
| **I/Q phase error ($\phi_{\text{IQ}}$)** | Deviation from $90^\circ$ quadrature demodulation; drives conjugate ghosts | Yes |
| **Quadratic dispersion ($\text{GDD}$)** | Spectral phase $\frac{1}{2}\text{GDD}\cdot c^2(k-k_0)^2$; broadens axial PSF | Yes |
| **Axial sample motion ($\delta z$)** | Inter-A-scan tremor + within-sweep Doppler depth shift | Yes (high-freq. component) |
| **Comb phase jitter ($\sigma_\phi$)** | Stochastic per-line spectral phase noise | No (robustness stress test) |
| **Receiver noise (SNR)** | Additive white Gaussian channel noise | No (noise-floor baseline) |

The 2D synthetic phantom models a smooth stratified epithelium with an intact basement membrane ($x < 0.80\text{ mm}$) transitioning laterally into a disrupted, higher-attenuation margin proxy ($x > 0.80\text{ mm}$), incorporating Beer–Lambert round-trip exponential decay, confocal axial roll-off, laterally correlated speckle, and sub-wavelength Fresnel interfaces evaluated directly in $k$-space.

---

## 3. 6/6 Analytical and Numerical Consistency Checks Passed & PCML Waveform Comparison

All six analytical and numerical consistency checks are consolidated into `run_physics_verification()` in [`croct_1060nm_digital_twin.ipynb`](croct_1060nm_digital_twin.ipynb) ([`results_verification_summary.csv`](results_verification_summary.csv)):

| # | Analytical / Numerical Consistency Check | Simulated | Theoretical / Expected | Status |
| :---: | :--- | :---: | :---: | :---: |
| 1 | **Axial PSF FWHM** ($1060\text{ nm}, 100\text{ nm}, n=1.38$) | `3.60 µm` | `3.59 µm` | **PASS** |
| 2 | **Point-Reflector CCSR** ($\epsilon = 0.15, \phi_{\text{IQ}} = 12^\circ$) | `17.98 dB` | `17.98 dB` | **PASS** |
| 3 | **Multi-Point GDD Broadening** (`500 / 1500 / 2500 fs²`, $8\ln 2$ law) | `9.79 / 27.55 / 45.67 µm` | `9.79 / 27.55 / 45.67 µm` (`0.02%` max err) | **PASS** |
| 4 | **Oracle Algebraic Invertibility** *(known params, zero noise — not blind)* | I/Q: `4.75e-17` <br> Joint: `1.04e-16` | `< 1e-12` | **PASS** |
| 5 | **CR-OCT Circular Wrap-Around & 80 GHz FSR Depth** *(numerical check)* | Wrap err: `5.51e-13` <br> $z_{\text{circ}}(\text{air})$: `1.874 mm` | `< 1e-12` <br> $c/(2\cdot 80\text{ GHz}) = 1.874\text{ mm}$ | **PASS** |
| 6 | **Dual-PM Integrator Check** *(single-frequency sinusoidal test tone + ideal $m$-seq)* | Single-tone Bessel $\Vert{}H\Vert{}$ err: `0.00e+00` <br> Ideal *m*-seq: `48.13 dB` | Exact $J_0(2A\sin(\pi f\Delta\tau))$ <br> $20\log_{10}(255) = 48.13\text{ dB}$ | **PASS** |

The multi-point dispersion check confirms the exact power-spectrum Gaussian broadening law:

$$B = \sqrt{1 + \left(\frac{\mathrm{GDD}\,\Delta\omega_{\mathrm{FWHM}}^2}{8\ln 2}\right)^2}$$

*Scope note on Checks 5–6:* Check 6 verifies the numerical dual-PM integrator against the closed-form Jacobi–Anger Bessel relation on a single-frequency sinusoidal test tone (not an analytical proof of the full chirped waveform) alongside the theoretical $20\log_{10}(255)$ ideal *m*-sequence sidelobe floor. Checks 5 and 6 establish numerical self-consistency rather than experimental laser validation.

### 3.1 Three-Way PCML Waveform Trade-Off (10 GHz Primary RF Ref., 12 GHz Secondary)
Evaluated on the matched Kim & Vakoc (2020) comb grid (`80 GHz FSR`, `54 ps` adjacent comb-line delay, `130 lines`, [`results_pcml_waveform_comparison.csv`](results_pcml_waveform_comparison.csv)):

| Phase-Code Waveform | Ideal Single-Pass SMSR | Primary @ 10 GHz EO BW | Secondary @ 12 GHz BW | Physical Trade-Off Profile |
| :--- | :---: | :---: | :---: | :--- |
| **Kim & Vakoc (2020) Ref. Chirp** (`1.00–1.88 GHz`, `42.98 ns`) | `3.3 dB` | **`3.3 dB`** | `3.3 dB` | Flat across 4–40 GHz RF BW; `<1 dB` penalty even at $\pm 27\text{ ps}$ timing offset; reaches `>25 dB` in ~8 passes |
| **Custom Wideband Chirp** (`1.00–12.07 GHz`, `13.77 ns`) | `16.04 dB` | **`16.6 dB`** | `14.72 dB` | Strong single-pass suppression at 10 GHz, but steepest PM1–PM2 timing sensitivity (`~13 dB` loss at $\pm 27\text{ ps}$) |
| **Exploratory 255-Chip M-Sequence** (`18.5 GHz` chip rate, `13.77 ns`) | `48.13 dB` | **`17.8 dB`** | `18.53 dB` | Highest 10 GHz extinction with gentler timing penalty (`~5.7 dB` at $\pm 27\text{ ps}$), but ~30 dB below its infinite-BW ideal |

This comparison illustrates why Kim & Vakoc's narrowband `1.0–1.9 GHz` chirp is physically attractive in hardware: although its single-pass extinction is modest (`3.3 dB`, closely aligned with the `>3.5 dB` experimental lower bound), it is virtually immune to electro-optic RF roll-off and modulator timing jitter. Conversely, both wideband alternatives achieve much higher single-pass extinction at 10 GHz at the expense of substantially tighter timing and RF-bandwidth constraints.

![Three-Way PCML Waveform Comparison at 10 GHz](fig1_pcml_filter_verification.png)

---

## 4. Exploratory Blind Recovery & Decoupled Parameter Accuracy

Using only corrupted raw $(I, Q)$ interferograms without external calibration targets, the exploratory recovery pipeline applies:
1. **Analytical Moment Initialization:** Circular-symmetry covariance estimates initial I/Q gain and quadrature phase offset.
2. **Joint Shannon-Entropy Optimization:** Coarse-to-fine Nelder–Mead minimization of normalized B-scan intensity Shannon entropy jointly refines $(\hat{\epsilon}, \hat{\phi}_{\text{IQ}}, \widehat{\text{GDD}})$.
3. **Curvature-Preserving Motion Compensation:** Sub-pixel adjacent A-scan log-intensity cross-correlation combined with Savitzky–Golay trend separation isolates high-frequency apparent axial displacement from smooth anatomical curvature and applies exact $k$-space phase correction.

Because reducing image entropy alone does not guarantee physically accurate parameters, **parameter-recovery accuracy** was evaluated independently of visual image quality across **3 synthetic phantom geometries × 5 randomized hardware/motion draws ($N = 15$ trials)** ([`results_parameter_recovery.csv`](results_parameter_recovery.csv)):

* **I/Q Gain Imbalance ($\epsilon$) MAE:** `0.0025` (across $\epsilon \in [-0.22, +0.22]$)
* **I/Q Quadrature Phase Error ($\phi_{\text{IQ}}$) MAE:** `0.32°` (across $\phi_{\text{IQ}} \in [-20^\circ, +20^\circ]$)
* **Chromatic Dispersion ($\text{GDD}$) MAE:** `7.3 fs²` (across $\text{GDD} \in [-2800, +2800]\text{ fs}^2$)
* **Apparent Axial Motion Trajectory RMSE:** `1.88 ± 0.64 µm` (compared directly against the total synthetic apparent axial displacement combining bulk tremor and within-sweep Doppler shift).

![Blind Parameter Recovery](fig2_parameter_recovery.png)

---

## 5. 2D Reconstruction, Monte Carlo Ablation & Stress Tests

![2D CR-OCT Recovery](fig3_2d_croct_recovery.png)

### 5.1 Monte Carlo Ablation Study ($N = 10$ Realizations, Mean ± SD)
Evaluation metrics are strictly separated—distinguishing **Tissue-to-Air RMS Contrast** from point-reflector **CCSR**, and separating **Truly Blind Surface Localization** (no ground-truth guidance) from **Ground-Truth-Guided Local Peak Error** ($\pm 30\ \mu\text{m}$ window) ([`results_ablation_mc.csv`](results_ablation_mc.csv), tested at $\epsilon = 0.18$, $\phi_{\text{IQ}} = 16^\circ$, $\text{GDD} = 2400\text{ fs}^2$, $9.5\ \mu\text{m}$ tremor, $\text{SNR} = 34\text{ dB}$):

| Pipeline Stage | Tissue/Air RMS Contrast (dB) | Truly Blind Surface RMSE (µm) | Guided Surface RMSE (µm) | Guided BM RMSE (µm) | Motion Trajectory RMSE (µm) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Raw Corrupted CR-OCT** | $10.95 \pm 0.22$ | $18.86 \pm 0.27$ | $14.41 \pm 0.75$ | $16.85 \pm 0.43$ | $8.58 \pm 0.14$ |
| **+ I/Q Calibration Only** | $12.74 \pm 0.33$ | $23.75 \pm 0.56$ | $14.50 \pm 0.55$ | $16.83 \pm 0.53$ | $8.58 \pm 0.14$ |
| **+ Joint I/Q & GDD Opt.** | $28.97 \pm 0.12$ | $8.52 \pm 0.19$ | $8.60 \pm 0.15$ | $13.30 \pm 0.88$ | $8.58 \pm 0.14$ |
| **Full Blind Recovery (+ Motion)** | **$28.86 \pm 0.11$** | **$3.29 \pm 0.16$** | **$3.46 \pm 0.28$** | **$11.95 \pm 0.77$** | **$3.32 \pm 0.16$** |

Uncompensated stochastic comb phase jitter ($\sigma_\phi \in [0, 0.50]\text{ rad}$, [`results_phase_jitter_robustness.csv`](results_phase_jitter_robustness.csv)) progressively reduces Tissue-to-Air RMS contrast from $\sim 36\text{ dB}$ downward, whereas blind surface localization remains stable across moderate jitter regimes.

![Ablation and Jitter Stress Test](fig4_ablation_and_jitter.png)

### 5.2 Repeated Monte Carlo 2D Operating Tolerance Map (245 Runs, 95% CI)
Sweeping axial motion tremor ($0\text{–}18\ \mu\text{m}$) against I/Q phase error ($0^\circ\text{–}24^\circ$) across a $7 \times 7$ grid with $N = 5$ independent realizations per point ([`results_tolerance_map_ci.csv`](results_tolerance_map_ci.csv)) suggests that joint entropy calibration renders reconstruction largely invariant to static I/Q phase imbalance and achieves **surface-localization RMSE below the nominal axial PSF FWHM ($3.59\ \mu\text{m}$) in the synthetic phantom** up to $\sim 8\ \mu\text{m}$ axial motion tremor within the tested parameter range, with nominal Student-*t* 95% confidence intervals based on five realizations per grid point.

![2D Operating Tolerance Map](fig5_tolerance_map_ci.png)

---

## 6. Limitations & Planned Next Stage

* **Source-to-Imaging Coupling:** The three-way PCML waveform study currently evaluates coherent single-pass transfer and linear round-trip cascades independently of the 1060-nm CR-OCT imaging simulator; the next stage will couple source-side comb sequencing and residual side-mode leakage directly into the 1060-nm interferometric forward model.
* **Tissue Physics:** The forward model uses a single-scattering first-order Born approximation and synthetic optical parameters; multiple scattering, polarization-mode dispersion, and measured biological tissue data are not yet included.
* **Motion Breakdown & Phase Jitter:** Beyond $\sim 8\text{–}9\ \mu\text{m}$ axial tremor, inter-A-scan speckle decorrelation degrades cross-correlation tracking, and stochastic per-line phase jitter remains uncompensated.

---

## 7. Reproducibility

```bash
git clone [https://github.com/mukerremsne/croct-digital-twin.git](https://github.com/mukerremsne/croct-digital-twin.git)
cd croct-digital-twin
pip install -r requirements.txt
jupyter notebook croct_1060nm_digital_twin.ipynb
```

*Repository layout note:* Pre-generated reference figures (`fig1`–`fig5`) and CSV tables (`results_*.csv`) are stored at the repository root for direct GitHub preview; re-running the notebook exports freshly regenerated copies into local `figures/` and `results/` subdirectories.

---

## 8. References

1. Kim, T. S., & Vakoc, B. J. (2020). Stepped frequency comb generation based on electro-optic phase-code mode-locking for moderate-speed circular-ranging OCT. *Biomedical Optics Express*, 11(7), 3534–3542. https://doi.org/10.1364/BOE.392359
2. Harper, D. J., & Vakoc, B. J. (2022). Relationship between axial resolution and signal-to-noise ratio in optical coherence tomography. *Optics Letters*, 47(6), 1517–1520. https://doi.org/10.1364/OL.449421
3. Harper, D. J., Park, H.-S., Kim, T. S., Yoon, Y.-C., Joo, J., Lippok, N., & Vakoc, B. J. (2025). Phase-Code Mode-Locked Laser at 1060 nm for Circular-Ranging Optical Coherence Tomography. *European Conferences on Biomedical Optics (ECBO) 2025*, paper W5D.1. https://doi.org/10.1364/ECBO.2025.W5D.1
4. Siddiqui, M., Nam, A. S., Tozburun, S., Lippok, N., Wieser, W., & Vakoc, B. J. (2018). High-speed optical coherence tomography by circular interferometric ranging. *Nature Photonics*, 12(2), 111–116. https://doi.org/10.1038/s41566-017-0088-x
5. Wojtkowski, M., Srinivasan, V., Ko, T., Fujimoto, J., Kowalczyk, A., & Duker, J. (2004). Ultrahigh-resolution, high-speed, Fourier domain optical coherence tomography and methods for dispersion compensation. *Optics Express*, 12(11), 2404–2422. https://doi.org/10.1364/OPEX.12.002404

*Full citation notes are also listed in [`REFERENCES.md`](REFERENCES.md). This repository documents an independent computational research prototype and does not constitute a clinical diagnostic tool or a reproduction of proprietary experimental hardware.*

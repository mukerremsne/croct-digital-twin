# Noise- and Motion-Robust Reconstruction in 1060-nm Phase-Code Circular-Ranging OCT (CR-OCT)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mukerremsne/croct-digital-twin/blob/main/croct_1060nm_digital_twin.ipynb)

A physics-based 2D computational digital twin investigating how uncalibrated I/Q demodulation errors, chromatic dispersion (GDD), frequency-comb phase jitter, and axial tissue motion degrade mucosal tumour-margin visibility—and how reference-free (blind) inverse optimization restores structural contrast.

## 1. Physical Model & Verification

The forward model simulates a discrete 1060-nm frequency-comb source ($M = 512$ lines, $\Delta\lambda_{\text{FWHM}} = 100\text{ nm}$, tissue refractive index $n = 1.38$) operating over a circular ranging depth $z_{\text{circ}} = \pi / (n\,\Delta k) \approx 0.695\text{ mm}$.

Each measured A-scan incorporates:
1. **Layered Mucosal Tumour-Margin Phantom:** Healthy stratified epithelium and intact basement membrane ($x < 0.80\text{ mm}$) transitioning into hypercellular dysplasia/early tumour ($x > 0.80\text{ mm}$) with elevated optical attenuation $\mu_t(z,x)$, Beer–Lambert round-trip exponential decay, confocal axial roll-off, and correlated lateral speckle.
2. **Chromatic Dispersion & Comb Jitter:** Quadratic spectral phase $\Phi_{\text{disp}}(k) = \frac{1}{2}\text{GDD}\cdot c^2(k-k_0)^2$ and comb-line phase noise $\delta\phi_{\text{src}}(m)$.
3. **2D Axial Sample Motion:** Inter-A-scan tremor and within-sweep axial displacement $\delta z(m,x)$ inducing Doppler shifts and PSF broadening.
4. **Non-Ideal I/Q Demodulation:** Amplitude imbalance $\epsilon$ and quadrature phase error $\phi_{\text{IQ}}$, generating overlapping complex-conjugate ghost artefacts across the $[-z_{\text{circ}}/2, +z_{\text{circ}}/2]$ complex depth range.

### Independent Analytical Verification (4/4 Passed)
Before running tissue experiments, the forward physics engine was verified against closed-form optical benchmarks:
* **Axial PSF FWHM:** `3.60 µm` simulated vs. `3.59 µm` analytical Gaussian coherence limit.
* **Complex-Conjugate Suppression Ratio (CCSR):** `17.98 dB` simulated vs. `17.98 dB` analytical prediction at $\epsilon = 0.15, \phi_{\text{IQ}} = 12^\circ$.
* **Dispersion Pulse Broadening:** `45.67 µm` simulated vs. `45.67 µm` analytical GDD broadening at $\text{GDD} = 2500\text{ fs}^2$.
* **Algebraic Invertibility:** `1.04e-16` relative reconstruction error in the zero-noise limit.

---

## 2. Blind Physics-Based Recovery Pipeline

Using only corrupted raw $(I, Q)$ interferograms without external calibration targets:
1. **Moment Initialization:** Analytical circular-symmetry covariance estimates initial I/Q gain and quadrature phase offset.
2. **Joint Shannon-Entropy Optimization:** Coarse-to-fine Nelder–Mead minimization of normalized B-scan intensity Shannon entropy jointly recovers $(\hat{\epsilon}, \hat{\phi}_{\text{IQ}}, \widehat{\text{GDD}})$.
3. **Curvature-Preserving Motion Compensation:** Sub-pixel adjacent A-scan log-intensity cross-correlation separated via Savitzky–Golay filtering isolates high-frequency axial tremor from smooth anatomical curvature and applies exact $k$-space phase correction.

![2D CR-OCT Tumour Margin Recovery](fig_2d_croct_recovery_v2.png)

---

## 3. Monte Carlo Ablation & Operating Tolerance

Evaluated across $N = 10$ independent tissue and noise realizations ($\epsilon = 0.18$, $\phi_{\text{IQ}} = 16^\circ$, $\text{GDD} = 2400\text{ fs}^2$, $\sim 9.5\text{ µm}$ motion tremor, $\text{SNR} = 34\text{ dB}$):

| Pipeline Stage | Tissue/Air Ghost Supp. (dB) | Surface RMSE (µm) | Basement Membrane RMSE (µm) |
| :--- | :---: | :---: | :---: |
| **Raw Corrupted CR-OCT** | $10.92 \pm 0.24$ | $14.47 \pm 0.75$ | $16.74 \pm 0.38$ |
| **+ I/Q Calibration Only** | $12.69 \pm 0.33$ | $14.53 \pm 0.51$ | $16.83 \pm 0.38$ |
| **+ Dispersion (GDD) Opt.** | $28.95 \pm 0.11$ | $8.60 \pm 0.15$ | $13.27 \pm 0.91$ |
| **Full Blind Recovery (+ Motion)** | **$28.86 \pm 0.09$** | **$3.45 \pm 0.27$** | **$11.94 \pm 0.66$** |

![Monte Carlo Ablation](fig_ablation_mc.png)

### 2D Operating Tolerance Map
Sweeping axial motion tremor ($0\text{–}18\text{ µm}$) against I/Q quadrature phase error ($0^\circ\text{–}24^\circ$) shows that joint entropy calibration renders reconstruction largely invariant to static I/Q phase error while preserving sub-resolution ($< 3.6\text{ µm}$) surface localization up to $\sim 8\text{–}9\text{ µm}$ axial tremor.

![2D Operating Tolerance Map](fig_2d_tolerance_expansion.png)

---

## 4. Model Scope & Physical Limitations
* **Single-Scattering First-Order Born Approximation:** Diffuse tissue backscatter is modeled via depth-attenuated single scattering; multiple scattering and polarization-mode dispersion are omitted.
* **Synthetic Parameter Assumptions:** Because full proprietary hardware parameters of recent 1060-nm PCML implementations are not publicly disclosed, comb spacing and noise levels are parameterized from published CR-OCT architectures.
* **Large-Tremor Breakdown:** Beyond $\sim 9\text{ µm}$ A-scan-to-A-scan axial displacement, local speckle decorrelation degrades cross-correlation tracking accuracy, defining the fundamental physical breakdown boundary observed in the tolerance map.

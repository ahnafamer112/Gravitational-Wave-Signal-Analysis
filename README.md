# Gravitational-Wave Signal Analysis
### Detecting and characterizing a binary black hole merger using LIGO open data

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![GWpy](https://img.shields.io/badge/GWpy-3.0%2B-4B8BBE)
![Data: GWOSC](https://img.shields.io/badge/Data-GWOSC-6A5ACD)

<p align="center">
  <img src="figures/fig06_qtransform_spectrograms.png" width="85%" alt="Q-transform spectrograms of GW150914 in LIGO Hanford and Livingston, showing the rising chirp">
</p>

A computational astrophysics project that recovers **GW150914**, the first gravitational-wave signal ever detected, from real LIGO detector data. Using only public data from the Gravitational Wave Open Science Center and standard scientific Python tools, the analysis goes from raw strain, where the signal is invisible, to a clear chirp seen in both detectors, a measured inter-detector time delay, and an order-of-magnitude mass estimate.

**Author:** Amer, BSc Astronomy, University of British Columbia

---

## Contents
- [Scientific motivation](#scientific-motivation)
- [Research questions](#research-questions)
- [Data](#data)
- [Methodology](#methodology)
- [Main findings](#main-findings)
- [Key visualizations](#key-visualizations)
- [Limitations](#limitations)
- [Running the notebook](#running-the-notebook)
- [Repository structure](#repository-structure)
- [References and acknowledgements](#references-and-acknowledgements)

---

## Scientific motivation

On 14 September 2015 the two LIGO detectors recorded spacetime stretching and squeezing by about one part in $10^{21}$, caused by two black holes of roughly 36 and 29 solar masses merging about 410 Mpc away. The signal lasted a fraction of a second, and in the raw data it is buried beneath detector noise about a hundred times larger.

This project asks how such a signal can be pulled out of the noise and what can be learned from it with transparent, well-understood methods. It is deliberately **not** a reproduction of LIGO's matched-filter and Bayesian analysis. Every measurement here is labelled as exploratory and compared against the published values.

## Research questions

1. How does gravitational-wave strain data from LIGO detectors change during a binary black hole merger?
2. How can signal processing techniques help distinguish a gravitational-wave signal from detector noise?
3. What does Fourier analysis reveal about the frequency characteristics of the event?
4. How does whitening improve the visibility of gravitational-wave signals?
5. How consistent are the observations from the two LIGO detectors, Hanford (H1) and Livingston (L1)?
6. How can we characterize the signal and estimate the approximate time difference between observations at the two detectors?

## Data

| Property | Value |
|---|---|
| Event | GW150914 (GPS 1126259462.4 = 2015-09-14 09:50:45 UTC) |
| Detectors | LIGO Hanford (H1), LIGO Livingston (L1) |
| Window | 32 s, GPS 1126259446 to 1126259478 |
| Sampling rate | 4096 Hz (131,072 samples per detector) |
| Quantity | Dimensionless strain $h = \Delta L / L$ |
| Source | [Gravitational Wave Open Science Center](https://gwosc.org/) |

The notebook downloads the data itself, through `gwpy.timeseries.TimeSeries.fetch_open_data`. If GWOSC cannot be reached, it falls back to the official GWOSC tutorial files for GW150914, which are distributed through GWOSC's LIGO tutorial repository. No raw data are stored in this repository; see [`data/README.md`](data/README.md).

## Methodology

| Step | Method | Purpose |
|---|---|---|
| Data quality | NaN/Inf checks, metadata table | Confirm a complete, usable segment |
| Detrending | Linear detrend | Prevent spectral leakage from offsets |
| Noise spectrum | Welch PSD/ASD (4-s Hann segments, 50 % overlap, median average) | Characterize coloured detector noise |
| Filtering | 35–350 Hz IIR bandpass, notches at 60/120/180 Hz, zero-phase (forward–backward) | Remove seismic noise and mains lines while preserving timing |
| Whitening | Divide by the ASD in the frequency domain, normalize to off-source $\sigma$ | Equalize noise across frequency so the signal stands out |
| Edge handling | Discard 2 s at each end | Avoid filter and windowing artifacts |
| Time–frequency | GWpy Q-transform ($Q$ = 4–64) and ridge tracking | Show and quantify the chirp |
| Detector comparison | Normalized cross-correlation within ±12 ms, parabolic peak refinement, robustness over 7 analysis choices | Estimate arrival-time difference and relative sign |
| Noise statistics | Rolling RMS, amplitude histograms vs. $N(0,1)$, skewness and kurtosis | Test stationarity and Gaussianity |
| Spectral content | Signal-window power ÷ mean of 103 off-source windows | Locate the signal's frequency band |
| Mass scale | Newtonian fit of $f^{-8/3}$ vs. $t$ | Order-of-magnitude chirp-mass check |

**Technologies:** Python, NumPy, SciPy, Pandas, Matplotlib, Seaborn, GWpy, Astropy, JupyterLab.

## Main findings

All numbers below come from the executed notebook. "Published" values are from Abbott et al., *PRL* **116**, 061102 (2016).

| Quantity | H1 | L1 | Published |
|---|---|---|---|
| Noise ASD at 150 Hz (strain/√Hz) | 8.0 × 10⁻²⁴ | 8.5 × 10⁻²⁴ | n/a |
| Peak whitened amplitude | 7.4 σ | 6.8 σ | n/a (network matched-filter SNR = 24) |
| Rolling RMS at event / largest off-source value | 2.5 σ / 1.29 σ | 1.8 σ / 1.36 σ | n/a |
| Chirp visible above threshold | 0.12 s | 0.10 s | about 0.2 s, 8 cycles |
| Ridge frequency range | 34 → 247 Hz | 36 → 220 Hz | 35 → 250 Hz |
| Smoothed excess power (ratio > 3) | 36–208 Hz | 40–212 Hz | n/a |

| Detector comparison | This notebook | Published |
|---|---|---|
| Arrival order | L1 first | L1 first |
| Time delay (cross-correlation) | **7.4 ms** (7.3–8.0 ms across 7 analysis choices) | 6.9 (+0.5 / −0.4) ms |
| Time delay (whitened peak times) | 7.3 ms | n/a |
| Relative sign | inverted (C = −0.68) | inverted |
| Newtonian chirp mass (detector frame) | 25–44 M☉ (exploratory, choice-dependent) | ≃ 30 M☉ |

**In words:**

- **The signal is invisible in raw strain.** Low-frequency seismic noise of order $10^{-19}$ dominates. Bandpassing removes it, but narrow instrumental lines (notably calibration lines near 36 Hz) still hide the signal.
- **Whitening reveals it.** Dividing by the noise spectrum turns the event into a clear chirp several $\sigma$ above Gaussian background in both detectors. Away from the event, the whitened noise is very close to Gaussian: the fraction of samples beyond 4σ (6.6 × 10⁻⁵ for H1, 5.6 × 10⁻⁵ for L1) matches the Gaussian 6.3 × 10⁻⁵.
- **The two detectors agree.** After shifting Livingston by the measured ~7.4 ms and inverting it, the two waveforms line up cycle by cycle. The delay lies inside the 10.0 ms light-travel limit for the 3002 km baseline and at the upper end of the published interval.
- **The frequency evolution says "black holes".** The chirp sweeps from ~35 Hz to over 200 Hz in about 0.1 s. A simple Newtonian fit gives a chirp mass of tens of solar masses. The fits vary between 25 and 44 M☉ and mostly sit above the published ≃ 30 M☉, so this is an order-of-magnitude check, not a measurement.
- **What simple methods cannot do.** The largest bandpassed strain near the event (3.1 × 10⁻²¹ in H1) is no larger than the biggest noise fluctuations, so it is *not* a measurement of the published 1.0 × 10⁻²¹ peak strain. That number requires fitting a waveform model.

## Key visualizations

<table>
<tr>
<td width="50%"><img src="figures/fig03_amplitude_spectral_density.png" alt="Amplitude spectral density of H1 and L1"><br><sub><b>Noise spectrum.</b> Seismic wall below ~30 Hz, a sensitive bucket near 10⁻²³ /√Hz at 100–300 Hz, and narrow instrumental lines.</sub></td>
<td width="50%"><img src="figures/fig04_processing_stages.png" alt="Raw, bandpassed and whitened strain around the event"><br><sub><b>Processing stages.</b> Raw → bandpassed → whitened. Only whitening makes the chirp visible.</sub></td>
</tr>
<tr>
<td><img src="figures/fig09_aligned_detector_overlay.png" alt="H1 and L1 whitened data aligned"><br><sub><b>Two detectors, one waveform.</b> L1 shifted by +7.43 ms and inverted lines up with H1.</sub></td>
<td><img src="figures/fig08_cross_correlation.png" alt="Cross-correlation between H1 and L1"><br><sub><b>Cross-correlation.</b> A strong negative peak inside the physically allowed ±10 ms.</sub></td>
</tr>
<tr>
<td><img src="figures/fig10_rolling_rms_noise_level.png" alt="Rolling RMS of whitened data"><br><sub><b>Local noise level.</b> The event is the largest excursion in the 28-s analysis window of each detector.</sub></td>
<td><img src="figures/fig13_newtonian_chirp_fit.png" alt="Newtonian chirp fit"><br><sub><b>Newtonian chirp.</b> f<sup>−8/3</sup> falls roughly linearly in time during the inspiral, as predicted.</sub></td>
</tr>
</table>

All 13 figures are in [`figures/`](figures/). Each figure in the notebook is followed by its interpretation.

## Limitations

- No matched filtering, so there is no calibrated SNR, false-alarm rate or formal parameter estimate.
- The PSD comes from only 32 s of data, so the whitening filter is itself noisy.
- Results depend on analysis choices (band, FFT length, Q range, thresholds, windows). The notebook quantifies this for the time delay and the chirp mass.
- Cross-correlation assumes the detectors saw scaled copies of one waveform, but their antenna responses differ.
- Two detectors and one delay constrain the source only to a ring on the sky. **No sky localization is claimed.**
- The Newtonian chirp relation breaks down near merger, where most of the signal power is.

Section 8 of the notebook discusses each point and possible improvements.

## Running the notebook

### Option 1: conda (recommended, especially on Windows)
```bash
git clone https://github.com/<your-username>/Gravitational-Wave-Signal-Analysis.git
cd Gravitational-Wave-Signal-Analysis
conda env create -f environment.yml
conda activate gw-signal-analysis
jupyter lab Gravitational_Wave_Signal_Analysis.ipynb
```

### Option 2: pip and a virtual environment
```bash
python -m venv .venv
# Windows:  .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab Gravitational_Wave_Signal_Analysis.ipynb
```

Then choose **Run → Run All Cells**. The notebook needs an internet connection the first time, to download about 2 MB of data, and runs in well under a minute on a laptop. Figures are written to `figures/`.

### Reproducibility note
The committed notebook was executed end to end with Python 3.13, NumPy 2.5, SciPy 1.18, Pandas 3.0, Matplotlib 3.11, GWpy 4.1 and Astropy 8.0. In that environment, `gwosc.org` was not reachable, so the run used the fallback route: the official GWOSC tutorial files (`*_LOSC_4_V2-1126259446-32.hdf5`). The first output cell of Section 2 shows this. The direct `fetch_open_data` route is the default and returns the same event data from the GWOSC archive, but it has not been exercised in the committed run. GWOSC's current data release may differ from the tutorial release in minor processing details, so expect small (sub-percent to percent-level) changes in the numbers if you re-run with direct access.

## Repository structure

```text
Gravitational-Wave-Signal-Analysis/
├── Gravitational_Wave_Signal_Analysis.ipynb   # the full analysis (executed)
├── README.md
├── requirements.txt
├── environment.yml
├── .gitignore
├── figures/                                   # 13 figures generated by the notebook
├── data/
│   └── README.md                              # where the data come from; raw files are git-ignored
└── references/
    └── references.md                          # bibliography and GWOSC acknowledgement
```

## References and acknowledgements

Key references (full list in [`references/references.md`](references/references.md)):

- B. P. Abbott et al. (LIGO Scientific and Virgo Collaborations), "Observation of Gravitational Waves from a Binary Black Hole Merger," *Phys. Rev. Lett.* **116**, 061102 (2016). [doi:10.1103/PhysRevLett.116.061102](https://doi.org/10.1103/PhysRevLett.116.061102)
- B. P. Abbott et al., "The basic physics of the binary black hole merger GW150914," *Ann. Phys.* **529**, 1600209 (2017). [doi:10.1002/andp.201600209](https://doi.org/10.1002/andp.201600209)
- R. Abbott et al., "Open data from the first and second observing runs of Advanced LIGO and Advanced Virgo," *SoftwareX* **13**, 100658 (2021). [doi:10.1016/j.softx.2021.100658](https://doi.org/10.1016/j.softx.2021.100658)
- D. M. Macleod et al., "GWpy: A Python package for gravitational-wave astrophysics," *SoftwareX* **13**, 100657 (2021). [doi:10.1016/j.softx.2021.100657](https://doi.org/10.1016/j.softx.2021.100657)

This research has made use of data or software obtained from the Gravitational Wave Open Science Center (gwosc.org), a service of the LIGO Scientific Collaboration, the Virgo Collaboration, and KAGRA. The full acknowledgement is in [`references/references.md`](references/references.md). GWOSC data are licensed under CC BY 4.0.

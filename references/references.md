# References

## Primary scientific papers

1. **B. P. Abbott et al.** (LIGO Scientific Collaboration and Virgo Collaboration), "Observation of Gravitational Waves from a Binary Black Hole Merger," *Physical Review Letters* **116**, 061102 (2016).
   DOI: [10.1103/PhysRevLett.116.061102](https://doi.org/10.1103/PhysRevLett.116.061102) · arXiv: [1602.03837](https://arxiv.org/abs/1602.03837)
   *Source of the published values used for comparison: 35–250 Hz frequency sweep, peak strain 1.0×10⁻²¹, combined SNR 24, arrival-time difference 6.9 (+0.5, −0.4) ms with L1 first, detector-frame chirp mass ≃ 30 M☉, source-frame masses, final mass, radiated energy and distance. Its Figure 1 uses the same 35–350 Hz band and the same "shift and invert H1" comparison as this notebook.*

2. **B. P. Abbott et al.** (LIGO Scientific Collaboration and Virgo Collaboration), "Properties of the Binary Black Hole Merger GW150914," *Physical Review Letters* **116**, 241102 (2016).
   DOI: [10.1103/PhysRevLett.116.241102](https://doi.org/10.1103/PhysRevLett.116.241102) · arXiv: [1602.03840](https://arxiv.org/abs/1602.03840)
   *Full Bayesian parameter estimation for GW150914.*

3. **B. P. Abbott et al.** (LIGO Scientific Collaboration and Virgo Collaboration), "GW150914: First results from the search for binary black hole coalescence with Advanced LIGO," *Physical Review D* **93**, 122003 (2016).
   DOI: [10.1103/PhysRevD.93.122003](https://doi.org/10.1103/PhysRevD.93.122003) · arXiv: [1602.03839](https://arxiv.org/abs/1602.03839)
   *Matched-filter searches (PyCBC, GstLAL) that detected the event; reports a 7.1 ms trigger time difference between detectors.*

4. **B. P. Abbott et al.** (LIGO Scientific Collaboration and Virgo Collaboration), "The basic physics of the binary black hole merger GW150914," *Annalen der Physik* **529**, 1600209 (2017).
   DOI: [10.1002/andp.201600209](https://doi.org/10.1002/andp.201600209) (open access)
   *An accessible analysis using the Newtonian chirp relation; the model for the exploratory chirp-mass check in Section 7.5.*

## Data and data-analysis software

5. **R. Abbott et al.** (LIGO Scientific Collaboration and Virgo Collaboration), "Open data from the first and second observing runs of Advanced LIGO and Advanced Virgo," *SoftwareX* **13**, 100658 (2021).
   DOI: [10.1016/j.softx.2021.100658](https://doi.org/10.1016/j.softx.2021.100658) · arXiv: [1912.11716](https://arxiv.org/abs/1912.11716)
   *Describes the GWOSC data products, including the strain data used here.*

6. **Gravitational Wave Open Science Center (GWOSC)**, https://gwosc.org/
   - GW150914 event page: https://gwosc.org/eventapi/html/GWTC-1-confident/GW150914/
   - GW150914 tutorial repository (source of the fallback data files): https://github.com/losc-tutorial/LOSC_Event_tutorial

7. **D. M. Macleod, J. S. Areeda, S. B. Coughlin, T. J. Massinger, A. L. Urban**, "GWpy: A Python package for gravitational-wave astrophysics," *SoftwareX* **13**, 100657 (2021).
   DOI: [10.1016/j.softx.2021.100657](https://doi.org/10.1016/j.softx.2021.100657)
   Documentation: https://gwpy.github.io/

8. **S. Chatterji, L. Blackburn, G. Martin, E. Katsavounidis**, "Multiresolution techniques for the detection of gravitational-wave bursts," *Classical and Quantum Gravity* **21**, S1809 (2004).
   DOI: [10.1088/0264-9381/21/20/024](https://doi.org/10.1088/0264-9381/21/20/024) · arXiv: [gr-qc/0412119](https://arxiv.org/abs/gr-qc/0412119)
   *The Q-transform method used in Section 5.*

9. **P. D. Welch**, "The use of fast Fourier transform for the estimation of power spectra: A method based on time averaging over short, modified periodograms," *IEEE Transactions on Audio and Electroacoustics* **15**, 70–73 (1967).
   DOI: [10.1109/TAU.1967.1161901](https://doi.org/10.1109/TAU.1967.1161901)
   *Welch's method for PSD estimation (Section 4.2).*

## Scientific Python

10. C. R. Harris et al., "Array programming with NumPy," *Nature* **585**, 357–362 (2020). DOI: [10.1038/s41586-020-2649-2](https://doi.org/10.1038/s41586-020-2649-2)
11. P. Virtanen et al., "SciPy 1.0: fundamental algorithms for scientific computing in Python," *Nature Methods* **17**, 261–272 (2020). DOI: [10.1038/s41592-019-0686-2](https://doi.org/10.1038/s41592-019-0686-2)
12. J. D. Hunter, "Matplotlib: A 2D Graphics Environment," *Computing in Science & Engineering* **9**, 90–95 (2007). DOI: [10.1109/MCSE.2007.55](https://doi.org/10.1109/MCSE.2007.55)
13. M. L. Waskom, "seaborn: statistical data visualization," *Journal of Open Source Software* **6**, 3021 (2021). DOI: [10.21105/joss.03021](https://doi.org/10.21105/joss.03021)
14. Astropy Collaboration et al., "The Astropy Project: Sustaining and Growing a Community-oriented Open-source Project and the Latest Major Release (v5.0) of the Core Package," *The Astrophysical Journal* **935**, 167 (2022). DOI: [10.3847/1538-4357/ac7c74](https://doi.org/10.3847/1538-4357/ac7c74)
15. The pandas development team, *pandas-dev/pandas: Pandas*, Zenodo. DOI: [10.5281/zenodo.3509134](https://doi.org/10.5281/zenodo.3509134)

## Acknowledgement (required by GWOSC)

This research has made use of data or software obtained from the Gravitational Wave Open Science Center (gwosc.org), a service of the LIGO Scientific Collaboration, the Virgo Collaboration, and KAGRA. This material is based upon work supported by NSF's LIGO Laboratory which is a major facility fully funded by the National Science Foundation, as well as the Science and Technology Facilities Council (STFC) of the United Kingdom, the Max-Planck-Society (MPS), and the State of Niedersachsen/Germany for support of the construction of Advanced LIGO and construction and operation of the GEO600 detector. Additional support for Advanced LIGO was provided by the Australian Research Council. Virgo is funded, through the European Gravitational Observatory (EGO), by the French Centre National de Recherche Scientifique (CNRS), the Italian Istituto Nazionale di Fisica Nucleare (INFN) and the Dutch Nikhef, with contributions by institutions from Belgium, Germany, Greece, Hungary, Ireland, Japan, Monaco, Poland, Portugal, Spain. KAGRA is supported by Ministry of Education, Culture, Sports, Science and Technology (MEXT), Japan Society for the Promotion of Science (JSPS) in Japan; National Research Foundation (NRF) and Ministry of Science and ICT (MSIT) in Korea; Academia Sinica (AS) and National Science and Technology Council (NSTC) in Taiwan.

*For the exact current wording, see https://gwosc.org/acknowledgement/*

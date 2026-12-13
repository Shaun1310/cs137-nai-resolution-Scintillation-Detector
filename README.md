# ¹³⁷Cs Gamma Spectrum and Energy Resolution of a NaI(Tl) Detector

This experiment finds the energy resolution of a NaI(Tl) scintillation detector using the 662 keV gamma line of ¹³⁷Cs. Converting absorbed energy into an electrical signal is statistical, so the photopeak is roughly Gaussian rather than a sharp line. Dividing its full width at half maximum (FWHM) by the peak position gives the percentage resolution, R = (FWHM / pulse height) × 100. NaI(Tl) detectors typically show 7-10 %.

The full report is in [`cs_137_spectrum_analysis_pythontex.pdf`](cs_137_spectrum_analysis_pythontex.pdf).

## Setup

| Parameter | Value |
|---|---|
| Source | ¹³⁷Cs, 370 kBq in 2020 (about 322 kBq after 6 years) |
| Source to detector distance | 4-5 cm |
| Operating voltage | 750 V |
| Photopeak position set near | 3.7 V |
| Analyser | Single channel analyser, window mode |
| LLD (baseline) range | 1.2 V to 4.8 V in 0.2 V steps |
| Counting time | 30 s per setting |

## Readings

| LLD (V) | 1.2 | 1.4 | 1.6 | 1.8 | 2.0 | 2.2 | 2.4 | 2.6 | 2.8 | 3.0 |
|---|---|---|---|---|---|---|---|---|---|---|
| Counts | 6800 | 5827 | 4565 | 3592 | 3530 | 3258 | 3198 | 4102 | 4675 | 5854 |

| LLD (V) | 3.2 | 3.4 | 3.6 | 3.8 | 4.0 | 4.2 | 4.4 | 4.6 | 4.8 |
|---|---|---|---|---|---|---|---|---|---|
| Counts | 8010 | 14745 | 32507 | 31746 | 11424 | 3740 | 2561 | 1550 | 930 |

## Results

![Counts against LLD with Gaussian fit](cs137_spectrum.png)

A Gaussian fit to the photopeak (2.8 V to 4.4 V) gives:

| Quantity | Value |
|---|---|
| Centroid | 3.685 V |
| Baseline | about 4,478 counts |
| R² | 0.986 |
| Half maximum | 20,386 counts, at 3.463 V and 3.906 V |
| FWHM | 0.443 V |
| **Resolution** | **about 12.02 %** |

The highest measured reading was 32,507 counts at 3.6 V.

## Conclusion

The measured resolution is slightly worse than the typical NaI(Tl) range. Likely causes are the coarse LLD steps near the peak and the background beneath it. Finer steps and longer counting times should improve the result.

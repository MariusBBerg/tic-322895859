# Which star is pulsing? · TIC 322895859

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25432760.svg)](https://doi.org/10.5281/zenodo.25432760) · [Zenodo preprint · v1.3](https://zenodo.org/records/25432760)

**When these two stars take turns eclipsing each other, a different pulse fades each time.** Seven sectors of TESS observations suggest that both stars in this 7.35-day binary pulsate.

[Read the preliminary report (16 pages)](TIC-322895859-v1.3.pdf) · [Eclipse comparison](assignment.png) · [Timing forecast](forecast.png)

![Two eclipses in Sector 109 and the 37-event comparison. Only one event favors reversing the proposed hosts.](assignment.png)

## What the eclipses tell us

[Zhou (2025)](https://doi.org/10.3847/2515-5172/ade301) had already identified candidate pulsations and flagged blending. I wanted to test which star carries each frequency. A background pulsator could keep shining during an eclipse. A pulsation on the hidden star should change as its disk disappears.

- The signal at **8.7656 cycles/day** weakens preferentially when star A is behind. The signal at **7.1143 cycles/day** weakens when B is behind.
- Fitting the signals outside eclipse and predicting their behavior inside gives lower errors for these assignments than for a swap in **36 of 37 usable eclipses**. The exception is in Sector 6.
- The comparison is exploratory. Eclipses share observations and model parameters. The count describes consistency and does not directly measure statistical significance.

## A separate prediction and a puzzle

![Measured timing residuals for the four withheld TESS sectors, compared with predictions from earlier observations.](forecast.png)

A Gaia DR4 astrometric orbit near 593 days motivates a three-body model. Predictions were stored locally before measuring the later light curves. There was no external preregistration.

Across 20 accepted eclipse times grouped into eight equal-weight means, the prograde model gave **42.51 seconds RMS** against **98.19 seconds** for the retrograde solution. The secondary eclipses drive the preference. All 11 primary eclipses arrived later than both forecasts, with an average offset of about 55 seconds for the prograde model. The cause remains open. The inferred tilt near 43° depends on the model.

## Feedback and credit

**MariusBBerg · Second Light · Research draft v1.3 · December 2026**

I directed this AI-assisted archival project. AI agents developed and ran the analysis, wrote the code, performed internal checks and drafted the report. The results await independent human scientific review. This release shares the report and figures. Code and working data remain private.

Written feedback through GitHub Issues is welcome. Could a single pulsator reproduce the reciprocal eclipse signals? Which observations would best explain the primary timing offset?

The report credits the original surveys and prior studies. Data sources include [NASA TESS via MAST](https://archive.stsci.edu/missions-and-data/tess/), the [MIT Quick-Look Pipeline](https://doi.org/10.17909/t9-r086-e880) and [ESA Gaia and DPAC](https://gea.esac.esa.int/archive/documentation/GDR4/). Please cite [the v1.3 preprint](https://doi.org/10.5281/zenodo.25432760) and relevant original work. Rights in the manuscript and figures are reserved where applicable. Third-party rights remain with their respective holders.

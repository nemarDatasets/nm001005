[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001005-blue)](https://doi.org/10.82901/nemar.nm001005)

# Widespread ripples synchronize human cortical activity during sleep, waking, and memory recall

## What this dataset is

Derived data from the analysis release of Dickey et al., PNAS 2022. From the release's Utah-array folder (three patients, U1-U3) this dataset holds the 'ripple LFPs': for every sorted unit, 4001-sample LFP segments (1000 Hz) centred on detected ripples, stored back to back in one file per unit (`RecordingType` is `epoched`). It is not a recording of continuous brain activity, and the rest of the release (ripple statistics, cross-correlograms, phase-locking results, spike rasters) is not included.

## Source and license

- Source record: https://zenodo.org/record/6270016 (doi:10.5281/zenodo.6270016)
- License on the source record: CC-BY 4.0
- Paper: https://doi.org/10.1073/pnas.2107797119

## Conversion for NEMAR

Segments were written in their stored order. Identical segment matrices appearing under both unit classes were written once.

## Known limitations

- Amplitude unit: not stated by the source; stored values have a s.d. of several thousand to tens of thousands and are not microvolts. `channels.tsv` gives `n/a`; the BrainVision headers give `ARU` (arbitrary units).
- Channel labels (`UA01`, ...) are positional; the source does not name the electrode of each unit.
- Whether the average reference of the authors' script was applied is not stated (`iEEGReference` is `n/a`).
- Segments are selected by a ripple detector and can overlap in time; they are not independent samples of ongoing activity.

## Ethics

> All patients gave fully informed written consent for their data to be used for research. This study was approved by the local Institutional Review Boards at Cleveland Clinic, University of California San Diego, Oregon Health & Science University, and Partners HealthCare (including Massachusetts General Hospital).

Source of this statement: Dickey et al. 2022, doi:10.1073/pnas.2107797119 (Europe PMC PMC9282280).

## How to cite

Cite the Zenodo record (doi:10.5281/zenodo.6270016) and Dickey et al., PNAS 2022, doi:10.1073/pnas.2107797119.

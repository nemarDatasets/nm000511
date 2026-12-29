[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000511-blue)](https://doi.org/10.82901/nemar.nm000511)

# High-density single-unit human cortical recordings using the Neuropixels probe

The original SpikeGLX metadata files (`sourcedata/`) are not part of this NEMAR copy: they were removed on 2026-12-25. They remain available from Dryad, https://doi.org/10.7272/Q6ST7N3B.

BIDS-iEEG conversion of Dryad dataset doi:10.7272/Q6ST7N3B (CC0-1.0; Chung et al., *Neuron* 2022). The dataset contains raw intraoperative Neuropixels 1.0 recordings from human cortex.

## Dataset facts

- Subjects: 8 (`sub-NP03`, `sub-NP04`, `sub-NP10`, `sub-NP11`, `sub-NP12`, `sub-NP13`, `sub-NP14`, `sub-NP15`).
- Recordings: 21.
- Channels: 385 in every recording (384 probe contacts plus the SY0 sync channel).
- Sampling rates (Hz), one exact `SamplingFrequency` value per recording: 2500.0, 2500.0367549668877, 2500.0470833333334, 2500.047558922559, 2500.049045138889, 2500.049451754386, 2500.0499999999997, 2500.060201149425, 2500.0625, 2500.0639344262295, 30000.0, 30000.44105960265, 30000.565, 30000.570707070707, 30000.588541666668, 30000.593421052632, 30000.6, 30000.61359223301, 30000.722413793104, 30000.75, 30000.767213114756.

## Source

Dryad dataset, version 5, CC0-1.0. URL: https://datadryad.org/dataset/doi:10.7272/Q6ST7N3B. DOI: 10.7272/Q6ST7N3B.

## Conversion

SpikeGLX `.bin` files are represented as unchanged BrainVision MULTIPLEXED INT_16 `_ieeg.eeg` files, with generated `.vhdr`/`.vmrk` headers. AP recordings are approximately 30 kHz and LF recordings approximately 2.5 kHz; the BIDS sidecars retain the exact calibrated sampling frequency from each source metadata file. NP12 contains one AP recording.

`acq_time` in every `*_scans.tsv` is `n/a`. The SpikeGLX `.meta` files are not included. Signal data were not changed.

## Directory layout

```text
LICENSE
CHANGES
README
dataset_description.json
participants.tsv
participants.json
scans.json
code/spikeglx_to_bids.py
code/README.md
code/PATHS.md
derivatives/neuralreport/
sub-NP03/ ... sub-NP15/
```

Each subject directory contains BIDS iEEG files and a subject-level `*_scans.tsv`. `derivatives/neuralreport/` holds an automated quality report on all 21 recordings (duration, sampling rates, channel counts, empty recordings).

## Ethics

Quoted from the associated article (Chung et al. 2022, *Neuron* 110, doi:10.1016/j.neuron.2022.05.007): "The experimental protocol was approved by the UCSF Institutional Review Board. Fifteen participants were included in the study (Table 1), and all provided written informed consent." This dataset holds recordings from 8 participants.

## Citation

Cite Chung JE, Sellers KK, et al. (2022), "High-density single-unit human cortical recordings using the Neuropixels probe," *Neuron*, doi:10.1016/j.neuron.2022.05.007, and the Dryad dataset doi:10.7272/Q6ST7N3B.

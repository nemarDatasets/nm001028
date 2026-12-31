[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001028-blue)](https://doi.org/10.82901/nemar.nm001028)

# Cross-validating models of continuous data from simulation and experiment by using linear regression and artificial neural networks: fNIRS recordings from 31 participants during a laparoscopic task

This BIDS dataset contains the continuous prefrontal fNIRS recordings of 31 participants performing Ring Transfer and Threading on a laparoscopic trainer at Nottingham Trent University. The task label `laparoscopy` covers both tasks and the repetition of the first. The EEG recordings and simulated data are outside the scope of this conversion.

The study reported 38 volunteers and excluded seven, as described in the Methods of the Scientific Reports paper. The 31 complete datasets reported there match the 31 participants in the Zenodo record.

## Source

Zakeri, Zohreh, Mansfield, Neil, Sunderland, Caroline, and Omurtag, Ahmet (2020). [Zenodo record 3648066](https://zenodo.org/records/3648066), DOI [10.5281/zenodo.3648066](https://doi.org/10.5281/zenodo.3648066).

Zenodo classifies this record as a journal article. Its only file is the [data archive](https://zenodo.org/records/3648066/files/Data.zip) (`Data.zip`, 11,358,175,256 bytes). The archive contains 62 EEGLAB file pairs and one CSV table. The recordings here come from that archive. The two article DOIs below identify related papers.

The Zenodo record lists [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This copy uses that license (see `LICENSE`). Credit the creators, cite the record and identify the changes described under Conversion.

- Associated publications:
  - Zakeri Z, Mansfield N, Sunderland C, Omurtag A. *Scientific Reports* (2020), https://doi.org/10.1038/s41598-020-69553-3
  - Zakeri Z, Mansfield N, Sunderland C, Omurtag A. *Informatics in Medicine Unlocked* (2020), https://doi.org/10.1016/j.imu.2020.100457

## Contents

- Participants: 31 (`sub-01` through `sub-31`; `participants.tsv` includes `task_order`, `t1_completion_min`, `t2_completion_min`, and `t1r_completion_min`, documented in `participants.json`).
- Recordings: 31 continuous SNIRF recordings (`sub-*/nirs/`, 1 per participant, `task-laparoscopy`), totaling 23.583 h (1,740.00-3,880.00 s per recording).
- Device and sampling: Artinis OctaMon, 10.0 Hz (`RecordingType`: `continuous`).
- Channels and optodes: 16 channels per recording (`NIRSCWAMPLITUDE`, 8 sources `S1`-`S8`, 2 detectors `D1`-`D2` at nominal wavelengths 760.0 nm and 850.0 nm; `units` = `n/a`, `status` = `good`).
- Events: 31 `*_events.tsv` files marking baseline (`BL`), rest periods (`R1`-`R4`), laparoscopic task intervals (`T1`, `T2`, `T1R`), and `boundary` markers.
  - `T1` is the first task performed, `T2` the second, and `T1R` the repetition of the first task. Which task came first is given by `task_order` in `participants.tsv`.
  - `boundary` is the marker EEGLAB writes where a recording is discontinuous. It occurs once in each of `sub-10`, `sub-11`, `sub-15` and `sub-17`.
- Completion times: the values are kept as deposited, in minutes.seconds notation (3.35 means 3 min 35 s, and 2.5 means 2 min 50 s). This reading agrees with the event durations within 3 s for 84 of the 91 intervals that have a duration. Two values, `sub-08` `t1r_completion_min` (3.28) and `sub-20` `t1_completion_min` (3.68), agree with the event durations as decimal minutes instead. Use the event durations when exact times matter.

## Conversion

The source archive (`Data.zip`) holds one fNIRS and one EEG recording per participant in EEGLAB format (`.set`/`.fdt`), and one table of task performance and workload scores. The 31 fNIRS recordings were converted to SNIRF (`sub-*/nirs/`). No filtering, resampling or epoching was applied. The deposited EEGLAB values are the Artinis OxySoft log representation `log10(2^16 / counts)`; the SNIRF files store continuous-wave amplitude counts recovered as `10^(4.81648 - deposited value)`, so the stored unit is counts and `*_channels.tsv` gives `units` as `n/a`. Each source file holds 32 receiver-transmitter rows; the 16 rows kept here are sources `S1`-`S4` with detector `D1` and sources `S5`-`S8` with detector `D2`, each at 760 nm then 850 nm, the OctaMon wavelength order. Task and rest markers were exported to `*_events.tsv`, and task order and completion times to `participants.tsv`.

Not converted:

- The 31 EEG recordings.
- 16 of the 32 receiver-transmitter rows in each source fNIRS file. The files here keep sources `S1`-`S4` with detector `D1` and sources `S5`-`S8` with detector `D2`, at two wavelengths each.
- The end of the `sub-31` recording. The source file is 22,116 s long; the file here stops at 3,880 s, after the last rest period (`R4`).
- The task error counts and NASA-TLX workload scores in the source table.

## Quality report

`derivatives/neuralreport/` holds an automated signal quality report on these recordings. Open `report.html` in a browser.

## SNIRF metadata

The eight source–detector pairs each contribute two wavelength channels. The SNIRF header uses the BIDS participant label and fixed placeholders for measurement date and time. These fields cannot be used to reconstruct acquisition dates. Missing 3-D probe positions are represented by NaN in SNIRF and `n/a` in the optode tables.

## Known limitations

- Optode coordinates in `*_optodes.tsv` are `n/a` (`NIRSCoordinateSystem`: `Other`, `NIRSCoordinateUnits`: `n/a`) because the source fNIRS files do not store 3-D optode coordinates.
- Physical optical-intensity units are not specified in `*_channels.tsv` (`n/a`).
- Only fNIRS is included here; the source record also holds EEG (see Conversion).

## Ethics

> The Ethical Committee of the College of Science and Technology at the Nottingham Trent University approved the study and all research was performed in accordance with relevant guidelines.

Source: Zakeri et al. (2020), *Scientific Reports*, https://doi.org/10.1038/s41598-020-69553-3.

# Cross-validating models of continuous data from simulation and experiment by using linear regression and artificial neural networks

## What this dataset is

Prefrontal continuous-wave functional near-infrared spectroscopy (fNIRS) recordings from 31 participants (`sub-01` through `sub-31`) performing basic laparoscopic trainer-box tasks (Ring Transfer and Threading) at Nottingham Trent University, released on Zenodo (record 3648066, `doi:10.5281/zenodo.3648065`) with Zakeri et al. (2020, *Scientific Reports*, doi:10.1038/s41598-020-69553-3; *Informatics in Medicine Unlocked*, doi:10.1016/j.imu.2020.100457).

Each recording stores 16 continuous-wave amplitude channels (8 sources, 2 detectors; 760 nm and 850 nm) acquired with an Artinis OctaMon system at 10.0 Hz, together with task-order and completion-time metadata in `participants.tsv` and task/rest/baseline event markers in `*_events.tsv`.

## Source

- Source record: https://zenodo.org/record/3648066 (`doi:10.5281/zenodo.3648065`)
- License on the source record: CC-BY-4.0 (Creative Commons Attribution 4.0 International)
- Associated publications:
  - Zakeri Z, Mansfield N, Sunderland C, Omurtag A. *Scientific Reports* (2020), https://doi.org/10.1038/s41598-020-69553-3
  - Zakeri Z, Mansfield N, Sunderland C, Omurtag A. *Informatics in Medicine Unlocked* (2020), https://doi.org/10.1016/j.imu.2020.100457

## Contents

- Participants: 31 (`sub-01` through `sub-31`, in source order; `participants.tsv` includes `task_order`, `t1_completion_min`, `t2_completion_min`, and `t1r_completion_min`, documented in `participants.json`).
- Recordings: 31 continuous SNIRF recordings (`sub-*/nirs/`, 1 per participant, `task-laparoscopy`), totaling 23.583 h (1,740.00-3,880.00 s per recording).
- Device and sampling: Artinis OctaMon, 10.0 Hz (`RecordingType`: `continuous`).
- Channels and optodes: 16 channels per recording (`NIRSCWAMPLITUDE`, 8 sources `S1`-`S8`, 2 detectors `D1`-`D2` at nominal wavelengths 760.0 nm and 850.0 nm; `units` = `n/a`, `status` = `good`).
- Events: 31 `*_events.tsv` files marking baseline (`BL`), rest periods (`R1`-`R4`), laparoscopic task intervals (`T1`, `T2`, `T1R`), and `boundary` markers.

## Conversion

The fNIRS recordings inside the Zenodo archive (`Data.zip`) were converted to BIDS-NIRS SNIRF format (`sub-*/nirs/`) without filtering, resampling, or altering signal amplitudes. Task/rest markers were exported to `*_events.tsv`, and per-participant laparoscopic task order and completion times were exported to `participants.tsv` / `participants.json`.

## SNIRF container notes

- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.

## Known limitations

- Optode coordinates in `*_optodes.tsv` are `n/a` (`NIRSCoordinateSystem`: `Other`, `NIRSCoordinateUnits`: `n/a`) because the source fNIRS files do not store 3-D optode coordinates.
- Physical optical-intensity units are not specified in `*_channels.tsv` (`n/a`).
- Only the fNIRS modality is included in this deposit.

## Ethics

> The Ethical Committee of the College of Science and Technology at the Nottingham Trent University approved the study and all research was performed in accordance with relevant guidelines.

Source: Zakeri et al. (2020), *Scientific Reports*, https://doi.org/10.1038/s41598-020-69553-3.

## Citation and contact

Zakeri, Zohreh, Mansfield, Neil, Sunderland, Caroline, Omurtag, Ahmet. "Cross-validating models of continuous data from simulation and experiment by using linear regression and artificial neural networks". Zenodo, https://zenodo.org/record/3648066 (`doi:10.5281/zenodo.3648065`), and *Scientific Reports* (2020), https://doi.org/10.1038/s41598-020-69553-3.

## At a glance

- 31 participant(s); 31 SNIRF recording(s); 16 CW-amplitude channels (8 sources, 2 detectors; 760/850 nm); device (sidecar): Artinis OctaMon; sampling 10.0 Hz; 23.583 h total; task(s): laparoscopy (conversion is signal-identical; details in Conversion above).

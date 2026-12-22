[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001346-blue)](https://doi.org/10.82901/nemar.nm001346)

# A Wearable Motion Capture Dataset for Gait Analysis Using IMUs and Shank-Mounted Egocentric Cameras

BIDS Motion (`motion/*_motion.tsv`) conversion of the 8-sensor Delsys Trigno Avanti IMU recordings from `WMCG_dataset.h5` in Nguyen et al. (2026), *Scientific Data* (doi:10.1038/s41597-026-07657-7; Figshare+ doi:10.25452/figshare.plus.29328746.v2, CC-BY-4.0).

## Dataset Summary

- **Participants**: 10 healthy adult participants (`sub-P01`..`sub-P10`), 14 recordings each.
- **Recordings**: 140 gait trials (10 participants x 14 trials), totaling 5.4511 hours (`tracksys-DelsysIMU`).
  - Overground: 6 trials (`overgroundfast`, `overgroundnormal`, `overgroundobstacles`, `overgroundround`, `overgroundslow`, `overgroundvfast`).
  - Slope: 2 trials (`slope1`, `slope2`).
  - Stair: 2 trials (`stair1`, `stair2`).
  - Treadmill: 4 trials (`treadmillfast`, `treadmillnormal`, `treadmillslow`, `treadmillvfast`).
- **Channels**: 48 per recording, from 8 IMU sensors x 6 channels each (3-axis accelerometer in `g`, 3-axis gyroscope in `deg/s`). Sensors are placed at the sternum, sacrum, and left and right thigh, shank and foot.
- **Sampling rate**: 100 Hz (`SamplingFrequency` in every `*_motion.json`).
- **Recording type**: `continuous` (`RecordingType` in every `*_motion.json`).

Scope of this conversion: all 140 IMU trials from `WMCG_dataset.h5` are converted. The shank-mounted egocentric camera videos (`Participant 01.zip`..`Participant 10.zip`) are not included and remain upstream.

## Events

No `*_events.tsv` or `*_events.json` tables are included. Each recording is a continuous motion timeseries; the walking condition of each trial is encoded in the `task-` label of its filename (for example `task-slope1`), not in event markers.

## Directory layout

```
.
├── dataset_description.json
├── README.md
├── CHANGES
├── LICENSE
├── participants.tsv
├── participants.json
├── sub-P01/
│   └── motion/
│       ├── sub-P01_task-<task>_tracksys-DelsysIMU_run-01_motion.tsv
│       ├── sub-P01_task-<task>_tracksys-DelsysIMU_run-01_motion.json
│       └── sub-P01_task-<task>_tracksys-DelsysIMU_run-01_channels.tsv
├── ...
└── sub-P10/
    └── motion/
        └── (same three files per recording, 14 recordings)
```

- `<task>` is one of the 14 labels listed under Dataset Summary.
- `*_motion.tsv`: samples x 48 channels; `*_motion.json`: sidecar with sampling rate, task name and channel counts; `*_channels.tsv`: one row per channel (name, component, type, tracked point, units, sampling frequency, placement).
- `participants.tsv` / `participants.json`: one row per participant with age, sex, height, weight, leg length, total recording duration in hours and number of recordings (`n_runs`, 14 for every participant).
- Repository housekeeping files (`.bidsignore`, `.gitattributes`, `.gitignore`, `.nemar/`) are not part of the BIDS dataset.

## Ethics

The study was approved by the University of Central Florida’s Institutional Review Board (approved IRB number STUDY00002011), and informed written consent was obtained from each participant prior to the experiments. Participants consented both to participation in the study and to the sharing of their de-identified data for research purposes.

## License

The dataset is released under the Creative Commons Attribution 4.0 International License (CC-BY-4.0). The full legal code is in `LICENSE`.

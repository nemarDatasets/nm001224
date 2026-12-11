[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001224-blue)](https://doi.org/10.82901/nemar.nm001224)

# EEG_Auditory_Oddball_Raw_Data

## What this dataset is

Raw scalp EEG (BioSemi ActiveTwo, 64 scalp channels plus external electrodes, 1024 Hz, BDF) from 21 healthy adults performing an audio-spatial attention task: white noise was played to both ears and an oddball sequence of pure tones (standard 85%, deviant 15%) to one ear, while participants attended one ear and reported single or double gaps in the white noise on that side, ignoring the tones (`task-audiospatialattention`). One continuous recording per participant. This deposit is the raw replication dataset from Harris et al. (2018, Figshare 10.6084/m9.figshare.5769141.v1), not the original paradigm's cohort (Garrido et al., 2017, doi:10.1093/cercor/bhx087) or the separately archived preprocessed release. The recordings are raw: no filtering, re-referencing, resampling or epoching was applied.

## Source

- Source title: EEG_Auditory_Oddball_Raw_Data
- Source record: Harris, Clare D; Randeniya, Roshini; Rowe, Elise; Garrido, Marta I (2018). Figshare, version 1, https://doi.org/10.6084/m9.figshare.5769141.v1 (published 2018-01-27; the record's only version).
- Licence of the source record: Creative Commons Attribution 4.0 International, as registered in the DataCite metadata of the version DOI (the Figshare API returns no licence field for this record). This dataset is distributed under the same licence (`CC-BY-4.0`).
- Publication: Harris, C. D., Rowe, E. G., Randeniya, R., & Garrido, M. I. (2018). Bayesian Model Selection Maps for Group Studies Using M/EEG Data. Frontiers in Neuroscience, 12, 598. https://doi.org/10.3389/fnins.2018.00598 . The record's description names it as the associated methods paper, and the article's Results and reference list cite the raw dataset "EEG_Auditory_Oddball_Raw_Data" on Figshare.
- The record also points to Garrido, Rowe, Halasz & Mattingley (2017), Cerebral Cortex (https://doi.org/10.1093/cercor/bhx087), for a description of the oddball paradigm.

## What was converted and what was left out

- Converted: all 21 files of the source record (`sub-01_EEG.bdf` to `sub-21_EEG.bdf`), one BIDS recording per participant. The record holds no other files.
- The BDF signal data were not modified. The BDF header's start date and the patient and recording identification fields were anonymised.
- The record points to analysis scripts on GitHub (https://github.com/ClareDiane/BMS4EEG); they are not part of the record or of this dataset.

## Participants and recordings

- Participants: 21. The publication states that twenty-one healthy adults took part; the record holds one recording for each, labelled `sub-01` to `sub-21` as in the source file names. `participants.tsv` lists the labels only.
- Recordings: 21 continuous recordings, 11.99 h in total, measured from the file headers (29 to 45 minutes each).
- Task label `audiospatialattention`: the publication's name for the task ("audio-spatial attention task"; "audio-spatial oddball attention task" in its abstract). The publication describes eight blocks of 190 s, each with 30 gap targets, attended-ear instructions and standard/deviant tones at 500 or 550 Hz.
- Events: no `events.tsv` files were written. The publication states that targets, standards and deviants were recorded with unique trigger codes; they are in the BDF `Status` channel. The record does not list the code values.

## Channels

Each recording has 73 channels at 1024 Hz:
- 64 scalp electrodes (10-10 system), as described in the publication.
- `LH`, `RH`, `LV`, `UV`: the eye electrodes (lateral to the left and right outer canthi, below and above the left eye) that the publication describes for horizontal and vertical EOG; typed `EOG`.
- `Nz`, `SNz`, `M1`, `M2`: four further external electrodes under these names, typed `EEG`; the publication does not describe them.
- `Status`: trigger channel (`TRIG`).

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed by NEMAR from the converted recordings. It is not part of the source record.

## Ethics

`EthicsApprovals` quotes the publication (Methods, Participants): "This study was approved by the University of Queensland Human Research Ethics Committee."

## Citation

Please cite the source record (Harris, Randeniya, Rowe & Garrido, 2018, "EEG_Auditory_Oddball_Raw_Data", Figshare, https://doi.org/10.6084/m9.figshare.5769141.v1) and the publication (Harris et al., 2018, https://doi.org/10.3389/fnins.2018.00598).

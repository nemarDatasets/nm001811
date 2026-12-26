[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001811-blue)](https://doi.org/10.82901/nemar.nm001811)

# Investigating Cognitive Demands in Software Testing Activities: An EEG-Based Experimental Study

Raw BrainVision EEG recordings from 8 professional software testers, 5 sessions each, collected to study the cognitive demands of software testing activities.

## Counts

- **Participants:** 8 (`sub-001` to `sub-008`)
- **Sessions per participant:** 5 (`ses-IBOE`, `ses-BL01`, `ses-BL02`, `ses-BL03`, `ses-BL04`)
- **Sessions in total:** 40
- **EEG recordings:** 40 BrainVision recordings (`.vhdr`, `.vmrk`, `.eeg`), 4.5286 h in total
- **Channels:** 68 EEG channels in every recording. 34 recordings have no trigger channel (68 channels in total). 6 recordings also have a `Status` trigger channel (69 channels in total).
- **Sampling rate:** 1000 Hz

## Task conditions

| Session | BIDS task | Condition |
|---|---|---|
| `ses-IBOE` | `task-baseline` | Resting-state EEG, eyes open (baseline used to normalise activity) |
| `ses-BL01` | `task-bl01` | Test automation code comprehension |
| `ses-BL02` | `task-bl02` | Syntax error identification |
| `ses-BL03` | `task-bl03` | Logic error identification |
| `ses-BL04` | `task-bl04` | Test case design |

Each participant completed all five sessions. The mapping of session code to condition follows the source record (https://doi.org/10.5281/zenodo.22583908).

## Source and ethics

- **Source dataset:** https://doi.org/10.5281/zenodo.22583908 (version 1), licensed CC-BY-4.0.
- **Paper:** Silva Farias et al., SAST 2026, https://sol.sbc.org.br/index.php/sast/article/view/45860 (DOI 10.5753/sast.2026.31048).
- **Ethics:** Approved by the Research Ethics Committee of the School of Nursing at the Federal University of Bahia (UFBA), Salvador, Bahia, Brazil (May 2024; Approval No. 78645624.2.0000.5531), as reported in Silva Farias et al. (SAST 2026, DOI 10.5753/sast.2026.31048).

## Directory layout

```
.
├── README.md
├── CHANGES
├── LICENSE
├── dataset_description.json
├── participants.tsv
├── participants.json
├── sub-001/ ... sub-008/
│   └── ses-IBOE/ ses-BL01/ ses-BL02/ ses-BL03/ ses-BL04/
│       ├── sub-00X_ses-YYY_scans.tsv
│       └── eeg/
│           ├── sub-00X_ses-YYY_task-<task>_channels.tsv
│           ├── sub-00X_ses-YYY_task-<task>_eeg.eeg
│           ├── sub-00X_ses-YYY_task-<task>_eeg.json
│           ├── sub-00X_ses-YYY_task-<task>_eeg.vhdr
│           ├── sub-00X_ses-YYY_task-<task>_eeg.vmrk
│           └── sub-00X_ses-YYY_task-<task>_events.tsv   (present for some recordings)
└── derivatives/
    └── neuralreport/   (QC and feasibility report, see its README)
```

`_events.json` and `_events.tsv` sidecars accompany the recordings where an event file was deposited. The `_scans.tsv` files list each recording with `acq_time` set to `n/a`.

[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001474-blue)](https://doi.org/10.82901/nemar.nm001474)

# Intra-prefrontal cortex development in the first half year after birth

BIDS-NIRS (SNIRF) derivative release of the public Mendeley Data infant fNIRS dataset (DOI: https://doi.org/10.17632/ts9bgxht4z.1, version 1), associated with preprint https://doi.org/10.64898/2026.03.25.26349326.

## Dataset Type (`derivative`)

`DatasetType` is set to `derivative` because the upstream Mendeley Data MATLAB files store author-preprocessed oxygenated hemoglobin (`nirsdata.oxyData`, HbO) and deoxygenated hemoglobin (`nirsdata.dxyData`, HbR) concentration changes rather than raw optical light intensities. Per the upstream NIRS-KIT `preprocessSet` metadata, signals were cropped, detrended, motion-corrected, and band-pass filtered (`0.01-0.08 Hz`) prior to release; this conversion preserves the released values verbatim without additional filtering or resampling.

## Source & Attribution

- **Repository**: Mendeley Data (`10.17632/ts9bgxht4z.1`, version 1, 2025)
- **URL**: https://data.mendeley.com/datasets/ts9bgxht4z/1
- **Creator**: 李, 康慧
- **Associated Preprint**: https://doi.org/10.64898/2026.03.25.26349326
- **License**: CC-BY-4.0 (see `LICENSE` and `dataset_description.json`)
- **Ethics**: Ethics Committee of the Xi'an People's Hospital (Xi'an Fourth Hospital), approval number `KJLL-Z-K-2024047` (recorded in `EthicsApprovals`).

## Dataset Summary (Verified from BIDS Files)

- **Participants**: 48 (`sub-02`..`sub-50`, matching the 48 converted MATLAB files in the Mendeley Data archive; internal subject codes of `SUB41`–`SUB50` are 3–12 and labels follow the source filenames because the release does not state whether they represent new infants or repeat visits)
- **Sessions**: None (single-session layout)
- **Recordings**: 48 SNIRF files (`.snirf`, total duration 3.223 h), all labeled `task-unknown`
- **Modality / Device**: fNIRS, Hitachi `HITACHI4000/7000 HB`, 3x5 prefrontal probe (8 sources, 7 detectors, 22 source-detector pairs, 3 cm spacing; wavelengths 695 nm and 830 nm per sibling lab recordings)
- **Sampling Rate**: 10.0 Hz across all 48 recordings
- **Channels per Recording**: 44 NIRS channels (`NIRSChannelCount = 44`: 22 `NIRSCWHBO` + 22 `NIRSCWHBR`) plus 22 total-hemoglobin (`hbt`, `S*_D* hbt`) auxiliary channels typed `MISC` = **66 total rows per recording in `*_channels.tsv`** (3,168 channel entries across all 48 runs: 1,056 `NIRSCWHBO`, 1,056 `NIRSCWHBR`, 1,056 `MISC`)
- **Events**: 304 events across runs (`*_events.tsv`); 15 recordings (~300 s each) contain no event markers (resting-type runs), while the remaining runs contain numeric onset codes 1–7 from NIRS-KIT `vector_onset` whose condition labels are not documented in the upstream release.
- **Optode Positions**: Not stored inside the source MATLAB structs; `optodes.tsv` lists optodes with `n/a` coordinates and SNIRF probe positions are stored as `NaN`.
- **Omitted Source Files**: Three `.txt` MATLAB analysis snippets (Fourier transform, NMF, Shannon entropy) and the raw `.mat` source containers are not redistributed here; the exact upstream Mendeley Data DOI is cited in `SourceDatasets`.

## Cross-Dataset Overlap Note

Fourteen recordings (`sub-03`, `sub-07`, `sub-08`, `sub-11`, `sub-12`, `sub-13`, `sub-16`, `sub-17`, `sub-18`, `sub-25`, `sub-28`, `sub-29`, `sub-30`, `sub-39`) contain values identical to the 0.01–0.08 Hz band-pass files in sibling Mendeley Data release `c3sdcp2m5b` from the same depositor; users should not pool both releases as independent infants.

## File Organization

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, `README.md`
- `sub-*/nirs/`: 48 subject directories, each containing one BIDS-NIRS recording (`sub-*_task-unknown_nirs.snirf`) and associated JSON/TSV sidecars (`_nirs.json`, `_channels.tsv`, `_optodes.tsv`, `_coordsystem.json`, and `_events.tsv` where events are present)
- `derivatives/neuralreport/`: NeuralReport QC outputs shipped with this release

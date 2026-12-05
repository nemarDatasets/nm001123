[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001123-blue)](https://doi.org/10.82901/nemar.nm001123)

# Haaglanden Medisch Centrum sleep staging database

## What this dataset is

BIDS (raw) EEG dataset: Haaglanden Medisch Centrum sleep staging database. This deposit contains 151 participant(s); 151 EEG recording(s); task(s): sleep. Source record: https://doi.org/10.13026/t79q-fr32.
151 whole-night polysomnographic recordings (1144.2 h in total) collected in 2018 at the sleep center of the Haaglanden Medisch Centrum
(The Hague, The Netherlands) from a heterogeneous population referred for PSG examination, with sleep-stage scoring (AASM 2.4) by sleep technicians.


## Citation and contact

Diego Alvarez-Estevez, Roselyne Rijsman. "Haaglanden Medisch Centrum sleep staging database". https://doi.org/10.13026/t79q-fr32. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream release: Alvarez-Estevez D., Rijsman R., "Haaglanden Medisch Centrum sleep staging database", PhysioNet version 1.1,
https://doi.org/10.13026/t79q-fr32 (CC-BY-4.0). Associated publication: https://doi.org/10.1371/journal.pone.0256111

## What was converted
- One subject per upstream recording identifier (SN001 to SN151 as released in version 1.1, which removed SN014, SN064 and SN135). The `SNXXX.edf` files are copied
  unmodified (256 Hz; four EEG, two EOG, one chin EMG and one ECG channel; no filtering or resampling by us); only the EDF header date, patient and recording
  fields were anonymised. Recording periods are clipped upstream to the interval between 'lights off' and 'lights on'.
- `SNXXX_sleepscoring.txt` (hypnogram with 30 s stage epochs and lights off/on markers) becomes `events.tsv` (onset, duration, trial_type, linked_channel).

## What was left out
`SNXXX_sleepscoring.edf` (EDF+ copy of the same hypnogram), `Subjects_info_aggregated.txt`, `HMCdatabase_quickcheck.xml`, `LICENSE.txt`, `RECORDS` and `SHA256SUMS.txt`.
No per-subject age or sex is published upstream (only aggregated statistics), so `participants.tsv` carries only identifiers.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 256.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Ethics approval for reuse of this dataset was granted by the Zuid-West Holland institutional review board (METC-19-065).

## At a glance

- 151 participant(s); 151 EEG recording(s); task(s): sleep; device (sidecar): n/a SOMNOscreen PSG, PSG+ or EEG 10-20 (SOMNOmedics); sampling 256.0 Hz (conversion is signal-identical; details in Conversion above).

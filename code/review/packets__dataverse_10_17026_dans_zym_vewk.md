# Review packet: dataverse_10_17026_dans_zym_vewk

- cid: dataverse:10.17026/dans-zym-vewk | family: table | census format: generic:csv | device: unknown | licence: CC0-1.0 | census hours unknown | census participants 43
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/dataverse_10_17026_dans_zym_vewk/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/8c75b92dc1/scripts/fnirs_bids (commit 8c75b92dc1)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/8c75b92dc1/scripts/fnirs_bids/configs/dataverse_10_17026_dans_zym_vewk.json

## Gate report
```json
{
 "id": "dataverse_10_17026_dans_zym_vewk",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1206,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 817,
   "warning:JSON_KEY_RECOMMENDED": 388,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 43,
  "ok": 43,
  "data_exact": 43,
  "n_times_ok": 43,
  "time_equal": 43,
  "mne_ok": 0
 },
 "events": {
  "expected": 86,
  "tsv": 86,
  "src_stim_rows": 86,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 264,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 264,
 "bytes": 173314533,
 "subjects": 43,
 "hours": 5.256,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 86, 'duplicates_by_fingerprint': 0}; selected 43; ok 43; fail 0; subjects 43 (census measured 43); hours 5.256; subject rules {'regex': 43}
- errors: 0
- first and last recordings (of 43):
  - {"bids": "sub-01/nirs/sub-01_task-rest_nirs.snirf", "n_times_src": 4400, "n_times_out": 4400, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 2, "events_tsv": 2, "events_from": "reader_stim", "fs": 10.0, "duration_s": 440.0, "pos_dim": 0, "mne_ok": false, "notes": ["one recording released as 2 files (oxy, deoxy); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README Introduction.pdf (text copy lane 7 tables inspect/papers_T2/zym_intro.txt): \"A continuous wave, multichannel NIRS system (ETG-4000 Optical Topography System; Hitachi Medical Co., Japan) with a temporal resolution of 10 Hz\"; same sentence in Goldbeck et al. 2019 Front Hum Neurosci doi 10.3389/fnhum.2018.00540 (PMC6339902); cross-check 4,400 rows / 10 Hz = 440 s vs README '7mi
  - {"bids": "sub-02/nirs/sub-02_task-rest_nirs.snirf", "n_times_src": 4400, "n_times_out": 4400, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 2, "events_tsv": 2, "events_from": "reader_stim", "fs": 10.0, "duration_s": 440.0, "pos_dim": 0, "mne_ok": false, "notes": ["one recording released as 2 files (oxy, deoxy); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README Introduction.pdf (text copy lane 7 tables inspect/papers_T2/zym_intro.txt): \"A continuous wave, multichannel NIRS system (ETG-4000 Optical Topography System; Hitachi Medical Co., Japan) with a temporal resolution of 10 Hz\"; same sentence in Goldbeck et al. 2019 Front Hum Neurosci doi 10.3389/fnhum.2018.00540 (PMC6339902); cross-check 4,400 rows / 10 Hz = 440 s vs README '7mi
  - {"bids": "sub-03/nirs/sub-03_task-rest_nirs.snirf", "n_times_src": 4400, "n_times_out": 4400, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 2, "events_tsv": 2, "events_from": "reader_stim", "fs": 10.0, "duration_s": 440.0, "pos_dim": 0, "mne_ok": false, "notes": ["one recording released as 2 files (oxy, deoxy); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README Introduction.pdf (text copy lane 7 tables inspect/papers_T2/zym_intro.txt): \"A continuous wave, multichannel NIRS system (ETG-4000 Optical Topography System; Hitachi Medical Co., Japan) with a temporal resolution of 10 Hz\"; same sentence in Goldbeck et al. 2019 Front Hum Neurosci doi 10.3389/fnhum.2018.00540 (PMC6339902); cross-check 4,400 rows / 10 Hz = 440 s vs README '7mi
  - {"bids": "sub-42/nirs/sub-42_task-rest_nirs.snirf", "n_times_src": 4400, "n_times_out": 4400, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 2, "events_tsv": 2, "events_from": "reader_stim", "fs": 10.0, "duration_s": 440.0, "pos_dim": 0, "mne_ok": false, "notes": ["one recording released as 2 files (oxy, deoxy); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README Introduction.pdf (text copy lane 7 tables inspect/papers_T2/zym_intro.txt): \"A continuous wave, multichannel NIRS system (ETG-4000 Optical Topography System; Hitachi Medical Co., Japan) with a temporal resolution of 10 Hz\"; same sentence in Goldbeck et al. 2019 Front Hum Neurosci doi 10.3389/fnhum.2018.00540 (PMC6339902); cross-check 4,400 rows / 10 Hz = 440 s vs README '7mi
  - {"bids": "sub-43/nirs/sub-43_task-rest_nirs.snirf", "n_times_src": 4400, "n_times_out": 4400, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 2, "events_tsv": 2, "events_from": "reader_stim", "fs": 10.0, "duration_s": 440.0, "pos_dim": 0, "mne_ok": false, "notes": ["one recording released as 2 files (oxy, deoxy); channels merged, time from the first file", "signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (release README Introduction.pdf (text copy lane 7 tables inspect/papers_T2/zym_intro.txt): \"A continuous wave, multichannel NIRS system (ETG-4000 Optical Topography System; Hitachi Medical Co., Japan) with a temporal resolution of 10 Hz\"; same sentence in Goldbeck et al. 2019 Front Hum Neurosci doi 10.3389/fnhum.2018.00540 (PMC6339902); cross-check 4,400 rows / 10 Hz = 440 s vs README '7mi
- aggregates over recordings: {'data_exact': 43, 'time_equal': 43, 'mne_ok': 0, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 43, 'events_from_reader_stim': 43}

## Tree (top level + first subject; tree total 264 files)
- .bidsignore
- .git
- .gitignore
- .nemar
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16

## dataset_description.json
```
{
  "Name": "The positive brain. Behavioral and fNIRS data (resting state cortical FC)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC0-1.0",
  "Authors": [
    "F. Goldbeck"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17026/dans-zym-vewk",
    "https://doi.org/10.3389/fnhum.2018.00540"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "8c75b92dc1",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17026/dans-zym-vewk",
      "URL": "https://doi.org/10.17026/DANS-ZYM-VEWK"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.3389/fnhum.2018.00540)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-04
sub-05
sub-06
sub-07
sub-08
sub-09
sub-10
sub-11
sub-12
sub-13
sub-14
sub-15
sub-16
sub-17
sub-18
sub-19
sub-20
sub-21
sub-22
sub-23
sub-24
sub-25
sub-26
sub-27
sub-28
sub-29
sub-30
sub-31
sub-32
sub-33
sub-34
sub-35
sub-36
sub-37
sub-38
sub-39
sub-40
sub-41
sub-42
sub-43

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# The positive brain. Behavioral and fNIRS data (resting state cortical FC)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Resting state functional connectivy (FC) of posterior cortical brain areas was assessed using functional near-infrared spectroscopy (fNIRS) in 43 participants. The participants were grouped according to their level of flourishing (high vs. normal) and subjective vitality (high vs.

## Source

- Repository: dataverse (dataverse:10.17026/dans-zym-vewk)
- Dataset DOI: https://doi.org/10.17026/dans-zym-vewk
- URL: https://doi.org/10.17026/DANS-ZYM-VEWK
- Creators (repository metadata): F. Goldbeck
- Publication year: 2018
- Licence stated by the source: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/)
- Associated paper: doi:10.3389/fnhum.2018.00540 (The Positive Brain – Resting State Functional Connectivity in Highly Vital and Flourishing Individuals) [paper link (confirmed, reverse;title)]

## Contents of this copy

- Recordings converted: 43 of 43 selected (table files in the release); subjects: 43; total duration: 5.256 h.
- fNIRS recording files found by the census, by format: {'table': 86}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 9, 'xml': 4, 'm': 2, 'sav': 1, 'pdf': 1, 'asv': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): rest.
- Signal type (census): Hb concentration (table names/headers).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 2236, 'NIRSCWHBR': 2236}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 43 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Using an online questionnaire, 62 individuals were prescreened with regard to the exclusion criteria and their level of Fl and SV."

## Conversion

- signal tables were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR; BIDS types NIRSCWHBO/NIRSCWHBR); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Hitachi ETG-4000 HBA export without the header block: tab-separated, header 'Probe1(Oxy)|Probe1(Deoxy)' (sample counter), CH1..CH52, Mark; HbO and HbR of one 7-min resting-state run in two files RS_VP<nn>_Probe_<Oxy|Deoxy>.csv (README: "fNIRS_rawdata: oxy & deoxy timecourses of 7-min resting state for all 43 partcipants"; "The system consisted of 52 channels").
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 0 of 43 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: one recording released as 2 files (oxy, deoxy); channels merged, time from the first file; signal table without a probe layout: source/detector indices are the table channel numbers; time = sample index / 10 Hz (release README Introduction.pdf (text copy lane 7 tables inspect/papers_T2/zym_intro.txt): "A continuous wave, multichannel NIRS system (ETG-4000 Optical Topography System; Hitachi Medical Co., Japan) with a temporal resolution of 10 Hz"; same sentence in Goldbeck et al. 2019 Front Hum Neurosci doi 10.3389/fnhum.2018.00540 (PMC6339902); cross-check 4,400 rows / 10 Hz = 440 s vs README '7min resting state measurement').

## Known issues

- 43 of 43 converted files do not open with mne.io.read_raw_snirf (MNE-Python): the SNIRF files carry no probe wavelengths and mne.io.read_raw_snirf needs at least two (the BIDS validator accepts them).
- The release does not state the unit of the HbO/HbR values: channels.tsv gives units n/a and the values are stored as released (their magnitudes alone do not identify the unit).

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 86 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.

## Known gaps

- 52-channel list CH1..CH52 (Hitachi 3x11 probe): source/detector indices are the channel numbers; channel coordinates (script_matlab/KoordsRecoded.txt) and the channel mapping (Nodlabels.txt) not converted.
- signal unit not stated in the files -> n/a; probe wavelengths not stated in the release.
- Mark column codes (non-zero samples) kept as trial_type codes; meaning not stated in the release (taken from the Oxy file).
- participant data VPdata.sav not converted.


```
## sample sub-01/nirs/sub-01_task-rest_nirs.json
```
{
  "TaskName": "rest",
  "SamplingFrequency": 10.0,
  "NIRSChannelCount": 104,
  "NIRSSourceOptodeCount": 52,
  "NIRSDetectorOptodeCount": 52,
  "RecordingDuration": 440.0,
  "RecordingType": "continuous",
  "Manufacturer": "Hitachi",
  "ManufacturersModelName": "ETG-4000"
}

```
## sample sub-01/nirs/sub-01_task-rest_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	n/a	good
S1_D1 hbr	NIRSCWHBR	S1	D1	n/a	n/a	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	n/a	good
S2_D2 hbr	NIRSCWHBR	S2	D2	n/a	n/a	good
S3_D3 hbo	NIRSCWHBO	S3	D3	n/a	n/a	good
S3_D3 hbr	NIRSCWHBR	S3	D3	n/a	n/a	good
S4_D4 hbo	NIRSCWHBO	S4	D4	n/a	n/a	good
S4_D4 hbr	NIRSCWHBR	S4	D4	n/a	n/a	good
S5_D5 hbo	NIRSCWHBO	S5	D5	n/a	n/a	good
S5_D5 hbr	NIRSCWHBR	S5	D5	n/a	n/a	good
S6_D6 hbo	NIRSCWHBO	S6	D6	n/a	n/a	good
S6_D6 hbr	NIRSCWHBR	S6	D6	n/a	n/a	good
S7_D7 hbo	NIRSCWHBO	S7	D7	n/a	n/a	good
S7_D7 hbr	NIRSCWHBR	S7	D7	n/a	n/a	good
S8_D8 hbo	NIRSCWHBO	S8	D8	n/a	n/a	good
S8_D8 hbr	NIRSCWHBR	S8	D8	n/a	n/a	good
S9_D9 hbo	NIRSCWHBO	S9	D9	n/a	n/a	good
S9_D9 hbr	NIRSCWHBR	S9	D9	n/a	n/a	good
S10_D10 hbo	NIRSCWHBO	S10	D10	n/a	n/a	good
S10_D10 hbr	NIRSCWHBR	S10	D10	n/a	n/a	good
S11_D11 hbo	NIRSCWHBO	S11	D11	n/a	n/a	good
S11_D11 hbr	NIRSCWHBR	S11	D11	n/a	n/a	good
S12_D12 hbo	NIRSCWHBO	S12	D12	n/a	n/a	good
S12_D12 hbr	NIRSCWHBR	S12	D12	n/a	n/a	good
S13_D13 hbo	NIRSCWHBO	S13	D13	n/a	n/a	good
S13_D13 hbr	NIRSCWHBR	S13	D13	n/a	n/a	good
S14_D14 hbo	NIRSCWHBO	S14	D14	n/a	n/a	good
S14_D14 hbr	NIRSCWHBR	S14	D14	n/a	n/a	good
S15_D15 hbo	NIRSCWHBO	S15	D15	n/a	n/a	good
S15_D15 hbr	NIRSCWHBR	S15	D15	n/a	n/a	good
S16_D16 hbo	NIRSCWHBO	S16	D16	n/a	n/a	good
S16_D16 hbr	NIRSCWHBR	S16	D16	n/a	n/a	good
S17_D17 hbo	NIRSCWHBO	S17	D17	n/a	n/a	good
S17_D17 hbr	NIRSCWHBR	S17	D17	n/a	n/a	good
S18_D18 hbo	NIRSCWHBO	S18	D18	n/a	n/a	good
S18_D18 h
```
## sample sub-01/nirs/sub-01_task-rest_events.tsv
```
onset	duration	trial_type	value
10.0	n/a	1	1.0
430.0	n/a	1	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
S13	source	n/a	n/a	n/a	n/a	n/a	n/a
S14	source	n/a	n/a	n/a	n/a	n/a	n/a
S15	source	n/a	n/a	n/a	n/a	n/a	n/a
S16	source	n/a	n/a	n/a	n/a	n/a	n/a
S17	source	n/a	n/a	n/a	n/a	n/a	n/a
S18	source	n/a	n/a	n/a	n/a	n/a	n/a
S19	source	n/a	n/a	n/a	n/a	n/a	n/a
S20	source	n/a	n/a	n/a	n/a	n/a	n/a
S21	source	n/a	n/a	n/a	n/a	n/a	n/a
S22	source	n/a	n/a	n/a	n/a	n/a	n/a
S23	source	n/a	n/a	n/a	n/a	n/a	n/a
S24	source	n/a	n/a	n/a	n/a	n/a	n/a
S25	source	n/a	n/a	n/a	n/a	n/a	n/a
S26	source	n/a	n/a	n/a	n/a	n/a	n/a
S27	source	n/a	n/a	n/a	n/a	n/a	n/a
S28	source	n/a	n/a	n/a	n/a	n/a	n/a
S29	source	n/a	n/a	n/a	n/a	n/a	n/a
S30	source	n/a	n/a	n/a	n/a	n/a	n/a
S31	source	n/a	n/a	n/a	n/a	n/a	n/a
S32	source	n/a	n/a	n/a	n/a	n/a	n/a
S33	source	n/a	n/a	n/a	n/a	n/a	n/a
S34	source	n/a	n/a	n/a	n/a	n/a	n/a
S35	source	n/a	n/a	n/a	n/a	n/a	n/a
S36	source	n/a	n/a	n/a	n/a	n/a	n/a
S37	source	n/a	n/a	n/a	n/a	n/a	n/a
S38	source	n/a	n/a	n/a	n/a	n/a	n/a
S39	source	n/a	n/a	n/a	n/a	n/a	n/a
S40	source	n/a	n/a	n/a	n/a	n/a	n/a
S41	source	n/a	n/a	n/a	n/a	n/a	n/a
S42	source	n/a	n/a	n/a	n/
```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```

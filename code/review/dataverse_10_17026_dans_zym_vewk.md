VERDICT: PASS

# QA review: dataverse_10_17026_dans_zym_vewk (lane 9, 5 Nov ~11:10Z)

## Summary
Hitachi ETG-4000 HbO/HbR export (43 subjects, 1 resting-state run each, 52 ch, 10 Hz) converted by the table/group reader: each RS_VP<nn>_Probe_Oxy.csv + _Deoxy.csv pair becomes one SNIRF. Data, time, events and subject grouping check out against the source. The MNE load-check failure ("0 wavelengths") is a real gap in the release: no probe wavelength is stated anywhere I could read (NOT_STATED, below). The converter cannot fix it and must not guess it. I found no P0/P1 problems. The follow-ups are metadata only: one device field that is dropped in code, and the README count of "other files".

## Load-check reason: (b) real gap in the release
- loadcheck/<ID>.json: 43/43 `RuntimeError: The data contains 0 wavelengths`. MNE 1.13 `mne/io/snirf/_snirf.py:190-198` needs at least 2 entries in `probe/wavelengths` for every SNIRF, including processed HbO/HbR (dataType 99999). Our files hold `probe/wavelengths` = [], dataType 99999 with labels HbO/HbR, and wavelengthIndex 0. That is correct for Hb data when no wavelength is stated.
- **NOT_STATED: probe wavelengths (nm).** Where I looked: the release README `Introduction.pdf` (text copy l7/tables/inspect/papers_T2/zym_intro.txt, the full Methods section: device, 10 Hz and 52 channels only); paper PMC6339902.xml (Goldbeck et al. 2019, full text: "We used a continuous wave, multichannel NIRS system (ETG-4000 ...) with a temporal resolution of 10 Hz. The distance between channels was 3 cm.", with no nm value); the release script `script_matlab/FlourVit_fNIRSanalysis.m` (sample_rate 10 only); and the CSV headers (`Probe1(Oxy)`, CH1..CH52, Mark). The README already says "probe wavelengths not stated in the release", which is truthful. Using a device data sheet is an open decision for Bruno and is not proposed here.
- **NOT_STATED: Hb unit.** No unit in the files, README or paper, so channels.tsv `units` = n/a is correct.

## Findings
P2-1 Device metadata is dropped in the group branch (NEEDS_CODE). The config `sidecar_meta` sets {"ManufacturerName":"Hitachi","Model":"ETG-4000"}. That key is applied only in the single-file table branch (`convert.py:1020-1021`). The `r.get('files')` / `cfg['group']` branch (`convert.py:964-981`) never applies it. As a result `sub-*_nirs.json` has no Manufacturer/ManufacturersModelName, and SNIRF metaDataTags has no ManufacturerName/Model. Checked: sub-01 SNIRF tags = FrequencyUnit, LengthUnit, MeasurementDate, MeasurementTime, SubjectID, TimeUnit; no "Manufacturer" in any sub-01 sidecar. Source: Introduction.pdf "ETG-4000 Optical Topography System; Hitachi Medical Co., Japan". Fix: apply `cfg['sidecar_meta']` to `src.meta` before `write_snirf` in the group branch as well. Interim config fix: `sidecar_extra` {"Manufacturer":"Hitachi Medical Co.","ManufacturersModelName":"ETG-4000"}.

P2-2 The README "Other files in the release, not converted: {'csv': 86, ...}" is wrong. The 86 csv files ARE the converted recordings. `dataset_text.py:279-286 release_other_files` subtracts only `EXT_FMT[fmt]`, and for fmt 'table' that does not include csv/mat. NEEDS_CODE: subtract the converted source files (or their extensions) from the census extension counts. The true not-converted list is mat 9, xml 4 (easy-migration.zip metadata), m 2, sav 1, pdf 1, asv 1.

P3-3 The README "Original description (shortened)" stops mid-sentence ("... subjective vitality (high vs."). The census description itself is cut there (DataCite field). Mark the cut with " [...]" when the text does not end on a full stop.

P3-4 Paper facts could be added and labelled as paper values: "The distance between channels was 3 cm" (PMC6339902). Channel positions exist only as release files (`script_matlab/KoordsRecoded.txt`, "located using a neuro-navigation system on a volunteer's head") and are correctly not used as optode positions. The README known gaps already say so.

P3-5 VPdata.sav (demographics + behaviour, per README "All demographic and behavioral data was assembled in the VPdata.sav file") is not converted, so participants.tsv holds only participant_id. This is listed in known gaps. Optional follow-up: map group membership (high/normal Fl/SV), age and sex if the .sav codes match RS_VP<nn>.

## Checks performed
- Config regexes vs release listing (`fnirs500-20261103/data/dataverse/10.17026_dans-zym-vewk/fNIRS_rawdata`, 86 files = 43 Oxy + 43 Deoxy): 43 groups, subject_regex `RS_VP(\d+)_` gives 01..43 = census 43. subject_map is plain codes.
- Source VP01: Oxy and Deoxy both 4401 lines (header + 4400), 54 columns. Oxy CH1 row 1 = -0.0568 = SNIRF data[0,0]; CH2 -0.0434 = data[0,2] (HbO/HbR interleaved, labels in measurementList match). The first column (sample counter) is not taken as data.
- Mark: non-zero at counter 101 and 4301 (same in the Oxy and Deoxy files). events.tsv onsets 10.0 / 430.0 s = (counter-1)/10 Hz. Correct, 2 per run, 86 total = gate.
- fs 10 Hz: README PDF + paper + release script (`sample_rate',10`). time[0..2] = 0, 0.1, 0.2. 4400 samples = 440 s, consistent with "7min resting state".
- Gate: validator 0 errors; round trip 43/43 data_exact against an independent re-read of the source tables. Events counted from the source Mark column.
- Privacy: MeasurementDate/Time 'unknown'; SubjectID = BIDS label; stim name '1'; dataset_description/README hold only the public creator name. The release script has a personal network path, but scripts are not copied.
- Metadata: License CC0-1.0 matches the census. Authors = the single DataCite creator (TOO_FEW_AUTHORS warning is expected). DOIs of the dataset and paper are correct. optodes n/a, coordsystem "Other" with an honest description.

## Not covered
- Did not read all 43 SNIRFs by hand (relied on the gate round trip). Did not open VPdata.sav or the .mat connectivity files.

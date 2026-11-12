# fnirs-montage derivative of nm000819 (tier T7p: positions stated in the dataset's papers)

The recordings of this dataset carry no optode positions. This derivative (geomd0_v35, base commit `c222e8427a2257078906f3603a225a1ff3ee18f3`, refs/remotes/origin/main of the paper-lane clone) records what the dataset's papers state about its montage, read in the paper round of 11-12 Nov 2026 (evidence file `nm000819.json`, miner C, schema paper_montage_evidence_v1). Raw files are not modified.

## What is written

- `paper_evidence.tsv`: every evidence row of the paper round (DOI, section/table/figure, verbatim quote of at most 300 characters or the figure reading), with the deposit file and line when the quote is in the deposit's `sourcedata/paper/` text, and what each row is used for.
- `paper_placements.tsv` (T7p schema): one row per stated position: optode labels (kind label, role source/detector, `assigned_to` the deposit optode), channel coordinates (kind coordinate, role channel, values as printed) and probe anchors (role probe-region: where the probe sits, not an optode position).
- `paper_channels.tsv`: 52 paper channels with their deposit source/detector and label; their positions are rows of `paper_placements.tsv` (column `placement_row`): kind coordinate (coordinates as printed) or kind label (the channel at the template position of the single 10-05 label the paper gives it). These are positions of **channels**, not optodes, copied as printed ({'n/a': 52}), registered as the paper states: "n/a" (52). They are not converted, not projected onto the scalp and not used to place optodes.
- 3 anchor rows (`role` probe-region): approximate; no optode is placed from them because the recordings carry no layout.

## Numbering

- Tie between the paper's optode/channel numbers and the deposit's S/D indices: **explicit_in_deposit** (evidence file), counts agree with the deposit: True.
- Notes of the evidence file: Three channel anchors stated in the text and repeated in the supplement caption: CH16 at Pz, CH43 at T3, CH52 at T4 (10-20 old names; T3/T4 = T7/T8). These are channel (midpoint) anchors, not optodes. In Supplementary Fig 1, CH43 and CH52 are the two ends of the lowest channel row, CH16 the 6th of the 11 vertical channels between optode rows 1 and 2 (centre column). EXTRA (not from the paper): the release ships script_matlab/KoordsRecoded.txt with 52 xyz rows and Nodlabels.txt with 52 numbered region labels matching Figure 1; recorded per channel as release_xyz_unstated_frame. Their frame and 

## Papers

- The Positive Brain – Resting State Functional Connectivity in Highly Vital and Flourishing Individuals (Front Hum Neurosci 2019) (doi 10.3389/fnhum.2018.00540; role original_study; read: oa_html; licence CC BY 4.0).
- Supplementary Material Data_Sheet_1.docx (doi 10.3389/fnhum.2018.00540; role other; read: supplement; licence CC BY 4.0).

## Positions are approximate

- Tier T7p (heuristic): positions are template positions of 10-10/10-5 labels stated in the papers, not measured.
- Transform: none. Label rows are the standard_1005 template positions of the stated labels; coordinate rows are as printed.
- Left/right: each label row lies on the side of its stated label; coordinate rows keep the sign printed in the paper.
- This README was rewritten by geomd0_v44 (README only). Every other file is byte-identical to the geomd0_v35 tree with manifest `cbce91ab8fa1d820cdec3aafa7edd0ee3fde96f88d83e2e248eab511ac7eec0a`.

## Space

fsaverage MRI (FreeSurfer surface RAS) coordinates in millimetres. fsaverage's talairach.xfm is the identity, so these are also MNI305 coordinates; MNI152 coordinates reported by a source were used as reported (MNI152 and MNI305 differ by a few millimetres).

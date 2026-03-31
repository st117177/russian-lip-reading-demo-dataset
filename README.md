# Russian Lip Reading Demo Dataset

This repository contains a compact Russian word-level lip reading dataset prepared as a coursework demonstration subset.

The dataset includes short word clips, metadata, a vocabulary list, a validation report, and two helper scripts for rebuilding metadata and validating the dataset structure.

## Dataset Summary

- 182 video clips
- 8 words
- 5 speakers

Included words:

- `просто` - 35 clips
- `человек` - 30 clips
- `будет` - 28 clips
- `сейчас` - 23 clips
- `делать` - 20 clips
- `хорошо` - 17 clips
- `потом` - 15 clips
- `сегодня` - 14 clips

## Repository Contents

- `clips/` - word-level video clips organized by word and speaker
- `labels.csv` - metadata for all clips in this dataset
- `vocab.txt` - list of included words
- `validation_report.txt` - result of automatic dataset validation
- `scripts/build_labels_from_clips.py` - rebuilds `labels.csv` from the current `clips/` structure
- `scripts/validate_ru_dataset.py` - validates metadata, vocabulary, and file consistency
- `HOW_DEMO_DATASET_WAS_PREPARED.md` - short preparation note describing the full preprocessing pipeline
- `docs/report.pdf` - coursework report for the demo dataset

## Metadata Format

`labels.csv` contains the following fields:

- `clip_id` - unique clip identifier
- `clip_path` - relative path to the clip file
- `word` - target word label
- `speaker_id` - speaker identifier
- `source` - clip source identifier
- `start_sec` - start time in seconds
- `end_sec` - end time in seconds

## How To Inspect The Dataset

1. Open `clips/` and browse the word folders.
2. Open `labels.csv` to inspect clip-to-word mappings.
3. Open `validation_report.txt` to see the latest validation result.
4. Open `HOW_DEMO_DATASET_WAS_PREPARED.md` for a short description of the preprocessing pipeline.
5. Open `docs/report.pdf` if you want the full coursework-style description of the dataset preparation process.

## Minimal Workflow

If you change the clips and want to rebuild metadata:

```powershell
python scripts/build_labels_from_clips.py
python scripts/validate_ru_dataset.py --report validation_report.txt
```

## Preparation Overview

The full preprocessing pipeline used to prepare this subset was:

`video -> TextGrid -> words_frames.txt -> word clips -> labels.csv -> validation`

This compact repository contains only the final demo subset and the minimal helper scripts needed to inspect and validate it.

## Notes

- All clips in this demo subset were derived from publicly available YouTube sources.
- This is a compact demonstration subset prepared for coursework and inspection, not a large-scale benchmark release.
- The larger working pipeline also included raw videos, MAUS inputs, forced alignment outputs, and intermediate preprocessing artifacts, but those are not part of this compact GitHub version.

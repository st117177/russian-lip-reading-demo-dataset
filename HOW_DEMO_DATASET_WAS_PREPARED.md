# How The Demo Dataset Was Prepared

This note briefly describes how the demo dataset was produced from the full working repository.

The demo folder itself contains the final small dataset:
- `clips/`
- `labels.csv`
- `vocab.txt`
- `validation_report.txt`

The intermediate preprocessing files such as raw videos, MAUS inputs, `TextGrid`, and `words_frames.txt`
were used during preparation and remain in the larger working repository.
For presentation, this demo folder stays compact, while this note documents the main preparation steps.

## Full Russian Dataset Pipeline

The full Russian dataset was prepared with the following pipeline:

`video (+ transcript/subtitles)`
-> `audio + transcript`
-> `MAUS / forced alignment`
-> `TextGrid`
-> `words_frames.txt`
-> `clips/<word>/<speaker>/*.mp4`
-> `labels.csv`
-> `validation_report.txt`

In more detail:

1. Take a Russian video with one visible speaker and, if possible, subtitles or a transcript.
2. Prepare MAUS input:
   - extract audio from the video
   - prepare the transcript text
3. Send the audio + transcript to BAS WebMAUS and receive a `TextGrid` alignment.
4. Convert `TextGrid` to frame-level word labels and generate `words_frames.txt`.
5. Cut word clips from the source video into `clips/<word>/<speaker>/`.
6. Build `labels.csv` from the clip folder structure.
7. Validate the final dataset and save a report.

## Main Scripts Used

### MAUS preparation and submission

- `prepare_maus_inputs.py`
  Prepares MAUS input from a video and transcript: audio (`.wav`) + text (`.txt`).

- `submit_webmaus_basic.py`
  Sends one prepared file pair to BAS WebMAUS and saves the resulting `TextGrid`.

- `batch_submit_webmaus_basic.py`
  Repeats `submit_webmaus_basic.py` automatically for many videos.

### Alignment post-processing

- `get_phonewords_frames.py`
  Converts `TextGrid` + video FPS into frame-level alignment files.
  The main output used for word cutting is `words_frames.txt`.

- `batch_generate_phonewords_frames.py`
  Runs the previous step automatically for many aligned videos.

### Clip cutting

- `cut_ru_clips_from_words_frames.py`
  Reads `words_frames.txt`, finds contiguous runs of the same word, converts frame ranges to seconds, and cuts word clips with `ffmpeg`.

### Dataset metadata

- `build_labels_from_clips.py`
  Scans `clips/<word>/<speaker>/` and creates `labels.csv`.

- `validate_ru_dataset.py`
  Checks `labels.csv`, `vocab.txt`, and the clip files, then writes `validation_report.txt`.

## Important Intermediate Files

- `TextGrid`
  Word/phoneme alignment returned by WebMAUS.

- `words_frames.txt`
  Frame-level word labels. This is the main file used for clip cutting.

- `phonemes_frames.txt`, `phonemekeys_frames.txt`
  Additional frame-level outputs that were produced during processing but were not the main source for the final word clips.

## Notes On The Work

- `get_phonewords_frames.py` was adjusted to handle additional non-speech / unclear sound markers such as `<usb>` and similar labels.
- `cut_ru_clips_from_words_frames.py` was added to cut word clips directly from `words_frames.txt`.
- Clip timing and QA were tested during preprocessing before assembling this small demo export.

## Example Command

Example MAUS input preparation command:

```powershell
venv\Scripts\python.exe prepare_maus_inputs.py `
  --video "ru_dataset\raw_videos\spk01\blsDbrTlm_4\blsDbrTlm_4.mp4" `
  --transcript "ru_dataset\raw_videos\spk01\blsDbrTlm_4\blsDbrTlm_4.sub.txt" `
  --out-dir "ru_dataset\raw_videos\spk01\blsDbrTlm_4\maus"
```
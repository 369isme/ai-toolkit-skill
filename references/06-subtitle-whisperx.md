# 06 — Subtitles & Transcripts with WhisperX

Source: whisperX (m-bain, BSD-2-Clause)

## What is it for?
To turn recorded speech into text, with word-level timestamps — for subtitles and transcripts.

## Important
WhisperX is a Python tool installed separately. This repo does not include WhisperX code.

## Advantages over plain Whisper
- Accurate word-level timestamps (using wav2vec2 alignment).
- Speaker separation (diarization, using pyannote) when there are multiple speakers.
- Faster (claimed up to 70x realtime with large-v2 via faster-whisper).
- Fewer hallucinations, using VAD.

## How to use it
1. Prepare the audio / video file.
2. Run WhisperX (CLI or Python) — choose the model for the need, starting with a small one if the computer is slow.
3. Result: transcript + word-level timestamps + speaker labels.
4. Export to SRT / VTT for subtitles.
5. Merge the subtitles into the video in Stage 5 (FFmpeg).

## Rule
If a word in the transcript is uncertain, flag it. Do not guess silently and then write it as a subtitle that looks certain.

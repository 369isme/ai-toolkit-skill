# Example Workflow — 30-Second Video

This example shows how to use Stages 1-10 for one short video. It is not a story to copy — replace the idea and characters with your own project.

## Idea
A little courier delivers a package at the morning market; the package turns out to contain a mischievous little cloud.

## Stage 2 — Script (short version)
- Scene 1 (10 seconds): The courier arrives at the morning market, holding the package.
- Scene 2 (10 seconds): The package opens by itself, a little cloud comes out and steals the courier's hat.
- Scene 3 (10 seconds): The courier chases the cloud through the stalls, then catches it and puts it back in the package.

Locked characters: courier with a green cap, red scarf, brown bag. Little white cloud, round eyes.

## Stage 3 — Prompt (clip 1 example)
1. Subject: a little courier with a green cap, red scarf, brown bag
2. Action: walking into the morning market while holding a package
3. Setting: morning market, colorful stalls, warm morning light
4. Camera: wide shot, slow dolly in
5. Light & style: warm morning light, miniature-diorama style
6. Mood: cheerful, light morning music

## Stage 4 — Animation
- Keyframes per scene are made first, the user approves them, then each clip is generated.
- Voice-over: short narration per scene.

## Stage 5 — Assembly
- Join 3 clips @10 seconds into 30 seconds with FFmpeg.
- Check with ffprobe: 30 seconds duration, 720x1280 vertical.

## Stage 6 — Subtitles
- Transcribe the narration with WhisperX, export SRT, merge into the final video.

## Stage 1 — Verification
- Check the list in `templates/checklist-verifikasi.md` before handing it over.

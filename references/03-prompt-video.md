# 03 — Video Prompt

Source: muse-video-prompt-skill (masonmosen, MIT)

## What is it for?
To write consistent video prompts, join short clips into a long video, and verify the result.

## The 6-part template
1. Subject / character
2. Action
3. Environment / setting
4. Camera & camera movement
5. Lighting & visual style
6. Mood & audio

Full template: `templates/video-prompt-6-bagian.md`

## Clip-joining rules
- One clip is ±10 seconds.
- A 30-second+ video = 3 or more clips, joined in order.
- Characters, visual style, and lighting must be the same in every clip. Copy the character description exactly — do not rewrite it from memory.

## Verification
After generating, extract frames from each clip and check: are the characters the same? Does the setting connect? Are there visual defects? If something is wrong, fix the prompt — do not move on to the next clip.

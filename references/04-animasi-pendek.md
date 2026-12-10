# 04 — Short Animation

Source: Muse-animated-short-film (sonlovinbot-team, MIT)

## What is it for?
To make an end-to-end short animated film, from idea to finished MP4 file.

## 8-step pipeline
1. Gather input (idea, references, target duration)
2. Lock characters (character sheet)
3. Story bible / script
4. Keyframes per scene
5. Mega prompt per scene
6. Generate video per clip
7. Voice-over / narration
8. Assemble the film with FFmpeg (see Stage 5)

Mega prompt template: `templates/mega-prompt-animasi.md`

## Example: "The Last Lantern"
The sample film in the original repo: 8 scenes, 2D Disney/Pixar style. It is used as a complete workflow example — not to copy its story, but to copy its structure: lock the characters first, keyframes first, then generate.

## User approval
Ask for approval at key points: characters locked, script finished, keyframes finished. Do not generate all clips before these 3 points pass.

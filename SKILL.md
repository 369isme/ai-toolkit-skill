---
name: ai-toolkit-skill
description: 'A universal AI toolkit skill — 8 sources merged into one workflow: agent operations, video pre-production, video prompts, short animation, FFmpeg assembly, WhisperX subtitles, AI teams, and a prompt bank. Works in Muse, Claude, ChatGPT, Gemini, and Cursor.'
---

# AI Toolkit Skill

One skill, one workflow. Do not skip stages. Ask the user for approval at key points before generating, rendering, or publishing.

## Principles

1. **Be honest, no fake status.** Never write "Connected", "Done", or quota numbers that have not actually been verified.
2. **English** is the working language; technical terms stay in their original form (prompt, storyboard, keyframe, and so on).
3. **One workflow, ten stages.** Every stage has an output that can be checked before moving on.
4. **Supporting tools are not skills.** FFmpeg and WhisperX are programs installed separately, not code copied into this repo.
5. **Credit the sources.** Every stage refers to its original repo in `CREDITS.md`. Never claim someone else's work as your own.

## Workflow — 10 stages

### Stage 1 — Tidy agent operations
Source: muse-agent-operations-kit
Purpose: make Muse / AI work tidily over the long term, not just once and then fall apart.

- Write a short work plan before starting: goal, output, constraints.
- When finished, verify the result yourself: check the file exists, opens, and matches the request.
- If there is a bug, record it: what went wrong, the cause, the fix, then verify again.
- Delete old rules / notes that are no longer used. Do not pile up rules.
- Output: plan + verification result.

### Stage 2 — Pre-production: idea into script & storyboard
Source: muse-video-skill
Purpose: turn a raw idea into a script, storyboard, and visual direction before generating.

- Use 6 roles: director, writer, camera, art, VFX, sound.
- Required output: a one-sentence logline, a script per scene, a storyboard per scene (visual + camera + sound + duration), and a list of locked characters (appearance, colors, distinguishing features).
- Lock the characters at the start. Characters must not change halfway through.
- Quality gate: the user approves the script + storyboard first, then move on to prompts.
- Template: `templates/naskah-storyboard.md`

### Stage 3 — 6-part video prompt
Source: muse-video-prompt-skill
Purpose: prompts that stay consistent across clips, ready to generate in Muse Video or another video model.

The 6 parts, always in this order:
1. Subject / character
2. Action
3. Environment / setting
4. Camera & camera movement
5. Lighting & visual style
6. Mood & audio

- One clip = about 10 seconds. A 30-second+ video is made from several clips joined together.
- Write the prompt in English for the video model, and also save a version in the user's own language as a note.
- Template: `templates/video-prompt-6-bagian.md`
- Ready-to-use example prompts: see `references/08-bank-prompt.md` — do not copy them raw, adapt them to the user's characters and story.

### Stage 4 — Short animation through to MP4
Source: Muse-animated-short-film
Purpose: an end-to-end short animated film, from idea to finished MP4 file.

8-step pipeline:
1. Gather input (idea, references, target duration)
2. Lock characters (character sheet)
3. Story bible / script
4. Keyframes per scene
5. Mega prompt per scene (Stage 2 + Stage 3 combined)
6. Generate video per clip
7. Voice-over / narration
8. Assemble the film (continue to Stage 5)

- Ask the user for approval at key points: characters locked, script finished, keyframes finished.
- Full example workflow: `examples/contoh-alur-30-detik.md` and the "The Last Lantern" reference (8 scenes, 2D Disney/Pixar style) in `references/04-animasi-pendek.md`.

### Stage 5 — Assemble video with FFmpeg
Source: FFmpeg (tool, not a skill)
Purpose: join clips, cut, add audio, export the final MP4.

- FFmpeg must be installed separately on the user's computer. This repo does not include FFmpeg code.
- Common tasks: join clips in order, match the resolution (for example 720x1280 vertical 9:16), add music / voice-over, add subtitles (from Stage 6), export MP4.
- Always check the result with `ffprobe`: duration, resolution, whether there is audio.
- Example commands are in `references/05-rakit-ffmpeg.md`. Adjust file names and resolution to the user's project.
- Never claim the video is finished if the MP4 file cannot be played through to the end.

### Stage 6 — Subtitles & transcripts with WhisperX
Source: whisperX (tool, not a skill)
Purpose: speech into text with word-level timestamps, for subtitles and transcripts.

- WhisperX must be installed separately (Python). This repo does not include WhisperX code.
- Result: transcript + word-level timestamps + speaker separation (diarization) when there are multiple speakers.
- Use this result for SRT / VTT subtitles, then merge them into the video in Stage 5.
- If the transcript is uncertain about a word, flag it — do not guess silently.
- Guide: `references/06-subtitle-whisperx.md`

### Stage 7 — AI team
Source: muse4ai
Purpose: turn AI accounts into "AI employees" with their own identity, memory, and skills.

- Create roles first, for example scriptwriter, designer, researcher. One role = one identity + one main task.
- Every employee has: a role name, work instructions, memory / notes, and the skills they are allowed to use.
- Tasks are assigned via Claude / ChatGPT / Cursor / other agents through MCP, REST, or CLI.
- Data is stored locally on the user's computer. Moving a profile to another account must carry its identity + memory with it, not start from zero.
- This is a third-party application, not from Meta. Do not claim it as an official Muse feature.
- Guide: `references/07-tim-ai.md`

### Stage 8 — Prompt bank
Source: muse-video-prompts
Purpose: find real, proven example prompts to learn how to write them.

- A collection of 204-205 original Muse Video prompts from X, complete with creator credits and links to the original posts.
- Search by category: Boyfriend POV, selfie/vlog, dance, fashion, outfit transitions, fantasy, cinematic, long multi-clip.
- Usage rules: copy the structure, replace the subject / character / setting with the user's project. Never claim someone else's prompt as your own, and credit the creator if it is published.
- Category index: `references/08-bank-prompt.md`

### Stage 9 — Auto-clip: long video into short clips (original addition)
Purpose: turn 1 long video into up to 10 vertical captioned clips, then schedule them across many platforms.
- Find moments that stand alone — one clip = one idea, 30-60 seconds.
- Cut vertically 9:16 with FFmpeg, add subtitles from Stage 6.
- Write captions + hashtags in a different style per platform.
- Save as a draft first, check each one, then schedule.
- Honest limit: paid auto-clip tools can be locked in trial — the free way out is to cut manually with FFmpeg.
- Guide: `references/09-auto-clip-auto-post.md`, example: `examples/contoh-auto-clip.md`

### Stage 10 — Miniature diorama (original addition)
Purpose: video / images in miniature-diorama style, like Pasar Pagi.
- Always write "miniature diorama" in the prompt, and lock the scale and lighting.
- No watermark. The story must move forward, not loop.
- Guide: `references/10-diorama-miniatur.md`, example: `examples/contoh-pasar-pagi.md`

## Original examples from the user's projects
Not from the source repos — this is what makes this skill different:
- `examples/contoh-leo-stickman.md` — Leo the stickman courier, 5 scenes, green cap + red scarf locked
- `examples/contoh-pasar-pagi.md` — Pasar Pagi miniature diorama, 3 scenes, story moves forward
- `examples/contoh-auto-clip.md` — Long video into short captioned clips
- `examples/contoh-alur-30-detik.md` — General 30-second workflow example

## Final verification checklist

Before handing the result to the user, check all of these:
- [ ] Script + storyboard approved by the user
- [ ] Characters consistent in every clip
- [ ] Every clip checked frame by frame (not just a claim of "already good")
- [ ] Final video plays through to the end, duration and resolution match
- [ ] Subtitles in sync with the audio
- [ ] No fake status / numbers
- [ ] Source credits included when using examples from the prompt bank

## Using it in other AIs

This skill is written to work outside Muse:
- In Claude / ChatGPT / Gemini: paste `SKILL.md` + the needed templates into the chat, then follow Stages 1-10 in order.
- In Claude Code / Cursor: keep this repo as a project reference and call the stage needed for each task.
- The Muse Video-specific part (video generation) can be swapped for another video model — the 6-part prompt template stays the same.

## Files in this repo

- `SKILL.md` — this master skill
- `README.md` — repo introduction
- `CREDITS.md` — the 8 original sources + licenses
- `templates/` — script template, 6-part prompt template, mega prompt, checklist
- `references/` — detailed notes for each stage
- `examples/` — 30-second workflow example

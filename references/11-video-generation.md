# Generating Clips That Remember Leo and Pasar Pagi

One lucky generation is easy. A sequence where the same character,
light, and world survive every clip is the actual craft — and it is
won in the prompt sheet, not in the render queue.

This reference extends `ai-toolkit-skill` instead of standing alone,
because clip generation already lives inside that toolkit. It is an
original rewrite; the inspiring source is credited at the end.

## Clip jobs that belong in this reference

- An idea or storyboard must become generated moving footage.
- Leo must keep his green cap and red scarf across five scenes.
- Pasar Pagi must advance as a story, not loop one pretty market.
- Output keeps drifting: new faces, new lighting, new scale.
- The finished piece is longer than a single model clip allows.

## Rules the render queue cannot bend

- Character and style wording is copied verbatim into every prompt.
- No watermark on miniature-diorama footage; inspect every corner.
- Never promise an exact likeness the model cannot guarantee.
- A clip is approved from extracted frames, not from a success toast.
- Ask before generating at scale, publishing, or spending credits.
- GitHub notes stay English; on-screen text follows the audience.

## From storyboard beats to a stitched sequence

### Write the cast and world sheet once

- Appearance, colours, props, and distinguishing marks per character.
- Lighting, camera language, scale, and palette for the world.
- For Pasar Pagi: miniature-diorama scale, dawn warmth, stall stripes.
- Keep the sheet beside the prompts; memory is where drift begins.

### Cut the story into beats the model can hold

- One beat, one main action, one camera move per clip.
- Number clips in story order and note each clip's end state.
- The next clip starts from that end state, so the story advances.
- A three-minute Pasar Pagi is many advancing beats, never a loop.

### Draft each prompt in six parts

- Subject, action, setting, camera, lighting and style, mood or audio.
- State restrictions explicitly: no watermark, no extra characters,
  no readable invented signage, no costume change.
- Keep dialogue short enough to survive the clip length.

### Generate one, extract frames, then continue

- Pull start, middle, and end frames from the first clip.
- Compare cap, scarf, lighting, and scale against the sheet.
- Fix the prompt wording before generating the remaining clips.
- Record what drifted; that note improves every later prompt.

### Stitch approved clips and finish honestly

- Join in numbered order, match loudness, add voice and captions.
- Verify the exported file plays fully at the target ratio.
- State any clip that remains imperfect instead of hiding it mid-cut.

## Worked example: Leo's five-scene courier run

Leo the stickman courier carries a parcel across five short scenes.

- Sheet: thin stickman, green cap, red scarf, brown parcel, flat
  colours, clean outlines, vertical framing throughout.
- Beats: parcel pickup, market shortcut, rain dodge, stair climb,
  doorstep handover — each ending where the next begins.
- Prompts repeat the sheet wording exactly; only action and setting
  change, so Leo cannot quietly become a different character.
- Frame check after scene one catches the scarf turning orange;
  the colour phrase is tightened before scenes two to five render.
- Delivery: five approved clips stitched, captions added, final file
  watched end to end, duration and ratio confirmed from the export.

## Generation traps that ruin a sequence

- Rewriting character descriptions from memory for each clip.
- Rendering every clip before inspecting the first one.
- Stitching clips whose lighting or scale visibly disagrees.
- Accepting a loop when the brief asked for an advancing story.
- Blaming the model for drift the prompt sheet invited.
- Spending the whole credit budget before a single frame check.

## Frame gate before a sequence ships

- [ ] Cast and world wording identical across every prompt
- [ ] Start, middle, and end frames inspected per clip
- [ ] Story advances beat to beat; nothing merely loops
- [ ] No watermark, costume change, or invented readable text
- [ ] Stitched export watched fully at the target ratio
- [ ] Model limits and imperfect clips stated plainly

## Settle these before the first render

- Total duration, clip count, ratio, and destination platform?
- Which reference frame locks the character and the world?
- Voice, music, and captions: generated, recorded, or added later?
- Who approves the storyboard before credits are spent?

## Handing over the finished sequence

Deliver the exported video, the numbered prompts, the cast sheet,
and frame evidence for the approved clips. Name any weakness that
survived, and offer the single prompt change most likely to fix it.

When an agent team splits the work — one agent storyboarding, one
prompting, one checking frames — the cast sheet and numbered beat
list are the contract between them. The checking agent reports drift
against that contract; it never quietly regenerates a different
scene and calls the sequence consistent. If a model refuses or a
clip fails, the fallback is a simpler beat or a still-to-motion
clip, stated openly, not a silently shortened story.

## Source credit for the clip-generation extension

- **ai-video-generation** — 101-skills/superpowers (skills.sh)
- Installs on the skills.sh leaderboard when checked: 1.1M
- Browse skills at: https://skills.sh/

This reference (`references/11-video-generation.md`) is an original
rewrite developed for Muse work. It does not reproduce the original
skill text. Credit for the original idea belongs to its source above.

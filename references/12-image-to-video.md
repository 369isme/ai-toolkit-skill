# Waking a Still Frame Without Warping It

Animating a still is an act of restraint. The picture already made
its promises — a face, a logo, a market stall — and motion must keep
every one of them while adding only the life that was asked for.

This reference extends `ai-toolkit-skill` instead of standing alone,
because still-to-motion work already lives inside that toolkit. It
is an original rewrite; the inspiring source is credited at the end.

## Stills that deserve careful motion

- A Pasar Pagi diorama frame should breathe without melting.
- A Leo keyframe needs one gesture, not a new character.
- A product or poster image gains gentle, motivated movement.
- Earlier attempts warped faces, hands, signage, or logos.
- A storyboard frame must preview how a scene will move.

## Restraint rules for borrowed pictures

- Small motivated motion beats dramatic transformation every time.
- Whatever must not change is named before whatever moves.
- Logos and text are protected zones, not decoration to animate.
- No watermark appears, and none is cropped into existence either.
- Ask before publishing or spending generation credits at scale.
- A loop is a deliberate choice, never an accident of short clips.

## Giving one frame a heartbeat

### Decide what moves, what rests, what the camera does

- List moving elements: steam, crowd, scarf, parcel, light.
- List fixed elements: stalls, signs, architecture, character design.
- Choose camera behaviour: locked, slow push, gentle pan — one only.
- If everything moves, nothing reads; pick a hierarchy.

### Fence off identity and lettering

- State face, costume, logo, and signage as must-not-change items.
- Keep motion paths away from text areas where possible.
- For Leo, cap and scarf colours are identity, not styling options.
- Reduce motion amplitude before accepting any identity drift.

### Choose duration and ending on purpose

- A story clip ends on a clear beat the next clip can continue.
- A loop needs start and end frames that genuinely match.
- Pasar Pagi scenes advance; do not loop a market moment to fill time.
- Match clip length to the action, not to the model's maximum.

### Generate, then compare three frames

- Extract start, middle, and end frames from the result.
- Lay them beside the source still and hunt for drift.
- Check fingers, bag handles, stall edges, and background faces.
- Reject melting early; longer clips only melt more.

### Finish for the destination screen

- Crop or pad to the target ratio without cutting protected zones.
- Add sound only when it supports the motion already present.
- Watch the exported file smoothly, start to finish, at full size.

## Worked example: steam over the Pasar Pagi stalls

Source: an approved vertical diorama still, dawn light, crowded
stalls, a stallholder mid-handover with a paper bag.

- Moves: steam curls upward, two shoppers shift weight, awning
  fabric trembles slightly, dawn light warms a fraction.
- Rests: stall structure, awning stripes, the stallholder's apron,
  the bag, and every sign stay exactly as drawn.
- Camera: locked. The still's composition was the achievement;
  a drifting camera would spend it.
- Frame check: middle frame shows a background sign smearing, so
  crowd motion near signage is reduced and the clip regenerated.
- Delivery: short vertical clip, source still kept beside it, and
  a note that the ending is a story beat, not a seamless loop.

## Motion traps that betray the source still

- Asking a detailed diorama for huge, fast movement.
- Letting a face or logo warp because nobody compared frames.
- Looping a clip whose first and last frames visibly differ.
- Adding cheerful sound that fights a quiet dawn scene.
- Animating text areas and accepting alphabet soup as signage.
- Regenerating blindly instead of reducing the offending motion.

## Still-to-motion gate before acceptance

- [ ] Moving, fixed, and camera behaviour listed before generating
- [ ] Identity, costume, logo, and text survived intact
- [ ] Start, middle, and end frames compared with the source
- [ ] Ending is a deliberate beat or a truly matching loop
- [ ] No watermark, melting edges, or extra limbs
- [ ] Export watched fully at the destination ratio

## Settle these before animating

- Which still is approved, and may it be altered at all?
- How many seconds, and does the story continue afterwards?
- Sound: silent, ambient, music, or voice?
- Who approves the motion test before a full batch renders?

## Handing over the awakened frame

Deliver the clip with its source still, the motion list, and the
three comparison frames. State plainly whether it loops or ends,
and name any area where motion had to be reduced to protect it.

The same restraint serves an AkunHub-style logo reveal or a Leo
title card: the mark itself stays pixel-true while light, shadow,
or background moves around it. If the only way to get dramatic
motion is to let the protected element warp, the honest answer is
less motion, and that trade-off belongs in the delivery note rather
than in a surprise the user discovers after publishing.

## Source credit for the still-to-motion extension

- **image-to-video** — gencraft-labs/skills (skills.sh)
- Installs on the skills.sh leaderboard when checked: 914K
- Browse skills at: https://skills.sh/

This reference (`references/12-image-to-video.md`) is an original
rewrite developed for Muse work. It does not reproduce the original
skill text. Credit for the original idea belongs to its source above.

---
name: game-art-calls
description: Choose and run an art approach for an indie game, covering 2D sprites, UI, icons, concept images and 3D models built in Blender from AI-drawn references. Use whenever someone wants game art made or improved, says models look like plastic toys, wants AI image generation in a game, needs consistent characters or clean cutouts, or asks whether to model, generate or buy assets.
---

# Game art calls

Settle the look with one approved image, then produce in volume. Most wasted work comes from making fifty assets in a style nobody agreed to.

## Answer in this shape

1. **Verdict:** the approach, and what to make first.
2. **Why** it fits this game, camera distance and budget.
3. **One sample** to approve before the rest.
4. **Risks:** licence, likeness to existing work, performance.

## Choosing an approach

| Need | Prefer | Avoid |
|---|---|---|
| A few hero 3D objects seen close up | Drawn reference, then built part by part in Blender | Modelling from a text description alone |
| Many 2D sprites in one style | A fixed style sentence plus an edit model that keeps identity | A fresh prompt for every pose |
| UI | Draw the concept over a real screenshot, then rebuild it in the engine | Shipping a generated picture of a UI |
| Trailers | Captured gameplay | Generated art standing in for the game |

Ask before installing tools, buying assets or using online generators. Some owners rule these out.

## 3D: draw, build, judge

Our first script-only cars looked like plastic toys. This method was the one the owner approved:

1. Have an image model draw a concept, plus side, front, top and rear views. Reject any drawing that resembles a real product or a known film vehicle.
2. Fix the scale from one trusted distance, such as the wheel hubs. Generated views rarely share a scale, so match the others to it.
3. When views disagree, the side view wins for heights and lengths, and the concept wins for character.
4. Build in parts: main shape, glass, lamps, trim, wheels. Overlay quick drafts on the drawing and correct the outline first.
5. Use fewer, smoother control points. A tiny kink shows as a dent in a reflection.
6. Render at full quality only at the end.
7. Have fresh reviewers compare the result with the target without knowing which is yours. Fix the concrete shape faults they name, and stop after two rounds.

Proportions and broad shapes count most, then lamps and face. Do not spend rounds on details a player cannot see at game distance. Too small a triangle budget made our doors ripple, so judge the budget by the surface and use lighter distant models.

## 2D generation

- Reuse one style sentence in every prompt: outline, shading, colour, background, no text.
- Ask for a plain light grey background. White subjects on white get holes when cut out. For pale subjects, flood-fill from the edges instead of using automatic removal.
- Make two to four seeds, view them side by side and choose.
- Check cutouts on dark and coloured backgrounds for holes, halos and leftover shadow.
- For new poses, edit an approved image rather than generating again. Check each result, because edit models can flip or shift the character.
- Name exclusions precisely. "Broad deciduous tree, not a conifer" worked better than "winter tree".

## UI

- Use one accent colour, one or two fonts and icons drawn as a set.
- Mixed emoji and drawn icons look unfinished.
- Check safe areas, the ad banner and the thumb. Our rhythm cue sat where the finger covered it.
- In action games keep the main control's area clear. We gave the accelerator half the screen and moved the rest to the other side.

## Atmosphere

More effects are not more mood. Our night street became convincing when neon gave way to ordinary street lamps. Choose one meaningful bright colour and keep the rest quiet.

## Rights

- Check the licence of the exact model and version. Sizes in the same family can differ.
- Keep a note of tool, model, prompt and date for each asset.
- Avoid protected emblems, including the red cross on medical items.
- Label AI-made material where the platform or advertiser rules require it.

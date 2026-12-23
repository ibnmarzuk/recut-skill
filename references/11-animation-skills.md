# Claude Animation Skills

Source: https://github.com/artemnovitckii/claude-animation-skills

This external collection of Claude skills generates finished vertical MP4 animations in many distinct styles. Recut can film and composite those outputs (or the HTML scenes they produce) into larger edits.

## Styles available

| Skill | Look |
|---|---|
| `/ps2` | PlayStation-2-era game scene |
| `/sims` | 2004 life-sim cut-away house |
| `/roblox` | Blocky game-world story |
| `/anthropic` | Quiet launch film, locked horizon |
| `/vox` | Paper-collage explainer |
| `/low-poly` | PS1-era 3D |
| `/minecraft` | Voxel build |
| `/zach-3d-films` | 3D cartoon explainer |
| `/kurzgesagt` | Flat-vector space |
| `/dan-koe` | Black-and-white line art |
| `/stick-figure` | Stick-figure explainer |
| `/map-route` | 3D city map with route |
| `/breakdown` | Exploded product labels |
| `/graph` | Counting number + line |
| `/minimalistic-graphics` | Hairline steps |

## How to use with Recut

1. Install the animation skills repo separately (see its README).
2. Generate a scene with the desired style. Most skills output an MP4 (1080x1920, 30 fps) and a contact sheet.
3. Drop the resulting MP4 into Recut as a clip or overlay.
4. Or, if the skill produces an HTML template, film it with Recut’s own `render_motion.py`:
   ```bash
   python3 scripts/render_motion.py template.html out.mp4
   ```
5. Score the motion with your sound library via `sfx.py` or an `edit.json` cue sheet.

All final Recut outputs remain MP4.

These skills are independent projects. Recut only consumes their video or HTML output; it does not include their code, fonts, or assets.

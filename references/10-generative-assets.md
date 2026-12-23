# Generative assets for Recut

Use the generative design skills in your Grok library to create motion scenes and stills that Recut can film and edit.

## Relevant skills

- **algorithmic-art** — interactive p5.js generative art (particles, flow fields, noise, seeded systems). Outputs self-contained HTML.
- **canvas-design** — static visual art (PNG/PDF) from a design philosophy. Good for key frames, end cards, overlays.
- **slack-gif-creator** — animated GIFs.
- Supporting: theme-factory, ui-designer, frontend-design.

## Workflow

1. Ask for a new motion scene or still using one of the skills above (e.g. “create a kinetic type scene with the algorithmic-art skill”).
2. Save the resulting HTML (or PNG) into `assets/motion/` or a working folder.
3. Film the HTML with Recut:
   ```bash
   python3 scripts/render_motion.py assets/motion/your-scene.html out.mp4
   ```
   Use `--sheet` for stills or `--alpha` for transparent overlays.
4. Drop the rendered clip or overlay into `edit.json` and build with `build.py`.
5. Cue your sound library (whooshes, risers, pops, etc.) against the motion with `sfx.py` or a cues.csv.

## Why this works

Recut already treats HTML as a motion engine. The generative skills simply become another way to produce those HTML scenes or stills, using only your own design direction and licensed assets.

## Notes

- Keep generated work original. Do not copy existing artists’ styles.
- Label any pure samples clearly if you use them for testing.
- Point the library at your Drive sound folders (or a local copy) so the generated motion can be scored immediately.

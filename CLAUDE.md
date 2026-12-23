# Recut Skill Instructions

You are working with the Recut video editing skill.

Repository: https://github.com/ibnmarzuk/recut-skill

## What Recut is

Recut turns you into a video editor. Given a reference video you like, you measure how it is edited (cuts, captions, colour, motion, sound), save that as a style card, then edit the user's clips in the same style. You storyboard first and only render the full video after approval.

All finished videos are always MP4.

## How to use it

1. Clone or ensure you have access to the repo:
   ```bash
   git clone https://github.com/ibnmarzuk/recut-skill.git
   ```

2. The main files you need:
   - `SKILL.md` — full operating instructions and hard rules
   - `scripts/` — the tools (`analyze.py`, `breakdown.py`, `build.py`, `render_motion.py`, `sfx.py`, `qa.py`, etc.)
   - `references/` — detailed guides for each mode
   - `styles/` — ready-made style cards
   - `examples/` — sample `edit.json` and cues
   - `assets/motion/` — HTML motion scenes
   - `visuals/` — workflow diagrams

3. Typical workflow:
   - Measure the reference: `python3 scripts/analyze.py ref.mp4 --out work/ref` and `python3 scripts/breakdown.py ref.mp4 --out work/ref --fps 10`
   - Study the frames and draft a style card.
   - Confirm the style with the user.
   - Prepare the user's clips (transcribe, cut silence, reframe).
   - Write one `edit.json` that describes the whole edit.
   - Render stills first: `python3 scripts/build.py edit.json --stills 6`
   - After a yes, full render: `python3 scripts/build.py edit.json` → final.mp4
   - Quality check: `python3 scripts/qa.py final.mp4`

4. Motion design:
   - Generate or use HTML scenes.
   - Film them: `python3 scripts/render_motion.py scene.html out.mp4` (always MP4).
   - Composite into the edit.

5. Sound:
   - Pack from the user's sound library: `python3 scripts/library.py pack /path/to/sounds --licence own`
   - Place cues with `sfx.py` or in the `edit.json`.

## Hard rules

- Copy the craft, never the content.
- Stills before full renders.
- Nothing that looks AI-made.
- Real, licensed, or owned assets only.
- All finished videos are MP4.
- Measure, don't guess.

## Requirements

`ffmpeg` and Python 3 with `numpy`, `pillow`, `opencv-python`, `faster-whisper`, `playwright`.

Keep the library in `./recut-library` (or `$RECUT_LIBRARY`) so references and sound kits persist.

Start by reading `SKILL.md` if you need the full details.

# Recut

**Learn any creator's edit. Recut your clips in it.**

Recut is a skill that turns an agent into a video editor. Drop in a video you love, Recut measures how it's edited (cuts, captions, colour, motion, sound) and saves it as a style card. Then the agent edits your own clips in that style, with a storyboard first and a 1080p render at the end.

**All final video renders are always MP4.** Motion overlays, full edits, masters, and deliveries come out as `.mp4`. Stills and intermediate files may be images or other formats, but every finished video is MP4.

## How it works

![Workflow](visuals/01-workflow.svg)

![Motion pipeline](visuals/02-motion-pipeline.svg)

![Sound integration](visuals/03-sound-kit.svg)

## Using Recut with any agent

The scripts in `scripts/` are ordinary Python and shell tools. Any agent that can run code, read files, and follow instructions can use them. You do not need Claude.

For a ready-to-paste prompt you can drop into a Claude project folder (or any agent’s instructions), see [`CLAUDE.md`](CLAUDE.md). It includes the repo link and the exact workflow.

### Quick start for any agent

1. Clone the repo and install requirements:
   ```bash
   git clone https://github.com/ibnmarzuk/recut-skill.git
   cd recut-skill
   # install ffmpeg + Python packages listed below
   ```

2. Give the agent the relevant reference files and the scripts folder.

3. Typical flow an agent can follow:
   - Measure a reference: `python3 scripts/analyze.py ref.mp4 --out work/ref` and `python3 scripts/breakdown.py ref.mp4 --out work/ref --fps 10`
   - Read the style card draft and the frames.
   - Write or refine a style card.
   - Prepare the user's clips (transcribe, cut silence, reframe).
   - Write an `edit.json` that describes the whole edit (output is always `.mp4`).
   - Build stills first: `python3 scripts/build.py edit.json --stills 6`
   - After approval, full render: `python3 scripts/build.py edit.json` → `final.mp4`
   - Quality check: `python3 scripts/qa.py final.mp4`

4. For motion design, film any HTML scene (always outputs MP4):
   ```bash
   python3 scripts/render_motion.py scene.html out.mp4
   ```

5. For sound, pack a kit from your library and place cues:
   ```bash
   python3 scripts/library.py pack /path/to/sounds --licence own
   python3 scripts/sfx.py video.mp4 cues.csv out.mp4
   ```

The agent should always show stills before a full render, keep the style card as the source of truth, and only use licensed or owned assets. Every finished video is an MP4.

### Claude-specific install

**Claude apps:** zip the folder and upload it under Customize > Skills (code execution must be on).

**Claude Code:**
```bash
git clone https://github.com/ibnmarzuk/recut-skill.git ~/.claude/skills/recut
```

## What it does

- **Learns any style** from reference videos: cut rhythm, shot lengths, palette, motion, loudness and sound hits, measured, not guessed
- **Frame-by-frame breakdowns** at 10 fps, with every sound event typed (hit, whoosh, riser, click...) and paired with the move it lands on
- **A memory:** a library of references, breakdowns, style cards and sound kits that carries over from job to job
- **Promos from a script:** lines up your script with the voiceover word by word and builds a timed shot list, card by card
- **Checks itself:** puts its stills next to the reference frames, then listens back to the final mix with Whisper
- **Stems:** separate voice, effects and music tracks with every delivery
- **Edits anything:** reels, ads, talking heads, podcasts, launch films, motion explainers, music edits
- **Captions** in four animated styles: premium two-weight, minimal kinetic, bold pop, clean
- **Motion design** written as HTML and filmed frame-perfect to 1080p, with transparent overlays
- **Cuts to the beat** with BPM, bar and hit detection
- **Talking heads:** removes dead air, follows the speaker into 9:16, captions on the new timeline
- **Sound:** cue sheets, pre-lapped effects, ducking and a two-pass -14 LUFS master
- **Colour:** a warm cinematic LUT that protects skin, whites and brand colours
- **One-command builds:** the whole edit lives in one `edit.json`, so every note is a re-run
- **Quality gate:** checks loudness, peaks, dead air, black and frozen frames before anything ships
- **Delivery:** covers and thumbnails from the strongest frame, posting copy

All video outputs are MP4.

## Install & Requirements

Requirements: `ffmpeg` and Python 3 with `numpy`, `pillow`, `opencv-python`, `faster-whisper` (transcripts) and `playwright` (motion).

The library lives in `./recut-library` (or `$RECUT_LIBRARY`, or `~/.recut/library`). Keep it in your project so Recut remembers your references and sounds next time.

## Try it

> "Here's a reel I love and three of my clips. Edit my clips in its style. Storyboard first."

> "Break down this video and save the style as 'clean-kinetic'."

> "Turn this 10-minute podcast into a 60-second 9:16 short."

> "Ref A for motion, ref B for sound, ref C for the logo ending. Here's my script and voiceover. Build the promo, no back and forth."

## Scripts

| Script | What it does |
|---|---|
| `analyze.py` | Measures any video into a style card draft and contact sheet |
| `transcribe.py` | Word-level transcript (JSON, TXT, SRT) |
| `captions.py` | Animated captions in four styles, burned in with one command |
| `cut_silence.py` | Removes pauses and remaps the transcript to the new cut |
| `reframe.py` | Smart vertical reframing that follows the subject |
| `beats.py` | Tempo, beats, bars, hits and cut points from any song |
| `render_motion.py` | Films an HTML motion design frame by frame (always MP4, or stills / alpha) |
| `sfx.py` | Places sound effects from a cue sheet and mixes them (MP4 out) |
| `make_lut.py` | Builds the cinematic grade as a .cube LUT |
| `master.sh` | Two-pass loudness master to -14 LUFS, true peak -1.5 dB (MP4) |
| `build.py` | Assembles the whole edit from one `edit.json`: clips, transitions, moves, overlays, grade, captions, music, effects, master (always MP4) |
| `qa.py` | Quality gate: PASS / WARN / FAIL on size, loudness, peaks, dead air, black and frozen frames |
| `thumbnail.py` | Finds the strongest frame and sets a cover title |
| `breakdown.py` | Frame-by-frame breakdown at 10 fps: every visual change named, every sound typed and paired with its move, spectrogram and timeline |
| `library.py` | Recut's memory: stores references, breakdowns, style cards and sounds (with licences), searches them, builds sound kits |
| `shotlist.py` | Script + voiceover to a timed shot list, every card landing on its word, readability checked |
| `compare.py` | Your stills next to the reference frames, with colour, type size and focus differences flagged |
| `stems.py` | Voice, effects, music and mix as separate tracks, with levels |
| `listen.py` | Listens to the final mix with Whisper and checks every line is clear and in sync |

Also inside: four ready-made looks in `styles/`, four motion scenes in `assets/motion/`, and a full example plan in `examples/`.

For new generative motion scenes and stills from your design skills (algorithmic-art, canvas-design, etc.), see `references/10-generative-assets.md`.

For ready-made animation styles (PS2, Kurzgesagt, stick-figure, Minecraft, graph, and more) that output MP4s you can drop straight into Recut, see `references/11-animation-skills.md` (source: https://github.com/artemnovitckii/claude-animation-skills).

## Rules Recut follows

Copy the craft, never the content. Stills before renders. No paid AI generation without a go-ahead. Nothing that looks AI-made. Real, licensed assets only. All finished videos are MP4.

## Licence

MIT. Fonts, music and footage you use with it keep their own licences.

Maintained by Abdurrahman Bature Suleiman (Ibnmarzuk / [@ibn_marzuk](https://x.com/ibn_marzuk)).

AI Native Software Developer · AI Lead at Onboard3 · Web3 Builder · based in Ilorin, Nigeria.

More about me: [https://ibn-marzuk.vercel.app](https://ibn-marzuk.vercel.app)

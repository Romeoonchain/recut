# Recut

**Learn any creator's edit. Recut your clips in it.**

Recut is a skill for Claude that turns it into a video editor. Drop in a video you love, Recut measures how it's edited (cuts, captions, colour, motion, sound) and saves it as a style card. Then Claude edits your own clips in that style, with a storyboard first and a 1080p render at the end.

## What it does

- **Learns any style** from reference videos: cut rhythm, shot lengths, palette, motion, loudness and sound hits, measured, not guessed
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

## Install

**Claude apps:** zip the `recut` folder and upload it under Customize > Skills (code execution must be on).

**Claude Code:**
```bash
git clone https://github.com/Romeoonchain/recut.git ~/.claude/skills/recut
```

Requirements: `ffmpeg` and Python 3 with `numpy`, `pillow`, `opencv-python`, `faster-whisper` (transcripts) and `playwright` (motion).

## Try it

> "Here's a reel I love and three of my clips. Edit my clips in its style. Storyboard first."

> "Break down this video and save the style as 'clean-kinetic'."

> "Turn this 10-minute podcast into a 60-second 9:16 short."

## Scripts

| Script | What it does |
|---|---|
| `analyze.py` | Measures any video into a style card draft and contact sheet |
| `transcribe.py` | Word-level transcript (JSON, TXT, SRT) |
| `captions.py` | Animated captions in four styles, burned in with one command |
| `cut_silence.py` | Removes pauses and remaps the transcript to the new cut |
| `reframe.py` | Smart vertical reframing that follows the subject |
| `beats.py` | Tempo, beats, bars, hits and cut points from any song |
| `render_motion.py` | Films an HTML motion design frame by frame (video, stills, alpha) |
| `sfx.py` | Places sound effects from a cue sheet and mixes them |
| `make_lut.py` | Builds the cinematic grade as a .cube LUT |
| `master.sh` | Two-pass loudness master to -14 LUFS, true peak -1.5 dB |
| `build.py` | Assembles the whole edit from one `edit.json`: clips, transitions, moves, overlays, grade, captions, music, effects, master |
| `qa.py` | Quality gate: PASS / WARN / FAIL on size, loudness, peaks, dead air, black and frozen frames |
| `thumbnail.py` | Finds the strongest frame and sets a cover title |

Also inside: four ready-made looks in `styles/`, four motion scenes in `assets/motion/`, and a full example plan in `examples/`.

## Rules Recut follows

Copy the craft, never the content. Stills before renders. No paid AI generation without a go-ahead. Nothing that looks AI-made. Real, licensed assets only.

## Licence

MIT. Fonts, music and footage you use with it keep their own licences.

Made by [@Romeo_Onchain](https://x.com/Romeo_Onchain). An independent project, not made or endorsed by Anthropic.

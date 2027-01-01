# ZERO PING — 4K Zero-Lag Video Editing Skill

An AI agent skill for creating high-energy, ultra-crisp **4K 60fps** video editing plans, director scripts, and **Remotion** workflows for any content type (talking-head, educational, tech tutorials, reels, shorts, and long-form videos).

## Features

- **Hybrid 4K 60fps Standards**: Auto-switches between `2160x3840` (9:16 Vertical) and `3840x2160` (16:9 Horizontal).
- **Signature Look (Obsidian Cyan)**: Deep dark canvas (`#0A0A0F`), Electric Cyan (`#00F0FF`), Neon Amber (`#FFB800`), animated micro-grid, and subtle film grain.
- **Zero-Lag Transitions**: Snappy spring physics, punch-in zooms, whip-slides, and micro RGB glitch cues.
- **Color Grading & Split-Screen Comparisons**: `Rec.709` contrast baseline with protected skin tones and glowing cyan divider wipes for Before/After clips.
- **Karaoke Highlight Captions**: Clean mixed typography (`BalooDa2-ExtraBold` for Bangla + `Inter`/`JetBrains Mono` for English/Numbers).
- **Interactive Workflow**: Presents a beat-by-beat Director Edit Plan first, then generates `plan.json` and Remotion TSX code after approval.
- **Audio Mastering**: Auto-ducked BGM (`-18` to `-22 dB`), voice peaks near `-1 dB`, and `-14 LUFS` target loudness.

## How to Use

1. Copy `SKILL.md` into your AI agent's skills directory.
2. Prompt your assistant with:
   > *"Create a 4K vertical edit plan using ZERO PING style for this script: [paste your script]"*

## Recommended Toolchain

- **Remotion** — Code-driven 4K motion graphics rendering
- **Whisper** — Word-level caption timestamps
- **FFmpeg** — Color matching, audio normalization, and final export

## License

MIT License
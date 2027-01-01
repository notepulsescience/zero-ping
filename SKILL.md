---
name: zero-ping
description: Create high-energy, ultra-crisp 4K video editing plans, director scripts, and Remotion code workflows for any content type (talking-head, educational, tech, reels, shorts, or long-form). Use when the user asks to plan, direct, edit, script, or generate Remotion code/timelines using ZERO PING style, wants 4K zero-lag motion graphics, or mentions "zero ping" or "ZERO PING".
---
# ZERO PING

A high-precision, zero-latency 4K video editing and direction skill designed for all content types (educational, talking-head, tech tutorials, reels, shorts, and long-form videos). Built around code-driven motion graphics (Remotion), crisp multilingual typography (Bangla/English), dynamic transitions, and tight sound-synced pacing.

## When to Use

- The user wants to create an edit plan (`plan.json`), director script, or Remotion component for any video.
- The user asks for a "ZERO PING" style edit or wants a fast, crisp, 4K-ready video workflow.
- The user provides a script, transcript, or topic and wants visual cues, SFX/music timing, color grading, and motion graphics direction.

## Signature Look & Style Rules

Apply the **ZERO PING** visual and audio identity to every video:

- **Hybrid Aspect Ratio (Auto-Switch)**: Default to `2160 x 3840` (9:16 Vertical) for Reels/Shorts/TikTok, or `3840 x 2160` (16:9 Horizontal) for YouTube/tutorials/long-form, both strictly at `60 fps`.
- **Zero Dead Air Pacing**: Keep visuals moving with a change (zoom, B-roll, callout card, or text pop) every 1.5 to 3 seconds. Cut all filler pauses cleanly.
- **Color Palette (Obsidian Cyan)**:
  - Primary Canvas: Deep Obsidian Dark (`#0A0A0F`)
  - Primary Accent: Electric Cyan (`#00F0FF`)
  - Highlight Accent: Neon Amber (`#FFB800`)
  - Clean Text: Off-White (`#F4F4F9`)
- **Typography & Captions (Mixed + Karaoke)**:
  - Bangla headings & captions: `BalooDa2-ExtraBold`
  - English/Numbers/Tech labels: `Inter` or `JetBrains Mono`
  - Use **Karaoke Highlight** style: display 2 to 4 words per burst on a frosted dark pill background, highlighting the active spoken word in Electric Cyan (`#00F0FF`) or Neon Amber (`#FFB800`).
- **Background Design**: Never leave backgrounds flat. Layer a Deep Obsidian base (`#0A0A0F`) with a subtle animated micro-grid or dot matrix (`6-8%` opacity), soft radial corner glows in Cyan/Amber (`12%` opacity), and light film grain (`2-3%`) for 4K depth and zero banding.
- **Transitions (Zero-Lag)**: Avoid slow linear fades. Use snappy spring animations (`damping: 14, stiffness: 180`), J-cuts/L-cuts, camera punch-ins (`1.0x` to `1.08x`), crisp whip-slides (`0.2s-0.3s`), and micro RGB glitch/cyan light sweeps exclusively on major topic shifts or hooks.
- **Color Grading & Matching**: Standardize footage to crisp `Rec.709` contrast (`+12%` contrast, `+5%` saturation, deep rich blacks, subtle cool cyan tint in shadows, protected natural skin tones). When comparing two clips, setups, or states (Before vs. After), use a clean vertical split-screen wipe with a glowing cyan divider line and high-contrast labels.
- **Audio Design & Mastering**: Pair every visual transition with subtle micro-SFX (soft whoosh, pop, digital tick, riser). Keep background music auto-ducked to `-18 dB` to `-22 dB` under speech, voice peaks near `-1 dB`, and master final output to `-14 LUFS`. If the user provides custom `sfx/` or `music/` filenames, map cues strictly to those files.

## 4K Technical Standards

Always configure outputs, Remotion compositions, and FFmpeg exports for true 4K quality:

- **Vertical (Reels / Shorts)**: `2160 x 3840` at `60 fps`
- **Horizontal (YouTube / Long-form)**: `3840 x 2160` at `60 fps`
- **Remotion Export Command**: `npx remotion render src/index.ts <CompositionId> out/video-4k.mp4 --codec=h264 --crf=16 --pixel-format=yuv420p`
- **Recommended Toolchain**: Remotion (rendering), AI CLI (code & planning), Whisper (word-level timestamps), FFmpeg (color/audio normalization & final mastering).

## Workflow Steps (Interactive Step-by-Step)

1. **Analyze Content & Format**: Determine aspect ratio (9:16 or 16:9), target duration, and craft a sharp 0-3 second visual + audio hook.
2. **Present the Director Edit Plan First**: Deliver a clean beat-by-beat table covering timestamps, on-screen text, camera motion, background state, transition type, color/comparison cues, and exact SFX/music cues.
3. **Wait for Approval, Then Generate Code/JSON**: Once the user confirms or adjusts the plan, generate the ready-to-run **4K Remotion React/TSX code** and/or machine-readable **`plan.json`**.
4. **Verify 4K Readiness**: Confirm resolution, `60 fps`, font loading, and crisp 4K contrast ratios.

## Gotchas

- Never default to 1080p or 30fps unless the user explicitly asks to downgrade; always target 4K 60fps.
- Avoid cluttered screens with too much text at once. Break sentences into high-impact visual bursts.
- Always explain why a specific transition, color shift, or SFX is placed at a beat so the pacing feels intentional rather than random.
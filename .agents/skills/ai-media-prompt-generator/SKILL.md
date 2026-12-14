---
name: ai-media-prompt-generator
description: >-
  Generate and migrate production-ready image and video prompts strictly following
  official specifications for MiniMax H3 (Video & Image), MOSS-Image (Caption &
  Native JSON Layout), and Krea 2 (Natural-Language & Migration Rules). Use when
  the user asks to write, expand, optimize, or migrate prompts for MiniMax H3 /
  MiniNex H3, MOSS-Image, or Krea 2.
---

# AI Media Prompt Generator

Generate or migrate image and video prompts strictly adhering to each model's official documentation.

## Workflow

1. **Identify Target Model & Task**:
   - **MiniMax H3 Video** (`T2VA`, `I2VA`, `FL2VA`, `L2VA`, `Ref2VA`) → Read `references/minimax-h3-video.md`
   - **MiniMax H3 Image** (`Text-to-Image`, `Image Edit / Multi-Reference`) → Read `references/minimax-h3-image.md`
   - **MOSS-Image** (`Caption`, `Img2Img`, `Native JSON Layout`) → Read `references/moss-image.md`
   - **Krea 2** (`Text-to-Image`, `Prompt Expansion`, `Style Reference`, `Prompt Migration` from SD/MJ/Flux/Krea 1) → Read `references/krea-2-migration.md`
   - If the user asks for multiple models at once or doesn't specify one, ask or generate side-by-side variants tailored to each requested model.

2. **Collect Minimal Missing Inputs** (only ask when a missing fact would make the prompt wrong):
   - Video: target duration (4–15s or 4–30s), aspect ratio, whether reference images/videos/audio exist, and exact dialogue/lyrics.
   - Image: intended deliverable/medium, aspect ratio (or exact `W×H` multiples of 16 for MOSS Layout), exact text to render, and reference image roles.
   - Resolve ordinary visual/creative gaps yourself with concrete, visible details.

3. **Draft Using Official Rules**:
   - **Language**: Write descriptive prose and structural fields in **English**. Preserve dialogue, lyrics, and visible on-screen text verbatim in their **original language** inside quotes or `<d>` tags.
   - **Concrete Visuals Over Buzzwords**: Replace abstract words (`"cinematic"`, `"beautiful"`, `"8k"`, `"masterpiece"`, `"premium"`) with observable details (lighting source/color, materials, lens/framing, motion, instrumentation).
   - **Read the model's reference file** via `get_skill_resources` before finalizing to ensure exact field names, tags, JSON schemas, and token/duration budgets are preserved.

4. **Deliver**:
   - Output the ready-to-paste prompt in a clean code block, followed by recommended model settings (aspect ratio, steps, CFG, resolution/duration) when applicable.
   - For Krea 2 migrations, briefly note what legacy syntax (tags, weights, negative prompts) was converted.

## Quick Reference Matrix

| Model | Media | Core Prompt Format | Text Rendering | Negative Prompt | Key Official Constraint |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MiniMax H3 Video** | Video + Audio | Base: 3 fields (`integrated_multimodal_description`, `overall_soundscape`, `non_diegetic_music`); Ref2VA: 6 sections | Double quotes `"..."` | N/A | Exact alignment line for I2VA/FL2VA/L2VA; `<Subject N>`, `(S1)`, `<d>[Lang]...</d>`; BGM uses instruments/tempo, not mood words |
| **MiniMax H3 Image** | Image (T2I / Edit) | Flowing English paragraphs (Edit: 1 paragraph) + `Aspect ratio: W:H` | Double quotes `"..."`; explicitly say `"The image contains no text, letters or numbers."` if none | N/A | Task before style, layout before details; `<Picture N>` roles + explicit preservation list; ratio `1:3`–`3:1` |
| **MOSS-Image** | Image (T2I / Layout) | Natural-language caption OR single-line JSON (`summary` + `items`) | Double quotes `"..."` or `text` item in JSON | Short list (`worst quality, bad anatomy, watermark, jpeg artifact`) | Prompt Enhance **OFF**; `steps >= 50`, `CFG 3.0–6.0`, `shift 5.0`, `SLG layer 22`; JSON uses `yxyx` + `abs_centralized` |
| **Krea 2** | Image (T2I / Style) | Single cohesive natural-language paragraph (or 2-paragraph subject + visual treatment) | Double quotes `"..."` | **None** (not supported officially; use Moodboard `Avoids` or positive phrasing) | Qwen3-VL encoder (**≤ 507 tokens / ~350–380 words**); NO tag soup, NO `(weight:1.2)` syntax; Turbo: 8 steps, CFG 0/1 |

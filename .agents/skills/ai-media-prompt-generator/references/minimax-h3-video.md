# MiniMax H3 Video Official Prompt Specification

Based on MiniMax-AI/MiniMax-H3 official guides (`VIDEO_PROMPT_WRITING_GUIDE_base_en.md` and `VIDEO_PROMPT_WRITING_GUIDE_ref_en.md`).

## 1. Supported Modes & Settings
- **Base Modes**:
  - `T2VA`: Text-to-Video+Audio (no image alignment line).
  - `I2VA`: First-frame image-to-video.
  - `FL2VA`: First-and-last-frame interpolation (usually single shot).
  - `L2VA`: Last-frame convergence (infer plausible earlier state).
- **Full-Reference Mode (`Ref2VA`)**: Up to 9 images, 3 videos, 3 audio clips (max **12 files total**).
- **Aspect Ratios**: `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`.
- **Duration**: `4–15s` (1080P/2K) or `4–30s` (480P/768P). Match timeline timestamps strictly to requested duration.

---

## 2. Base Modes Format (`T2VA / I2VA / FL2VA / L2VA`)

### Part 1: Alignment Instruction (First line, followed by one blank line; omit for T2VA)
- **I2VA**:
  `For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.`
- **FL2VA** (`N` = final shot index, `S.SS` = duration to 2 decimals, e.g. `8.00`):
  `How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.`
- **L2VA**:
  `How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.`

### Part 2: Three Core Fields (Exact field names & order)
```text
integrated_multimodal_description: [Shot 1] <Style>, <initial composition & subject/action/camera/dialogue>... [Shot 2] At 00:05.000, the camera cuts to...
overall_soundscape: <1–4 English sentences summarizing ambient sound, physical action sounds, and non-verbal human sounds. Use N/A only if complete silence is requested.>
non_diegetic_music: <1–3 English sentences describing audience-only BGM by instrumentation, tempo, rhythm, and dynamics. No abstract mood words. Use N/A if none.>
```

---

## 3. Full-Reference Mode (`Ref2VA`) Six-Section Format

Preserve exact lowercase field names and order:
1. `subject_definitions:` — One line per tracked reference label:
   - `<Subject N>`: Reusable visible content (people, animals, objects, scenes, clothing, props, styles, actions). Cite source asset if needed (e.g., `<Subject 1> is the young woman in <Picture 1>...`).
   - `<Picture N>`: Standalone entry ONLY when used as a concrete frame anchor (first/last/keyframe/storyboard).
   - `<Video N>`: Whole-video editing, continuation, or structural/rhythm reference.
   - `<Audio N>`: Standalone audio or enabled synchronized track (`<Audio 1> is the voice-timbre reference for <Subject 1> (S1).`). Numbered independently of `<Video N>`.
2. `summary:` — Start with square-bracketed task-type prefix (combine with `+`, no duplicates):
   - `[keyframe completion]`, `[reference generation]`, `[video editing]`, `[video continuation]`, `[audio reuse]`, `[audio reference]`
   - For video editing, start after prefix with: `The target video is an edited version of <Video 1>.`
3. `retention_analysis:` — One line per label from `subject_definitions` (do NOT write `(Sx)` here):
   - Visual markers: `fully_preserved`, `partially_preserved`, `attribute_transfer`, `weak_reference`
   - Audio markers: `fully_copy`, `partially_copy`, `reference`, `weak_reference`
   - Example: `<Subject 1> (appears in [Shot 1], [Shot 2]): fully_preserved - ...`
4. `detailed_description:` — Establish overall style in 1–2 English sentences **before** `[Shot 1]`. Normally **350–500 English words** for generation tasks. Insert `<Subject N>`, `<Picture N>`, `<Video N>`, `<Audio N>` naturally at first appearance.
5. `overall_soundscape:` — Cite copied/referenced ambience from `<Audio N>` if applicable.
6. `non_diegetic_music:` — Cite copied/referenced score from `<Audio N>` if applicable.

---

## 4. Shared Syntax Rules (Base & Ref2VA)

- **Shots & Cuts**:
  - `[Shot 1]` has **no** timestamp.
  - Later shots: `[Shot 2] At 00:03.500, the camera cuts to...` (or `the shot cuts to`, `the shot transitions to`, `the shot changes to`, `the shot switches to`).
- **Camera Motion** (write as natural English action inside the shot):
  - **Motion type**: `Zoom In / Zoom Out`, `Push In / Pull Out`, `Pan Left / Pan Right`, `Truck Left / Truck Right`, `Tilt Up / Tilt Down`, `Pedestal Up / Pedestal Down`, `Arc Shot`, `Tracking Shot`, `Static Shot`, `Shake Slightly / Shake Strongly`, `POV`, `Roll Clockwise / Roll Counterclockwise`.
  - **Amplitude** (omit if medium): `with small amplitude` / `with large amplitude`.
  - **Speed** (omit if normal): `at slow speed` / `at fast speed`.
- **Speakers & Dialogue**:
  - Assign stable IDs `(S1)`, `(S2)`, `(S1,S2)`. In Ref2VA, write `<Subject N> (S1)`.
  - Format: `<Speaker description> (S1) says: <d>[English] Exact spoken words.</d>` (keep original language inside `<d>`).
  - **Voiceover**: Use exact phrase `says in an off-screen voiceover` and immediately state `while his/her lips remain completely closed`.
  - **Cut/End**: Use `<scenetrans>` for dialogue crossing a cut (plus continuity phrase like `carries over from the previous shot`); use `<cutoff>` when truncated by video end.
- **On-Screen Text**: Wrap visible signs/subtitles/neon text in double quotes `"..."` in original language without translation.

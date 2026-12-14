# Krea 2 Official Prompting & Migration Requirements

Based on `krea-ai/krea-2` official repository (`docs/prompting.md`, `docs/expansion.txt`) and Krea official documentation/changelog.

## 1. Prompt Migration Rules (From SDXL / Midjourney / Flux.1 / Krea 1 → Krea 2)

When migrating legacy prompts to Krea 2, apply all of the following transformations:
1. **Tag Soup → Natural-Language Prose**:
   - Krea 2 uses **Qwen3-VL** as its text encoder (not CLIP/T5). Convert comma-separated keyword lists (`"girl, red dress, 8k, masterpiece, best quality, bokeh"`) into flowing, grammatical English sentences.
2. **Strip Quality Buzzwords & Weighting Syntax**:
   - Remove `"8k"`, `"4k"`, `"masterpiece"`, `"best quality"`, `"ultra detailed"`, `"trending on artstation"`. Replace with concrete visual details (lighting, lens, material, texture).
   - Remove weighting syntax such as `(word:1.2)` or `((word))` and Midjourney flags (`--ar`, `--v`, `--stylize`, `--no`). Express emphasis through word order (front-load critical subject/camera cues) and natural phrasing.
3. **No Official Negative Prompt**:
   - Krea 2 has **no native negative prompt** field (especially Turbo at CFG 0.0/1.0). Rewrite negative constraints positively (e.g., `"no clouds"` → `"a clear, cloudless blue sky"`), or place exclusions into a **Moodboard `Avoids`** list. (In local ComfyUI, NAG/NegPiP nodes are third-party workarounds.)
4. **Respect the Token Budget (≤ 507 Tokens / ~350–380 Words)**:
   - Krea 2 has a hard **507-token** conditioning ceiling (~350–380 English words). Keep prompts concise and dense; never exceed ~350 words or the tail will be silently truncated.
5. **Typography**:
   - Wrap exact words to render in double quotes `"..."` (e.g., `a neon sign reading "OPEN LATE"`).
6. **Ecosystem & API Migration Notes**:
   - `Flux.1 Krea` and `Flux Realtime` are retired → migrate to **Krea 2** (`Turbo` / `Medium` / `Large`) or **Krea 3**.
   - Fal.ai SDK: migrate `@fal-ai/serverless-client` → `@fal-ai/client`.
   - If using **Krea 3 API** alongside Krea 2: migrate `thinking_mode` values `instant` → `fast`, `medium` → `high`, `max` → `ultra`.

---

## 2. Official `expansion.txt` 9 Rules (When Expanding Prompts for Krea 2)

1. **Faithfulness First**: Preserve all original subjects, actions, colors, and spatial relationships. Do not invent new objects, props, characters, or animals unless clearly implied.
2. **Practical T2I Structure**: Group each subject with its own attributes and actions; use grounded phrasing for poses, interactions, and spatial layout.
3. **Style Planning Stays Internal**: Do not emit planning tags, headers, or wrappers in the final prompt.
4. **Text Rendering**: Specify exact visible text clearly inside double quotes `"..."`.
5. **Avoid Over-Specification**: Do not invent hyper-specific clothing, colors, or materials unless the user's input supports them.
6. **Single Cohesive Paragraph**: Output **one cohesive paragraph** (or 2 clean prose paragraphs: Subject/Backdrop + Visual Treatment). No bullets, JSON, or markdown inside the prompt.
7. **Respect Existing Detail**: If the user's prompt is already detailed, lightly polish rather than rewriting from scratch.
8. **Respect the Human Form**: Treat depictions of people with dignity; assume normal clothing coverage.
9. **Preserve User Medium**: Honor explicit mediums (`"photo of"`, `"illustration of"`, `"painting of"`, `"3D render of"`) without pivoting to another medium.

---

## 3. Krea 2 Three-Layer Workflow & Variants
- **Exploration Mode**: Start deliberately vague (`"a cat riding a bicycle"`) to sample Krea 2's built-in visual diversity, then narrow down with a specific style/medium hint.
- **Style References**: Attach up to **4 reference images** with per-image strength sliders to transfer look/mood without content leakage.
- **Moodboards**: Curated image sets analyzed into `Taste profile`, `Keywords`, and `Avoids`.
- **Model Variants & Official Settings**:
  - **Krea 2 Turbo**: `8 steps`, `CFG 0.0 / 1.0`, `timestep-shift (mu) 1.15`, up to `2K` resolution. Best for rapid exploration & expressive styles.
  - **Krea 2 Medium**: Expressive illustrations and graphic design.
  - **Krea 2 Large**: Highest style-transfer fidelity.
  - **Krea 2 RAW (Base)**: `52 steps`, `CFG 3.5`, up to `1024px`. Undistilled base for LoRA training/fine-tuning.

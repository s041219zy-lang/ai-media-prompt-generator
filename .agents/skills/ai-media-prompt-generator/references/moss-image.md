# MOSS-Image Official Prompt Specification

Based on OpenMOSS/MOSS-Image official documentation (`USERGUIDE.md`, `skills/moss-image-prompt-enhancer/SKILL.md`, `references/layout.md`) and ComfyUI/Mage Space official guides.

## 1. Two Deliverable Modes
1. **Caption Mode** (default for scenes, portraits, illustrations, and Img2Img):
   - Cohesive English prose (up to 4,096 tokens). Describe everything: subject & action, setting, camera/framing, medium, lighting (by source & color), materials, palette, and mood.
   - **Text in Image**: Put exact words in double quotes `"..."` in their original language with placement and typography style (e.g., `a chalkboard sign by the door that reads "FRESH COFFEE $3" in white hand-lettered capitals`). Use `\n` or actual line breaks for exact multi-line breaks.
   - **Negative Prompt**: Optional short list for artifacts:
     `worst quality, bad anatomy, watermark, jpeg artifact` (or `nsfw, worst quality, bad anatomy, watermark, jpeg artifact`). Only takes effect when `CFG > 1.0`.
   - **Prompt Enhance**: Leave **OFF** — detailed MOSS-Image prompts perform worse when an enhancer appends random words.
   - **Character Consistency**: MOSS-Image takes no character reference inputs. Write a fixed word-for-word character description (age, build, face, hair, clothing) and reuse it verbatim across prompts with a fixed seed.
   - **Starting from a Picture (Img2Img)**: Prompt must still describe the **entire finished picture**, not an edit instruction (`"Make the sky pink"` fails; describe the full scene under a pink sky).

2. **Native JSON Layout Mode** (for posters, multi-panel layouts, infographics, precise text/object placement):
   - **Model-Facing Compiled JSON Format** (one compact line, passed directly as `prompt`):
     - `summary`: `{ "caption": "<overall scene and style>", "meta": [...], "canvas": "single" | "multi_panel" | "collage" }`
     - `items`: flat array of `{ "label": "object" | "character" | "text", "caption": "<appearance/typography>", "bbox": [y_min, x_min, y_max, x_max], "text": "<exact string for text items>" }`
     - `bbox_format`: `"yxyx"` — **`[y_min, x_min, y_max, x_max]`** (Y comes FIRST!).
     - `bbox_coord_space`: `"abs_centralized"` — **Absolute pixel coordinates with canvas center `(0, 0)` as origin** (`x` right, `y` down).
       - Conversion from top-left `[x1, y1, x2, y2]` on `W × H` canvas:
         `[y1 - H/2, x1 - W/2, y2 - H/2, x2 - W/2]`
       - Example for `1024×1024`: each axis ranges from `-512` to `+512`.
     - Do **not** include `width`, `height`, `id`, `children`, or `parent` in the compiled model-facing JSON; state `W × H` outside the prompt.

## 2. Official Recommended Inference Settings
- **Dimensions**: Positive multiples of **16** (recommended total pixels: 1M, 1.5M, or 2M; extrapolates from `512×512` to 2K/4M).
- **Steps**: `>= 50` (official Base/SFT default `50`; ComfyUI template fast preset uses `25` with `er_sde`).
- **CFG Scale**: `3.0` default (recommended `3.0–6.0`; raise toward `4.0–6.0` for short prompts).
- **Sampler & Shift**: `euler`, `sigma_shift = 5.0` (do not leave at default `1.73`).
- **SLG (Skip Layer Guidance)**: Layer `22` (0-indexed; layers 22, 24, 26 improve quality; disabling SLG looks more realistic but may collapse fine detail).
- **Checkpoint**: Prefer `MOSS-Image-SFT` for inference and text/layout accuracy; use `MOSS-Image-Base` for fine-tuning/LoRA training.

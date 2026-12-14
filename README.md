# AI Media Prompt Generator

An agent skill for writing, expanding, optimizing, and migrating production-ready image and video prompts that follow each model's official prompting specification — instead of generic tag soup.

基于 MiniMax H3、MOSS-Image 与 Krea 2 的官方文档与迁移规范制作的 Agent 技能：生成、扩写、优化和迁移可直接使用的图片 / 视频提示词。

## Supported models

| Model | Tasks | What the skill enforces |
| --- | --- | --- |
| **MiniMax H3 Video** | T2VA, I2VA, FL2VA, L2VA, Ref2VA | The exact multimodal fields and alignment lines, `<Subject N>` / `(S1)` / `<d>[Lang]…</d>` conventions, and music described by instrumentation and tempo rather than mood words |
| **MiniMax H3 Image** | Text-to-image, image edit, multi-reference | Flowing-paragraph structure, task before style, layout before details, `<Picture N>` roles with an explicit preservation list |
| **MOSS-Image** | Caption, img2img, native JSON layout | Natural-language captions or single-line JSON (`summary` + `items`), `yxyx` coordinates, and the recommended sampling settings |
| **Krea 2** | Text-to-image, prompt expansion, style reference, migration from SD / Midjourney / Flux / Krea 1 | One cohesive natural-language paragraph within the encoder token budget; legacy tags, weights, and negative prompts converted to positive phrasing |

## How it works

1. Identify the target model and task, then load only that model's reference file.
2. Ask only for missing facts that would make the prompt wrong (duration, aspect ratio, reference roles, exact dialogue or on-screen text).
3. Draft in English with concrete, observable detail — lighting source and color, materials, lens and framing, motion — while preserving dialogue, lyrics, and visible text verbatim in their original language.
4. Deliver a ready-to-paste prompt plus the recommended model settings (aspect ratio, steps, CFG, resolution or duration) where they apply. For Krea 2 migrations, it also notes what legacy syntax was converted.

## Installation

Clone the repository:

```bash
git clone https://github.com/s041219zy-lang/ai-media-prompt-generator.git
```

Then either open the cloned folder in your agent app / IDE / CLI so it loads `.agents/skills/ai-media-prompt-generator` automatically, or copy that skill folder into your agent's global skills directory to use it across projects. On Windows with Antigravity, the global location is `%USERPROFILE%\.gemini\config\skills\`.

## Example requests

- "Write a MiniMax H3 Ref2VA prompt for a 10-second vertical product video; the reference image is the product, and the voiceover line is …"
- "Migrate this Stable Diffusion tag prompt to Krea 2 natural language, keeping the same composition."
- "Generate a MOSS-Image native JSON layout for a 16:9 poster with the headline text in the top third."
- "Turn this idea into a MiniMax H3 image-edit prompt that changes only the background and preserves the subject exactly."

## Repository structure

```text
.agents/skills/ai-media-prompt-generator/
├── SKILL.md                        # Workflow, routing rules, quick-reference matrix
└── references/
    ├── minimax-h3-video.md         # MiniMax H3 video spec (T2VA / I2VA / FL2VA / L2VA / Ref2VA)
    ├── minimax-h3-image.md         # MiniMax H3 image spec (T2I / Edit)
    ├── moss-image.md               # MOSS-Image spec (Caption / Native JSON Layout)
    └── krea-2-migration.md         # Krea 2 prompting and migration rules
```

## Contributing

Corrections against the official model documentation are welcome: open an issue citing the official source, or send a pull request that updates the relevant reference file and the quick-reference matrix in `SKILL.md` together.

## License and attribution

The original skill workflow and documentation in this repository are released under the [MIT License](LICENSE). MiniMax, MOSS-Image, and Krea are trademarks of their respective owners; this is an independent community project and is not affiliated with or endorsed by them. Any excerpts or summaries of official model documentation remain subject to their owners' terms.

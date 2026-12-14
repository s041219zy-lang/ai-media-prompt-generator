# MiniMax H3 Image Official Prompt Specification

Based on MiniMax-AI/MiniMax-H3-Image official guide (`skills/h3-image-prompt-writing/SKILL.md`).

## 1. Core Writing Rules
1. **Task Before Style**: Open with what the image is and what it is for, then the main subjects and their state/action. Style comes after.
2. **Layout Before Details**: Specify subject count, positions (left/right, foreground/background), viewpoint, and empty space. For dense layouts (posters, infographics, UI), name regions first, then fill each one.
3. **Style Through Visible Details**: Describe color, material, light source, and texture (e.g., `"soft side light, brushed-metal reflections, generous white space"`) rather than vague quality words (`"premium"`, `"high-end"`, `"8k"`).
4. **Grids**: Always write `"2 rows and 3 columns"` or `"3×3 (rows × columns)"` — never ambiguous `"2×3"`. Address cells as `"row 2, column 1"`.

## 2. Text, Letters, and Data
- **Quote Every Visible Word**: Wrap exact text in double quotes `"..."` in its original language and spacing, specifying position, size hierarchy, and line breaks.
- **No Text Rule (T2I)**: If no text should appear, explicitly append:
  `The image contains no text, letters or numbers.`
- **No Extra Text (Edit)**: Explicitly state that no other lettering is added so existing source text is preserved.
- **Charts & Data**: Give exact values, units, relationships, and time ranges; mark illustrative data as illustrative.

## 3. Reference Images & Editing (Up to 16 Images)
- Refer to uploaded images in order as `<Picture 1>`, `<Picture 2>`, ...
- **Edit Prompt Structure** (single English paragraph):
  1. **Source definitions** (`<Picture 1>` shows...)
  2. **Target & each source's role** (what each image contributes, what stays vs. what changes; if only borrowing color, state shape/material are not borrowed)
  3. **Changed details & preservation list** (locate target by position/features, describe finished state and what fills removed areas, and explicitly name what stays fixed: `"the cup on the left becomes blue; its shape, material, position and size stay the same."`)

## 4. Output Format
Write the description in English (keeping rendered text in its original language):
- **Text-to-Image**: One or more flowing paragraphs.
- **Image Editing**: One single paragraph.
- **Aspect Ratio**: `width:height` between `1:3` and `3:1` (keep input's ratio for framing-preserving edits).

```text
<the prompt>
```
Aspect ratio: 3:4

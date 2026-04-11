# Transcription to PPTX Skill — Design Spec

**Date:** 2026-04-08
**Status:** Approved

---

## Overview

A Claude Code skill that automatically detects when a video/lecture transcription is pasted and converts it into a beautifully designed PPTX presentation for study and review purposes.

---

## File Structure

```
~/.claude/plugins/local/transcription-to-pptx/
└── skills/
    └── transcription-to-pptx/
        ├── SKILL.md                  ← Main: workflow + references to helper docs
        ├── detection.md              ← How to detect transcriptions in messages
        ├── structure-extraction.md   ← How to extract structure and generate slides
        └── slide-design.md           ← Visual design guidelines and color palettes
```

The skill is added as a user-level skill via the local plugin directory. No `plugin.json` required.

---

## Trigger Detection

The skill activates when **any one** of the following conditions is met:

### Explicit Detection
The message starts with one of:
- `תמלול:` / `תמלול -`
- `transcription:` / `transcript:`

### Automatic Detection
The message meets **all** of these criteria:
- Length > 500 words
- Contains transcription-typical patterns: filler words ("אה", "אמ", "יעני"), repetitions, or timestamps (`[00:12]`, `00:12:34`)
- No programming code
- No explicit instructions to Claude

### Activation Behavior
When triggered, Claude immediately announces:
> "זיהיתי תמלול. יוצר מצגת..."

No clarifying questions before starting.

---

## Structure Extraction

### Slide Count by Transcription Length

| Transcription Length | Slide Count |
|----------------------|-------------|
| Up to 2,000 words    | 5–8         |
| 2,000–5,000 words    | 8–15        |
| 5,000–10,000 words   | 15–25       |
| Over 10,000 words    | 25–40       |

### Fixed Presentation Structure

1. **Title slide** — lecture name + date (if found in transcription)
2. **Table of contents** — list of main topics
3. **Content slides** — one or more per topic
4. **Summary slide** — 3–5 key takeaways from the entire lecture

### Content Slide Structure

```
[Slide Title — identified from topic/chapter]
  • Main point
      ↳ Example / detail / explanation from the lecture
  • Main point
      ↳ Example / detail
```

### Merge / Split Rules

- Topic with fewer than 3 points → merge with adjacent topic
- Topic with more than 6 points → split into two slides, second titled "[Title] (המשך)"

### Structure Preservation

The skill preserves the original lecture structure (chapters, topics, transitions) as the primary guide, but applies merge/split rules where needed for readability.

---

## Visual Design

### Generation Method

pptxgenjs — created from scratch, no template required.

### Color Palette Selection

Claude selects a palette based on the lecture subject from a fixed list in `slide-design.md`:

| Subject Area              | Palette              | Colors                            |
|---------------------------|----------------------|-----------------------------------|
| Science / Technology      | Midnight Executive   | `1E2761` navy, `CADCFC` ice blue  |
| Business / Economics      | Charcoal Minimal     | `36454F` charcoal, `F2F2F2` white |
| Medicine / Biology        | Teal Trust           | `028090` teal, `00A896` seafoam   |
| History / Humanities      | Warm Terracotta      | `B85042` terracotta, `E7E8D1` sand|
| General / Unrecognized    | Midnight Executive   | (default)                         |

### "Sandwich" Dark/Light Structure

- Title slide + Summary slide → dark background, light text
- All content slides → light background, dark text

### Rotating Layouts

Layouts rotate across content slides to avoid repetition:
1. Single column with colored left-side accent bars
2. Two columns: bullets left, highlight box right
3. Cards layout — one card per main point

### Typography

| Element          | Font          | Size   | Style       |
|------------------|---------------|--------|-------------|
| Slide title      | Georgia Bold  | 36–40pt | Bold       |
| Main bullets     | Calibri       | 16pt   | Bold        |
| Details/examples | Calibri       | 13pt   | Regular, muted color |

### Output Location

Saved to the current working directory (the directory from which Claude Code was launched). Filename: `[lecture-name]-presentation.pptx` (derived from the detected title, slugified). If no title is detected: `lecture-YYYY-MM-DD.pptx` using today's date.

---

## Workflow

```
1. Detect transcription (explicit or automatic)
2. Announce: "זיהיתי תמלול. יוצר מצגת..."
3. Identify subject area → select color palette
4. Extract structure: title, topics, points, examples
5. Apply merge/split rules
6. Generate PPTX via pptxgenjs
7. QA: extract text with markitdown, visual check via subagent
8. Save to current working directory
9. Report: filename, slide count, palette used
```

---

## Quality Assurance

After generation, the skill runs a QA pass:
- Text extraction via `python -m markitdown output.pptx` to verify content completeness
- Visual inspection via subagent (convert to images, check for overlaps, overflow, contrast issues)
- Fix any issues found before declaring done

---

## Out of Scope

- Interactive structure approval step (by design — fully automatic)
- Support for non-lecture transcription types (interviews, podcasts) in v1
- Custom user-defined templates

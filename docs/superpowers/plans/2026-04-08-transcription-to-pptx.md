# Transcription to PPTX Skill — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a Claude Code skill that detects pasted lecture transcriptions and automatically generates a beautifully designed PPTX presentation for study and review.

**Architecture:** A local Claude Code plugin with 4 skill files. `SKILL.md` is the main entry point Claude reads when the skill activates; three reference files (`detection.md`, `structure-extraction.md`, `slide-design.md`) provide detailed guidance for each phase. When activated, Claude writes and runs a Node.js script using pptxgenjs to generate the PPTX.

**Tech Stack:** Claude Code skills (markdown), pptxgenjs (Node.js), python markitdown (QA), LibreOffice + pdftoppm (QA visual)

---

## File Map

| File | Responsibility |
|------|---------------|
| `~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/SKILL.md` | Entry point: trigger description, full workflow, file references |
| `~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/detection.md` | Exact rules for detecting explicit and automatic transcription triggers |
| `~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/structure-extraction.md` | Step-by-step guide to extract slide structure from transcription text |
| `~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/slide-design.md` | pptxgenjs code templates, color palettes, layout patterns |

---

### Task 1: Install Prerequisites

**Files:** None (system-level)

- [ ] **Step 1: Install pptxgenjs globally**

```bash
npm install -g pptxgenjs
```

Expected: `added N packages` — no errors.

- [ ] **Step 2: Install markitdown with pptx support**

```bash
pip install "markitdown[pptx]"
```

Expected: `Successfully installed markitdown-...`

- [ ] **Step 3: Verify pptxgenjs works**

```bash
node -e "const PptxGenJS = require('pptxgenjs'); const p = new PptxGenJS(); console.log('pptxgenjs ok, version:', p.version)"
```

Expected: `pptxgenjs ok, version: X.X.X`

---

### Task 2: Create Directory Structure

**Files:**
- Create: `~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/`

- [ ] **Step 1: Create the skill directory**

```bash
mkdir -p ~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx
```

Expected: no output (success).

- [ ] **Step 2: Verify**

```bash
ls ~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/
```

Expected: empty listing, no error.

---

### Task 3: Write detection.md

**Files:**
- Create: `~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/detection.md`

- [ ] **Step 1: Write the file**

```markdown
# Transcription Detection Rules

## Explicit Triggers

The user's message begins with one of these prefixes (case-insensitive, optional space after separator):

- `תמלול:`
- `תמלול -`
- `transcription:`
- `transcript:`

**Action:** Read `structure-extraction.md` and begin immediately. Do not ask questions.

## Automatic Detection

Activate when the message meets ALL of the following:

1. **Length:** More than 500 words.
2. **At least one transcription pattern:**
   - Hebrew filler words anywhere in text: `אה`, `אמ`, `יעני`, `נכון?`, `בעצם`
   - Timestamps: `[00:12]`, `[00:12:34]`, `(0:12)`, `00:12:34`
   - Speaker labels: lines like `[מרצה:]`, `[Speaker 1:]`, or `Name: text`
   - Many short fragmented lines (< 6 words) typical of spoken transcription
3. **No code blocks:** Message does not contain ` ``` ` or lines starting with `def `, `function `, `import `, `const `, `class `.
4. **No direct Claude instructions:** Message does not open with: `תסכם`, `תתרגם`, `תסביר`, `תנתח`, `summarize`, `translate`, `explain`, `analyze`.

**Action:** Read `structure-extraction.md` and begin immediately. Do not ask questions.

## When NOT to Activate

- Under 500 words with no explicit prefix
- Message opens with a direct instruction to Claude
- Contains code blocks
- Reads like a written document (dense paragraphs, no spoken patterns)
```

- [ ] **Step 2: Commit**

```bash
cd ~/.claude/plugins/local/transcription-to-pptx && git init && git add . && git commit -m "feat: add detection.md"
```

---

### Task 4: Write structure-extraction.md

**Files:**
- Create: `~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/structure-extraction.md`

- [ ] **Step 1: Write the file**

```markdown
# Structure Extraction Guide

## Step 1: Determine Slide Count Target

Count words in the transcription:

| Word Count   | Content Slides Target |
|--------------|-----------------------|
| < 2,000      | 3–6                   |
| 2,000–5,000  | 6–13                  |
| 5,000–10,000 | 13–23                 |
| > 10,000     | 23–38                 |

Total slides = content slides + title slide + TOC slide + summary slide.

## Step 2: Extract Title and Date

Scan the first 200 words for:
- Title signals: "הרצאה על X", "היום נדבר על X", "הנושא שלנו הוא X", "הקורס של X"
- Date signals: "תאריך:", "DD/MM/YYYY", "DD בחודש YYYY"

If no title found → use `"הרצאה"` as title, combine with date in filename.

## Step 3: Identify Topic Boundaries

Scan for spoken transition phrases that signal a new main topic:
- "עכשיו נדבר על...", "הנושא הבא הוא...", "בחלק הבא..."
- "אז, לגבי...", "בואו נעבור ל...", "רגע, נעצור פה..."
- Numbered sections: "ראשית", "שנית", "שלישית", "בנוסף"
- Large timestamp jumps (if present)

Group the entire transcription into N main topics matching the slide count target.

## Step 4: Extract Points Per Topic

For each topic, extract 2–6 main points:
- One point = one complete idea or claim from the lecture
- Immediately after each point, find the best example, detail, or explanation the lecturer gave

## Step 5: Apply Merge / Split Rules

- Topic with fewer than 3 points → merge into the nearest adjacent topic. Add the merged topic as a subtitle on that slide.
- Topic with more than 6 points → split into two slides. First slide: points 1–4. Second slide title: `"[Topic Name] (המשך)"`, points 5+.

## Step 6: Extract Summary Takeaways

From the full transcription, identify 3–5 key takeaways — the most important conclusions or ideas the lecturer emphasized (look for phrases like "הדבר החשוב ביותר", "לסיכום", "תזכרו ש...").

## Step 7: Output Internal Outline

Before generating PPTX, produce this internal outline (not shown to user):

```
Title: [detected title]
Date: [detected date or ""]
Subject area: [Science/Technology | Business/Economics | Medicine/Biology | History/Humanities | General]
Palette: [selected palette name]
Slides:
  [title slide]
  [TOC: topic1, topic2, ...]
  [content: Topic 1 — point1 (detail), point2 (detail), ...]
  [content: Topic 2 — ...]
  ...
  [summary: takeaway1, takeaway2, ...]
```

Then read `slide-design.md` and proceed to PPTX generation.
```

- [ ] **Step 2: Commit**

```bash
cd ~/.claude/plugins/local/transcription-to-pptx && git add . && git commit -m "feat: add structure-extraction.md"
```

---

### Task 5: Write slide-design.md

**Files:**
- Create: `~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/slide-design.md`

- [ ] **Step 1: Write the file**

````markdown
# Slide Design Guide

## Color Palettes

Select palette based on detected subject area:

| Subject Area            | Palette Name       | primary  | secondary | accent   | bg_light | text_muted |
|-------------------------|--------------------|----------|-----------|----------|----------|------------|
| Science / Technology    | Midnight Executive | 1E2761   | CADCFC    | FFFFFF   | F4F6FF   | 6B7A9F     |
| Business / Economics    | Charcoal Minimal   | 36454F   | F2F2F2    | 212121   | FAFAFA   | 8A9BA8     |
| Medicine / Biology      | Teal Trust         | 028090   | 00A896    | FFFFFF   | F0FAFA   | 5A9EA6     |
| History / Humanities    | Warm Terracotta    | B85042   | E7E8D1    | A7BEAE   | FAF9F3   | 9A7B78     |
| General (default)       | Midnight Executive | 1E2761   | CADCFC    | FFFFFF   | F4F6FF   | 6B7A9F     |

## PPTX Generation: Node.js Script Template

Claude writes this script to a temp file (e.g., `generate-slides.js` in the current working directory), fills in all variables from the extracted outline, then runs it.

```javascript
const PptxGenJS = require('pptxgenjs');
const pptx = new PptxGenJS();
pptx.layout = 'LAYOUT_WIDE'; // 13.33" × 7.5"

// ── Palette (fill from selected palette above) ──────────────────────────────
const P = {
  primary:    '1E2761',  // dark background for title/summary slides
  secondary:  'CADCFC',  // accent color, borders, bars
  accent:     'FFFFFF',  // text on dark backgrounds
  bg:         'F4F6FF',  // light background for content slides
  text:       '1E2761',  // main text on light backgrounds
  muted:      '6B7A9F',  // detail/example text
};

// ── Helpers ─────────────────────────────────────────────────────────────────
function darkSlide(title, subtitle) {
  const s = pptx.addSlide();
  s.background = { color: P.primary };
  s.addText(title, {
    x: 0.8, y: 2.2, w: 11.73, h: 1.6,
    fontSize: 40, bold: true, color: P.accent,
    align: 'center', fontFace: 'Georgia', rtlMode: true
  });
  if (subtitle) {
    s.addText(subtitle, {
      x: 0.8, y: 4.0, w: 11.73, h: 0.6,
      fontSize: 18, color: P.secondary,
      align: 'center', fontFace: 'Calibri', rtlMode: true
    });
  }
  return s;
}

function tocSlide(topics) {
  const s = pptx.addSlide();
  s.background = { color: P.bg };
  s.addText('תוכן עניינים', {
    x: 0.5, y: 0.3, w: 12.33, h: 0.7,
    fontSize: 28, bold: true, color: P.text,
    fontFace: 'Georgia', rtlMode: true
  });
  // divider line
  s.addShape(pptx.ShapeType.rect, {
    x: 0.5, y: 1.1, w: 12.33, h: 0.04, fill: { color: P.secondary }
  });
  topics.forEach((topic, i) => {
    s.addText(`${i + 1}. ${topic}`, {
      x: 1.0, y: 1.3 + i * 0.55, w: 11.33, h: 0.5,
      fontSize: 16, color: P.text,
      fontFace: 'Calibri', rtlMode: true
    });
  });
  return s;
}

// Layout A — Single column with left accent bar
function layoutA(title, points) {
  const s = pptx.addSlide();
  s.background = { color: P.bg };
  // accent bar
  s.addShape(pptx.ShapeType.rect, {
    x: 0.3, y: 0.2, w: 0.12, h: 7.1, fill: { color: P.secondary }
  });
  s.addText(title, {
    x: 0.7, y: 0.25, w: 12.13, h: 0.7,
    fontSize: 28, bold: true, color: P.text,
    fontFace: 'Georgia', rtlMode: true
  });
  s.addShape(pptx.ShapeType.rect, {
    x: 0.7, y: 1.05, w: 12.13, h: 0.04, fill: { color: P.secondary }
  });
  let y = 1.2;
  points.forEach(({ point, detail }) => {
    s.addText('• ' + point, {
      x: 0.7, y, w: 12.13, h: 0.45,
      fontSize: 16, bold: true, color: P.text,
      fontFace: 'Calibri', rtlMode: true
    });
    y += 0.45;
    if (detail) {
      s.addText('    ↳ ' + detail, {
        x: 0.7, y, w: 12.13, h: 0.38,
        fontSize: 13, color: P.muted,
        fontFace: 'Calibri', rtlMode: true
      });
      y += 0.42;
    }
    y += 0.08;
  });
  return s;
}

// Layout B — Two columns: bullets left, highlight box right
function layoutB(title, points, highlight) {
  const s = pptx.addSlide();
  s.background = { color: P.bg };
  s.addText(title, {
    x: 0.4, y: 0.25, w: 12.53, h: 0.7,
    fontSize: 28, bold: true, color: P.text,
    fontFace: 'Georgia', rtlMode: true
  });
  s.addShape(pptx.ShapeType.rect, {
    x: 0.4, y: 1.05, w: 12.53, h: 0.04, fill: { color: P.secondary }
  });
  let y = 1.2;
  points.forEach(({ point, detail }) => {
    s.addText('• ' + point, {
      x: 0.4, y, w: 7.5, h: 0.45,
      fontSize: 16, bold: true, color: P.text,
      fontFace: 'Calibri', rtlMode: true
    });
    y += 0.45;
    if (detail) {
      s.addText('    ↳ ' + detail, {
        x: 0.4, y, w: 7.5, h: 0.38,
        fontSize: 13, color: P.muted,
        fontFace: 'Calibri', rtlMode: true
      });
      y += 0.42;
    }
    y += 0.08;
  });
  // highlight box right
  s.addShape(pptx.ShapeType.rect, {
    x: 8.3, y: 1.2, w: 4.6, h: 5.8,
    fill: { color: P.primary }, line: { color: P.primary }
  });
  s.addText(highlight || '', {
    x: 8.5, y: 1.6, w: 4.2, h: 5.0,
    fontSize: 14, color: P.accent,
    fontFace: 'Calibri', rtlMode: true, valign: 'top', wrap: true
  });
  return s;
}

// Layout C — Cards (one card per point, up to 4 points)
function layoutC(title, points) {
  const s = pptx.addSlide();
  s.background = { color: P.bg };
  s.addText(title, {
    x: 0.4, y: 0.2, w: 12.53, h: 0.7,
    fontSize: 28, bold: true, color: P.text,
    fontFace: 'Georgia', rtlMode: true
  });
  s.addShape(pptx.ShapeType.rect, {
    x: 0.4, y: 1.0, w: 12.53, h: 0.04, fill: { color: P.secondary }
  });
  const cols = Math.min(points.length, 2);
  const rows = Math.ceil(points.length / cols);
  const cardW = cols === 2 ? 5.9 : 12.13;
  const cardH = rows === 1 ? 5.5 : 2.6;
  points.slice(0, 4).forEach((p, i) => {
    const col = i % cols;
    const row = Math.floor(i / cols);
    const x = 0.4 + col * (cardW + 0.33);
    const y = 1.15 + row * (cardH + 0.2);
    s.addShape(pptx.ShapeType.rect, {
      x, y, w: cardW, h: cardH,
      fill: { color: P.primary }, line: { color: P.primary }
    });
    s.addText(p.point, {
      x: x + 0.15, y: y + 0.15, w: cardW - 0.3, h: 0.55,
      fontSize: 15, bold: true, color: P.accent,
      fontFace: 'Calibri', rtlMode: true
    });
    if (p.detail) {
      s.addText(p.detail, {
        x: x + 0.15, y: y + 0.75, w: cardW - 0.3, h: cardH - 1.0,
        fontSize: 12, color: P.secondary,
        fontFace: 'Calibri', rtlMode: true, wrap: true
      });
    }
  });
  return s;
}

// ── Build slides ─────────────────────────────────────────────────────────────

// TITLE SLIDE (dark)
darkSlide('LECTURE_TITLE', 'LECTURE_DATE');

// TOC SLIDE
tocSlide(['TOPIC_1', 'TOPIC_2' /* ... */]);

// CONTENT SLIDES — rotate layouts A → B → C → A → B → C ...
const contentSlides = [
  { title: 'TOPIC_1', points: [{ point: 'POINT', detail: 'DETAIL' }], highlight: 'KEY_IDEA' },
  /* ... */
];

contentSlides.forEach((slide, i) => {
  const layout = i % 3;
  if (layout === 0) layoutA(slide.title, slide.points);
  else if (layout === 1) layoutB(slide.title, slide.points, slide.highlight);
  else layoutC(slide.title, slide.points);
});

// SUMMARY SLIDE (dark)
const summarySlide = pptx.addSlide();
summarySlide.background = { color: P.primary };
summarySlide.addText('סיכום', {
  x: 0.5, y: 0.3, w: 12.33, h: 0.7,
  fontSize: 32, bold: true, color: P.accent,
  align: 'center', fontFace: 'Georgia', rtlMode: true
});
summarySlide.addShape(pptx.ShapeType.rect, {
  x: 0.5, y: 1.1, w: 12.33, h: 0.04, fill: { color: P.secondary }
});
const takeaways = ['TAKEAWAY_1', 'TAKEAWAY_2', 'TAKEAWAY_3'];
takeaways.forEach((t, i) => {
  summarySlide.addText(`${i + 1}. ${t}`, {
    x: 1.0, y: 1.3 + i * 0.9, w: 11.33, h: 0.7,
    fontSize: 18, color: P.accent,
    fontFace: 'Calibri', rtlMode: true
  });
});

// ── Write file ───────────────────────────────────────────────────────────────
pptx.writeFile({ fileName: 'OUTPUT_FILENAME' })
  .then(() => console.log('Done: OUTPUT_FILENAME'))
  .catch(err => { console.error(err); process.exit(1); });
```

## Typography Rules

| Element          | fontFace  | fontSize | bold  | color        |
|------------------|-----------|----------|-------|--------------|
| Slide title      | Georgia   | 28–40pt  | true  | P.text / P.accent |
| TOC items        | Calibri   | 16pt     | false | P.text       |
| Bullet point     | Calibri   | 16pt     | true  | P.text       |
| Detail/example   | Calibri   | 13pt     | false | P.muted      |
| Card heading     | Calibri   | 15pt     | true  | P.accent     |
| Card detail      | Calibri   | 12pt     | false | P.secondary  |
| Summary items    | Calibri   | 18pt     | false | P.accent     |

Always set `rtlMode: true` for Hebrew text.

## Output Filename

- Derived from detected title: lowercase, spaces → hyphens, Hebrew kept as-is.
  Example: `"מבוא לכלכלה"` → `מבוא-לכלכלה-presentation.pptx`
- If no title detected: `lecture-YYYY-MM-DD.pptx`
- Save to current working directory.

## QA Steps (After Generation)

1. Extract and check content:
   ```bash
   python -m markitdown OUTPUT_FILENAME.pptx
   ```
   Verify all topics and takeaways appear.

2. Convert to images for visual check:
   ```bash
   python scripts/office/soffice.py --headless --convert-to pdf OUTPUT_FILENAME.pptx
   rm -f slide-*.jpg
   pdftoppm -jpeg -r 150 OUTPUT_FILENAME.pdf slide
   ls -1 "$PWD"/slide-*.jpg
   ```

3. Use subagent to visually inspect images — look for: overlapping elements, text overflow, low contrast, cramped spacing.

4. Fix any issues and regenerate if needed.
````

- [ ] **Step 2: Commit**

```bash
cd ~/.claude/plugins/local/transcription-to-pptx && git add . && git commit -m "feat: add slide-design.md"
```

---

### Task 6: Write SKILL.md

**Files:**
- Create: `~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/SKILL.md`

- [ ] **Step 1: Write the file**

```markdown
---
name: transcription-to-pptx
description: Use this skill when the user pastes a video or lecture transcription. Triggers when the message starts with "תמלול:", "תמלול -", "transcription:", or "transcript:", OR when a message is over 500 words and shows transcription patterns (filler words like "אה"/"אמ"/"יעני", timestamps like [00:12], speaker labels) without containing code or direct instructions to Claude. Creates a beautifully designed PPTX presentation for study and review.
version: 1.0.0
---

# Transcription to PPTX

## Activation

When this skill is triggered, immediately announce:

> "זיהיתי תמלול. יוצר מצגת..."

Do not ask clarifying questions. Do not wait for confirmation. Begin immediately.

For full detection rules → read `detection.md`.

## Workflow

**1. Detect & announce**
Announce the detection message above.

**2. Extract structure**
Read `structure-extraction.md` and follow every step:
- Identify word count → determine target slide count
- Extract title, date, subject area
- Identify topic boundaries
- Extract points and details per topic
- Apply merge/split rules
- Select color palette based on subject area (see `slide-design.md`)
- Produce internal outline

**3. Select palette**
Based on the subject area identified in step 2, choose the matching palette from `slide-design.md`.

**4. Generate PPTX**
Read `slide-design.md`.
- Fill the JavaScript template with all data from the internal outline
- Replace every CAPS_PLACEHOLDER with actual content
- Write the script to `generate-slides.js` in the current working directory
- Run it:
  ```bash
  node generate-slides.js
  ```
- Delete the script after successful generation:
  ```bash
  rm generate-slides.js
  ```

**5. QA**
Run the QA steps from `slide-design.md`:
- Text extraction check
- Visual inspection via subagent
- Fix any issues found

**6. Report**
Tell the user:
```
✓ מצגת נוצרה: [filename]
  שקופיות: [N]
  פלטה: [palette name]
```
```

- [ ] **Step 2: Commit**

```bash
cd ~/.claude/plugins/local/transcription-to-pptx && git add . && git commit -m "feat: add SKILL.md — skill complete"
```

---

### Task 7: Register the Skill

**Files:**
- Modify: `~/.claude/plugins/installed_plugins.json`

- [ ] **Step 1: Read current installed_plugins.json**

```bash
cat ~/.claude/plugins/installed_plugins.json
```

- [ ] **Step 2: Add the local plugin entry**

Add to the `"plugins"` object in `installed_plugins.json`:

```json
"transcription-to-pptx@local": [
  {
    "scope": "user",
    "installPath": "C:\\Users\\USER\\.claude\\plugins\\local\\transcription-to-pptx",
    "version": "1.0.0",
    "installedAt": "2026-04-08T00:00:00.000Z",
    "lastUpdated": "2026-04-08T00:00:00.000Z"
  }
]
```

- [ ] **Step 3: Restart Claude Code**

Close and reopen Claude Code (or reload the window) so the new skill is loaded.

- [ ] **Step 4: Verify skill is loaded**

Type `/help` in Claude Code and confirm `transcription-to-pptx` appears in the skills list, OR paste a short test transcription starting with `תמלול:` and verify Claude responds with "זיהיתי תמלול. יוצר מצגת...".

---

### Task 8: Push to GitHub

**Files:** None (git operations)

- [ ] **Step 1: Initialize git in Claude_Code project (if not already)**

```bash
cd ~/Desktop/Claude_Code && git init
```

- [ ] **Step 2: Add remote**

```bash
git remote add origin https://github.com/amity66-ui/amit-repo.git
```

- [ ] **Step 3: Stage and commit the spec and plan**

```bash
git add docs/superpowers/specs/2026-04-08-transcription-to-pptx-design.md
git add docs/superpowers/plans/2026-04-08-transcription-to-pptx.md
git commit -m "docs: add transcription-to-pptx spec and implementation plan"
```

- [ ] **Step 4: Copy skill files to project repo for version control**

```bash
mkdir -p ~/Desktop/Claude_Code/skills/transcription-to-pptx
cp ~/.claude/plugins/local/transcription-to-pptx/skills/transcription-to-pptx/*.md \
   ~/Desktop/Claude_Code/skills/transcription-to-pptx/
git add skills/transcription-to-pptx/
git commit -m "feat: add transcription-to-pptx skill files"
```

- [ ] **Step 5: Push to GitHub**

```bash
git push -u origin main
```

Expected: `Branch 'main' set up to track remote branch 'main' from 'origin'.`

If the remote uses `master`:
```bash
git push -u origin master
```

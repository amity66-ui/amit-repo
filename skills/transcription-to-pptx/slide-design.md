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

Claude writes this script to a temp file (`generate-slides.js` in the current working directory), fills in all variables from the extracted outline, then runs it.

```javascript
const PptxGenJS = require('pptxgenjs');
const pptx = new PptxGenJS();
pptx.layout = 'LAYOUT_WIDE'; // 13.33 x 7.5 inches

// -- Palette (fill from selected palette above) --
const P = {
  primary:    '1E2761',  // dark background for title/summary slides
  secondary:  'CADCFC',  // accent color, borders, bars
  accent:     'FFFFFF',  // text on dark backgrounds
  bg:         'F4F6FF',  // light background for content slides
  text:       '1E2761',  // main text on light backgrounds
  muted:      '6B7A9F',  // detail/example text
};

// -- Helpers --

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
  s.addShape(pptx.ShapeType.rect, {
    x: 0.5, y: 1.1, w: 12.33, h: 0.04, fill: { color: P.secondary }
  });
  topics.forEach((topic, i) => {
    s.addText((i + 1) + '. ' + topic, {
      x: 1.0, y: 1.3 + i * 0.55, w: 11.33, h: 0.5,
      fontSize: 16, color: P.text,
      fontFace: 'Calibri', rtlMode: true
    });
  });
  return s;
}

// Layout A: Single column with left accent bar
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
    s.addText('\u2022 ' + point, {
      x: 0.7, y, w: 12.13, h: 0.45,
      fontSize: 16, bold: true, color: P.text,
      fontFace: 'Calibri', rtlMode: true
    });
    y += 0.45;
    if (detail) {
      s.addText('    \u21B3 ' + detail, {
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

// Layout B: Two columns - bullets left, highlight box right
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
    s.addText('\u2022 ' + point, {
      x: 0.4, y, w: 7.5, h: 0.45,
      fontSize: 16, bold: true, color: P.text,
      fontFace: 'Calibri', rtlMode: true
    });
    y += 0.45;
    if (detail) {
      s.addText('    \u21B3 ' + detail, {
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

// Layout C: Cards (one card per point, up to 4 points)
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

// -- Build slides --

// TITLE SLIDE (dark)
darkSlide('LECTURE_TITLE', 'LECTURE_DATE');

// TOC SLIDE
tocSlide(['TOPIC_1', 'TOPIC_2' /* fill from outline */]);

// CONTENT SLIDES - rotate layouts A, B, C
const contentSlides = [
  { title: 'TOPIC_1', points: [{ point: 'POINT', detail: 'DETAIL' }], highlight: 'KEY_IDEA' },
  // fill from outline...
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
  summarySlide.addText((i + 1) + '. ' + t, {
    x: 1.0, y: 1.3 + i * 0.9, w: 11.33, h: 0.7,
    fontSize: 18, color: P.accent,
    fontFace: 'Calibri', rtlMode: true
  });
});

// -- Write file --
pptx.writeFile({ fileName: 'OUTPUT_FILENAME' })
  .then(() => console.log('Done: OUTPUT_FILENAME'))
  .catch(err => { console.error(err); process.exit(1); });
```

## Typography Rules

| Element          | fontFace  | fontSize | bold  | color              |
|------------------|-----------|----------|-------|--------------------|
| Slide title      | Georgia   | 28-40pt  | true  | P.text or P.accent |
| TOC items        | Calibri   | 16pt     | false | P.text             |
| Bullet point     | Calibri   | 16pt     | true  | P.text             |
| Detail/example   | Calibri   | 13pt     | false | P.muted            |
| Card heading     | Calibri   | 15pt     | true  | P.accent           |
| Card detail      | Calibri   | 12pt     | false | P.secondary        |
| Summary items    | Calibri   | 18pt     | false | P.accent           |

Always set `rtlMode: true` for Hebrew text.

## Output Filename

- Derived from detected title: lowercase, spaces replaced with hyphens, Hebrew kept as-is.
  Example: "מבוא לכלכלה" becomes `מבוא-לכלכלה-presentation.pptx`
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

3. Use subagent to visually inspect images. Look for: overlapping elements, text overflow, low contrast, cramped spacing.

4. Fix any issues and regenerate if needed.

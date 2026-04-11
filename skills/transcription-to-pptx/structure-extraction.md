# Structure Extraction Guide

## Step 1: Determine Slide Count Target

Count words in the transcription:

| Word Count   | Content Slides Target |
|--------------|-----------------------|
| < 2,000      | 3-6                   |
| 2,000-5,000  | 6-13                  |
| 5,000-10,000 | 13-23                 |
| > 10,000     | 23-38                 |

Total slides = content slides + title slide + TOC slide + summary slide.

## Step 2: Extract Title and Date

Scan the first 200 words for:
- Title signals: "הרצאה על X", "היום נדבר על X", "הנושא שלנו הוא X", "הקורס של X"
- Date signals: "תאריך:", "DD/MM/YYYY", "DD בחודש YYYY"

If no title found, use `"הרצאה"` as title, combine with date in filename.

## Step 3: Identify Topic Boundaries

Scan for spoken transition phrases that signal a new main topic:
- "עכשיו נדבר על...", "הנושא הבא הוא...", "בחלק הבא..."
- "אז, לגבי...", "בואו נעבור ל...", "רגע, נעצור פה..."
- Numbered sections: "ראשית", "שנית", "שלישית", "בנוסף"
- Large timestamp jumps (if present)

Group the entire transcription into N main topics matching the slide count target.

## Step 4: Extract Points Per Topic

For each topic, extract 2-6 main points:
- One point = one complete idea or claim from the lecture
- Immediately after each point, find the best example, detail, or explanation the lecturer gave

## Step 5: Apply Merge / Split Rules

- Topic with fewer than 3 points: merge into the nearest adjacent topic. Add the merged topic as a subtitle on that slide.
- Topic with more than 6 points: split into two slides. First slide: points 1-4. Second slide title: `"[Topic Name] (המשך)"`, points 5+.

## Step 6: Extract Summary Takeaways

From the full transcription, identify 3-5 key takeaways — the most important conclusions or ideas the lecturer emphasized (look for phrases like "הדבר החשוב ביותר", "לסיכום", "תזכרו ש...").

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

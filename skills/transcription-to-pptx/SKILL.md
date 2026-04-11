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

For full detection rules, read `detection.md`.

## Workflow

**1. Detect & announce**
Announce the detection message above.

**2. Extract structure**
Read `structure-extraction.md` and follow every step:
- Identify word count to determine target slide count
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
- Replace every CAPS_PLACEHOLDER with actual content from the transcription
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
- Text extraction check with markitdown
- Visual inspection via subagent
- Fix any issues found

**6. Report**
Tell the user:

```
מצגת נוצרה: [filename]
שקופיות: [N]
פלטה: [palette name]
```

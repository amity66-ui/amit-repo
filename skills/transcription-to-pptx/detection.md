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

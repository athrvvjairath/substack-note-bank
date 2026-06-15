# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A bank of short-form notes intended for publishing on Substack. The repository contains a single data file (`notes.txt`) with 200 notes, each formatted as a JSON object on its own line (newline-delimited JSON / NDJSON).

## Data Format

Each line in `notes.txt` is a standalone JSON object matching Substack's Notes API payload structure:

```json
{
  "bodyJson": {
    "type": "doc",
    "attrs": {"schemaVersion": "v1"},
    "content": [
      {
        "type": "paragraph",
        "content": [{"type": "text", "text": "<the note text>"}]
      }
    ]
  },
  "tabId": "for-you",
  "surface": "feed",
  "replyMinimumRole": "everyone"
}
```

The only field that varies between notes is `text` inside `content[0].content[0]`. All other fields are fixed boilerplate required by the Substack API.

## Content Conventions

- Each note is a single standalone observation — one paragraph, no markdown, no links.
- Notes cover student life, learning psychology, focus, motivation, procrastination, cognitive biases, and social dynamics.
- Tone is direct and punchy; observations are typically 1–3 sentences.
- No note repeats a theme already covered by another note in the file.

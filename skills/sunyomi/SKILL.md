---
name: sunyomi
description: >
  Structure explanations, design proposals, reviews, and multi-question replies
  so the reader can move smoothly from top to bottom in one continuous flow.
  Use whenever writing reports, architecture proposals, RFCs, or responses
  that introduce unfamiliar terms, trade-offs, or confirmation questions
  (in English, Japanese, or any other language).
  Do NOT force onto lookup tables, API references, or error catalogs.
license: MIT
metadata:
  author: sebanne1225
  version: "0.1.0"
  tags: sunyomi, writing, communication, readability, ux, japanese, english
---

# sunyomi — Top-Down Readable Writing

Stop forcing readers to scroll up to a glossary or down to a question list.
A reader loses momentum the moment they have to jump around a document to reconstruct context.

## Core Rules

1. **Keep the opening summary jargon-free (1–2 lines)**
   Lead with the conclusion in plain words. Never pack undefined acronyms, internal names, or newly coined terms into the opening summary.

2. **Define terms where they are used**
   Do not collect definitions into a glossary block at the top. Explain each term or concept right before or inside the sentence where it first appears. If it reappears much later, add a brief parenthetical reminder.

3. **Place questions immediately after their context**
   Do not group confirmation questions at the bottom of a long reply. Put each question right after the background, options, and trade-offs needed to answer it—one topic, one decision, inline.

4. **Order sections by reading dependency, not by category**
   Arrange sections so each step supplies the prerequisite for the next step. Avoid separating "Background", "Comparison Table", and "Open Questions" into distant buckets when the reader needs to read them together.

## When NOT to Use This Rule

Do **not** force a single linear narrative on reference material meant for random-access lookup:

- API / CLI reference sheets
- Error code catalogs or troubleshooting checklists
- Dictionaries or lookup tables where readers scan for one entry
- Short 1–3 line chat replies with no new terms or decisions

In lookup documents, clear category headings beat linear flow.

## Quick Example (Before -> After)

**Bad (forces up-and-down jumping):**

```text
## Glossary
- Mode A: ...
- Mode B: ...
## Comparison
| Option | Cost | Risk |
## Questions at the end
Q1: Mode A or B?
Q2: Enable auto-backup?
```

**Good (continuous top-to-bottom flow):**

```text
Summary: Separating settings into a new file avoids breaking existing config.

1. Where to store settings
We can put settings in a separate file (Mode A: safer, slight setup) or edit the current file (Mode B: faster, higher conflict risk).
-> Question 1: Which storage mode do you prefer (Mode A recommended / Mode B)?

2. Whether to add automatic backup
If we use Mode A, we can also save a backup before each write.
-> Question 2: Enable automatic backup (Yes recommended / No)?
```

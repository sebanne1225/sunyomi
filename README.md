**English** | [日本語](README.ja.md)

# sunyomi

![sunyomi — Make AI answers read smoothly from top to bottom](assets/sunyomi-ogp-en.png)

An AI agent skill that structures explanations, design proposals, reviews, and multi-question replies so readers can move smoothly from top to bottom without scrolling back and forth.

*The name **sunyomi** (すんよみ) comes from the Japanese sense of reading smoothly straight down from top to bottom ("sunnari yomu") without getting tripped up.*

---

## Why sunyomi?

AI assistants often split helpful replies into separate buckets: a glossary at the top, a comparison table in the middle, and a list of confirmation questions at the bottom.

That layout forces the reader's eyes to jump up to check a term, jump back to compare options, and jump down to answer questions. Every jump breaks focus and makes complex decisions feel harder than they really are.

**`sunyomi`** teaches AI agents to write in one continuous path from top to bottom—working in English, Japanese, or any other language—while explicitly stepping aside for reference documents meant for random-access lookup.

---

## The 4 Core Rules

1. **Keep the opening summary jargon-free (1–2 lines)**
   Lead with the conclusion in plain words. Do not pack undefined acronyms, internal names, or newly coined terms into the first two lines.
2. **Define terms where they are used**
   Skip top-level glossaries. Explain each term right before or inside the sentence where it first appears, and add a short parenthetical reminder if it reappears far below.
3. **Place questions immediately after their context**
   Do not collect confirmation questions at the end of a long response. Put each question right after the background, options, and trade-offs needed to decide.
4. **Order sections by reading dependency, not by category**
   Arrange sections so each step supplies what the next step depends on, instead of splitting "Background", "Comparison", and "Open Questions" into separate buckets.

### When NOT to Use This Skill

Do **not** force a single linear flow onto lookup material where readers scan directly for one entry:

- API / CLI reference sheets
- Error code catalogs or troubleshooting checklists
- Dictionaries or lookup tables
- Short 1–3 line chat replies with no new terms or decisions

---

## Before / After Example

### Before (forces up-and-down jumping)

```text
## Glossary
- Mode X: Moves settings into a dedicated external file
- Mode Y: Appends settings directly into the existing config screen

## Comparison
| Aspect | Mode X | Mode Y |
|---|---|---|
| Initial effort | Slightly higher once | Immediate |
| Safety | Hard to break existing setup | Higher risk of conflicts |

## Confirmation Questions
Q1. Do you want Mode X or Mode Y?
Q2. Should we enable automatic backups before writing?
```

*Why this tires readers:* To compare Mode X and Mode Y in the middle table, you scroll back up to check the glossary. Then you scroll down to the questions, and scroll back up again to remember the trade-offs.

### After (one continuous top-to-bottom flow)

```text
Conclusion: To keep your existing setup safe, we recommend storing the new settings in a dedicated file instead of editing the current screen directly.

### 1. Decide where to store the settings
We have two ways to handle the settings:
- Mode X (separate file, recommended): Takes a little extra setup once, but avoids breaking your existing configuration.
- Mode Y (edit existing file directly): Faster to write at first, but harder to roll back if settings conflict.
-> Question 1: Which storage approach do you prefer—Mode X (recommended) or Mode Y?

### 2. Decide how to handle backups
If you choose Mode X, we can also save a backup of the previous file automatically before each write.
- Automatic backup (recommended) / Manual backup only
-> Question 2: Would you like automatic backups enabled before each write?
```

*Why this reads smoothly:* The opening line gives the conclusion in plain words. Each term is explained at the exact moment it appears, and each question sits immediately below the options needed to answer it.

---

## Install

### Option 1: skills CLI (recommended)

```bash
npx skills add sebanne1225/sunyomi
```

Installs the skill from `skills/sunyomi/` using the [skills.sh](https://skills.sh) CLI.

### Option 2: Claude Code Plugin

```bash
claude plugin marketplace add sebanne1225/sunyomi
claude plugin install sunyomi@sunyomi
```

### Option 3: Manual Copy / Git Clone

Clone the repository and copy `skills/sunyomi/` into your AI agent's skills directory (for example, `.claude/skills/` or `.agents/skills/`):

```bash
git clone https://github.com/sebanne1225/sunyomi.git
```

---

## Repository Structure

```text
sunyomi/
├── .claude-plugin/
│   ├── marketplace.json          # Claude Code marketplace manifest
│   └── plugin.json               # Claude Code plugin metadata
├── assets/
│   ├── sunyomi-banner-jp.png     # Japanese README banner
│   ├── sunyomi-icon.png          # Square plugin icon (512x512)
│   └── sunyomi-ogp-en.png        # English README banner / OGP
├── skills/
│   └── sunyomi/
│       ├── LICENSE.txt           # MIT License (bundled with the skill)
│       └── SKILL.md              # Skill instructions (Agent Skills format)
├── .gitignore
├── LICENSE                       # MIT License
├── README.md                     # English documentation
└── README.ja.md                  # Japanese documentation
```

---

## Scope, Privacy, and Disclaimer

- **Text-only, non-destructive skill**: This repository contains only Markdown instructions and JSON metadata. It includes no executable code, hooks, or network requests.
- **No personal data collected**: This skill does not collect, store, or transmit any user data or telemetry.
- **Free open-source distribution**: Distributed free of charge under the MIT License with no paid features or commercial support attached.
- **No warranty**: Provided **"AS IS"** without warranty of any kind. AI agent outputs vary by model and context; always review generated text and decisions before acting on them.

---

## License

Licensed under the **MIT License** (`SPDX-License-Identifier: MIT`).
Copyright (c) 2026 sebanne. See [LICENSE](LICENSE) for full terms.

# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## What this repo is
This repository is a **Claude Code skill** implemented entirely as Markdown. It merges [blader/humanizer](https://github.com/blader/humanizer) with [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop).

The "runtime" artifact is `SKILL.md`: Claude Code reads the YAML frontmatter (metadata + allowed tools) and the prompt/instructions that follow.

`README.md` is for humans: installation, usage, and a compact overview of the patterns.

## Key files (and how they relate)
- `SKILL.md`
  - The actual skill definition.
  - Starts with YAML frontmatter (`---` … `---`) containing `name`, `version`, `description`, and `allowed-tools`.
  - After the frontmatter is the editor prompt: the canonical, detailed pattern list with examples, plus Edit/Detect mode instructions and the Final Verification Checklist.
- `README.md`
  - Installation and usage instructions.
  - Contains a pattern category table and a version history.

When changing behavior/content, treat `SKILL.md` as the source of truth, and update `README.md` to stay consistent.

## Common commands
### Install the skill into Claude Code
Recommended (clone directly into Claude Code skills directory):
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/eshaanjain26/no-ai-slop-humanizer.git ~/.claude/skills/humanizer
```

Manual install/update (only the skill file):
```bash
mkdir -p ~/.claude/skills/humanizer
cp SKILL.md ~/.claude/skills/humanizer/
```

## How to "run" it (Claude Code)
Invoke the skill:
- `/humanizer` then paste text (edit mode)
- `/humanizer is this AI slop? <text>` (detect mode, no rewrite)

## Making changes safely
### Versioning (keep in sync)
- `SKILL.md` has a `version:` field in its YAML frontmatter.
- `README.md` has a "Version history" section.

If you bump the version, update both.

### Editing `SKILL.md`
- Preserve valid YAML frontmatter formatting and indentation.
- Keep pattern numbering stable unless intentionally re-numbering — the README table and cross-references assume the same numbering (1-25 from the original Wikipedia-based patterns, 26-32 from No AI Slop).

### Documenting non-obvious fixes
If you change the prompt to handle a tricky failure mode (e.g., a repeated mis-edit or an unexpected tone shift), add a short note to `README.md`'s version history describing what was fixed and why.

# Humanizer + No AI Slop

A Claude Code / Codex / Cowork skill that removes signs of AI-generated writing from text while protecting the writer's actual voice, and can audit a draft for AI patterns without rewriting it.

This is a merge of two open-source skills:

- [blader/humanizer](https://github.com/blader/humanizer) (MIT, © Siqi Chen) — the original 25-pattern skill based on Wikipedia's ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide.
- [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) (MIT, © Peter Yang) — contributed Detect mode, the voice-preservation framework (minimum effective edit, portability test), and 7 additional patterns.

32 patterns total, a formal verification checklist, and a detect-only audit mode. See [`SKILL.md`](SKILL.md) for the full editor prompt.

## Installation

Recommended (clone directly into Claude Code's skills directory):

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/eshaanjain26/no-ai-slop-humanizer.git ~/.claude/skills/humanizer
```

Manual install/update (only the skill file):

```bash
mkdir -p ~/.claude/skills/humanizer
cp SKILL.md ~/.claude/skills/humanizer/
```

## Usage

### Edit (default)

```text
/humanizer

[paste your text here]
```

Or ask directly: "Please humanize this text: [your text]"

### Detect (audit without rewriting)

```text
/humanizer is this AI slop? [paste your text here]
```

The skill names each pattern it finds, quotes the line, and gives a short fix in a few words. It does not rewrite the draft, score it, or guess whether AI wrote it — named patterns are evidence you can check yourself.

## What's new versus the original humanizer skill

- **Detect mode** — audit a draft for AI patterns without touching it.
- **Voice preservation** — identify 3-5 voice signals before editing, apply the *minimum effective edit*, and run every generic-sounding sentence through the *portability test* (if a sentence could belong to anyone, it's filler — cut it or make it specific).
- **7 new patterns**: faux-insight setups, colon reveals, interpretive metadiscourse, dramatic fragmentation, rhetorical setups, fake-profound kickers, summary-recap endings.
- **Expanded vocabulary and filler-phrase lists.**
- **A formal Final Verification Checklist** run before returning an edit, in addition to the original two-prompt self-audit.

## Pattern categories

| Category | Patterns |
|---|---|
| Content | Significance inflation, notability name-dropping, superficial `-ing` analyses, promotional language, vague attributions, formulaic "challenges" sections |
| Language | AI vocabulary, copula avoidance, negative parallelisms, rule of three, synonym cycling, false ranges |
| Style | Em dash overuse, boldface overuse, inline-header lists, title case headings, emojis, curly quotes, hyphenated word-pair overuse |
| Communication | Chatbot artifacts, knowledge-cutoff disclaimers, sycophantic tone |
| Filler & hedging | Filler phrases, empty adverbs, excessive hedging, generic conclusions |
| From No AI Slop | Faux-insight setups, colon reveals, interpretive metadiscourse, dramatic fragmentation, rhetorical setups, fake-profound kickers, summary-recap endings |

Full before/after examples for every pattern are in [`SKILL.md`](SKILL.md).

## Version history

- **3.0.0** — Merged Peter Gyoung's [No AI Slop](https://github.com/petergyang/no-ai-slop): added Detect mode, the voice-preservation framework, 7 new patterns, expanded vocabulary/filler lists, and a formal verification checklist.
- **2.3.0** — Added hyphenated word pair overuse (upstream, blader/humanizer).
- **2.2.0** — Added a final "obviously AI generated" audit + second-pass rewrite prompts (upstream).
- **2.0.0** — Complete rewrite based on raw Wikipedia article content (upstream).
- **1.0.0** — Initial release (upstream).

## License

MIT. This repo is a derivative work combining text from [blader/humanizer](https://github.com/blader/humanizer) (© 2025 Siqi Chen) and [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) (© 2026 Peter Yang), both MIT licensed, plus merge work and additional patterns by Eshaan Jain. See [`LICENSE`](LICENSE).

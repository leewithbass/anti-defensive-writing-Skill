# Anti-Defensive Writing

**Stop defensive writing in academic papers — a lightweight, zero-dependency Skill + prompt pack for AI writing assistants. Copy and go.**

[中文 README](README.md) · [English Skill](skills/anti-defensive-writing-en/SKILL.md) · [中文 Skill](skills/anti-defensive-writing/SKILL.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill/pulls)

---

### Install as a Codex plugin

Publisher: **Adkid-Zephyr**. This repository includes Chinese and English skills. A repository-installed plugin is separate from a published listing in the official plugin directory.

```bash
codex plugin marketplace add leewithbass/anti-defensive-writing-Skill
codex plugin add anti-defensive-writing@adkid-zephyr-writing
```

After installation, start a new conversation, select Anti-Defensive Writing, and use its Chinese or English skill to revise your paper. You can also give Codex the [Chinese skill URL](skills/anti-defensive-writing/SKILL.md) or [English skill URL](skills/anti-defensive-writing-en/SKILL.md) and ask it to install the skill.

The plugin bundles the same two skills and has no MCP server or extra runtime dependencies. Run `python3 scripts/build_plugin.py` to build the ZIP for OpenAI submission. See the [privacy policy](PRIVACY.md). Official directory publication is determined by the OpenAI dashboard; a GitHub release is not an official directory listing.

## What is this

Many people use AI to polish their papers and end up with something that reads like a self-audit: before the reviewer says a word, the text is already full of "unfortunately", "limited improvement", and "still lags behind". Work-report structure, self-censoring language — **it hands the reviewer a knife, with a user manual attached.**

This is **defensive writing**.

The antidote is one principle:

> **A paper is a press conference, not a project summary.**
> A press conference leads with the strongest supported contribution.

Lead with the strongest supported contribution. Report key comparisons, unfavorable results, and material limitations in factual language. Keep claims within the scope of the evidence.

## Before / After

| | Defensive writing | Press-release principle |
|---|---|---|
| Weakness framing | Although our method improves accuracy on two in-domain datasets, we must acknowledge that cross-domain generalization has not been tested, so these results should be interpreted cautiously. | Our method improves accuracy on two in-domain datasets. Cross-domain generalization has not been evaluated. |
| Structure | We first tried A, then B, and finally chose C | Problem X matters, existing methods lack Y, we propose Z, evidence follows |
| Experiments | An appendix-style pile of results | Each analysis answers a research question |
| Conclusion | Sudden self-negation in the final paragraph | Summarizes the main finding within the scope of the evidence |

## Quick start

### Option 1: Copy the prompt (works with any AI)

Copy [`prompts/quick-prompt-en.txt`](prompts/quick-prompt-en.txt) ([中文](prompts/精简版提示词.txt)) and paste it at the start of your AI conversation, then send your paper draft.

### Option 2: Install the Skill (Claude Code / Cursor / other agent tools)

Copy the skill folder of your preferred language into your skills directory:

```bash
# English
cp -r skills/anti-defensive-writing-en ~/.claude/skills/

# 中文版
cp -r skills/anti-defensive-writing ~/.claude/skills/
```

Then just ask "polish this paragraph" or "revise my abstract" — the agent applies the press-release principle automatically.

## Core rules

Organize results around the research question, remove gratuitous self-criticism, and keep qualifications that affect interpretation. Distinguish prespecified and exploratory analyses. Make targeted edits when polishing and restructure when requested.

See the [English Skill](skills/anti-defensive-writing-en/SKILL.md) for details.

## Repository structure

```
anti-defensive-writing/
├── skills/
│   ├── anti-defensive-writing/      # 中文 Skill
│   └── anti-defensive-writing-en/   # English Skill
├── prompts/
│   ├── 精简版提示词.txt           # 中文精简提示词
│   └── quick-prompt-en.txt       # English quick prompt (copy & paste)
└── README.md / README_EN.md
```

## Use cases

- Writing / revising abstracts, introductions, conclusions
- Cutting paper length (the decision rules tell you what to cut first)
- Organizing the experiments section
- Pre-rebuttal self-check (the "don't hand the reviewer a knife" checklist)

## License

MIT. PRs welcome — and feel free to share it with your labmates.

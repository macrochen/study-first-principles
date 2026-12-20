# study-first-principles

An Agent Skill generated from the article *《万字长文，讲透提高孩子考试成绩的第一性原理》* by 龙海 (@longhaiqwe123) with [book-to-skill](https://github.com/virgiliojr94/book-to-skill). It distills the article's four learning principles (extraction/retrieval practice, spaced review, the 85% difficulty rule, interleaved practice) and four home-ready replacement methods (closed-book recall, 1-3-7 spaced checks, mixed 6-problem sets, error-redo with two follow-up questions) into a structured, on-demand knowledge base.

## Install

On any Agent Skills host (Copilot CLI, Amp, Codex, Claude Code, OpenCode, OpenClaw, …):

```bash
npx skills add https://github.com/macrochen/study-first-principles --skill study-first-principles
```

Or copy the folder into your skills root:

```bash
git clone https://github.com/macrochen/study-first-principles ~/.agents/skills/study-first-principles
```

## File inventory

| Path | What it is |
|---|---|
| `SKILL.md` | Core frameworks & mental models, chapter index, topic index |
| `chapters/ch01–ch10` | Per-chapter study notes: frameworks, key concepts, anti-patterns, worked example, takeaways |
| `glossary.md` | Key terms with definitions and chapter references |
| `patterns.md` | 12 concrete home techniques with when/how/trade-offs |
| `cheatsheet.md` | Decision rules, decision tree, trade-off matrix, thresholds, tells & smells |
| `provenance.json` | Source fingerprint (sha256) and generator metadata |

## Note

The files here are **synthesized summaries and structured notes**, not the original article text. The source article and the studies it cites belong to their respective authors; this repository is an independent knowledge-organization project generated with book-to-skill.
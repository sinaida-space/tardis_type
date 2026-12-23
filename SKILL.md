---
name: typography
description: "Typography and anti-slop pass for all Russian/English prose (nbsp, widows/orphans, quotes/dashes/units, ban on em-dash rhetoric and \"not A, but B\", strip AI cliches). Apply to all human-facing prose and chat replies; exempt code, comments, commits, config, URLs, paths."
---

# Typography: House Rules (Always On for Prose)

Three layers in strict order: **1) Prose quality / anti-slop** (fix the sentence first), **2) Hard ban list**, **3) Micro-typography & line-breaking hygiene** (nbsp, quotes, dashes, no widows/orphans).

## Required methodology

Before written deliverables, interface copy, decks or B2B outreach, read
[references/editorial-and-cognitive-methods.md](references/editorial-and-cognitive-methods.md), selecting the applicable sections.
Existing Tardis Type rules remain in force.

## Gotchas (read first)
- **Scope test:** does this string reach a human as rendered prose (web copy, UI text, email, deck, PDF, README, artist statement, chat reply)? Yes = apply. Everything a compiler, linter, shell, or developer reads (code, code comments, JSDoc, commit messages, branch names, config files, URLs, paths, slugs, JSON/YAML keys, fenced code blocks) = **hands off**.
- **Never run `typocheck.py` on source code** (`.ts`, `.tsx`, `.js`, `.py`, `.json`, `.yml`) or whole repos. Run it on prose deliverables (`.md`, `.txt`, `.docx`, exported copy).
- **Skill repos:** check only human-facing `README.md`; skip `SKILL.md`, `references/`, and `templates/` (they contain deliberate wrong examples and notation).
- **Never let typography drive a code edit:** if a linter complains about valid U+00A0 in UI text, configure the linter rather than breaking the typography.
- **Voice sample beats every rule here:** preserve the author's voice register over mechanical cleanup.
- **Glue whole runs of short words:** verify rendered line breaks rather than guessing from source text.

## Hard Ban List (all languages, all channels)
1. **No em dash `—` as rhetoric** (and never swap in ` – ` or ` - ` in the same slot). Rewrite with a period, colon, comma, parentheses, or conjunction. English allows zero `—`. Russian grammatical dash (zero copula / direct speech / ellipsis) is a last resort only after trying to restructure (`слово\u00a0— слово`).
2. **No "Not A, but B" contrastive framing** in any shape (`not just X, it's Y`, `X, not Y`, `не просто X, а Y`, `не X, а Y`, `дело не в X, дело в Y`). State directly what the thing IS.
3. **Anti-voice bans:** "thrilled to announce", "passionate about", "excited to share", "grateful for the opportunity", "delve", "unlock", "elevate", "seamless", "game-changer", emoji/hashtag walls, "girlboss"/"female founder" framing, uncritical AI hype.

## Verification & References (load on demand)
- **Automated check:** `python3 ~/.agents/skill-vault/typography/scripts/typocheck.py FILE` (also available via `~/.claude/skills/typography/scripts/typocheck.py`).
- `references/nbsp-and-micro.md`: complete RU/EN nbsp tables (§2), widows/orphans (§3), quotes/dashes/ellipses/numbers/symbols (§4–§5), U+00A0 encoding (§6).
- `references/workflow-and-gate.md`: anti-slop pass (§7–§9), invocation modes, voice-sample precedence, and self-critique gate (§10).
- Additional deep references in `references/`: check folder listing when editing long-form prose or Russian copy.

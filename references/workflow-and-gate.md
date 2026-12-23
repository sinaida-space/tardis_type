# Typography: Anti-Slop Pass, Workflow & Self-Critique Gate (§7-§10)

## 7–9. Prose quality: the anti-slop pass

Read `references/anti-slop.md` before any written deliverable (site copy, email, caption, deck, statement, README). Skip it for short chat replies: the ban list in §1 is enough there. It holds §7 (AI vocabulary, copula avoidance, inflated significance, participle tails, triads, hedging, signposting, sycophancy), §8 (what not to flag), §9 (where this skill overrules the humanizer source).

---

<!-- typocheck: on -->

## 10. Workflow

When writing any prose:

1. **Write for meaning first.** Typography is a pass, not a constraint on drafting.
2. **Run the anti-slop pass** (§7) on the draft, before any character-level work.
   Ask the two audit questions out loud:
   - *What makes this obviously AI-generated?*
   - *Does the rewrite state any fact, name, number, date, or citation that was not in
     the source?* A fabrication is a defect even when it reads better.
   Then check the result against §8 and put back anything you flattened.
3. **Rewrite every dash out** (§1.1–1.2) and every "not A, but B" (§1.3). Do this before
   touching spaces; rewriting changes the line breaks anyway.
4. **Run the nbsp pass** (§2) over the final wording.
5. **Read the last line of every paragraph, heading, and button** (§3). Fix widows by
   rewriting, then by gluing.
6. **Fix micro-typography** (§4–5): quotes, ellipses, ranges, units, symbols.
7. **Encode for the target** (§6).
8. **Verify** with the checker below and fix what it reports.

```bash
python3 ~/.claude/skills/typography/scripts/typocheck.py path/to/file.md
```

`--lang ru|en|auto` (default `auto`), `--fix` writes back the mechanical fixes
(nbsp insertion, quotes, ellipsis, `×`, double spaces). Dash rewrites, widow rewrites and
every §7 hit are reported only, never auto-fixed: they need a human sentence, not a
substitution. `--no-slop` silences §7 checks, `--slop-only` runs nothing else.

Do not report a text as finished until the checker is clean or every remaining hit has a
stated reason.

### 10.1 Voice sample beats every rule here

If the user supplies a sample of their own writing, read it first and match its habits:
sentence length, paragraph openings, punctuation density, recurring phrases. A real
sample outranks §7 and §8 entirely, and it outranks §1.1 for that text only if she is
plainly using dashes on purpose. Matching the author beats scrubbing the tell. §1.3, §2,
§3 and §4 still apply: those are typesetting, not voice.

### 10.2 Invocation modes

- **Pasted text.** Deliver the rewrite plus a short list of what was changed and why.
- **File.** Read it, run the whole loop internally, write the final text back in place,
  and report a summary in chat instead of pasting the file. Prose only: frontmatter,
  code blocks, data and link targets stay untouched.
- **Embedded** (this skill running as one step of a larger task). Output the final prose
  only. No draft, no audit list, no summary.

### 10.3 Self-critique gate — before declaring done

The loop in §10 has no stop rule on its own. This gate is the stop rule. Answer every
line explicitly; a "no" carries the offending span, quoted.

| # | Check | Pass condition |
|---|---|---|
| 1 | §1.1–1.2 rhetorical dash | zero `—` as a break/pause/appositive; surviving RU grammatical dashes counted, ≤1 |
| 2 | §1.3 "not A, but B" | zero, every shape, both languages |
| 3 | §7 tells | every subsection walked; each remaining hit has a defensible reason logged (§8, §10.1), not left silent |
| 4 | §7 rule 2 — no fabrication | no name, number, date, quote, venue, citation in the rewrite that was absent from the source |
| 5 | §3 line ends | last line of every paragraph, heading, button, list item read; widows rewritten then glued |
| 6 | §4–5 micro | quotes, ellipsis, ranges, units, symbols converted |
| 7 | checker | `typocheck.py` clean, or each remaining flag annotated with a reason |

**Iteration cap: three full passes.** If pass N reintroduces a tell that pass N−1
removed, stop. Keep pass N−1's fix for that span and flag the conflict to the user
rather than looping toward it again. Non-monotonic edits (a rewrite that fixes §7.13
but opens a §1.3) are a signal the sentence needs the author, not another automatic pass.

**"Finished" is a report, not a word.** Name what was checked and what was kept:
"typocheck clean; two §7.13 hits kept as her phrasing (§10.1); all paragraph tails
filled" — never a bare "done" or "clean".

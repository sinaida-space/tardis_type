# Typography: NBSP Rules, Widows & Micro-Typography (§2-§6)

## 2. Non-breaking space — the core mechanic

The character is **U+00A0**. How to encode it depends on the target; see §6.
Everything below is written as `&nbsp;` for legibility only.

### 2.1 The one governing principle

> A line must never end on a word that has no meaning of its own, and must never begin
> with a fragment that belongs to the word before it.

Everything in this section is that rule, itemised.

### 2.2 Russian — nbsp AFTER these (glue forward)

- **Prepositions and conjunctions of 1–3 letters** at the start of a phrase:
  `в&nbsp;`, `на&nbsp;`, `с&nbsp;`, `к&nbsp;`, `по&nbsp;`, `за&nbsp;`, `из&nbsp;`,
  `от&nbsp;`, `до&nbsp;`, `для&nbsp;`, `при&nbsp;`, `над&nbsp;`, `под&nbsp;`,
  `про&nbsp;`, `без&nbsp;`, `и&nbsp;`, `а&nbsp;`, `но&nbsp;`, `да&nbsp;`, `что&nbsp;`,
  `как&nbsp;`, `или&nbsp;`, `не&nbsp;`, `ни&nbsp;`
- **Any single-letter word, always**: `в&nbsp;Праге`, `я&nbsp;не`, `о&nbsp;свете`
- **Initials and titles**: `А.&nbsp;С.&nbsp;Пушкин`, `г-н&nbsp;Новак`,
  `тов.&nbsp;Иванов`
- **Number + unit / noun**: `10&nbsp;кг`, `60&nbsp;fps`, `1920&nbsp;px`,
  `5&nbsp;млн`, `300&nbsp;₽`, `25&nbsp;мая`, `2026&nbsp;г.`, `XX&nbsp;в.`,
  `3&nbsp;часа`
- **Abbreviation + number**: `№&nbsp;5`, `§&nbsp;3`, `с.&nbsp;12`, `стр.&nbsp;40`,
  `рис.&nbsp;4`, `табл.&nbsp;2`, `гл.&nbsp;7`
- **Geographic / address abbreviations**: `г.&nbsp;Прага`, `ул.&nbsp;Каприкорн`,
  `д.&nbsp;12`, `кв.&nbsp;5`
- **Multi-part abbreviations**: `и&nbsp;т.&nbsp;д.`, `и&nbsp;т.&nbsp;п.`,
  `т.&nbsp;е.`, `и&nbsp;др.`, `см.&nbsp;выше`, `P.&nbsp;S.`

### 2.3 Russian — nbsp BEFORE these (glue backward)

- **Particles**: `&nbsp;же`, `&nbsp;бы`, `&nbsp;б`, `&nbsp;ли`, `&nbsp;ль`,
  `&nbsp;уж`, `&nbsp;ж`
- **A dash that survived §1.2**: `слово&nbsp;—`
- **Short final word (1–2 letters) at the end of a sentence**: `остался&nbsp;он.`
- **Units after a number** (same rule as 2.2, stated from the other side)

### 2.4 English — nbsp AFTER these

- **Articles and one/two-letter words**: `a&nbsp;`, `an&nbsp;`, `the&nbsp;`,
  `I&nbsp;`, `to&nbsp;`, `of&nbsp;`, `in&nbsp;`, `on&nbsp;`, `at&nbsp;`, `by&nbsp;`,
  `is&nbsp;`, `as&nbsp;`, `it&nbsp;`, `we&nbsp;`, `or&nbsp;`, `if&nbsp;`, `so&nbsp;`
- **Titles and initials**: `Mr.&nbsp;Novak`, `Dr.&nbsp;Herd`,
  `J.&nbsp;R.&nbsp;R.&nbsp;Tolkien`
- **Number + unit**: `60&nbsp;fps`, `10&nbsp;km`, `4&nbsp;GB`, `1920&nbsp;px`,
  `25&nbsp;°C`, `€500`, `$5` (currency symbol touches the digits, no space)
- **Reference + number**: `Fig.&nbsp;3`, `p.&nbsp;12`, `No.&nbsp;5`,
  `Chapter&nbsp;4`, `WCAG&nbsp;2.1&nbsp;AA`
- **Venue/place name + numbered unit**, even when the number sign is the Cyrillic `№`
  inside otherwise-English prose (a loanword venue name like "Sklad" keeps its native
  numbering convention): `Sklad&nbsp;№3`, `Studio&nbsp;№2`, `Hall&nbsp;№12`,
  `Gate&nbsp;№7`. The glue sits between the name and `№3`, not inside `№3` itself —
  that pair stays solid, no space, matching how it prints on the venue's own signage.
- **Dates**: `May&nbsp;25`, `25&nbsp;May&nbsp;2026`
- **Never split**: `COVID-19`, `WWII`, `TouchDesigner&nbsp;2023`, version numbers

### 2.5 English — nbsp BEFORE these

- **The last word of a heading, button, link, or list item** (widow prevention, §3.2)
- **A trailing short word**: `and it&nbsp;is.`
- **Percent, units, and closing references**: `50&nbsp;%` if spaced at all (see §4.6)

### 2.6 Never put nbsp

- Between more than two words in a row (freezes the line, causes overflow on mobile)
- Inside anything in the "never touch" column of §0
- Around long words on narrow mobile layouts — a 320&nbsp;px viewport breaks before it
  honours your typography

---

## 3. Widows and orphans

Definitions, so the fix is the right one:

- **Widow** — the last line of a paragraph left alone at the top of the next column/page,
  or (loose usage, and the one that matters most on the web) a single word alone on the
  last line of a paragraph.
- **Orphan** — the first line of a paragraph left alone at the bottom of a column/page.

### 3.1 Prose level (works everywhere, including plain text)

- Read every paragraph's last line. One word alone: rewrite. Add or cut two or three
  words earlier in the paragraph so the line fills. This is a **writing** fix, and it is
  the only one that survives a copy-paste into any medium.
- Never end a line with: a preposition, a conjunction, a particle, an initial, `№`, `§`,
  an opening quote or bracket, a hyphenated fragment.
- Never begin a line with: a closing quote or bracket, a punctuation mark, a unit, `%`,
  a dash that belongs to the previous phrase.
- **Headings, buttons, CTAs, nav items, card titles, list items**: glue the last two
  words with nbsp, always, without checking. These are short and high-visibility, and a
  one-word second line in a heading is the most visible typographic failure there is.

### 3.1a Drop caps

- At least **two full lines** run under a drop cap. One short line left below the initial
  reads as an orphan; a paragraph that stops level with the initial looks cut off.
- Count the initial's depth (usually 2 or 3 lines): the paragraph needs that many lines
  beside it plus two below. If it is too short, narrow the measure, reduce the depth,
  rewrite the paragraph or drop the initial.
- Check every language version and breakpoint: line breaks differ in each.

### 3.2–3.3 CSS and document output

See `references/output-formats.md` §3.2–3.3 when the target is a web page, .docx, .pptx or PDF.


### 3.4 Terminal / plain text / Markdown

Widows are invisible until they are not — the reader's window width is unknown. So:
keep paragraphs short, keep lines under ~90 characters when you control the wrap, and
still write out the single-word last lines. Literal U+00A0 works in Markdown, .docx,
email, and chat, and it renders as a normal space in a terminal.

---

## 4. Micro-typography reference

### 4.1 Quotes

| Context | Outer | Nested |
|---|---|---|
| Russian | `«ёлочки»` | `„лапки"` |
| English | `"curly"` | `'single'` |

Straight `"` and `'` are forbidden in prose. Apostrophe is always `’` (`don’t`, not
`don't`). Russian keeps the outer `«»` even when the quoted string is English:
`«TouchDesigner»`.

### 4.2 Dashes and hyphens

| Character | Use |
|---|---|
| `-` hyphen | compound words, `какой-то`, `full-time`, phone numbers |
| `–` en dash | numeric and date ranges, **no spaces**: `2010–2015`, `10–20&nbsp;fps`, `с&nbsp;10 до&nbsp;20` |
| `—` em dash | only per §1.2, only Russian, only grammatically forced |
| `−` U+2212 minus | negative numbers and arithmetic: `−5&nbsp;°C`, not a hyphen |

If a range's endpoints already contain spaces or dashes, use `с … до …` / `from … to …`
instead of a dash.

### 4.3 Ellipsis

`…` (U+2026), never `...`. Russian order with other marks: `?..` `!..` `…?` — and never
`....`.

### 4.4 Numbers and math

- Thin space or nbsp as thousands separator: `1 000 000` (never a comma in Russian).
- Decimal separator: `,` in Russian, `.` in English.
- Multiplication sign `×`, not `x`: `1920×1080`, `2×2`. No spaces in dimensions.
- Fractions: `½ ¼ ¾` where they exist.
- Degrees: RU `25&nbsp;°C` (space, per GOST), EN `25°C` (no space). Angles never take a
  space in either: `45°`.

### 4.5 Symbols

`©` `®` `™` `№` `§` `→` `←` `•` — real characters, never `(c)`, `(tm)`, `->`, `No.` in
Russian. `№` is Russian-only; English uses `No.&nbsp;5`.

### 4.6 Percent

Set solid in both languages: `50%`, `+25%`. (GOST specifies `50&nbsp;%`; use the spaced
form only in a document that is explicitly GOST-conforming, and then keep it nbsp.)

### 4.7 Spacing hygiene

- No double spaces, ever.
- No space before `. , ; : ! ? ) ] » …`; one space after.
- No space after `( [ «`.
- No space before or after `/` in `и/или`, `and/or`.
- No trailing whitespace at end of lines.
- One space after a sentence-ending period, never two.

---

## 5. Language-specific extras

### Russian
- `ё` — write it in art/poetic/personal texts and in names (`Королёв`); optional in
  dry technical copy, but be consistent within a document.
- Comma before `а` and `но`, always.
- `!?` is wrong; write `?!`.
- No `!!!` or `???`. One mark.
- Direct speech uses `—` at the line start with a following space, and that dash is
  exempt from §1.1 (it is punctuation, not rhetoric). Prefer quoted speech when possible.
- Cyrillic/Latin homoglyph check: `с о е а р х у к`, `М Н О Р С Т Х А В Е К` — never mix
  alphabets inside one word.

### English
- Serial (Oxford) comma: on.
- Sentence case for headings and buttons, not Title Case, unless the surrounding design
  system already uses Title Case.
- `%` `&` spelled out in body prose (`and`), symbols kept in labels and data.
- Non-breaking hyphen U+2011 for things like `e‑mail`, `re‑render` when a break there
  would read badly.

---

## 6. Encoding U+00A0

Literal U+00A0 in Markdown, .docx, email, chat and plain HTML text. Entity and CSS forms for other targets: `references/output-formats.md` §6.

---

<!-- typocheck: off -->

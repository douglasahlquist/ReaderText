# Format

## The list (README.md)

- Each `## Beginner`, `## Intermediate`, `## Advanced`, `## Characters`, `## Music` or
  `## Other Study Materials` heading starts a section in the app. Sections start collapsed;
  the app remembers which ones you leave open.
  Keep the space after `##` so GitHub shows it as a heading.
- Each `- [Title](folder/file.md)` line under a heading is one entry, shown in the order written.
  The path is relative to this repository's root and must end in `.md`, except under
  `## Characters`, where entries point to character or word lists ending in `.json`.
- Inside a section, a `### Heading` starts a group: the entries under it are shown together and
  the group collapses on its own (the app remembers which groups are open). `## Characters` uses
  groups for Single Characters, Multi Character Words and Radicals.
- Inside a group, `####` and deeper headings nest further: the Bible's 经文 Passages list is
  `### 经文 Passages` › `#### 新约 New Testament` › `##### 罗马书 Romans` › `- [12](passages/romans-12.md)`.
  Settings › Bible passages in the list shows them nested like that, or as *Book and chapter*:
  the innermost heading joined to the entry (罗马书 Romans 12), the levels between left out.
- A group can hold both entries of its own and `####` headings: the app shows the headings first,
  then the entries. The Bible's 研读笔记 Study Notes lists the notes, then `#### 书卷 Books of the Bible`
  (one `#####` heading per language), which appears at the top of the group.
- Lines inside `<!-- … -->` are ignored, which is handy for entries that aren't ready yet.
- Folders: `dialogs/beginner/`, `dialogs/intermediate/`, `dialogs/advanced/`, `hsk-2021/hsk1/` …,
  `hsk-2025/`, `bible/`, `idioms/`, `music/hymnal/`, `other_topics/food/` …. Each addable section has its own index file
  (`dialogs/`, `hsk-2021/`, `hsk-2025/`, `bible/`, `idioms/`, `music/`, `other_topics/` each have a `README.md`), listed in
  `catalog.md`; links in an index are relative to that index file.

## A lesson page

```markdown
# 第3课：我喜欢吃什么 | Dì 3 kè : wǒ xǐ huan chī shén me | Lesson 3: What I like to eat

## 第一组：日常聊天 | Dì yī zǔ : rì cháng liáo tiān | Group 1: Everyday chat

| Hanzi | Pinyin | English |
|---|---|---|
| A：你饿了吗？ | Nǐ è le ma ? | Are you hungry? |
```

- `#` is the page title; `##` starts a group (or a verse). Both take `Hanzi | Pinyin | English`;
  the pinyin and English parts are optional.
- Each table row is one line of text. A leading `A：` or `B：` is shown as the speaker.
- Pinyin: **one space-separated syllable per Hanzi character**. Punctuation in the pinyin is
  optional; each syllable is matched to the next non-punctuation character.
- A Latin word in the Hanzi, such as a name (`我爸爸叫David。`), counts as one unit: write it
  as-is in the pinyin (`Wǒ bà ba jiào David .`).
- Leave the English cell empty if there's no translation yet.
- An empty row, `| | | |`, ends an exchange (a question and its answer). The app spaces the
  lines inside an exchange closely and leaves a larger gap between exchanges; both gaps are
  set in Settings. Without empty rows, a new exchange starts each time the group's first
  speaker speaks again (A B | A B), so add them whenever an exchange has three or more lines.

## Notes (grammar and explanations)

A line starting with `> ` is a note: a paragraph that is always shown (it isn't hidden like the
English of a line), set off with a colored bar. Use it for grammar explanations. `**bold**` and
`*italic*` work inside a note. Each `> ` line is its own paragraph; a line with just `>` is skipped.

```markdown
## 语法：吗 | Yǔ fǎ : ma | Grammar: yes/no questions with 吗

> Put **吗** at the end of a statement to turn it into a yes/no question. The word order doesn't change.

| Hanzi | Pinyin | English |
|---|---|---|
| 你 好 吗？ | Nǐ hǎo ma ? | How are you? |
```

Older app builds ignore notes.

## Glossaries (word lists)

Put this line directly above a table to show it as a glossary: Hanzi, pinyin and English are
all visible at once, with no tapping. Tapping a row speaks its Hanzi. Only the next table is
affected; it ends at the first line that isn't a table row.

```markdown
## 生词 | Shēng cí | New words

<!-- reader: table=glossary -->
| Hanzi | Pinyin | English |
|---|---|---|
| 你 | nǐ | you |
| 名字 | míng zi | name |
```

The HSK lessons use glossaries for their new-word and extra-word lists, and each starts with a
`> **Goal:** …` note. Older app builds show a glossary as an ordinary table.

## Cards (the idioms)

Put `<!-- reader: table=cards -->` directly above a table to show each row as a card of its own,
with everything visible: the Hanzi, the pinyin, a Chinese explanation and the English. Tapping the
Hanzi speaks it. Columns: Hanzi | Pinyin | English | 中文 (explanation) | No. — the last two are
optional. Older app builds show such a table as ordinary lines.

## Page settings

Put this line at the top of a page to change how tapping sounds:

```markdown
<!-- reader: speak=word -->
```

- `speak=character` (the default): tapping speaks just that character.
- `speak=word`: tapping speaks the whole word the character belongs to. Words are separated
  by spaces in the Hanzi; a line with no spaces counts as one word (e.g. a book name).

- `english=inline`: each line's English follows its Hanzi on the same line, without a
  double-tap (used for the Books of the Bible). Readers can turn this off in Settings
  (“Show English after the Hanzi”), and the English goes back to double-tap.

Several settings go in one line, separated by spaces: `<!-- reader: speak=word english=inline -->`.

GitHub hides the line, since it's an HTML comment.

## Sheet music (music pages)

A Markdown image on its own line shows a score (PNG, JPEG, HEIC, or every page of a PDF).
The path is relative to the page, as on GitHub:

```markdown
![Score](score.png)
```

## Character and word lists (characters/data)

Entries under `## Characters` open a list of characters or words instead of a lesson. Each list is
a JSON file of up to 1,000 entries; the app downloads a group only when you open it and keeps a
copy, like a lesson.

| Files | Contents |
|---|---|
| `hanzi-0001-1000.json` … `hanzi-6001-7000.json` | Single characters, ranks 1–7000, 1,000 per file |
| `words-0001-1000.json` … `words-4001-5000.json` | Multi-character words, ranks 1–5000 |
| `radicals.json` | The 214 Kangxi radicals |
| `index.json` | Small index that links the files (below) |
| `strokes/XX.json` | Stroke shapes, split by Unicode block: `XX` is the character's code point divided by 256, in hex (`的` U+7684 → `76.json`) |

`hanzi.json`, `words.json` and `strokes.json` are the older single-file versions, kept for app
builds from before the split; new builds don't read them.

`index.json` lets any screen find what it needs without loading every group:

```json
{
  "groups": { "characters": [ { "from": 1, "to": 1000, "path": "characters/data/hanzi-0001-1000.json" } ],
              "words": [ … ] },
  "characters": { "的": [1, 106, [55, 120]] },   // rank, radical number (0: none), ranks of words using it
  "traditional": { "們": "们" }                   // traditional form → its simplified entry
}
```

Characters past rank 7,000 are left out: they are rare or variant forms, and most have no stroke data.


```json
{
  "kind": "characters",            // "characters" (single Hanzi), "words" or "radicals"
  "title": "Top 2000 Characters",
  "strokes": "characters/data/strokes.json",
  "items": [
    { "rank": 5, "simplified": "了", "traditional": ["了", "瞭"],
      "pinyin": ["le", "liǎo", "liào"], "english": "(completed action marker)",
      "meanings": [ { "pinyin": "le", "definitions": ["(completed action marker)"] } ] }
  ]
}
```

- `traditional` lists every traditional form, the usual one first (Taiwan standard).
- `pinyin` lists every reading, the most common first. A word has one, written as one word (`wǒmen`).
- Word lists may add `"hsk": "1"` … `"7–9"` (HSK 3.0 level) per item.
- The radicals list (`radicals.json`) uses the same fields: `rank` is the Kangxi number (1–214),
  `traditional` the Kangxi form and `simplified` its simplified form (the same when there is none).
  Each item adds `"radical"`: `strokes`, `forms` (shapes inside characters, such as 亻),
  `simplifiedForms`, `name` (such as 单人旁), `position` (`left`/`right` for 阝), `characters`
  (the top-2000 characters with this radical, most common first), `totalCharacters` (of about
  9,500 common characters) and `unicode`.
- The stroke files (`strokes/`) hold the stroke shapes for every character used in either list, simplified and
  traditional, keyed by character: `strokes` (SVG outlines, in writing order) and `medians`
  (the centre line of each stroke, used to animate it). Coordinates are 1024 × 1024 with y
  pointing up and the baseline at 900, from Make Me a Hanzi (Arphic Public License).
- The app links the lists: a word shows each of its characters with that character's rank,
  a character shows its radical and the common words that contain it, and a radical shows
  the characters that use it.

The other files in `characters/` (spreadsheets, the PDF and the web page) are for reading and
printing; the app uses only `characters/data/`.

## Bible verses (versions stacked)

Only Bible passage pages use this. Put this line directly above a table: each row is one verse,
shown as the Hanzi (pinyin on tap), then each version as a row of its own underneath: the Greek
or Hebrew first, then the English, then any other versions. The header names the versions, in
the order they are shown; the rows aren't labeled, so name the versions in a `> ` note at the
top of the page. A leading verse number ("16 …") is shown small beside the verse. The `##`
group headings of a verses page aren't shown, and its Hanzi have a size of their own. Greek and Hebrew are recognized by
their letters; Hebrew is set right to left. An empty cell is left out. Settings can hide the
English rows or the Greek and Hebrew rows.

```markdown
<!-- reader: table=verses -->
| Hanzi | Pinyin | SBLGNT | WEB | KJV |
|---|---|---|---|---|
| 1 所以， 弟兄们， … | 1 Suǒ yǐ , dì xiong men , … | Παρακαλῶ οὖν ὑμᾶς, ἀδελφοί, … | Therefore I urge you, brothers, … | I beseech you therefore, brethren, … |
```

A column of Chinese characters (`简体` or `繁體`) is a second Hanzi line: it shares the row's
pinyin (same characters one for one, same word spaces) and is drawn in its own color, chosen
in Settings > Display. Put it right after Pinyin:

```markdown
| Hanzi | Pinyin | 繁體 | SBLGNT | WEB |
|---|---|---|---|---|
| 1 所以， 弟兄们， … | 1 Suǒ yǐ , dì xiong men , … | 1 所以， 弟兄們， … | Παρακαλῶ … | Therefore … |
```

`bible/bible_pages.py` in the ChineseReaderTools repository writes these pages (see its `bible/README.md`). Older app builds
show the Hanzi, pinyin and the first version (the Greek or Hebrew) as an ordinary line.

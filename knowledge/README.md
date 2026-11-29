# Knowledge base

Optional reference material that the `training` and `nutrition` agents consult before giving theoretical recommendations. The repo ships **only the structure**: no books, no summaries of copyrighted works. You bring your own sources.

## How the agents use it

1. They read `knowledge/<area>/INDEX.md` first. It tells them which sources exist, how much to trust each one, and what is **not** covered.
2. They open only the notes relevant to the question.
3. For principles, ranges and theoretical recommendations they **cite the note and page** (using the ID you gave the source). Arithmetic on your own data needs no citation.
4. They keep three things apart: what the source says, the calculation on your data, and their interpretation for you.
5. If no source covers a point, they say so. They never invent a figure and attribute it to a source.
6. If sources disagree, they follow the hierarchy in `INDEX.md` and explain the difference.

If `INDEX.md` has no sources yet, the agents say so and fall back to conservative, widely accepted practice, labeled as such.

## Layout

```
knowledge/
  training/
    INDEX.md        source list, hierarchy, coverage and gaps
    notes/          your own notes, one file per source or topic
    sources/        raw PDFs or books (git-ignored, local only)
  nutrition/
    INDEX.md
    notes/
    sources/
```

## Adding a new source

1. **Choose it well.** Prefer sources you can defend: official guidelines, peer-reviewed reviews, reputable books. Note the author, edition and year.
2. **Check the license.** Summarize in your own words and cite pages. Do **not** paste long passages or whole tables from copyrighted works. Public-domain and openly licensed material can be quoted within its license terms. Keep raw files in `sources/` (git-ignored).
3. **Give it a short ID**, uppercase and stable, e.g. `GUIDE-WHO-2020`, `BOOK-AUTHOR-2014`. The agents cite by this ID.
4. **Write a note** in `notes/<id>.md` using the template below. Record page numbers so claims can be verified.
5. **Register it in `INDEX.md`**: add a row to the sources table, place it in the hierarchy and update the coverage and gaps sections.
6. **Commit** the note and the index. Do not commit `sources/`.
7. **Test it:** ask the coach a question the source should answer and check that the agent cites the right ID and page.

You can ask Claude Code to help: *"Read `knowledge/sources/<file>` and draft a note following the template, in my own words, with page references."* Review the result for accuracy before committing.

## Note template (`notes/<id>.md`)

```markdown
# <ID>: <Title>

- **Author / publisher:**
- **Edition / year:**
- **Type:** guideline | book | review | table | other
- **Audience / population:** (who the advice is written for)
- **Reliability:** (how to weigh it; limitations)

## Key points
- <claim in your own words> (p. 00)
- <claim> (p. 00)

## Figures and ranges
| Item | Value | Conditions | Page |
|---|---|---|---|

## Not covered / caveats
- <what this source does not say; where it should not be extrapolated>
```

## Rules of thumb

- One claim per line, each with a page. A claim without a page cannot be audited.
- Separate the source's recommendation from your own commentary.
- Mark opinions as opinions (e.g. an author's training philosophy is not controlled evidence).
- Record contradictions between sources in `INDEX.md`, not silently in notes.
- Review the index when you add or remove a source, so the hierarchy stays coherent.

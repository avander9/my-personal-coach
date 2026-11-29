# Training knowledge index

The `training` agent reads this file first. Keep it accurate: it decides which sources are trusted and how.

Status: **no sources registered yet.** Until you add one, the agent uses conservative, widely accepted practice and labels it as such. See `knowledge/README.md` for how to add sources.

## Sources

| ID | Title | Author / year | Type | Covers | Note |
|---|---|---|---|---|---|
| _example_ `GUIDE-EXAMPLE-2020` | _Example guideline_ | _Org, 2020_ | guideline | _weekly volume, progression_ | `notes/GUIDE-EXAMPLE-2020.md` |

Delete the example row when you add your first real source.

## Hierarchy (when sources disagree)

1. _Source ID_: _for what (e.g. intensities, progression)_
2. _Source ID_: _for what (e.g. strength, technique)_

Rule: the higher source wins for the topic it is listed for. If a lower source adds nuance, mention it and say which one you apply.

## Coverage

What the sources **do** cover (topics, populations, volumes):
-

## Gaps (what is NOT covered)

The agent must not invent figures for these; it says the material does not support a recommendation:
-

## Known limitations

- Plans in a source are written for a given weekly volume and level. Do not extrapolate them automatically to another volume.
- Opinions of an author (training philosophy, technique) are not controlled evidence.

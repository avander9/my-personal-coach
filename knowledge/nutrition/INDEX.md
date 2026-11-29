# Nutrition knowledge index

The `nutrition` agent reads this file first. Keep it accurate: it decides which sources are trusted and how.

Status: **no sources registered yet.** Until you add one, the agent uses conservative, widely accepted practice and labels it as such. See `knowledge/README.md` for how to add sources.

## Sources

| ID | Title | Author / year | Type | Covers | Note |
|---|---|---|---|---|---|
| _example_ `GUIDE-EXAMPLE-2020` | _Example guideline_ | _Org, 2020_ | guideline | _protein ranges, hydration_ | `notes/GUIDE-EXAMPLE-2020.md` |

Delete the example row when you add your first real source.

## Hierarchy (when sources disagree)

1. _Source ID_: _for what (e.g. quantities and ranges)_
2. _Source ID_: _for what (e.g. general principles)_

Rule: the higher source wins for the topic it is listed for. If sources differ, explain the difference and which reference you apply.

## Coverage

What the sources **do** cover (nutrients, populations, contexts):
-

## Gaps (what is NOT covered)

The agent must not invent figures for these; it says the material does not support a recommendation. Typical gaps to check against your sources:
- calorie targets and deficits
- carbohydrate grams per hour during exercise
- caffeine, gels and other supplements
- protein per meal

## Known limitations

- General recommendations are not individual clinical prescriptions.
- Food-composition values may be generic, branded or user-declared; state which.

# Memory split

Principle: **nothing is lost**. The coach always keeps the original (or, once its `MEMORY.md` becomes an index, a line pointing to the current owner). A fact owned by an assistant is copied to it; the original stays in the workspace's git history. Before any reorganization: commit the workspace.

Owner = who stores the fact. The split exists so each assistant loads only its own context (fewer tokens), not for internal confidentiality.

This file is a **checklist, not a source of facts**: confirm each item with the user before treating it as current.

## Coach (stays with the coach)
- Human profile: age, sex, location, lifestyle, habits, sleep, work schedule.
- Motivation and mindset: long-term ambitions, attitude to the plan, activities they dislike.
- **Health:** injuries, medical treatment (start, dose, notes, referral to their doctor), weight and body-composition history. This is the original source; Training and Nutrition keep a copy of what they use.
- Communication preferences, standing requests (e.g. plain-language analysis), what not to insist on.
- Fundamental decisions: the current plan and agreed strategy.
- Initial interview and profile gaps.
- Historical archive `memory/YYYY-MM-DD*.md` (not modified).

## Training
- Running history, seasons, breaks, confirmed race results.
- Goals: target races and dates, time goals, milestones, long-term weekly volume.
- Current plan: available days and times, block progression, base session, time trials, deloads, treadmill use.
- HR: confirmed maximum, zones, reference values (with the caution of any declared medical factor).
- Home strength: routine, calendar, equipment, progression.
- Shoes (change date, accumulated distance), manually observed metrics.
- Medical treatment as it affects HR and recovery (copy from the coach).

## Nutrition
- Meal schedules, flexible day, sustainable meal plan.
- Protein target and its origin (who set it), gap vs actual intake, log in progress.
- Declared supplements, only as data.
- Preferences, aversions, satiety.
- Medical treatment as it affects appetite (copy from the coach). Weight and trend: requested from the coach or Data when needed.

## Data
- Ingestion: how data is synced, schedule, known gaps, device changes and dates.
- Procedures (not values): scale integration, export generators.
- Observability and dashboards, if any.
- No personal data about the user.

## Memory
- No domain of its own. It is the custodian: this split, `memory/_changes.md` and the index.

## Inconsistencies found
Record here any contradiction found while splitting, and resolve it with the user before migrating.

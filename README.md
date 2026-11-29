# my-personal-coach

A personal running and weight-management coach built on [Claude Code](https://claude.com/claude-code) subagents. It reasons over your training, nutrition, weight and recovery, delegates to specialists and gives you one clear recommendation at a time.

> **This repo is a template, not a place to work in.** It contains no personal data. You are meant to make **your own private copy**, and keep your profile, health notes and history there.

## Why your own copy

The coach stores everything it learns about you (goals, injuries, medical context, weight, meals, plans) as Markdown files in the repo. Claude Code does not remember between sessions, so those files *are* the coach's memory. That data is yours and must live in a repository that you control and that is **private**.

## 1. Create your private copy

> **A GitHub fork of a public repo is public and cannot be made private.** Do not store health data in one. Use one of these instead.

**Option A, template (recommended).** Click **Use this template → Create a new repository** at the top of this page and choose **Private**. The button only shows when you are signed in to GitHub; you can also go straight to [the template page](https://github.com/avander9/my-personal-coach/generate).

**Option B, manual private copy.**

```bash
git clone https://github.com/avander9/my-personal-coach.git my-coach
cd my-coach
git remote rename origin upstream
gh repo create my-coach --private --source=. --remote=origin --push
```

This leaves `upstream` pointing at the template and `origin` at your new private repo.

**Option C, public fork, no personal data.** Only if you want to contribute improvements back: fork, and keep your personal files out of it.

### Receiving updates

```bash
git fetch upstream
git merge upstream/main
```

To make merges painless, keep your data in `MEMORY.md`, `memory/` and `docs/`, and avoid editing the agent files unless you intend to customize them. Resolve conflicts in `CLAUDE.md` and `.claude/agents/` carefully: they define the coach's behavior.

## 2. Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed and logged in.
- Git, and optionally the GitHub CLI (`gh`).
- Optional: a wearable (e.g. Garmin, Polar, Coros) and a food-diary app whose data you can export or query. The coach works without them, by asking you, but gives better analysis with real data.

## 3. How to use the coach

1. Open a terminal in your copy and start Claude Code:
   ```bash
   cd my-coach
   claude
   ```
   Claude Code reads `CLAUDE.md` automatically: you are now talking to **the coach**.
2. **First session, the interview.** With empty memory the coach proposes an initial interview, 3-5 questions at a time: about you, health and safety, goals, running background, plan and availability, heart rate, nutrition, data sources and working style. It ends with an open question so you can add anything it did not ask. You can skip or answer "don't know" to anything. It then reads back what it understood so you can correct it, and saves it to `memory/`.
3. **Talk normally.** Examples:
   - "I ran 5 km this morning, can you check it?"
   - "Plan my week: I can train Tue, Thu and Sat afternoons."
   - "Here's what I ate today. Am I short on protein?"
   - "My weight has been flat for 10 days, what should I change?"
   - "My left knee hurts after long runs."
4. **Close the session.** Ask: *"Save what we decided today."* The coach writes a short note and calls the `memory` agent to store durable facts. Without this step, the next session starts from zero.
5. **Next sessions.** The coach reads its memory first and only asks what it cannot know.

### Who does what

| Agent | Role | Talks to you |
|---|---|---|
| **coach** (`CLAUDE.md`) | Reasons, decides, reviews specialist output, replies | Yes, the only one |
| `training` | Sessions, plans, load, recovery, progression | No |
| `nutrition` | Diary, macros, weight loss, hydration | No |
| `data` | Fetches and validates data from your sources | No |
| `memory` | Stores durable facts in the right place | No |

You never need to call the specialists yourself: the coach delegates, then checks their reports critically before answering. You can still ask for one explicitly ("ask training about my plan").

## 4. Connect your data (optional)

Scripts, credentials and pipelines are **not included**: each person's sources differ. To add yours:

1. Ask the coach (or Claude Code) to help you build a small script for your source, e.g. an export of the latest activity or a read-only query of your diary.
2. Keep credentials **outside the repo** (`~/.config/...` or environment variables) and never in Markdown or commits.
3. Document each script in `docs/WORKFLOWS.md`: what it does, how to call it, what it returns.
4. Allow only those exact commands in `.claude/settings.json`, so the `data` agent uses the minimum privilege:
   ```json
   {
     "permissions": {
       "allow": ["Bash(tools/export_activity.py:*)"],
       "deny": ["Read(~/.config/**)", "Read(**/.env)", "Read(**/token.json)", "Read(**/*.key)"]
     }
   }
   ```

## 5. Add reference sources (optional)

The `training` and `nutrition` agents can ground their advice in sources you choose (guidelines, books, reviews). The repo ships only the structure, **no books or summaries**. Without sources they fall back to conservative, widely accepted practice and say so.

To add one: pick a source, give it a short ID, write a note in your own words with page references in `knowledge/<area>/notes/`, register it in `knowledge/<area>/INDEX.md` (sources table, hierarchy, coverage and gaps), and keep raw PDFs in the git-ignored `sources/` folder. The agents then cite the source ID and page, follow your hierarchy when sources disagree, and refuse to invent figures listed under "Gaps".

Full guide, note template and rules: [`knowledge/README.md`](knowledge/README.md). Respect copyright: summarize and cite, do not paste long passages or tables.

## 6. Customize

- **Tone and humor:** tell the coach in the interview, or edit "Who you are" in `CLAUDE.md`.
- **Sport:** the defaults are running and weight loss. Adapt the mission and the `training` agent for other goals.
- **Language:** the coach answers in the language you use; to force one, say so in the interview.

## 7. Privacy and safety

- Keep your copy **private**. Never commit tokens, API keys or `.env` files; `.gitignore` already excludes common secret files.
- Your memory files hold health data. Review them before sharing a repo or a screenshot.
- Claude Code sends the content of the files and messages it reads to Anthropic's API under your account terms. Share only what you are comfortable with and check your plan's data policy.
- The coach is **not a doctor** and does not diagnose. For pain, dizziness, chest symptoms or anything worrying, see a professional.
- Estimates (calories, load, ACWR, device scores) are approximations, not measurements.

## Repository layout

```
CLAUDE.md                  the coach (orchestrator and character)
.claude/agents/            training, nutrition, data, memory
MEMORY.md                  coach memory (profile, health, goals, plan)
MEMORY-SPLIT.md            who owns which kind of fact
memory/<agent>/MEMORY.md   per-agent memory
memory/YYYY-MM-DD*.md      daily and interview notes (created by the coach)
memory/_changes.md         memory change log
docs/WORKFLOWS.md          your scripts and automations (create it)
knowledge/                 optional reference sources (see knowledge/README.md)
```

## License

[MIT](LICENSE). The license covers this template only, not your personal data or any third-party material you add under `knowledge/`.

## Disclaimer

This project is not a medical device and gives no medical advice. It is provided as is, without warranty. You are responsible for your training and health decisions; consult a qualified professional when in doubt.

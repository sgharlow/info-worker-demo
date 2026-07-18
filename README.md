> 📦 **Archived** — Demonstration repo, Dec 2025. Demo concluded; not maintained. Code and history remain browsable.

# Claude Code Recipes for Information Workers

[![Skill Crossroads](https://skillcrossroads.com/api/badge/sgharlow/info-worker-demo.svg)](https://skillcrossroads.com/s/sgharlow/info-worker-demo)

Claude Code artifacts graded by [Skill Crossroads](https://skillcrossroads.com) — click the badge for the evidence-cited scorecard.

A library of **200+ Claude Code slash commands** ("recipes") that turn everyday knowledge-work
into one-line prompts — meeting notes → action items, performance-review drafts, PRD/requirements
docs, incident root-cause analysis, weekly status reports, and more. Built for engineers, PMs,
QA, and people managers.

## Use it

Copy the commands into your Claude Code config:

```bash
cp -r .claude/commands ~/.claude/commands   # personal, across all projects
# or keep them in a project's .claude/commands/ for the whole team
```

Then in Claude Code, invoke a recipe and pass your input as the argument:

```
/recipe-001 <paste your meeting notes here>
```

Each recipe is a single `.md` file in [`.claude/commands/`](./.claude/commands) with a
`description` and a prompt template that reads `$ARGUMENTS`. See
[`recipe-template.md`](./recipe-template.md) to author your own.

## 30-minute team demo

[`DEMO-GUIDE.md`](./DEMO-GUIDE.md) is a ready-to-run 30- or 45-minute demo (meeting notes,
performance reviews, PRDs, incident RCA, status reports) for showing the productivity gains to a
mixed audience of engineers, PMs, QA, and managers.

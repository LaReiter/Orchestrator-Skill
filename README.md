# Orchestrator Skill

A Claude Code skill that offers a structured way to plan and build projects. Claude acts as an **orchestrator**: it finds out what you want, splits the work into parallel tasks, and hands them to a team of agents.

## What it does

When you type `/orchestrate`, Claude:

1. **Asks what you want**: plan, build, or plan and then build.
2. **Quizzes you** with up to 10 clickable questions about scope, audience, tech stack, style and what "done" means.
3. **Confirms your intent** in a short summary (`intent-summary.md`) that you approve or change.
4. **Designs a team** of 1–7 worker agents, each with its own expert persona and files, plus a reviewer. Each agent gets a model and effort level that fits its task: Haiku, Sonnet or Opus, and rarely Fable for an exceptionally hard task.
5. **Shows you the team** as a list inside the question dialog, for approval before any work starts.
6. **Runs the agents** in parallel, in waves when some tasks depend on others, and joins their work together.
7. **Reviews** the result against your confirmed intent and fixes problems.
8. **Delivers** a plan (`plan.md`), a finished product, or both. With "plan and build", nothing gets built until you approve the plan.

You can change things at every approval step.

## When to use it

Use it for projects big enough to benefit from planning and splitting up, for example:

- building a small game, web app or tool
- planning a project before you commit to it
- turning an existing plan into a working product

For a quick fix or a single small change, just ask Claude directly.

The skill works best when the session runs on **Opus 5.6 with high effort**.

## Installation

Copy the `orchestrate` folder into your Claude Code skills folder.

**For all your projects** (personal skill):

```bash
# macOS / Linux
cp -r orchestrate ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse orchestrate "$HOME\.claude\skills\"
```

**For one project only**: copy it to `.claude/skills/` inside that project.

Then start a new Claude Code session and type:

```
/orchestrate
```

You can add context after the command, for example `/orchestrate build a puzzle game`.

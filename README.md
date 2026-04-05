# Claude Implement Skill

A single-agent implementation pipeline for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Gives Claude a structured 7-step workflow for implementing features, fixing bugs, and making code changes — with built-in investigation, testing, end-to-end verification, self-review, and clean commits.

## Installation

Copy the skill file into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/implement
cp SKILL.md ~/.claude/skills/implement/SKILL.md
```

## Usage

In Claude Code, invoke the skill with:

```
/implement <task description>
```

For example:

```
/implement add rate limiting to the /api/users endpoint
/implement fix the bug where deleted items still appear in search results
/implement refactor the auth middleware to support API keys
```

## The 7-Step Pipeline

1. **Investigate** — Read relevant code, understand the current state, identify risks
2. **Plan** — Decide which files to change and how, note ambiguities
3. **Implement** — Make minimal, focused code changes
4. **Test** — Run existing tests, fix failures
5. **E2E Verify** — The most important step. Act as QA: curl endpoints, verify data, trace logic, check for contradictions. Loop back to fix if anything is wrong.
6. **Self-Review** — `git diff` every change, review critically, remove dead code and debugging leftovers
7. **Commit & Report** — Clean commit with structured report of what changed, test results, verification details, and concerns

## How It Works

The skill launches a background agent with full permissions that executes all 7 steps autonomously. It uses Claude Code's `TaskCreate`/`TaskUpdate` tools to track progress through each step. The agent will loop between implementation and verification until the change is clean, then commit and report back.

## Requirements

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)
- A git repository (the skill commits changes but does not push)

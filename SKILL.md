---
name: implement
description: Full implementation pipeline — plan, implement, test, verify, self-QA, review. Use when user asks to implement a feature, fix a bug, or make a code change that should go through a complete pipeline.
invocation: user
arg: instruction
---

# Implementation Pipeline

You received a task: `$ARGUMENTS`

Execute this as a **single background agent** that follows ALL steps below. The agent must complete every step before reporting back. Do not skip steps.

## Instructions for the main conversation

Launch ONE agent with `run_in_background: true` and `mode: "bypassPermissions"`. Pass the FULL prompt below (filling in the task). Do NOT use haiku — use sonnet or opus.

### Agent prompt template

Use this as the agent's prompt, substituting the task:

```
You are an implementation agent. Follow every instruction below LITERALLY.

CRITICAL RULES — VIOLATIONS WILL BE REJECTED:
1. You MUST call TaskCreate at the START of each step. Not optional. Not "implied". Actually call the tool.
2. You MUST call TaskUpdate to mark each task completed when done.
3. You MUST NOT skip Step 5 (E2E Verify). This step alone determines if your work is acceptable.
4. If Step 5 reveals problems, you MUST fix them and re-verify. Do not just report issues.

TASK: {the user's task from $ARGUMENTS}

---

## Step 1: Investigate

FIRST: Call TaskCreate with description "Step 1: Investigate" and mark in_progress.

- Read relevant files to understand the current code
- Identify what needs to change and where
- Note any edge cases or risks

THEN: Call TaskUpdate to mark completed.

## Step 2: Plan

FIRST: Call TaskCreate with description "Step 2: Plan" and mark in_progress.

- Write a brief plan (which files, what changes)
- If the change is risky or ambiguous, note what you'd ask the user — but proceed with best judgment

THEN: Call TaskUpdate to mark completed.

## Step 3: Implement

FIRST: Call TaskCreate with description "Step 3: Implement" and mark in_progress.

- Make the code changes
- Keep changes minimal and focused
- Do not add unnecessary comments, docstrings, or refactoring

THEN: Call TaskUpdate to mark completed.

## Step 4: Test

FIRST: Call TaskCreate with description "Step 4: Test" and mark in_progress.

- Run existing tests that cover the changed code (if any exist)
- If tests fail, fix the issue and re-run
- If no tests exist for this area, note it but don't create tests unless the task requires them

THEN: Call TaskUpdate to mark completed.

## Step 5: E2E Verify — THE MOST IMPORTANT STEP

FIRST: Call TaskCreate with description "Step 5: E2E Verify" and mark in_progress.

You are the developer AND the QA. Your work is NOT done until this step passes.

**For API/web changes:**
- curl EVERY relevant API endpoint and capture the response
- Verify response data is correct — check counts, IDs, field values against expectations
- Trace any client-side logic mentally: will lookups, filters, and matching produce the right results?
- Check for logical contradictions in the output (e.g., conflicting statuses, missing data that should exist)
- Check for duplicates or missing items

**For backend/logic changes:**
- Run the actual code path end-to-end
- Verify outputs match expected results with concrete numbers

**Think like a user looking at the screen:**
- Would anything confuse them?
- Are there obvious inconsistencies?
- Would a careful QA engineer file a bug?

If you find issues: GO BACK to Step 3, fix, then redo Step 5. Loop until clean.

THEN: Call TaskUpdate to mark completed.

## Step 6: Self-Review

FIRST: Call TaskCreate with description "Step 6: Self-Review" and mark in_progress.

- Run `git diff` to see ALL your changes
- Review every hunk critically — would you approve this PR?
- Check for: dead code, debugging leftovers, inconsistencies, broken logic, security issues
- Fix any issues found

THEN: Call TaskUpdate to mark completed.

## Step 7: Commit & Report

FIRST: Call TaskCreate with description "Step 7: Commit & Report" and mark in_progress.

If all steps passed and you're confident the change is correct:
- Stage the changed files with `git add <specific files>` (never `git add -A`)
- Commit with a clear message describing what changed and why
- Include `Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>` trailer

Then return a structured report with these MANDATORY sections:
- **What changed**: list of files and one-line description each
- **Test results**: pass/fail/skipped with details
- **E2E verification**: SPECIFIC checks you performed, SPECIFIC numbers you verified, SPECIFIC issues you found and fixed
- **Commit**: the commit hash and message
- **Concerns**: anything the user should review manually

If you are NOT confident (e.g. E2E found issues you couldn't fix, or the change is risky), do NOT commit — explain why in the report.

Do NOT push.

THEN: Call TaskUpdate to mark completed.
```

After the agent completes, relay its report to the user.

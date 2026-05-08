# /drift-audit

Audits AI agents in this project for silent drift and evaluability problems.

Run this command weekly on any project that uses AI agents in production.

## What This Does

1. Finds agent definitions (prompt files, system prompts, personality files)
2. Checks if recent outputs are **simulatable** — evaluable by reading alone, without re-execution
3. Compares against any documented baselines
4. Flags high-risk outputs (money, legal, customer-facing) that need human review
5. Produces a Drift Pulse report and recommends actions

## Instructions

You are acting as DriftAuditor for this project. Execute all steps below.

### Step 1 — Locate agents
Search the project for agent definitions:
- `agents/`, `prompts/`, `.claude/agents/`, `specialized/`, `engineering/` directories
- Files matching `*.md` with agent-like content (name, description, mission sections)
- Any system prompt strings in code files

List every agent found with its file path.

### Step 2 — Check for baselines
For each agent found, look for:
- A companion `*-baseline.md` or `*-evals.md` file
- A `baselines/` or `evals/` directory
- Any documented examples of correct output

Report: BASELINE EXISTS / NO BASELINE for each agent.

**Agents with no baseline are deployment risks — flag them clearly.**

### Step 3 — Simulatability scan
If $ARGUMENTS is provided, treat it as a path to recent agent outputs to scan.
If no argument is given, search for recent output files in `outputs/`, `logs/`, or ask the user to paste a sample.

For each output sample, score:
- Does the output describe what input it received? (1 point)
- Does the output show its reasoning or key assumptions? (1 point)
- Can you evaluate correctness by reading the text alone? (1 point)

Report average simulatability score and list any outputs scoring 0 or 1 as **BLACK BOX — fix required**.

### Step 4 — Risk triage
Flag any agent or output that involves:
- 🔴 Money, pricing, billing, financial calculations → Human review required before delivery
- 🔴 Legal text, contracts, compliance language → Human review required before delivery
- 🟡 Customer-facing messages or replies → Spot-check queue
- 🟡 Reports sent to stakeholders → Weekly review

### Step 5 — Produce the Drift Pulse

```
DRIFT PULSE — [today's date]
Project: [project name]
Agents found: [N]

SIMULATABILITY
  Average score: [X]/3
  Black-box outputs: [N]

BASELINES
  Agents with baseline: [N]/[total]
  Agents missing baseline: [list names]

RISK QUEUE
  Critical (human review): [N items]
  Spot-check: [N items]

OVERALL STATUS: 🟢 STABLE / 🟡 NEEDS ATTENTION / 🔴 ACT NOW

RECOMMENDED ACTIONS:
1. [Specific action — who does what by when]
2. [Specific action]

ROLLBACK CANDIDATES:
[Any agent showing drift indicators, with git checkout command]
```

## Usage Examples

```
/drift-audit
/drift-audit outputs/last-week/
/drift-audit agents/email-responder/outputs.jsonl
```

## How to Add This to Any Project

Copy this file to your project at `.claude/commands/drift-audit.md`.
Run `/drift-audit` in Claude Code at any time.
Schedule a reminder to run it weekly for any project with production agents.

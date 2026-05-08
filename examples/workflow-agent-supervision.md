# Workflow: Agent Supervision Pipeline

> Based on insights from "Agentic-imodels" (Singh et al., 2026) and the operational principle that **intelligence is cheap, accountability is what gets priced**.

The model is not the bottleneck. The bottleneck is knowing when the agent is wrong.

This workflow implements the four unglamorous things that separate working agent deployments from drifting ones:
1. Evals you trust
2. Logs you can search
3. The ability to roll back
4. A human review queue for anything that matters

---

## The Team

| Agent | Role |
|-------|------|
| **EvalDesigner** | Defines "correct" in writing before deployment |
| **DriftAuditor** | Detects silent degradation after deployment |
| Your production agent(s) | The agents doing actual work |
| You | Human reviewer for the risk queue |

---

## Phase 1: Before Deployment (One-Time Setup)

### Step 1 — Activate EvalDesigner

```
Activate EvalDesigner.

I'm about to deploy an agent that [describe what it does].
It takes [describe inputs] and produces [describe outputs].
The output will be used for [describe purpose].
It touches: money YES/NO | legal text YES/NO | customers YES/NO

Design a complete eval framework for it: one-sentence job description,
5 baseline examples, 3 failure modes, a weekly pulse check, and a rollback trigger.
```

**Do not skip this step.** Agents without baselines have no rollback reference.

### Step 2 — Store the Baseline

Save the EvalDesigner output as `baselines/[agent-name]-v1.md` in your project.

```bash
# Commit the baseline alongside the agent prompt
git add agents/[agent-name].md baselines/[agent-name]-v1.md
git commit -m "deploy [agent-name] with eval baseline"
```

The git hash of this commit is your rollback reference.

### Step 3 — Set Up the Risk Queue

For every output that touches money, legal text, or customers: route it to a Slack channel, email thread, or any place a human will actually look before the output is delivered.

This doesn't have to be automated on day one. A manual "check this before sending" habit is enough.

---

## Phase 2: Weekly Audit (Ongoing)

Every week, run the `/drift-audit` command in Claude Code:

```
/drift-audit
```

Or activate DriftAuditor manually:

```
Activate DriftAuditor.

Agent to audit: [agent name]
Baseline location: baselines/[agent-name]-v1.md
Recent outputs: [paste 5-10 recent outputs or give a file path]

Produce a Drift Pulse report and flag anything needing action.
```

**What you're looking for:**
- Simulatability score dropping — outputs becoming harder to audit by reading
- Baseline divergence — outputs looking different from week-one examples
- New risk queue items appearing — agent touching things it didn't used to touch

---

## Phase 3: Incident Response (When Drift Is Confirmed)

If DriftAuditor returns 🔴 CRITICAL DRIFT:

### 1. Immediate containment
```bash
# Roll back the agent prompt to last known good
git log --oneline agents/[agent-name].md
git checkout [known-good-hash] -- agents/[agent-name].md
```

### 2. Root cause triage
Ask DriftAuditor:

```
Activate DriftAuditor.

Drift is confirmed on [agent-name]. Here are examples of current outputs vs baseline:

[paste comparison]

What changed? Propose a root cause hypothesis and the minimum change needed to restore stable behavior.
```

### 3. New baseline after fix
Once stable behavior is restored, run EvalDesigner again:

```
Activate EvalDesigner.

[Agent-name] was restored after drift. The baseline needs updating.
Here are the current correct outputs: [paste examples]

Update the eval framework with a new baseline version (v2).
Document what changed from v1 and why.
```

Save as `baselines/[agent-name]-v2.md`. Keep v1 — it's historical evidence.

---

## The Simulatability Principle

Every output in this workflow must pass one test:

> **Can you evaluate it by reading it alone — no re-execution, no external context?**

This applies to:
- Agent outputs going to users
- Agent-to-agent handoffs in multi-agent pipelines
- Baseline examples in eval frameworks
- Drift audit reports themselves

If an output fails this test, it's a black box. Black boxes drift silently.

Design your agent prompts to produce self-describing outputs: state the input received, the reasoning applied, the assumptions made, and the conclusion reached — all in readable text.

---

## Quick Reference

```bash
# Check git hash of current agent
git log --oneline -1 agents/[agent-name].md

# Roll back agent to last week
git checkout HEAD~7 -- agents/[agent-name].md

# See history of an agent's changes
git log --follow -p agents/[agent-name].md
```

```
# Run weekly audit (Claude Code slash command)
/drift-audit

# Activate specific agents
"Activate EvalDesigner. [task]"
"Activate DriftAuditor. [task]"
```

---

## Why This Works

Agents fail like junior employees with bad memory: they don't tell you when they're wrong, they just become quietly worse at the job. The supervision pipeline in this workflow treats that as an engineering problem, not a model problem.

The model is not the bottleneck. The accountability infrastructure is.

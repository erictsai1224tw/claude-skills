---
name: agent-model-routing
description: Decision rules for routing steps in an agentic coding workflow to Opus, Sonnet, or Haiku. **Must be used** whenever the user is planning a multi-agent task, configuring sub-agents, discussing token usage or cost, complaining about agent sessions being expensive, setting up CLAUDE.md or SPEC.md workflows, working with git worktrees and agents, or hesitating about which model to assign to a step. Triggers on keywords including: model routing, dispatch, sub-agent config, save tokens, reduce usage, cost optimization, Opus vs Sonnet vs Haiku, plan mode, worktree agent, ccusage, agent orchestration, and any "which model should handle this" discussion.
---

# Agentic coding three-model routing

Decision rules for assigning Opus, Sonnet, or Haiku to each step in a multi-agent coding workflow. Core principle: **Opus plans, execution is dispatched by risk**. When Opus writes the plan in enough detail, downstream Haiku/Sonnet can nearly transcribe it — that's where the savings come from.

## Decision flow

```
New task
  ↓
Planning phase needed? (architecture decisions, multi-step work)
  ├─ Yes → Haiku scans context → Opus writes detailed plan → Execution phase
  └─ No  → Execution phase
       ↓
Execution task nature?
  ├─ High risk, hard to debug, rerun cost is hours → Opus executes
  ├─ Needs judgment, general reasoning, most coding → Sonnet executes
  └─ Purely mechanical (batch edits, template fills) → Haiku executes
```

## Phase 1: Before planning

### Step 1 — Haiku scans the codebase first

The most expensive failure mode of planning is letting Opus read a pile of files to understand the current state. That single turn can burn 10x more tokens than needed.

**Do this instead**: use Haiku (or Sonnet) to produce a context scan first:

- Project architecture summary
- List of relevant files
- Key interfaces and function signatures

Then feed **only the summary** to Opus. Plan quality rarely degrades, but token cost drops substantially.

**Anti-pattern**: launching Opus plan mode and letting it `find . -name "*.py" | xargs cat`.

### Step 2 — Opus writes the plan

Plan granularity directly determines downstream cost. The goal: write a plan that downstream models can nearly transcribe.

**Good plan** (downstream Haiku can execute):

> In `src/synthesis/repair.py` around line 120, add `apply_sv_fix(tree: AST) -> AST`. Logic: (1) check Annex B entry → (2) apply matching rewrite rule → (3) return new tree.

**Bad plan** (downstream has to think, forcing Sonnet+ cost):

> Modify the repair module to support SystemVerilog.

The more the plan specifies file paths, line numbers, function signatures, and step-by-step logic, the further down the model tier execution can go.

## Phase 2: Execution dispatch

The dispatch rule is **not** "use cheaper models for simpler tasks". It's **"use more reliable models when failure is expensive"**.

### Opus execution (counterintuitive but sometimes cheapest)

**Use when**:

- A single failure requires rerunning an entire pipeline (synthesis flow changes, data preprocessing changes, training config changes)
- Hard-to-debug reasoning tasks
- High-stakes architectural changes

**Why this saves money**: suppose Sonnet fails 20% of the time and Opus fails 5%. Opus costs more per call, but expected total cost (including reruns) is lower. Don't optimize single-step cost when rerun cost dominates.

**Decision test**: "If this step fails, how long does the rerun take?" If the answer is measured in hours, use Opus.

### Sonnet execution (standard sweet spot)

**Use when**:

- General coding tasks requiring judgment
- Medium-complexity refactors
- Code reading, debugging, typical reasoning
- **Default choice for most execution work**

### Haiku execution (mechanical tasks only)

**Use when**:

- Batch renaming, formatting
- Running pre-written scripts
- Filling templates with provided content
- Simple file moves or path adjustments

**Critical anti-pattern: don't give Haiku tasks that require *judgment***

Tasks like "does this code have a bug?", "what does this error mean?", or "evaluate this design" will get plausible-sounding but wrong answers from Haiku. The downstream debugging cost (paid in Sonnet/Opus rates) exceeds what Sonnet would have cost in the first place.

## Main agent model selection at startup

The `main` agent (the one the user chats with) runs every turn. Its model choice has compounding cost impact.

**Default: start with Sonnet** (`--model sonnet`)

Rationale:

- Orchestration work (file reads, tool calls, clarifications, small edits) doesn't need Opus-level reasoning
- Use `/model opus` mid-session for planning moments, then `/model sonnet` to return to execution
- Launching with Opus means every trivial interaction pays Opus rates

**Start with Opus only when** the session is known upfront to be pure reasoning with no execution — e.g., a dedicated planning or brainstorming session.

## Sub-agent configuration template

In `.claude/agents/`, specify model per agent role:

```yaml
# scanner.md
---
model: haiku
---
Scan project structure, read specified files, produce summaries.
Do not evaluate or make judgments. Output: architecture summary,
file list, key interfaces.
```

```yaml
# planner.md
---
model: opus
---
Given a scanner summary, produce an execution plan. Plan must include
file paths, line numbers, function signatures, and step-by-step logic
detailed enough for downstream execution to transcribe.
```

```yaml
# executor.md
---
model: sonnet
---
Given a detailed plan from planner, execute the modifications.
Follow the plan literally when possible; flag ambiguity rather than
resolving it silently.
```

## Anti-patterns to avoid

<details>
<summary>Skipping the Haiku scan before planning</summary>

Launching Opus plan mode directly and letting it read files is the single most expensive pattern. One extra Haiku call is vastly cheaper than letting Opus rummage through the codebase.
</details>

<details>
<summary>Plans too vague for Haiku to execute</summary>

Short plan → downstream must think → downstream needs Sonnet+ → savings evaporate.
Detailed plan → downstream transcribes → downstream can drop to Haiku.
</details>

<details>
<summary>Using Sonnet for execution when rerun cost is hours</summary>

Test: "If this fails, how long to rerun?" If hours, use Opus. Don't optimize single-step cost at the expense of pipeline rerun cost.
</details>

<details>
<summary>Feeding multiple worktrees to Opus for planning</summary>

Opus plans should scope to a single worktree. Cross-worktree comparison is faster and more accurate done by a human than by an LLM.
</details>

<details>
<summary>Giving judgment tasks to Haiku</summary>

Haiku returns plausible-but-wrong answers for evaluation, debugging, or design critique. The cleanup cost exceeds what Sonnet would have cost.
</details>

<details>
<summary>Starting the main session with Opus by default</summary>

Every trivial orchestration turn (ls, reading a log, small clarification) pays Opus rates. Start with Sonnet, switch to Opus for planning moments only.
</details>

## Supporting cost controls

These are not model-routing decisions but share the same goal:

- **Clear context on task switch**: `/clear` between unrelated tasks. Long sessions replay history every turn.
- **`/compact with instructions`**: specify what to preserve; more precise than auto-compact.
- **Trim CLAUDE.md**: keep only what's needed every turn. Move the rest to `docs/` and reference on demand.
- **Install `ccusage`**: measure per-session token burn to identify personal waste patterns.
- **Scope sub-agents tightly**: "read these 50 files and find pattern X" is fine; "explore related files" leads to runaway reads.

## Quick decision checklist

For any agentic coding task, ask in order:

1. Is planning needed? → If yes: Haiku scan + Opus plan, in that order.
2. Is the plan detailed enough for a cheaper model to transcribe? → If no, make it more detailed before execution.
3. What's the rerun cost if this step fails? → Hours → Opus. Minutes → Sonnet. Seconds → Haiku (if mechanical).
4. Does this step require judgment? → If yes, don't assign to Haiku.

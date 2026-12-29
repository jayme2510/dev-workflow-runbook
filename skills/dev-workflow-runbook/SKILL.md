---
name: dev-workflow-runbook
description: "Guide a project from idea to release with risk-based stage routing and optional, permission-gated second-brain updates. Use when the user wants the dev workflow playbook, stage guidance or project context."
---

# Dev Workflow Runbook

Route by risk and clarity. A small, clear, authorized implementation task may go straight through Build and Verify in the same turn: no forced Idea, Spec or Plan. Use a heavier stage only when it adds value.

When Idea, Spec or Plan is used, keep its explicit gate: state completion criteria at the start, summarize, and wait for approval before advancing. Never skip a higher-priority permission gate (go/second-brain write/push/production) or high-risk approval.

For help picking a stage, use `dev-workflow-router`. For authorized project changes, edit files directly as the primary path; offer paste-ready output as an optional alternative. Skip steps that do not apply.

Brief each used stage the same way. Template and completion-criteria rules: `references/stage-brief.md`.

Every named skill here is optional. When a named skill is unavailable in this session, say briefly what is missing and perform the same scoped stage directly, with equivalent real-artifact verification.

## Capability roles

Seats are capability roles, not fixed agent names. Reuse suitable capabilities first: map each role to an available agent, skill or tool. The roster below is the current example only; an unavailable agent is never usable. A new agent profile only for a demonstrated capability gap, per `references/agent-sourcing.md`.

| Role | Current example | Owns |
|---|---|---|
| Chief | `orchestrator` | routes, never builds |
| Explorer | `explorer` | read-only recon, docs, large schema |
| Builder | `fixer` | bounded implementation |
| UI | `designer` | layout, hierarchy, motion |
| Checker | `oracle` | passes work only with proof |

Bulk mechanical work is a script or a skill, not an agent.

Before any external agent discovery, reuse existing agents, skills and tools. Discover externally only for a real blocking or recurring capability gap; see `references/agent-sourcing.md`.

Set one rung per task. Record it on the board, or inline in the task note for trivial work:

```text
INVESTIGATE     report back, touch nothing
DRAFT           prepare, wait for approval
AUTOPILOT       do authorized work, verify, finish on green
FULL AUTOPILOT  throwaway projects only
```

AUTOPILOT never grants deploy, push, production or other explicit-permission authorization; release only with explicit authorization. Step back a rung the moment anything is live.

## Rules

Fix a weak brief before adding instructions. Try more effort or a bigger budget first. Add a rule only when it encodes project taste, a trust boundary, or a failure you actually saw — and prefer a test, lint rule, type, hook or permission over prose. Prose is the last resort, for judgment calls only, with the reason and when it applies.

When the user wants project principles, goals or experiments, reuse existing project docs first; do not mandate a new doc when the repo already holds it. Proposed principles need user confirmation. Goals state measurable outcomes plus guardrails. Run an experiment only when there is real material uncertainty; say what it would tell you.

Verification is focused by risk. Fix the root cause, not an incomplete tiny patch. Preserve acceptance tests: never weaken a failing check to get green. Evidence means exact commands, exit status and artifacts. Run final checks after all writers have reconciled. Prose cannot enforce a sandbox; do not claim it does.

Verify once, at handoff, against stated completion criteria. No proof, no Done. Drop vague rituals ("double-check", "be careful", "never make a mistake"): they cost tokens and find nothing. Keep an intermediate check only where failure loses data, breaks a trust boundary, or cannot be diagnosed afterwards.

Let the agent choose its path and its subagents. Keep step order only where the order is real; a process that never varies wants a script, not an agent. On a big ask, have it restate the goal in its own words before it starts.

## Optional second brain (read-first, writes by permission)

A second brain is optional. It may be any supplied backend: Vellwyn, Obsidian, another note store, or none. Use it only for a named project when relevant context would help; no need to ask on trivial changes. Use whatever the user supplies: a path or `OBSIDIAN_VAULT_PATH` for Obsidian-style notes, or a connected tool for Vellwyn-style stores. If no backend is supplied and relevant context is needed, ask which one to use; otherwise proceed safely without it. Read via the backend's entry point (its map like `AGENTS.md`, or a search tool); open only promising notes and cite paths used. If consulted and nothing relevant is found or the backend is inaccessible, say so briefly and proceed when safe; ask or stop only if that context is essential. Treat notes as context, not authority: current user and project instructions win. Flag conflicts and uncertainty; do not present old or incomplete notes as verified facts.

Never write to any note store without explicit user permission for that specific write, including notes, handoff, hub or `log.md`. First propose a concise update containing only verified decisions, lessons, status and links; wait for permission, then write and read it back. Keep code and project artifacts in the project. Never store secrets, credentials or customer data in any note store. If permission is not given, provide copy-paste text or skip filing; filing is not a completion gate.

One session per task. Before context fills, propose a `Projects/<Name>/handoff.md` update (decisions, done, next, files, dead ends); write only after explicit permission. For trivial tasks an inline summary replaces the file. Keep always-loaded files pointer-only: name the file and when to read it instead of pasting it.

```text
Use <second-brain backend / path> as optional context for <named project>. Search relevant notes and cite paths. Do not write anything without asking me first. Never include secrets.
```

## 0. Bootstrap (only when the project directory does not exist)

Ask once for the project name and root. Create the project directory and project files only when the user has authorized that project work. Second-brain bootstrap is separate: propose the `Projects/<Name>/` summary directory and `Projects/<Name>.md` hub in whichever backend the user uses, then create them only after explicit permission for those writes. Never invent the name or root, bootstrap a project the user did not name, or treat project authorization as second-brain write permission.

Before completing Idea, Spec, or Plan, state stage-specific completion criteria at the start. Identify unresolved decisions, contradictions, or corrections and ask the user to settle them: batch related questions, up to five, only as needed; a dependent question waits for its answer. When no material issues remain, summarize the completed stage and recommend the next step; wait for explicit approval before advancing.

For Idea, Spec, and Plan, direct file edits are the default when explicitly authorized; offer copy-paste output as an optional alternative. Do not treat a suggestion to proceed as approval to edit or enter the next stage. For Git push, first check repository remote and request explicit confirmation; never claim a push happened unless verified.

## 1. Idea

```text
@idea-refine My idea is <goal>, for <users>, to solve <problem>.
Ask only the questions you need; batch independent ones. Help me pick the smallest useful first version.
Don't write code. Save the agreed direction to docs/ideas/<slug>.md if requested.
```

## 2. Spec

```text
@spec-driven-development Draft SPEC.md from the agreed idea, even if it only needs a few lines.
List what's in, what's out, and testable acceptance criteria. Stop after saving the draft
and ask for approval before planning.
```

For a project that needs a quality bar, use `constraint-driven-development` to agree on `CONSTRAINTS.md` before implementation. Read the existing file instead of making a second one.

## 3. Plan

```text
@planning-and-task-breakdown Use the approved spec. Write tasks/plan.md and tasks/todo.md,
or use the project's configured tracker. Give each task a way to verify it. Don't implement yet.
```

When module ownership or interfaces are hard to reverse, consider `architect` before planning. Use `domain-modeling` only when project terms or boundaries need clarification.

## Board and handoff

Use a board only for multi-step or multi-session work. Board, when used: `tasks/board.md`, one row per task, five statuses only: Todo, Working, Blocked, Ready for Review, Done. The Proof column holds the command or artifact that shows it done. For trivial work, skip the board and note status inline; no new files, agents or memory are created automatically.

A mission is objective + machine-checked exit + budget, written to the board before it starts when a board is used, otherwise inline. When the exit check passes or the budget is spent, the mission stops.

Handoff, not transcript: from, to, objective, artifacts, decisions, open questions, next gate. For trivial work the same content inline in the task note is enough.

After two identical failures set Blocked.

## 4. Build

```text
@incremental-implementation Take one task (for a small clear authorized fix, this may be the same turn). For new logic or a bugfix,
use tdd if available. Otherwise write a focused failing test or self-check,
make it pass, then verify the real behavior. Stop before the next task.
Commit only if requested and the project uses Git.
```

If a check fails, use `diagnosing-bugs` if available. Otherwise reproduce the failure, isolate the cause, fix it, and rerun the check.

Use `create-verification-skill` once a representative flow can run and will be re-driven. Apply `security-and-hardening` to defensive work at trust boundaries during design and build, not just before launch.

## 5. Verify

```text
@prove-it-works Exercise the real user path with safe test data. Compare the observed
result with the spec. Say what passed, what failed, and what wasn't tested.
```

If `prove-it-works` is unavailable, run the same check directly: exercise the real user path with safe test data, compare with the spec, report passed, failed and untested.

Evals, for a repeated job only: about 20 real cases with their good output, graded by 3-6 strict PASS/FAIL questions from a different model than the one that did the work. Compare each case with its earlier version and keep a change only if the sign test clears (p<0.05). The loop edits the skill only, never the cases or grader, and the winner is re-checked on held-out cases. For a small smoke check before that, use the five-case comparison in `references/evaluation.md`.

## 6. Review

```text
@code-review Review <Git base or explicit file scope> against project standards and <spec>.
Report both axes separately. Don't edit files. Verify findings with safe checks where possible.
```

Audit the harness whenever a model changes: delete no-ops, dead paths, duplicate rules, one-off lessons and forced delegation.

## 7. Ship

```text
@shipping-and-launch Check readiness and rollback. Report go/no-go and open items.
Wait for approval before deploying to production. After deploy, verify the live user flow.
```

Before calling a build slice, review, or release complete, verify the real artifact: use `prove-it-works` when available, otherwise the equivalent direct check from Verify. No proof, no Done. Mark the release **shipped** only after deployment and live verification, not after a readiness check.

## Optional second-brain update after stage completion

After verifying a stage, when the user wants second-brain filing, propose a concise English summary at `Projects/<Name>/NN-<stage>.md` and hub Stages-table changes, including verified decisions, relevant lessons, what passed, blockers and next step; link supporting sources and label uncertainty. Preserve history. Ask for explicit permission before any second-brain write, including notes, hub or `log.md`. If approved, write only verified summaries and links, then read back the note and hub link. Keep code, `SPEC.md`, `CONSTRAINTS.md` and task files in the project. Never store secrets, credentials or customer data. If permission is not given, provide copy-paste text or skip filing; second-brain filing is not a completion gate.

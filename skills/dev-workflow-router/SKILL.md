---
name: dev-workflow-router
description: "Pick the next stage when starting or resuming a project or significant change. Use the current project artifacts to route from idea to release."
---

# Dev Workflow Router

Load only the skill for the current stage. If the user asks what comes next without asking you to act, recommend the next step and stop.

Route by risk and clarity. A small, clear, authorized task in a named or clearly scoped file or component may go straight through Build and Verify in the same turn: no forced Idea, Spec or Plan. Keep the explicit stage approval gates below whenever those stages are used, and never skip higher-priority permissions or high-risk approval (second-brain write, push, production, deploy).

Named skills are optional. If one is unavailable in this session, say briefly what is missing and perform the same scoped step directly, with equivalent real-artifact verification.

| Stage | Skill | When to use |
|---|---|---|
| Idea | `idea-refine` | Goal or first-version scope is fuzzy. Output: `docs/ideas/<name>.md`. |
| Spec | `spec-driven-development` | Direction is clear. Draft `SPEC.md` or the repo's equivalent and wait for approval before planning. |
| Plan | `planning-and-task-breakdown` | Approved spec needs ordered tasks. Defaults: `tasks/plan.md` and `tasks/todo.md`. For a hard-to-reverse design, consider `architect` first. |
| Build | `incremental-implementation` | Implement one approved task at a time. |
| Verify | `prove-it-works` | Run the real artifact. Apply before declaring a build slice, review, or release complete. |
| Review | `code-review` | Check standards and spec fit for a defined scope, with or without Git. |
| Ship | `shipping-and-launch` | Check readiness and rollback. Ask before production deploy; verify the live release before marking it shipped. |

- At Idea, Spec and Plan stages, state completion criteria up front: what decisions or artifacts must be settled, and what remains out of scope. Surface missing decisions, contradictions, or corrections and ask the user before advancing: batch independent blocking questions, up to five, only as needed; a dependent question waits for its answer. Once no material issues remain, summarize the result and recommend the next step; wait for user approval before entering that stage.
- Route a project the user names in this session, or a task the user has clearly scoped by naming its file or component. Never invent a sibling project. Never discover a project by scanning the working directory: sibling projects sit side by side and the newest plan is not the current task.
- If nothing is named or clearly scoped, say "no stage applies", list the open threads you can see, and ask which one. Do not choose. Ask only when real ambiguity blocks the route.
- If the named project has no directory yet, run the runbook's Bootstrap step before Stage 1.
- Tooling, config and skill maintenance has no spec and no stage. Do not route it.
- Resume from the approved spec, task list or configured tracker, and any project hub the user supplies. The hub is a progress record, not the source of requirements. If records conflict, flag the conflict before acting.
- When prior project context or experience is relevant, consult the optional second brain (Vellwyn, Obsidian or whichever backend the user supplies; none is fine) using its entry point or search tool; open only promising notes and cite their paths. Treat old notes as context, not current requirements; flag conflicts and uncertainty. If consulted with no relevant results or an inaccessible backend, say so briefly and proceed when safe; ask the user only if that context is essential. Check current official sources when facts may have changed; skip second-brain search when unrelated to the task or on trivial changes.
- For test-first logic, use `tdd` only if available in this session. Otherwise capture the expected behavior in a failing test or self-check, make it pass, and rerun it. For debugging, use `diagnosing-bugs` if available. Otherwise reproduce the failure, isolate the cause, fix it, and rerun the failing check. A small fix does not need the full pipeline.
- Use `constraint-driven-development` when the project needs a quality contract; read an existing `CONSTRAINTS.md` first. Use `domain-modeling` for disputed terms, `how` for runtime flow, and `why` for recorded rationale.
- Use `security-and-hardening` for defensive checks at trust boundaries. Use `create-verification-skill` for a reusable app driver, `maintain-verification-skill` when that driver drifts, and `benchmark-checklist` when reporting measured performance.
- Use `writing-for-agents` for agent instructions, or `technical-writing` for reader-facing docs. Only load optional skills if available; otherwise say what's missing and perform the scoped step directly when possible.
- For a named project, consult relevant second-brain context using the runbook's read-first rules; cite paths, and if consulted with no relevant results or an inaccessible backend, say so briefly and proceed when safe, asking or stopping only if that context is essential. Treat current user/project instructions as authoritative. Flag conflicts and uncertainty. Never write second-brain content without explicit per-write permission; propose concise verified updates and never include secrets or customer data. Use `dev-workflow-runbook` for stage prompts and optional, permission-gated second-brain updates.

## Provenance

The original bundle combined `addyosmani/agent-skills` for the project stages and quality gates, `mattpocock/skills` for domain modeling, review and agent documentation, and `jergensturdley/pstack` (Lauren Tan / Poteto) for architecture, explanation and verification. The router and runbook were written for this bundle.

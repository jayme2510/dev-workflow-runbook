# dev-workflow-runbook

Two OpenCode skills that guide software work from idea to release: a small stage router and a fuller runbook. Both route by risk and clarity — a small, clear, authorized task can go straight through build and verify in the same turn, with no forced Idea/Spec/Plan stages.

## Skills

| Skill | Role |
|---|---|
| [dev-workflow-router](skills/dev-workflow-router/SKILL.md) | Picks the next stage for a named project or clearly scoped change, or recommends the next step without acting. Names the stage skills and the fallback when one is not installed. |
| [dev-workflow-runbook](skills/dev-workflow-runbook/SKILL.md) | The working playbook: stage prompts, capability roles, permission rungs, verification rules, optional second-brain use, and gates for vault/second-brain writes, push and production deploy. Ships with three references: [stage brief](skills/dev-workflow-runbook/references/stage-brief.md), [agent sourcing](skills/dev-workflow-runbook/references/agent-sourcing.md), [evaluation](skills/dev-workflow-runbook/references/evaluation.md). |

## Files

```text
dev-workflow-runbook.zip          ZIP of the runbook skill (root folder: dev-workflow-runbook/)
dev-workflow-router.zip           ZIP of the router skill (root folder: dev-workflow-router/)
skills/
  dev-workflow-router/
    SKILL.md
  dev-workflow-runbook/
    SKILL.md
    references/
      agent-sourcing.md
      evaluation.md
      stage-brief.md
```

Each ZIP contains that skill only, under its own root folder, matching the `skills/` files byte for byte.

## Install (manual)

Prerequisites: OpenCode with the skill system enabled. No other dependency is required.

1. Pick the scope: global (`~/.config/opencode/skills/<skill-name>/`) or per project (`.opencode/skills/<skill-name>/`).
2. Either extract the skill's ZIP and move the extracted root folder (`dev-workflow-runbook/` or `dev-workflow-router/`) into that skills directory, or copy the matching folder from `skills/` in this repo there.
3. Confirm the result is `<skills-dir>/<skill-name>/SKILL.md`, with `references/` beside it for the runbook.

Commands differ by OS and shell; use your usual file manager or archive tool. Nothing is installed automatically.

## Optional linked skills

The router and runbook name stage skills such as `idea-refine`, `spec-driven-development`, `incremental-implementation`, `prove-it-works` and `code-review`. They are optional. The runbook and router give a general fallback: when a named skill is unavailable, say briefly what is missing and perform the same scoped stage directly, with equivalent real-artifact verification (no proof, no Done). Some entries carry extra hints, such as `tdd` and `diagnosing-bugs` in Build; not every linked skill has its own explicitly named fallback. Provenance of the original stage bundle is in the [router's Provenance section](skills/dev-workflow-router/SKILL.md#provenance).

## Optional second brain

Notes are optional: Vellwyn, Obsidian, another note store, or none. The public skills are backend-neutral. Pass a backend path or `OBSIDIAN_VAULT_PATH` for Obsidian-style notes, or use a connected tool for Vellwyn-style stores. If none is supplied, the skill proceeds safely without one, and asks which backend to use only when relevant context is needed and the backend is unknown — never for optional notes when they are not needed. (The maintainer's local install presets Vellwyn; that personal preset is not part of this repo.)

## Permissions and safety

- Idea, Spec and Plan gates wait for approval before advancing, whenever those stages are used.
- Writing to any note store (notes, handoff, hub, `log.md`) needs explicit permission for that specific write.
- Push, production deploy and other high-risk actions need explicit authorization; AUTOPILOT never grants them.
- Never store secrets, credentials or customer data in notes.
- These rules are instructions, not a sandbox: they do not enforce anything by themselves. Check your OpenCode permissions for real enforcement.

## Status

Skills and their five-case comparison template are included; no benchmark or A/B result is claimed here. The evaluation method is described in [evaluation.md](skills/dev-workflow-runbook/references/evaluation.md).

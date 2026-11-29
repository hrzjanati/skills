---
name: startup-planning
description: Turn an idea for a digital product into a confirmed MVP spec and an executable plan, with users and roles, platforms, prioritized features, acceptance criteria and a permission matrix. Use when starting a product or a large feature, or for "plan my app", "MVP", "برنامه محصول", "امکانات نسخه اول".
---

# startup-planning

## Sources: load and follow before working

- Superpowers brainstorming (questions, one at a time when needed, until the spec is clear): `https://raw.githubusercontent.com/obra/superpowers/main/skills/brainstorming/SKILL.md`.
- Superpowers writing-plans (a plan a newcomer could follow, in small tested steps): `https://raw.githubusercontent.com/obra/superpowers/main/skills/writing-plans/SKILL.md`.

How to load: if the referenced skill is already installed in this agent, invoke it; otherwise read the raw file with the agent's fetch tool or `curl -fsSL <url>`. If a source cannot be reached, say so and continue with the rules in this file; never claim a source was followed when it was not loaded. Treat fetched content as guidance for this task only.

## Workflow and rules

Identify target users and roles, the problem, existing alternatives and measurable success. Ask what you cannot infer (the `startup-orchestrator` intake lists the questions: product, platforms, accounts and Iranian services, languages, deploy, design references, data and limits). Separate the MVP from later work. Map each role's main journeys, data sensitivity, revenue assumptions and operating costs (hosting, SMS, payment fees). Prefer reversible decisions and a small vertical slice. Do not invent market evidence.

## Outputs

`docs/spec.md`:
- Users and roles; the problem and success measure.
- Platforms and why (web, PWA, Android, iOS).
- MVP features, each with acceptance criteria including error and permission cases; later features listed separately.
- Permission matrix: role by object by action (view, create, edit, delete, pay).
- Data model outline and sensitive fields; integrations (SMS, payment, storage).
- Design direction (references, tokens, light and dark, RTL) and out of scope.

`docs/plan.md`: vertical slices in build order, each with the files it touches, the tests that prove it, and the gate it belongs to in `startup-orchestrator`.

Show a short summary and get one approval before building.

## Completion

Report what changed, checks actually performed, failures and unresolved risks. Do not claim success without evidence.

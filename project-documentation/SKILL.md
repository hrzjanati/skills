---
name: project-documentation
description: Document each AI task in a Markdown file under the project's root docs directory and keep the root README current with the real folder structure, architecture, and design patterns.
---

# Project documentation

## One Markdown note per task

Create `docs/tasks/` at the project root if needed. For each distinct AI task performed in the project, create one `docs/tasks/YYYY-MM-DD-short-task-name.md` file. Reuse the same file on retries and later review rounds for that task. When the user explicitly requests read-only work, provide the equivalent record in the response.

Record the task scope and outcome, the changes and affected paths, design decisions that matter, test or check commands and results, and remaining blockers. For implementation tasks, record each of the three review rounds with actionable defect locations, fixes, and verification. Write the actual outcome and omit credentials and private data.

## Root README

Keep one navigable overview in the root README. Show the main folder tree and each important directory's purpose. Describe the architecture, entry points, module boundaries, and the flow through them. Explain design patterns that are demonstrably present and point to the files where they appear. For a new project, document the structure once it exists. Update affected descriptions when the structure or patterns change and link to `docs/tasks/`.

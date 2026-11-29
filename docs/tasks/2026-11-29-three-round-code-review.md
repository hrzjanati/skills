# Three-round code review and project documentation

Replace the existing code-review workflow with a review based on the project's standards and the task requirements. Add three review-and-fix rounds to every implementation closeout, report exact defect locations, and document AI tasks and project structure.

## Changes

- `code-review/` defines how to find and report defects, fix them, and re-review the updated code in each round. It includes the upstream MIT license.
- `startup-orchestrator/SKILL.md` runs the review before completion or release and records each round.
- `project-documentation/SKILL.md`, `AGENTS.md`, and `CLAUDE.md` describe one Markdown note per task and an architecture overview in the root README.
- `catalog.json`, `package.json`, the README, and the banner include the documentation skill.

## Review rounds

1. The review entry point at `code-review/SKILL.md:28` left ordinary review requests ambiguous. The baseline at `startup-orchestrator/SKILL.md:10` also assumed a Git revision existed. Clarified that stand-alone review reports findings, and specified how to establish a task baseline in dirty and new working trees. All three skill files passed the frontmatter validator.
2. The release build workflow in `startup-orchestrator/SKILL.md` could precede fixes from the review rounds. Moved release packaging and verification after all three rounds at `startup-orchestrator/SKILL.md:34`. The instructions now record the checked final revision and require rebuilding when release inputs change. The installer test passed. The first dry-run pack used a cache outside the workspace, so packaging verification uses a workspace cache.
3. Re-read the final workflow, including stand-alone review, a new repository, repeat reviews on the updated diff, and the release and completion gates. No further defect was confirmed. `git diff --check`, the skill validators, `npm test`, the npm dry run, Markdown link and banner checks, and installation of the packed 29-skill startup bundle into temporary Codex and Claude Code targets passed. The dry run contained 31 skills plus the upstream review license.

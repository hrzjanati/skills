---
name: code-review
description: Review a pull request, commit range, or working tree for defects and report their locations. For implementation closeout, run three rounds of review, fixes, and verification against the latest code.
---

# Code review

## Establish the scope

Use the PR base, the requested revisions, or the task baseline captured before implementation. For local work, include task-relevant staged, unstaged, and new files. Account for pre-existing changes when identifying the task delta. Keep the baseline fixed during closeout and review the latest complete task diff in every round.

Read affected callers, tests, repository rules, and the task requirements from the user, linked issue, or spec. If requirements are unavailable, review the code and record the verification gap.

## Review the changes

- **Standards and behavior.** Check documented conventions, correctness, regressions, error paths, authorization, migrations, secrets, and test gaps. Check retries and concurrency where the change affects state. Report maintainability issues with a concrete consequence.
- **Requirements.** Check the implementation against the acceptance criteria. Look for requirements that were missed or only partly implemented, and unintended behavior introduced by the change.
- For each actionable defect, give the affected `file:line`, severity, triggering conditions, and user or system impact. Cite the applicable rule or spec when it makes the issue clear. Keep optional suggestions out of the fix queue.

## Implementation closeout

Run all three rounds on each implementation task, including tasks with an initially clean diff. A round consists of reading the current code, recording findings, fixing confirmed in-scope defects, and running relevant checks before moving on.

1. **Review 1.** Review the initial implementation and report where each bug is. Fix confirmed defects and run focused checks. Record the findings, fixes, and results.
2. **Review 2.** Re-read the whole task diff after round 1. Confirm the first fixes at their actual entry points and look for regressions and missed defects. Fix confirmed issues and rerun the affected checks.
3. **Review 3.** Re-read the whole task diff after round 2. Confirm earlier fixes and check the final acceptance criteria. Fix any remaining confirmed in-scope defects, inspect the third-round fixes, and run the targeted and broader checks needed to verify the resulting code. This verification closes round 3.

If a round has no confirmed defect, record the result and continue. If scope, access, or a failing check blocks verification, record the blocker and complete what can be checked. A stand-alone review request reports findings without editing the reviewed code. Apply the three-round workflow when the user requests review and fixes or when closing an implementation task.

## Report the result

Report the findings and fixes for each round, with original defect locations, the checks and their results, and any remaining issue or verification gap. For an implementation task, also record the rounds in its `docs/tasks/` note using `project-documentation` when available. Record the final commit or identify the working tree that was checked. Call the work complete only after all three rounds are recorded and the final code passes the required checks with any confirmed in-scope defects resolved.

For user-facing application text, apply `localization-i18n`: use locale catalogs, English code and comments, and stable API error codes. Verify coverage, fallback, and RTL when relevant.

The standards and requirements review adapts [Matt Pocock's code-review skill](https://github.com/mattpocock/skills/blob/bbadaa631c37af594e5a05c9cefacd9956136b18/skills/engineering/code-review/SKILL.md) under the [MIT License](LICENSE).

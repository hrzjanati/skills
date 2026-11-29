---
name: startup-orchestrator
description: Build or evolve a project from requirements through architecture, implementation, testing, three rounds of code review and bug fixes, documentation, and authorized release.
---

# Startup workflow

## Establish the task

Inspect the project, its existing stack, conventions, and the user's requested outcome. Record the baseline revision and any pre-existing changes before editing. If Git is unavailable or the project has no commits yet, record the initial file state so the reviews can still cover the full task. Resolve routine decisions from the project. If a material decision is missing, ask once and continue independent work. For a new project with unspecified defaults, use Persian and English, with paid integrations and deployment left out unless requested.

Keep the existing stack and architecture. Apply the Django skills to new Django projects and existing Django code. Use equivalent techniques for other stacks. For each AI task, create or update one Markdown note under the root `docs/tasks/` and keep the root README accurate. Follow `project-documentation` when it is available.

## Design, build, and verify

1. **Plan.** Use `startup-planning` to identify the MVP, users, acceptance criteria, data sensitivity, and target environment.
2. **Prepare the foundation.** Use `django-architecture`, `python-development`, `database-design`, and `environment-secrets` where relevant. Add the localization catalogs before writing application copy. Keep local secrets untracked, list environment variable names in `.env.example`, and exclude secrets from Docker builds. Record reusable project instructions in the root `AGENTS.md` and `CLAUDE.md`, preserving existing rules. Document the actual folder layout, architecture, and design patterns in the root README.
3. **Build accounts and integrations when in scope.** Apply `django-user-model`, `django-accounts`, and `django-otp-auth` before the first Django migration. Use `kavenegar-sms` for system OTP, `sabanovin-sms` for customer messages, and `zibal-payment` for payments as applicable. Use provider adapters and isolated tests.
4. **Implement the requested behavior.** Apply `frontend-design` and `web-development` for interfaces, `django-api` for Django endpoints, and `localization-i18n` for user-facing text. Use UI/UX Pro Max if available. Run the relevant unit, integration, permission, and browser checks with `python-testing` and `webapp-testing`.
5. **Check security.** Apply `secure-coding`, including access control, input handling, data protection, secret management, and relevant dependency checks. Use defensive security checks appropriate to the code and the authorized environment.

## Close every implementation task

Once the implementation and its documentation are ready, and before release, run the `code-review` skill. Complete all three review-and-fix rounds on the complete task diff, even when an earlier round found no bugs.

1. Review the initial implementation, report the defects at their file and line, fix confirmed defects, and check the fixes.
2. Review the updated code after the first fixes, check those fixes for regressions, fix confirmed findings, and rerun the affected checks.
3. Review again after the second fixes, fix any remaining confirmed findings, and verify the resulting code and acceptance criteria.

Record each round and the final verification in the task note. If `code-review` is unavailable, follow these same three rounds directly. Report any other unavailable skill or verification and continue with the available steps.

## Deploy and report

For a release, use `github-ci-cd` and `docker-deployment` after the three rounds. Build from the final reviewed revision and validate migrations, compiled locales, static assets, startup, health, workers, and rollback as applicable. Verify with synthetic settings and an isolated database. Record the checked revision or artifact, and rebuild and rerun affected checks if the release inputs change.

When deployment is requested, use `hamravesh-darkube` for the actual repository, revision, port, health route, disk, runtime environment, database, and rollback. Apply `monitoring-logging`, `performance-optimization`, and `seo-accessibility` where relevant. Verify the running revision and service responses before reporting a successful release.

Continue ordinary in-scope work through failures. Request user action for missing credentials or deployment access, a real payment or SMS, a paid resource, or destructive data changes. Have the user enter secrets through the provider UI or the project's local environment. Continue any independent steps during a blocker.

Close the task note with the three review results, bug fixes, test commands and outcomes, documented changes, and remaining blockers. Report the actual URL and revision for a verified deployment. Report the task as complete once the required checks pass, the three rounds are recorded, and any requested deployment is verified.

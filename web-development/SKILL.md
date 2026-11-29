---
name: web-development
description: Implement websites and web interfaces with maintainable components and verified behavior.
---

# web-development

## Workflow and rules

Every page, view or component with a user interface follows the required workflow in `frontend-design`: layout with UI/UX Pro Max, UX and UI review with Apple Design, three review rounds. Inspect existing stack; prefer Django templates, Tailwind and HTMX for simple server-rendered projects, not mandatory for every project. Use semantic HTML, progressive enhancement, reusable components and server-side validation. Escape template values in JavaScript with escapejs or json_script; never inject untrusted HTML. Keep secrets server-side. Build assets, run tests and inspect mobile/desktop behavior. Avoid adding dependencies without a clear need.

## Completion

Report what changed, checks actually performed, failures and unresolved risks. Do not claim success without evidence.

## Localization

Apply `localization-i18n` for all user-facing text. If it is not installed, keep these rules: every human-facing string comes from translation catalogs; no Persian in executable source, identifiers or comments (English for code); stable, locale-independent API error codes; verify locale coverage, fallback and RTL before release.

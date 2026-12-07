# Agent guidance for this repository

This repository contains reusable skills for product research and Help Center content updates. Treat company-specific names, ticket formats, connectors, and writing rules in examples as placeholders that a team must adapt.

## Working rules

- Read the relevant skill and its references before changing them.
- Keep claims grounded in supplied sources. Separate explicit facts from inference and preserve unresolved questions as gaps.
- Do not invent ticket identifiers, source links, product behavior, UI labels, launch dates, or approval status.
- Keep draft content reviewable. For article copy, use an organization-provided style guide when available; otherwise default to the current Microsoft Writing Style Guide. Do not publish or apply content to a production Help Center unless the user explicitly asks and the connected tool supports that action.
- Before any commit, push, or pull request, summarize the exact changes and ask for explicit authorization for that action. A prior plan approval is not approval to publish repository changes.
- Use a feature branch and pull request when the repository's configured workflow supports them. Do not claim branch protection or required review unless verified in the hosting settings.
- Do not install unreviewed plugins, hooks, or scripts. Follow the user's organization policy for integrations and data handling.

## Skill maintenance

- Keep each skill's `SKILL.md`, README, and reference files consistent with one another.
- Update section numbers and cross-links when changing an output template.
- Place project skills under `.claude/skills/<skill-name>/` so GitHub Copilot can discover them.
- Keep examples fictional and free of customer, employer, or internal system identifiers.

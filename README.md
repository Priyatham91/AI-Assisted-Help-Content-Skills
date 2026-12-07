# AI-Assisted Help Content Skills

A reusable skill suite for teams that research product changes and update Help Center content. The examples and workflow are generic starting points; tailor connectors, writing rules, and approval steps to your organization.

## Skills

| Skill | Purpose |
|---|---|
| [`content-research`](.claude/skills/content-research/) | Gather and summarize evidence from a product-change request and its source documents. |
| [`content-update`](.claude/skills/content-update/) | Draft sourced updates to existing Help Center articles. |
| [`content-create`](.claude/skills/content-create/) | Draft a new Help Center article from supplied evidence and editorial guidance. |

## Use with Claude Code or GitHub Copilot

All three skills live in `.claude/skills/`, which Claude Code uses for project skills and GitHub Copilot also recognizes as a project-level skill location. This keeps one maintained copy of each skill.

### Claude Code

1. Install and sign in to Claude Code.
2. Open a session from this repository's root:
   ```bash
   claude
   ```
3. Invoke a skill by name, or describe the task:
   ```text
   /content-research Summarize <request-id> for content planning.
   ```
   ```text
   /content-update Draft updates using the attached research summary and article HTML files.
   ```
   ```text
   /content-create Draft a new task article using the attached research summary and writing guide.
   ```

### GitHub Copilot CLI

1. Install and sign in to Copilot CLI.
2. Start a session from this repository's root:
   ```bash
   copilot
   ```
3. Confirm discovery with `/skills list`. Reload with `/skills reload` if the skill files were added while the session was open.
4. Invoke `/content-research`, `/content-update`, or `/content-create`, or describe the task in plain language.

## Integrations and inputs

The skills do not bundle credentials or integrations. Configure the ticket, document, spreadsheet, messaging, and web access that your team authorizes. If an integration is unavailable, provide the source text or files directly; the skills are instructed to report missing information rather than guess.

## Reuse and portfolio notes

This repository is a reusable workflow example, not a turnkey integration. Before using it in production, tailor the source systems, output locations, editorial guidance, and review process. Do not provide credentials or confidential source material in public prompts or outputs.

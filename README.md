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
   /content-research Research this change using the attached product brief and launch notes. Flag conflicts and gaps.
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

The skills are instruction files; they do not contain file parsers, credentials, or integrations. They can work with text you paste and text files the assistant can open, including HTML. The assistant host must provide readable access to files; document, spreadsheet, PDF, and image contents may need host support or conversion to text. URLs need browser/web access, and internal tickets or documents need an authorized connector or readable export. If the assistant cannot access a source, provide its contents directly; the skills are instructed to report missing information rather than guess.

To use local files, attach them in the chat or give the assistant paths it can access, then ask it to confirm which files it read. Copilot CLI supports `@relative/path` references and PDF/image attachments when using a model with image input. Claude Code can read files in its working folder and other files when permission is granted. For reliable spreadsheet input across hosts, export the relevant sheet to CSV if `.xlsx` cannot be read. See [ADOPTING.md](ADOPTING.md) for examples and checks.

When a Claude Code workflow needs PDF, Word, or Excel extraction, the skills check for Anthropic's matching document skill. If missing, they ask before suggesting the official plugin installation steps; they never install it automatically. This does not apply to Copilot, which uses its own file access and attachments.

## Adopting the skills in another organization

Start with [ADOPTING.md](ADOPTING.md) to map your source systems, editorial guidance, validation needs, output location, and review steps. Sources can be product documents, tickets, links, pasted text, uploaded files, screenshots, design material, rollout trackers, or existing Help content, depending on what the selected assistant can read. A ticket ID is optional. The skills are workflow instructions, not connectors. HTML article files are supported as inputs to `content-update`.

Use [EVALUATION.md](EVALUATION.md) to run a small pilot against known examples and record whether the output is accurate, traceable, useful, and appropriately cautious. Treat results as evidence for your environment; performance in one team does not establish performance in another.

The [synthetic dry run](examples/dry-run/assessment.md) shows all three skills applied to fictional product sources, including conflicting facts and an uploaded HTML article. It is an example of the workflow, not a claim of real-world performance.

## Reuse and portfolio notes

This repository is a reusable workflow example, not a turnkey integration. Before using it in production, tailor the source systems, output locations, editorial guidance, and review process. Do not provide credentials or confidential source material in public prompts or outputs.

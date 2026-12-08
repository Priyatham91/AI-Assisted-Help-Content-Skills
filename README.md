# AI-Assisted Help Content Skills

Four skills help technical writers research product changes, audit existing Help content, and draft new or updated articles.

| Skill | Use it to |
|---|---|
| [`content-research`](.claude/skills/content-research/) | Gather product evidence and prepare a source-linked research summary. |
| [`content-update`](.claude/skills/content-update/) | Compare a research summary with an existing article and propose supported edits. |
| [`content-create`](.claude/skills/content-create/) | Draft a new article from product evidence and editorial guidance. |
| [`content-duplicate`](.claude/skills/content-duplicate/) | Find duplicate or overlapping articles, contradictions, research-backed gaps, and update candidates. |

## Start a skill

All four skill folders are in `.claude/skills/`. Claude Code reads project skills from this folder. GitHub Copilot CLI also supports this location, so the repository keeps one copy of each skill.

### Claude Code

Open a terminal with the repository folder as its current folder. Start Claude Code:

```bash
claude
```

Then invoke a skill by name:

```text
/content-research Research this change using the product brief and launch notes. Flag conflicts and gaps.
/content-update Compare the research summary with the supplied article HTML. Propose supported edits and list questions to confirm.
/content-create Draft a task article for workspace admins from the product brief. Use the attached writing guide.
/content-duplicate Audit these article files for duplicate or overlapping guidance and contradictions. Compare them with the supplied research. This is the complete set for workspace exports.
```

### GitHub Copilot CLI

Open a terminal with the repository folder as its current folder. Start Copilot CLI:

```bash
copilot
```

Run `/skills list` to confirm Copilot found the skills. If you opened Copilot before adding the skills, run `/skills reload`. Then invoke `/content-research`, `/content-update`, `/content-create`, or `/content-duplicate`.

## Give the skill its sources

- **Research:** Provide product evidence, such as a brief, decision record, release notes, issue, launch notes, or relevant URLs. A ticket ID is optional.
- **Update:** Provide a research summary and the current article as text, an accessible URL, or an HTML file.
- **Create:** Provide product evidence, the reader's goal, and the intended audience.
- **Duplicate audit:** Provide the article set or an accessible article index. Add product research to check for supported gaps and update candidates. State whether the supplied set is complete for the audit scope.

Paste source text into the prompt or give the assistant a path to a file it can open. Put local files in the repository folder or another accessible folder. Ask the assistant to confirm which files it read before it drafts.

For PDF, Word, or Excel files in Claude Code, the skills check for Anthropic's matching `pdf`, `docx`, or `xlsx` skill. If a skill is missing, they ask before suggesting Anthropic's official plugin. See [Adopting the skills](ADOPTING.md) for setup steps and Copilot file guidance. For images, use a model with vision support or provide a transcription.

## What the skills do and don't do

The skills guide the assistant. They don't connect to company systems or publish articles. Use an authorized connector for internal sources, or provide an export the assistant can read. A writer must review each draft. For DITA or another structured format, provide the schema and validation rules. The skills don't claim compliance without validation.

## Set up and evaluate

- [Adopting the skills](ADOPTING.md) explains how to provide sources, style rules, and validation requirements.
- [Evaluating the skills](EVALUATION.md) gives a pilot plan and review rubric.
- [The synthetic dry run](examples/dry-run/assessment.md) shows the four skills handling fictional sources, conflicting facts, an HTML article, and an article-set audit.

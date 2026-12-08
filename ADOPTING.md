# Adopting the help content skills

Use this guide to prepare the skills for your team's sources, editorial rules, and review process.

## Provide the required inputs

| Skill | Required input | Useful context |
|---|---|---|
| `content-research` | Readable sources that describe a product change | Source owner, update date, rollout details, and which source takes precedence |
| `content-update` | A research summary and the current article | Article URL or file, style guide, and areas to focus on |
| `content-create` | Product evidence, article purpose, and audience | Style guide, terminology, article template, and required format |
| `content-duplicate` | A set of articles or an accessible article index | Product research, audit scope, and whether the set is complete for that scope |

Useful sources include:

- Product briefs, decisions, release notes, tickets, and launch plans.
- Rollout trackers and support notes.
- Designs and screenshots.
- Existing Help articles and article indexes.
- Product research to assess whether the supplied articles cover current product behavior.

Provide material the assistant can access. A ticket or request ID is optional; use it to find related records.

## Make sources available to the assistant

The skills are instruction files. They do not read files, install file readers, or connect to company systems on their own. The assistant app provides those capabilities.

### Text and HTML

Paste source text into the prompt, or put a text or HTML file in the repository folder and name its path. Claude Code can read files in its working folder. Copilot CLI can include a file with `@relative/path`.

Ask the assistant to list the files it read. If a file is missing, provide its contents another way.

### PDF, Word, and Excel

In Claude Code, the skills check whether Anthropic's `pdf`, `docx`, or `xlsx` skill is available. If the matching skill isn't available, the content skill asks whether you want to install Anthropic's official `document-skills` plugin. If you approve, run these commands in Claude Code:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

After installation, start or reload the Claude Code session if it asks you to. The content skills don't install the plugin.

Copilot CLI supports PDF attachments when the selected model supports image input. If Copilot can't read a Word document, export it to PDF or text. If it can't read an Excel workbook, export the relevant sheets to CSV. Include each sheet's name and explain formulas or formatting that affect the data.

Check extracted text, tables, footnotes, scanned pages, formulas, and worksheet names before using them as evidence. If extraction misses important information, provide a readable version or record the gap.

### Images and links

Attach screenshots or images when the assistant supports vision. Include a transcription if an image contains small text.

To use a web page, provide its address and use an assistant with browser access. To use an internal ticket or document, connect an authorized tool or provide a readable export.

## Add your organization's rules

Provide the local materials that should govern the work:

- Style guide and terminology list.
- Rules for deciding which product source is authoritative.
- Article templates, topic types, metadata, and link conventions.
- Output format and any DITA specialization, schema, or Schematron rules.
- Required reviewers and the approved publishing process.

When you don't supply an organization style guide, the skills use the current [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/). Your guide takes precedence where it differs.

For DITA or another structured format, provide the schema and validation rules. The skills don't claim compliance unless the output is checked against those rules.

## Review before use

Run the skills on a representative change. Ask a writer or subject-matter expert to compare the outputs with the sources and your team's process. Record corrections and review time. Use [Evaluating the skills](EVALUATION.md) to score the results and decide what to adjust.

## Setup brief

Copy this brief when you configure the skills:

```text
Product or team:
Sources and how the assistant can access them:
Rule for choosing authoritative sources:
Style guide and terminology:
Article templates and required metadata:
Output format and validation rules:
Required reviewers:
Approved publishing process:
Known access limits:
```

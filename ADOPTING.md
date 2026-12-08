# Adopting the Help Content Skills

Use this guide to configure the three skills for a team's workflow. The skills are reusable instructions; they do not include connectors, credentials, product knowledge, or an organization's policies.

## 1. Identify the materials and access

For each workflow, decide how the assistant will receive its inputs:

| Workflow | Needed inputs | Examples of source access |
|---|---|---|
| Research | Change request and relevant product evidence | Authorized ticket/document connectors, links, pasted text, or files |
| Update | Research summary and current article | Public URL, authorized browser, pasted article, or uploaded HTML/article file |
| Create | Reviewed research summary or source material, plus article purpose and audience | Source links, pasted text, or files |

Useful source material includes product briefs, launch/readiness documents, decision records, release notes, issue/ticket records, public or authorized internal URLs, pasted text, uploaded or workspace files, screenshots, design/mockup links, rollout trackers, discussion notes, existing Help articles, and article indexes. The skills themselves are Markdown instructions; they do not install parsers or connect to systems. They can use pasted text and readable text files, including HTML. Access to PDF, Word, spreadsheet, image, or other binary file contents depends on the assistant host's file-reading capability; convert or paste the relevant content if it cannot extract it. URLs require browser/web access. Internal systems require an authorized connector or an export the assistant can read. A ticket/request ID is optional and should only be needed when it helps locate related records. Do not give the assistant credentials in prompts or documents.

### Make source files available

1. Attach the files in the assistant's chat interface, or place them in a folder the assistant is allowed to read.
2. Name the files or paths in the prompt and invoke the skill. For example: `/content-research Use product-brief.pdf, rollout.csv, and screenshot.png as sources. First tell me which files you could read.`
3. Check that the assistant confirms the expected files and extracts the relevant content before relying on its summary. If it cannot read a file, provide the relevant text, convert the document to a readable format, or use a host with support for that file type.

For spreadsheets, export relevant sheets to CSV when the host cannot read `.xlsx`; include the sheet name and note formulas or formatting that affect meaning. For Word documents, export to PDF or copy the relevant text if `.docx` is not readable. For images, attach the image and use a model with vision support; if the image contains small text, provide a text transcription too. For PDFs, check that tables, footnotes, and scanned pages were extracted correctly.

### Optional document skills for Claude Code

Anthropic publishes a Claude Code plugin with `pdf`, `docx`, `xlsx`, and `pptx` skills. When one of the first three formats is needed, the content skill should check whether the matching skill is available in the session. If it is missing, it should ask before offering installation. In Claude Code, the user can add the official marketplace and install the document skills with:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

The content skills do not install this plugin. It is specific to Claude Code; Copilot users need to use Copilot's file attachments or readable text exports. The document-skills plugin includes PDF/Word/Excel/PowerPoint handling, not a separate image skill. See Anthropic's [official skills repository](https://github.com/anthropics/skills) for the current plugin instructions.

## 2. Supply local rules

Provide the assistant with the materials that should guide its work, such as:

- Organization style guide and terminology list.
- Approved product source-of-truth rules, including how to resolve conflicts and stale content.
- Article types, templates, metadata, link conventions, and output format.
- Applicable markup, CMS constraints, DITA specialization, XML schema, or Schematron rules when structured output is required.
- Required human reviews and publication boundaries.

The skills use the current Microsoft Writing Style Guide only when no organization-specific guide is supplied. They do not claim DITA or schema compliance without the relevant rules and validation.

## 3. Agree on outputs and review

Choose where drafts should be saved and who reviews factual accuracy, style, structure, and validation. Keep the source evidence visible in drafts. Decide whether outputs should be Markdown, HTML, DITA, or another format, and provide a validated example when the format has organization-specific conventions.

These skills create research summaries and draft proposals. They do not publish to a Help Center or decide whether a change should go live.

## 4. Start with one representative change

Run the workflow end to end on a change with accessible source material and an existing article, if applicable. Capture the source inputs, assistant output, reviewer corrections, and time spent. Use [EVALUATION.md](EVALUATION.md) to record what worked and what needs tuning before wider use.

## Setup brief to reuse

Copy and fill this brief when configuring the skills for a team:

```text
Team/product:
Authorized source systems and available connectors:
How to identify authoritative sources and resolve conflicts:
Organization style guide and terminology:
Article types/templates and required metadata:
Required output format and validation rules:
Output location:
Required human reviewers:
Publication boundary (who may publish and through what approved process):
Known source or access limitations:
```

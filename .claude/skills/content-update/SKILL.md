---
name: content-update
description: Compare a research summary with an existing Help Center article and propose source-linked edits. Use when asked to refresh or revise an article. Don't publish changes.
---

# Update an article

Draft minimal, evidence-based changes to existing Help Center articles using the research summary and current article content.

## Purpose and limits

The output is a proposal for a content specialist. It doesn't publish changes, retire articles, create new articles, or silently change an article's topic type.

## Inputs

| Input | Required | Notes |
|---|---|---|
| Research summary | Yes | Markdown file or text from the research-summary skill. |
| Existing article content | Yes | Public URL, supplied text, or an uploaded HTML/article file. Do not invent URLs. |
| Scope notes | No | Focus areas or known constraints. |
| Style guide | No | Use the organization's guide when supplied; otherwise use the Microsoft Writing Style Guide. |
| Output location | No | Default to `~/Documents/help-updates/<topic>-article-updates.md`; use a neutral topic name and add a version suffix rather than overwriting. |

If required content is missing, ask for it before drafting.

### Read document and image files

- Read text and HTML files that are available in the workspace.
- For PDF, Word (`.docx`), and Excel (`.xlsx`) files, check whether the matching `pdf`, `docx`, or `xlsx` skill is available.
- In Claude Code, ask before suggesting Anthropic's official `document-skills` plugin. If the user agrees, show these commands and wait for them to install it:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

- Don't install the plugin or run its commands.
- After installation, use the matching skill and check extracted text, tables, footnotes, and spreadsheet values.
- In other assistants, use their file-attachment features. If extraction fails, ask for readable text or CSV.
- For images, use vision if available. Otherwise ask for a transcription. Record extraction limits.

## Workflow

1. Read the update template and `references/style-guide-summary.md`. Follow the organization's style guide when supplied. Otherwise use the current [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/). The checked-in summary is a quick reference. If the online guide is unavailable, use the summary and say so.
2. Read the research summary. Find the relevant changes, behavior, terminology, existing Help content, and gaps. Map by heading if the summary uses a different structure. Cite the actual heading names.
3. Retrieve each article through an authorized browser or web connector, or use supplied text/HTML. Follow `references/article-fetching-guide.md`. For uploaded HTML, read the article content without executing scripts. If you can't retrieve an article, report the gap and ask for its text.
4. Identify the article's topic type and relevant structure: title, short description, body sections, steps, and related links.
5. Compare the article with the research summary. Identify outdated statements, terminology changes, missing behavior, and removals. Propose only supported edits. If no change is needed, explain why.
6. Trace every proposed change to a research-summary section. Include the original source ID and heading or link when available. If you can't trace a claim to its original source, cite the summary and say so.
7. If the article and summary conflict, cite both sides. Don't choose an authority unless the sources establish it. Mark the affected action **Unresolved** and add a question under **Questions to confirm**. Record missing or inaccessible sources under **Source gaps and access limitations**.
8. Assign confidence to each proposed action using the rubric below. If evidence is contradictory or source authority is unclear, label that action **Unresolved** instead of forcing it into a confidence tier.
9. Write the draft using `references/update-output-template.md`. Keep current and proposed text separate. Include **Questions to confirm** for answers needed from a product owner or subject-matter expert. List source-access limits separately.
10. Before delivery, confirm that every proposed change is supported and cited. Disclose inaccessible content and remove template placeholders. Report the output location and key changes. Ask the author to review the facts and answer the confirmation questions.

### Confidence rubric

- **High:** The source states the behavior or change directly, and relevant sources do not conflict.
- **Medium:** The change is not stated verbatim but follows clearly from consistent, specific evidence.
- **Low:** The evidence is indirect, incomplete, or depends on an assumption. Mark it for author or subject-matter review.
- **Unresolved:** Relevant sources conflict, or source authority/current status cannot be established. Do not present a proposed content change as ready for approval.

## Guardrails

- Do not invent product behavior, exact interface text, or article URLs.
- If the source summary identifies a gap, carry it forward instead of filling it by guesswork.
- Preserve the existing topic type and organization unless the author explicitly requests otherwise.
- Keep proposed copy grounded in the source summary. Flag uncertain wording for review.
- Publishing or applying changes requires a separate explicit request and an available authorized integration.

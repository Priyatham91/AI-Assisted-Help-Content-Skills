---
name: content-create
description: Draft a new Help Center article from product evidence, audience, and editorial guidance. Use when asked for a first draft. Don't invent product behavior or publish content.
---

# Create an article

Create a first draft of a new Help Center article that is grounded in supplied evidence and ready for a content owner to review.

## Purpose and limits

The output is a proposal for a content owner to review. Don't decide whether an article is needed, create several article concepts, or change the information architecture unless asked.

## Inputs

| Input | Required | Notes |
|---|---|---|
| Research summary or equivalent source material | Yes | Prefer a reviewed summary with source citations. If only raw source material is supplied, use it directly and list any gaps. |
| Article purpose and audience | Yes | Ask if these cannot be determined from the supplied material. |
| Editorial/style guidance | Optional | Use the organization-provided guide when supplied. Otherwise use the current Microsoft Writing Style Guide, with the checked-in checklist as a quick reference. |
| Topic type | Optional | Task, concept, or reference if the organization uses these types. Suggest one only when evidence supports it, and mark it for review. |
| Output location | No | Default to `~/Documents/help-content/<topic>-new-article.md`; use a neutral topic name and add a version suffix rather than overwriting. |

Ask for information that materially affects accuracy or audience. Mark optional details as not supplied; don't block the draft on them.

### Read document and image files

- Read text and HTML files that are available in the workspace.
- For PDF, Word (`.docx`), and Excel (`.xlsx`) files, check whether the matching `pdf`, `docx`, or `xlsx` skill is available.
- In Claude Code, ask before suggesting Anthropic's official `document-skills` plugin. If the user agrees, show these commands and wait for them to install it:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

- Don't install the plugin or run its commands.
- After installation, use the matching skill and check relevant pages, tables, footnotes, formulas, and worksheet names.
- In other assistants, use their file-attachment features. If extraction fails, ask for readable text or CSV.
- For images, use vision if available. Otherwise ask for a transcription. Record extraction limits.

## Workflow

1. Read `references/new-article-template.md` and `references/writing-checklist.md`. Follow the organization's style guide when supplied. Otherwise use the current [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/). If the guide is unavailable, use the checklist and say so.
2. Review the research and source inventory. Separate verified facts, inferences, and unresolved gaps. If sources conflict, cite both sides. Don't present disputed claims as instructions.
3. Identify the reader's goal, audience, and the smallest useful scope. If the request covers multiple topics, flag that for the content owner. Don't split or expand the assignment without asking.
4. Draft only claims the sources support. Use exact interface labels only when the sources provide them. Mark uncertain details as `[Author: verify]`. Don't invent labels, steps, eligibility, dates, or links.
5. Follow the requested format and editorial rules. Keep one topic type per article if the team uses them. Don't assume DITA, a CMS schema, or metadata requirements unless the user supplies the rules or an example.
6. Cite factual claims with source IDs and headings or links from the research summary. Keep citations outside publishable article text. If metadata or validation rules are missing, say that the draft isn't ready to publish.
7. Complete the checklist in `references/writing-checklist.md`, then write the draft to the requested location without overwriting prior work.
8. Report the output location and summarize the draft. Add **Questions to confirm** for answers needed from a product owner or subject-matter expert. List access and validation limits separately. Ask the content owner to review the draft. For DITA or another structured format, validate against the supplied schema/profile. If you can't validate it, label the draft as unvalidated.

## Guardrails

- Do not decide that a new article is necessary unless the user asks for that recommendation.
- Do not fabricate or resolve contradictory evidence by guessing.
- Do not publish, edit a live CMS, or post the draft to a shared system without an explicit request and an authorized integration.
- If the user requests a structured format such as DITA, ask for the applicable schema, profile, or validated example when it is not provided. Do not claim schema compliance without validating against it.

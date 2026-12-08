---
name: content-create
description: Draft a new Help Center article from an approved research summary, source material, and the organization's editorial guidance. Use when asked to create a first draft for a new article or topic. Does not invent unsupported product behavior or publish content.
---

# Content Create

Create a first draft of a new Help Center article that is grounded in supplied evidence and ready for a content owner to review.

## This is a drafting aid

The output is a proposal, not approved or published content. The content owner decides whether an article is needed, its final structure, and whether to publish it. Do not create multiple article concepts or make information-architecture decisions unless asked.

## Inputs

| Input | Required | Notes |
|---|---|---|
| Research summary or equivalent source material | Yes | Prefer a reviewed summary with source citations. If only raw source material is supplied, use it directly and list any gaps. |
| Article purpose and audience | Yes | Ask if these cannot be determined from the supplied material. |
| Editorial/style guidance | Optional | Use the organization-provided guide when supplied. Otherwise use the current Microsoft Writing Style Guide, with the checked-in checklist as a quick reference. |
| Topic type | Optional | Task, concept, or reference if the organization uses these types. Suggest one only when evidence supports it, and mark it for review. |
| Output location | No | Default to `~/Documents/help-content/<topic>-new-article.md`; use a neutral topic name and add a version suffix rather than overwriting. |

Ask for missing information that materially affects accuracy or audience. Do not block on optional metadata; mark it as not supplied.

### Reading document and image files

Text files and HTML can be read directly when available in the assistant's workspace or supplied as text. For PDF, Word (`.docx`), or Excel (`.xlsx`) sources, check the session's available skills for Anthropic's `pdf`, `docx`, or `xlsx` skill before attempting extraction. If running in Claude Code and the needed skill is unavailable, ask the user whether they want to install Anthropic's official `document-skills` plugin. If they agree, give them these Claude Code commands and wait for them to complete setup:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

Do not install it or run installation commands on the user's behalf. After installation, use the matching skill and verify that relevant pages, tables, footnotes, formulas, and worksheet names were extracted correctly. If the host is not Claude Code, the user declines, or the skill still cannot read the file, ask for the relevant text or a CSV export and record the limitation. For standalone images, use the host's vision capability if available; otherwise request a transcription. The document-skills plugin does not include a standalone image skill.

## Workflow

1. Read `references/new-article-template.md` and `references/writing-checklist.md`. Use the author's organization style guide if supplied; otherwise follow the current [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/). If the guide is unavailable, use the checked-in checklist and state that fallback.
2. Review the supplied research and source inventory. Distinguish verified facts, inferences, and unresolved gaps. If sources conflict, cite both sides and do not use disputed claims as settled instructions.
3. Identify the reader's goal, audience, and the smallest article scope that satisfies it. If the requested scope implies multiple topics, flag that for the content owner instead of splitting or expanding the assignment silently.
4. Draft only claims supported by the sources. Preserve exact interface labels only when they are explicitly supplied. Use `[Author: verify]` for uncertain wording or missing product details; never invent UI labels, steps, eligibility, dates, or links.
5. Structure the draft for the requested format and the supplied editorial rules. If the team uses topic types, keep one type per article. Do not assume DITA, a CMS schema, or a metadata model unless the user supplies the required rules or an example.
6. Include source references for factual statements, preferably using the source IDs and headings/links from the research summary. Keep citations distinguishable from publishable article text. If the requested deliverable must be publish-ready and the team's required metadata or validation rules were not supplied, identify that limitation instead of claiming readiness.
7. Complete the checklist in `references/writing-checklist.md`, then write the draft to the requested location without overwriting prior work.
8. Present the output path and a short summary. In the draft, include a dedicated **Questions to confirm** section for specific answers needed from a product owner or subject-matter expert; list access or validation limitations separately. Ask the content owner to review accuracy and suitability. If the user asks for DITA or another structured format, deliver only the level supported by the supplied schema/profile and available validation; otherwise label the result as a draft that still needs validation.

## Guardrails

- Do not decide that a new article is necessary unless the user asks for that recommendation.
- Do not fabricate or resolve contradictory evidence by guessing.
- Do not publish, edit a live CMS, or post the draft to a shared system without an explicit request and an authorized integration.
- If the user requests a structured format such as DITA, ask for the applicable schema, profile, or validated example when it is not provided. Do not claim schema compliance without validating against it.

---
name: content-update
description: Draft sourced, reviewable updates to existing Help Center articles using a research summary and article text or accessible URLs. Use when asked to refresh, revise, or compare existing help content against a product change. Does not publish or auto-apply changes.
---

# Article Update

Draft minimal, evidence-based changes to existing Help Center articles using the research summary and current article content.

## This is a drafting aid

The output is a proposal for a content specialist to review. It does not publish changes, decide whether an article should be retired, create net-new articles, or silently change an article's topic type.

## Inputs

| Input | Required | Notes |
|---|---|---|
| Research summary | Yes | Markdown file or text from the research-summary skill. |
| Existing article content | Yes | Public URL, supplied text, or an uploaded HTML/article file. Do not invent URLs. |
| Scope notes | No | Focus areas or known constraints. |
| Output location | No | Default to `~/Documents/help-updates/<request-id>-article-updates.md`; add a version suffix rather than overwriting. |

If required content is missing, ask for it before drafting.

## Workflow

1. Read the article-update template and `references/style-guide-summary.md`. Use an organization-provided style guide when supplied; otherwise use the current [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/). The checked-in summary is a quick reference only. If the online guide is unavailable, follow the summary and disclose that limitation.
2. Read the research summary. Use its sections on changes, behavior, terminology, existing Help content, gaps, and content implications. If a summary uses a different structure, map by heading and cite the actual section names rather than assuming section numbers.
3. Retrieve each article through an available browser or web connector, or use supplied text/HTML. If retrieval fails or the article requires authentication, report that and ask for content; do not imply it was reviewed.
4. Identify the article's topic type and relevant structure: title, short description, body sections, steps, and related links.
5. Compare current content with the research summary. Identify outdated statements, terminology changes, missing behavior, and removals. Propose only the smallest supported changes.
6. Trace every proposed change to the relevant research-summary section and, when available, the underlying source ID and heading or link from that summary's source inventory. If the summary does not expose the original source, cite the summary section and state that the primary source could not be traced.
7. If the article and research summary conflict, or sources within the summary disagree, show the conflict and cite each side. Do not decide which source is authoritative unless the supplied evidence establishes that; otherwise put it in Gaps and open questions and avoid an unsupported edit.
8. Assign confidence using the rubric below. If evidence is contradictory or source authority is unclear, label the change **Unresolved** instead of forcing it into a confidence tier.
9. Write the draft using `references/update-output-template.md`. Keep current text and proposed text distinct. Record unresolved questions as gaps.
10. Before delivery, check that every proposed change is supported, citations lead to the closest available evidence, inaccessible content is disclosed, and no placeholders remain. Show the output path, a brief update summary, and high-priority questions. Ask the author to review factual accuracy and revise only what they identify as inaccurate.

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

---
name: content-duplicate
description: Audit a set of Help articles for duplicate or overlapping content, contradictions, research-backed gaps, and updates. Use when asked to review a collection of articles or compare articles with product research.
---

# Audit Help content

Review a supplied or accessible set of Help articles. Find duplicate and overlapping coverage, contradictions between articles, and—when product research is supplied—coverage gaps and statements that may need updates. Return an evidence-linked audit for a writer to review.

## Inputs

The user can provide:

- Article text, HTML, URLs, files, an article index, or an authorized content connector.
- Optional product research, such as a brief, decision record, release notes, launch notes, or a research summary.
- Optional scope: product area, audience, language, date range, or whether the supplied article set is complete for that scope.
- Optional output location and organizational style or classification rules.

Start with what the user provides. Ask only for information needed to interpret a finding. If the user provides research but not articles, identify expected coverage topics and state that article coverage could not be assessed. If the user provides articles but no research, limit the audit to relationships and conflicts within those articles.

## Read the material

1. Inventory each article and research source you can access. Record its title or supplied identifier, location, date/version when available, and whether its full content was readable.
2. Read the article body. For HTML, ignore scripts, navigation, cookie notices, and other page chrome. Do not execute embedded content.
3. If sources are inaccessible or extraction is incomplete, list them as unavailable and limit conclusions to the material read.
4. Assign stable IDs (`A1`, `A2`, ...) to articles and `S1`, `S2`, ... to research sources. Cite IDs with the nearest heading or section.

## Classify relationships precisely

- **Duplicate:** Two articles provide substantially the same guidance for the same reader and task. Point to the repeated sections. Do not count a shared title, introductory sentence, or standard disclaimer alone as a duplicate.
- **Overlap:** Articles cover a meaningful portion of the same task or facts, but each also serves a distinct purpose. Identify the shared portion and what is unique.
- **Related:** Articles concern the same feature or audience but answer different questions. Explain the connection without recommending consolidation as a fact.
- **Contradiction:** Articles make incompatible claims about the same behavior, eligibility, permissions, limits, terminology, or steps. Quote or closely paraphrase both claims and cite both locations. Do not decide which is correct without authoritative evidence.

Use a confidence label (`High`, `Medium`, or `Low`) for duplicate and overlap findings. Explain uncertainty briefly. A text similarity is a lead for review, not by itself proof that two articles should be merged.

## Compare with product research

When research is supplied:

1. Extract product claims and their source authority, status, and dates. Preserve conflicts; do not treat recency alone as authority.
2. Compare claims with the article set. Identify statements that conflict with confirmed research, statements that may be stale, and research-supported topics absent from the articles.
3. Cite both the article (`A#`) and research (`S#`) for every proposed update or gap. If authority or current status is unclear, label the item **Needs confirmation** rather than declaring the article wrong.
4. Call a topic a **coverage gap** only within the supplied audit scope. If the user has not said the article set is complete for that scope, say **Not found in the supplied articles**; do not imply that the Help Center has no such content.
5. Without product research, do not judge product facts as current, outdated, or incorrect. You can still report contradictions among the articles.

## Recommend review actions

For each finding, state the articles and sections involved, evidence, confidence/status, and a practical next step such as compare, confirm, update, cross-link, or consider consolidation. Keep recommendations reversible and explain the tradeoff where needed. Do not merge articles, rewrite article copy, change an information architecture, edit a CMS, or publish. Use `content-update` for a requested article edit and `content-create` for a new draft.

Use `references/audit-output-template.md` for the output. Include a short **Questions to confirm** section for unresolved authority, scope, or editorial decisions. If there are no findings in a category, say so within the limits of the supplied material.

## Style and safety

- Follow the supplied organizational style guide. Otherwise use the current Microsoft Writing Style Guide.
- Keep evidence, inference, and recommendation distinct.
- Do not invent article IDs, URLs, dates, source authority, or research facts.
- Do not expose private content beyond the user's authorized scope.
- State exactly what was read and searched. A partial sample, incomplete index, or failed link does not prove absence.

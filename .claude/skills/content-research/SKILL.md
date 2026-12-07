---
name: content-research
description: Research a product-change request and summarize its linked or supplied source material for a Help Center content specialist. Use when asked to gather inputs, summarize a launch, or prepare evidence for content planning. Produces a source-linked research summary; it does not recommend article strategy or draft content.
---

# Research Summary

Given a product-change request, gather the relevant ticket and source materials, then prepare a concise, auditable summary for a content specialist.

## This is a research aid

The output is decision support, not a decision. It summarizes what the inputs say and makes uncertainty visible. It does not recommend whether to create or update articles, select article types, design information architecture, or write Help Center copy.

## Inputs

Ask for a ticket or request identifier, unless the user has already supplied one. A linked launch or readiness ticket may contain the best product details. Optional inputs include rollout tier, additional source links, and a path for the output. Never invent identifiers or links.

If the user provides source text or files instead of a ticket, proceed from those materials and note the missing system context.

## Workflow

### 1. Gather the request and linked sources

- Read the ticket or request and follow relevant links to paired launch/readiness records.
- Check descriptions, comments, linked records, and document links for source material.
- Build a source inventory. Assign each accessible source a stable ID (`S1`, `S2`, ...). Classify links as product documents, design files, rollout trackers, team discussions, other, or referenced-but-not-linked.
- Record any source that is mentioned but unavailable as a gap.

Use the team's configured connectors when available. If a connector is unavailable or access fails, continue with accessible sources and report the limitation. Do not imply that inaccessible sources were reviewed.

### 2. Read and extract evidence

For each accessible source, capture the relevant product behavior, audience, product area, exact terminology, rollout dates, dependencies, and impacted support topics. Note the source date or version when available. Treat design links that cannot be viewed as needing manual review. Do not infer visual behavior from a link title alone.

### Resolving conflicting or stale evidence

- Preserve conflicting statements and cite both sources. Do not silently pick the version that seems most plausible.
- Prefer a source only when the materials identify it as authoritative or explicitly say it supersedes another source. Consider dates and ownership, but do not treat recency alone as proof of authority.
- If authority or current status is unclear, mark the item unresolved in section 10 and keep both versions visible.
- Flag dates that have passed as potentially stale. Do not describe a planned date as current status unless a source confirms it.

### 3. Check existing Help content

If the user supplies a local article index, search it using terms derived from the request. Follow [references/content-discovery.md](references/content-discovery.md). If no index or search integration is available, say the check was not performed; do not report “no matching content” as a finding.

### 4. Synthesize

Fill [references/research-summary-template.md](references/research-summary-template.md). Cite each material claim inline using the source ID and nearest useful heading or page (for example, `[S2, "Eligibility"]`). Mark inferences as `[Inferred]`; use `[Not found in inputs]` for missing facts. Keep strategy decisions out of the summary.

### 5. Deliver and review

Write the summary to the requested output location, or use a clear default such as `~/Documents/help-research/<request-id>-research-summary.md`. Do not overwrite an existing run; use a version suffix. Report the output path, a short recap, and the most important gaps. Ask the user to review factual accuracy and incorporate corrections.

Posting a summary back to a ticket or another shared system is an external action. Do it only when the user explicitly requests it and the connected tool supports it.

Before delivery, check that every material claim has a source citation or an `[Inferred]` label; conflicts and stale dates are visible; inaccessible sources are not presented as reviewed; and no template placeholders remain.

## Guardrails

- Never fabricate dates, percentages, audiences, product names, UI labels, or source claims.
- Preserve exact identifiers and URLs supplied by the user.
- Keep facts, inferences, and gaps distinguishable.
- Do not make content strategy recommendations or write article drafts.
- A missing result from an incomplete local index is not evidence that no relevant Help content exists.

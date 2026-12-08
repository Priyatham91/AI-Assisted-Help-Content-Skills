---
name: content-research
description: Research a product-change request and summarize its linked or supplied source material for a Help Center content specialist. Use when asked to gather inputs, summarize a launch, or prepare evidence for content planning. Produces a source-linked research summary; it does not recommend article strategy or draft content.
---

# Research Summary

Given a product-change request, gather the relevant ticket and source materials, then prepare a concise, auditable summary for a content specialist.

## This is a research aid

The output is decision support, not a decision. It summarizes what the inputs say and makes uncertainty visible. It does not recommend whether to create or update articles, select article types, design information architecture, or write Help Center copy.

## Inputs

Start with the source material, not a ticket number. The user can provide one or more of the following:

- Product briefs, launch or readiness documents, decision records, release notes, and specifications.
- Issue, ticket, or project links/records, including relevant comments and linked records when an authorized connector can access them.
- Public or authorized internal URLs.
- Pasted text or uploaded files, such as Markdown, text, PDF, Word, spreadsheets/CSV, HTML, or XML.
- Screenshots, design/mockup links, rollout trackers, or meeting/thread notes, when the assistant can read them.
- Existing Help articles, an article index, or a content inventory when coverage overlap should be checked.

The assistant can only use material it can actually read. Access to a URL, file type, or connected system depends on the host tools and permissions. If the user provides only an inaccessible link or a reference to a source without its contents, report the access gap and ask them to paste or upload it. A request or ticket identifier is optional and useful only when it enables access to relevant records. Other optional context includes audience, rollout tier, additional source links, and output location. Never invent identifiers, links, or source details.

### Reading document and image files

Text files and HTML can be read directly when available in the assistant's workspace or supplied as text. For PDF, Word (`.docx`), or Excel (`.xlsx`) sources, check the session's available skills for Anthropic's `pdf`, `docx`, or `xlsx` skill before attempting extraction. If running in Claude Code and the needed skill is unavailable, ask the user whether they want to install Anthropic's official `document-skills` plugin. If they agree, give them these Claude Code commands and wait for them to complete setup:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

Do not install it or run installation commands on the user's behalf. After installation, use the matching skill for the source file and inspect the extracted output for missing pages, tables, footnotes, formulas, or other material details. If the host is not Claude Code, the user declines, or the skill still cannot read the file, ask for the relevant content as text, PDF, or CSV as appropriate and record any limitations. For standalone images, use the host's vision capability if available; otherwise ask for a text transcription. Do not claim an image skill is included in Anthropic's document-skills plugin.

## Workflow

### 1. Gather the supplied sources and context

- Read each supplied source. When a request/ticket record is available through an authorized connector, check its description, relevant comments, linked records, and document links for additional evidence.
- If the user supplies source files directly, proceed without asking for a ticket identifier or for unavailable system context.
- Build a source inventory. Assign each accessible source a stable ID (`S1`, `S2`, ...). Classify links as product documents, design files, rollout trackers, team discussions, other, or referenced-but-not-linked.
- Record any source that is mentioned but unavailable as a gap.

Use only the team's authorized, configured connectors. If a connector is unavailable or access fails, continue with accessible sources and report the limitation. Do not ask the user to configure a connector when they can provide the relevant source text or files instead. Do not imply that inaccessible sources were reviewed.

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

Fill [references/research-summary-template.md](references/research-summary-template.md). Cite each material claim inline using the source ID and nearest useful heading or page (for example, `[S2, "Eligibility"]`). Mark inferences as `[Inferred]`; use `[Not found in inputs]` for missing facts. Keep strategy decisions out of the summary. For each source, distinguish its publication/update date from the date it was accessed when both are available.

### 5. Deliver and review

Write the summary to the requested output location. If none is requested, use a clear default such as `~/Documents/help-research/<topic>-research-summary.md`; use a neutral topic slug when there is no request identifier. Do not overwrite an existing run; use a version suffix. If the environment cannot write to that location, deliver the summary in the conversation or ask for an accessible location. Report the output path, a short recap, and the most important gaps. Ask the user to review factual accuracy and incorporate corrections.

Posting a summary back to a ticket or another shared system is an external action. Do it only when the user explicitly requests it and the connected tool supports it.

Before delivery, check that every material claim has a source citation or an `[Inferred]` label; conflicts and stale dates are visible; inaccessible sources are not presented as reviewed; and no template placeholders remain.

## Guardrails

- Never fabricate dates, percentages, audiences, product names, UI labels, or source claims.
- Preserve exact identifiers and URLs supplied by the user.
- Keep facts, inferences, and gaps distinguishable.
- Do not make content strategy recommendations or write article drafts.
- A missing result from an incomplete local index is not evidence that no relevant Help content exists.

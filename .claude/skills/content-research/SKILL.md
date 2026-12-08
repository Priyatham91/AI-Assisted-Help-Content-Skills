---
name: content-research
description: Research a product change and summarize accessible sources for Help Center planning. Use when asked to prepare a source-linked research summary. Don't recommend article strategy or draft content.
---

# Research a product change

Gather product evidence and prepare an auditable summary for a content specialist.

## Purpose and limits

Summarize what the sources say. Make conflicts and gaps visible. Don't decide whether to create or update an article, choose an article type, design information architecture, or draft article copy.

## Sources and context

Start with the source material, not a ticket number. The user can provide one or more of the following:

- Product briefs, launch or readiness documents, decision records, release notes, and specifications.
- Issue, ticket, or project links/records, including relevant comments and linked records when an authorized connector can access them.
- Public or authorized internal URLs.
- Pasted text or uploaded files, such as Markdown, text, PDF, Word, spreadsheets/CSV, HTML, or XML.
- Screenshots, design/mockup links, rollout trackers, or meeting/thread notes, when the assistant can read them.
- Existing Help articles, an article index, or a content inventory when coverage overlap should be checked.

Use only sources you can open or read from the prompt. If a link or file is inaccessible, record the gap and ask the user to provide its contents. A ticket ID is optional; use one if it helps find related records. The user can also provide the audience, rollout tier, extra sources, or output location. Don't invent IDs, links, or source details.

### Read document and image files

- Read text and HTML files that are available in the workspace.
- For PDF, Word (`.docx`), and Excel (`.xlsx`) files, check whether the matching `pdf`, `docx`, or `xlsx` skill is available.
- In Claude Code, ask before suggesting Anthropic's official `document-skills` plugin. If the user agrees, show these commands and wait for them to install it:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

- Don't install the plugin or run its commands.
- After installation, use the matching skill and check the extracted pages, tables, footnotes, or formulas.
- In other assistants, use their file-attachment features. If extraction fails, ask for readable text or CSV.
- For images, use vision if available. Otherwise ask for a transcription. Record extraction limits.

## Workflow

### 1. Gather sources

- Read each supplied source. When a request/ticket record is available through an authorized connector, check its description, relevant comments, linked records, and document links for additional evidence.
- If the user supplies source files directly, proceed without asking for a ticket identifier or for unavailable system context.
- Build a source inventory. Assign each accessible source a stable ID (`S1`, `S2`, ...). Classify links as product documents, design files, rollout trackers, team discussions, other, or referenced-but-not-linked.
- Record any source that is mentioned but unavailable as a gap.

Use only authorized, configured connectors. If a connector is unavailable, continue with the sources you can read and report the limitation. Ask the user to provide source text or files when needed. Never claim to have reviewed an inaccessible source.

### 2. Extract evidence

Capture the product behavior, audience, product area, terminology, rollout dates, dependencies, and affected support topics. Use `references/source-guide.md` for source-specific details. Record each source's date or version when available. Flag designs you can't open for manual review. Don't infer visual behavior from a link title.

### Resolve conflicts and check dates

- Preserve conflicting statements and cite both sources. Do not silently pick the version that seems most plausible.
- Prefer a source only when the materials identify it as authoritative or explicitly say it supersedes another source. Consider dates and ownership, but do not treat recency alone as proof of authority.
- If authority or current status is unclear, mark the item unresolved in section 10 and keep both versions visible.
- Flag dates that have passed as potentially stale. Do not describe a planned date as current status unless a source confirms it.

### 3. Check existing Help content

If the user supplies an article index, search it using terms from the request. Follow [references/content-discovery.md](references/content-discovery.md). If you have no index or search integration, say that you didn't search. Don't report “no matching content” as a finding.

### 4. Write the summary

Use [references/research-summary-template.md](references/research-summary-template.md). Cite material claims with the source ID and nearest useful heading or page, such as `[S2, "Eligibility"]`. Mark inferences as `[Inferred]`. Use `[Not found in inputs]` for missing facts that matter. Don't include strategy decisions. Distinguish a source's update date from its access date when both are available.

### 5. Deliver the summary

Save the summary to the requested location. If the user doesn't specify one, use `~/Documents/help-research/<topic>-research-summary.md`. Name it for the topic if no request ID is available. Don't overwrite an existing summary; add a version suffix. If you can't save it there, provide the summary in the conversation or ask for an accessible path. Report the output location, key findings, and important gaps. Ask the user to review the facts.

Posting a summary back to a ticket or another shared system is an external action. Do it only when the user explicitly requests it and the connected tool supports it.

Before delivery, confirm that every material claim has a citation or an `[Inferred]` label. Show conflicts, potentially stale dates, and inaccessible sources. Remove all template placeholders.

## Guardrails

- Never fabricate dates, percentages, audiences, product names, UI labels, or source claims.
- Preserve exact identifiers and URLs supplied by the user.
- Keep facts, inferences, and gaps distinguishable.
- Do not make content strategy recommendations or write article drafts.
- A missing result from an incomplete local index is not evidence that no relevant Help content exists.

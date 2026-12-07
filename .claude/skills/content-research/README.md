# content-research

Summarizes a product-change request and its source material for a Help Center content specialist. The skill produces an evidence-focused research summary; it does not make content-strategy decisions or draft articles.

## Use it for

- Gathering information from a request and related product documents.
- Tracking what was reviewed and what remains unavailable.
- Recording existing Help content that may overlap with a product change, when an index or search connector is available.

## Example

```text
/content-research Summarize <request-id> for content planning.
```

Provide a request identifier or source text, any additional links, and an optional output location. A linked launch/readiness record may contain important details. If system connectors are unavailable, provide the source text or files directly.

## Limits

The skill depends on organization-specific access to ticket and document systems. It cannot inspect inaccessible design files, and a local article index may be incomplete. It reports these gaps rather than guessing.

Material findings use source IDs from the inventory. Conflicts remain visible unless the supplied sources establish which one supersedes the other.

## Files

- `SKILL.md` — workflow and guardrails.
- `references/research-summary-template.md` — the aligned 11-section output structure.
- `references/source-guide.md` — common source types and extraction targets.
- `references/content-discovery.md` — optional existing-content search.

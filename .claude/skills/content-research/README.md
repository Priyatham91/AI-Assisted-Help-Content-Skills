# content-research

Summarizes product evidence for a Help Center content specialist. It records sources, facts, conflicts, and gaps. It doesn't choose an article strategy or draft article copy.

## Use it for

- Gathering information from a request and related product documents.
- Tracking what was reviewed and what remains unavailable.
- Recording existing Help content that may overlap with a product change, when an index or search connector is available.

## Example

```text
/content-research Research this change using the attached product brief, launch notes, and screenshots. Cite the sources and call out conflicts or missing details.
```

Provide readable product evidence, such as a brief, decision record, release note, ticket, URL, pasted text, or file. A ticket ID is optional. Name the sources you want reviewed. If the assistant can't read a file or link, provide its contents or ask it to record the gap.

## Limits

The skill depends on organization-specific access to ticket and document systems. It cannot inspect inaccessible design files, and a local article index may be incomplete. It reports these gaps rather than guessing.

Material findings use source IDs from the inventory. Conflicts remain visible unless the supplied sources establish which one supersedes the other.

## Files

- `SKILL.md` — workflow and guardrails.
- `references/research-summary-template.md` — the research summary structure.
- `references/source-guide.md` — common source types and extraction targets.
- `references/content-discovery.md` — optional existing-content search.

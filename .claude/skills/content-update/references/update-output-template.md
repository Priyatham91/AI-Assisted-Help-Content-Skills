# Article Update Draft Template

Use this structure for a reviewable proposal. Cite the actual section names in the research summary; do not assume that all source summaries use identical numbering.

```markdown
# Article Update Draft — <feature or change>

> Draft based on the supplied research summary. A content owner reviews and decides what to publish.

| Field | Value |
|---|---|
| Source research summary | <file path or brief source/topic description> |
| Articles reviewed | <number> |
| Articles with proposed changes | <number> |
| Prepared | <YYYY-MM-DD> |

## Update summary
| Article | Topic type | Change scope | Confidence / status |
|---|---|---|---|
| <title> — <URL> | Task / Concept / Reference | Minor / Moderate / Major | High / Medium / Low / Unresolved |

## Article: <title>
- **URL:** <article URL, if available>
- **Topic type:** <Task / Concept / Reference / uncertain>
- **Change scope:** <Minor / Moderate / Major>
- **Confidence:** <High / Medium / Low / Unresolved>
- **Rationale:** <why this article may need a change; cite source sections>

### Current content
> Quote only the relevant passage.

### Proposed changes
| Action | Location | Current content | Proposed content | Confidence / status | Evidence trail |
|---|---|---|---|---|---|
| Modify / Add / Remove / Hold | <section or step> | <text or N/A> | <text, N/A, or reason held> | High / Medium / Low / Unresolved | <research-summary section; source ID and source heading/link when available> |

### Questions to confirm
- <specific question for a product owner or subject-matter expert that must be answered before the draft can be finalized; write “None” if no confirmation is needed>

### Style notes
- <relevant issue only; avoid rewriting unrelated text>

## Articles reviewed with no proposed change
- <title> — <URL> — <brief reason>

## Source gaps and access limitations
- <missing source, inaccessible material, or limitation that could not be resolved; write “None” if there are none>

## Sources used
| Source | Contribution |
|---|---|
| Research summary | <supported change and source sections> |
| Article | <current content baseline> |
```

## Authoring reminders

- Ground every proposed change in the research summary. If support is incomplete, flag it instead of asserting it.
- Assign a confidence/status to each proposed action, not just to the article as a whole. Use Unresolved for any action blocked by conflicting or unclear evidence.
- Include a distinct “Questions to confirm” section for questions a product owner or subject-matter expert must answer before the draft can be finalized. Keep source-access limitations in their own section.
- Preserve the citation chain to original evidence whenever the research summary provides source IDs or links.
- If sources conflict, mark the proposal Unresolved and explain what must be confirmed before the text is changed.
- Preserve article structure and topic type unless the content owner asks for a broader change.
- Use the supplied organization style guide when available; otherwise use the Microsoft Writing Style Guide quick reference in `style-guide-summary.md`.
- Keep changes minimal and do not invent interface text.
- High means direct, consistent evidence; Medium means a clear implication from consistent evidence; Low means indirect or incomplete evidence and requires review. Use Unresolved for contradictions or unclear source authority.

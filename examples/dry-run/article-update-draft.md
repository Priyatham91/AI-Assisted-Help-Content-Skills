# Article Update Draft — Workspace JSON export

> Synthetic dry-run output. Proposed changes are not approved or publishable without owner review.

| Field | Value |
|---|---|
| Source research summary | `research-summary.md` |
| Articles reviewed | 1 |
| Articles with proposed changes | 1 |
| Prepared | 2026-12-08 |

## Update summary
| Article | Topic type | Change scope | Confidence / status |
|---|---|---|---|
| Export workspace data | Task (working classification) | Moderate | Mixed: High for shared JSON/data-scope facts; Unresolved for requester, plan, timing, expiry, and CSV availability |

## Article: Export workspace data
- **URL:** Not supplied; local HTML fixture only.
- **Topic type:** Task, inferred from the procedural content.
- **Change scope:** Moderate.
- **Confidence:** Mixed by proposed change; see below.
- **Rationale:** The current article says CSV, while both the product brief and launch checklist describe JSON. The sources agree on the included/excluded data but disagree on requester role, plan eligibility, processing time, and link expiry. [Research summary §§2, 4, 5, 10]

### Current content
> Only workspace owners can request a CSV export.
>
> To request an export, open Settings and choose Data export.
>
> Your export includes project names and task details. It does not include attachments or deleted tasks.

### Proposed changes
| Action | Location | Current content | Proposed content | Confidence / status | Evidence trail |
|---|---|---|---|---|---|
| Modify | First paragraph | “request a CSV export” | “request a JSON export” | High for JSON; verify CSV availability before removing all CSV guidance | S1 and S2 both describe JSON; confirm replacement status. Research summary §§2, 5, 10. |
| Modify | Third paragraph | “project names and task details”; excludes attachments and deleted tasks | “The export includes project names, task titles, descriptions, status, due dates, and member display names. It does not include attachments, comments, deleted tasks, or billing records.” | High | S1 and S2 describe the same payload. Research summary §4. |
| Hold for review | First paragraph | “Only workspace owners” | Do not change until role authority is confirmed. S2 says administrators can request exports; S1/S3 say owners only. | Unresolved | Research summary §§3, 10. |
| Hold for review | Add eligibility, processing time, or link expiry | Not currently stated | Do not add until eligibility, completion time, and expiry are confirmed. | Unresolved | Research summary §§3, 4, 6, 10. |

### Questions to confirm
- Is CSV still supported alongside JSON, or is JSON replacing it?
- Which roles and plans can request exports?
- What are the expected processing time and download-link expiry?
- Is Settings > Data export still the exact current interface label?

### Style notes
- Use the exact label only after confirming it remains current.
- No broader stylistic rewrite is needed for this evidence comparison.

## Articles reviewed with no proposed change
- None.

## Source gaps and access limitations
- No live product status was available; the only inputs are fictional source notes and a local HTML fixture. See research summary §10 for source questions that require confirmation.

## Sources used
| Source | Contribution |
|---|---|
| Research summary | Compared source facts, conflicts, and evidence IDs S1–S3. |
| Current HTML article | Current wording extracted from the `<article>` body; navigation and script were ignored and not executed. |

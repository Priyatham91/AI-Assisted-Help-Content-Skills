# Synthetic content audit

> Example output for the fictional article excerpts in `content-audit-inputs.md` and research in `research-summary.md`. The supplied article set is declared complete for workspace exports only for this exercise.

## Scope and method

- **Requested scope:** Workspace export articles.
- **Articles read:** A1–A4 in `content-audit-inputs.md`.
- **Research read:** S1–S4 summarized in `research-summary.md`.
- **Search/index coverage:** Four supplied article excerpts; no live Help Center search.
- **Limitations:** Fictional sources; product authority and current launch status remain unresolved where the research summary says so.

## Summary

One likely duplicate pair, one overlapping article, two unresolved article-to-article contradictions, and research-backed coverage/update candidates were found in the supplied sample.

## Duplicate and overlap findings

| Type | Articles and sections | Evidence | Confidence | Suggested review action |
|---|---|---|---|---|
| Duplicate | A1 and A2, full article bodies | Both describe the same export task, path, payload, exclusions, requester group, processing time, and expiry. Wording differs, but the guidance is materially the same. | High | Compare intended audience and search demand; consider consolidating or differentiating the articles. |
| Overlap | A3 with A1/A2, requester and access details | All address export access and use the same settings path. A3 focuses on permissions, while A1/A2 also explain payload and timing. | High | Confirm intended purpose; consider linking A3 to a retained task article or folding the permission detail into it. |
| Related | A4 with A1/A2, export format | All discuss data export, but A4 is limited to legacy CSV guidance and only names part of the payload. This is related subject matter, not a duplicate. | High | Confirm whether CSV remains available and whether the article should be retained or updated. |

## Contradictions between articles

| Topic | Article claim | Conflicting claim | Evidence | Status / question |
|---|---|---|---|---|
| Requester and eligible plans | A1/A2: owners on Pro and Business | A3: administrators on Business and Enterprise | A1/A2 vs A3; product brief S1 and launch checklist S2 also conflict | Needs confirmation: which role and plans are current and authoritative? |
| Completion and link expiry | A1/A2: usually five minutes; link lasts 24 hours | A3: one to two minutes; link lasts seven days | A1/A2 vs A3; S1 vs S2 | Needs confirmation: which timing and expiry are current? |
| Export format | A1/A2/A3: JSON | A4: CSV | A1–A4; S1/S2 describe JSON while S3 documents CSV | Needs confirmation: does CSV remain available alongside JSON or is A4 outdated? |

## Research-backed update candidates

| Article and section | Article statement | Research evidence | Status | Suggested action |
|---|---|---|---|---|
| A1/A2, format | JSON export | Product brief S1 and launch checklist S2 describe JSON; current article fixture in the research run says CSV | Shared research supports JSON, but launch/current status and source authority are not established | Confirm whether JSON replaced or coexists with CSV before revising format guidance. |
| A4, format and payload | CSV export with project names and task titles | S1/S2 describe JSON with additional fields; S3 says CSV but does not establish current status | Needs confirmation | Confirm whether CSV remains supported and verify its payload before updating. |
| A1/A2, requester and plans | Owners on Pro and Business | S1 says owners on Pro/Business; S2 says administrators on Business/Enterprise | Conflicting research | Hold edits until product owner confirms. |
| A1/A2, processing and expiry | Five minutes/24 hours | S1 says five minutes/24 hours; S2 says one to two minutes/seven days | Conflicting research | Hold edits until current values are confirmed. |

## Coverage gaps

| Topic supported by research | Evidence | Coverage result within scope | Question / suggested action |
|---|---|---|---|
| Export contents and exclusions | S1/S2 describe included fields and excluded attachments, comments, deleted tasks, and billing records | Covered by A1/A2; duplicated in the supplied set | If consolidating, preserve these details in the chosen destination. |

## Questions to confirm

- Which source is authoritative for requester role and plan eligibility?
- Which processing time and link expiry are current?
- Is JSON currently available, and does CSV remain available?
- Should A1 and A2 serve distinct audiences or search intents?

## Source inventory

| ID | Title or identifier | Location | Date/version | Access status |
|---|---|---|---|---|
| A1 | Export workspace data | `content-audit-inputs.md` | Not supplied | Read supplied excerpt |
| A2 | Download a workspace export | `content-audit-inputs.md` | Not supplied | Read supplied excerpt |
| A3 | Who can request an export? | `content-audit-inputs.md` | Not supplied | Read supplied excerpt |
| A4 | Export support files | `content-audit-inputs.md` | Not supplied | Read supplied excerpt |
| S1–S4 | Workspace export research | `research-summary.md` | Research fixture | Read supplied summary |

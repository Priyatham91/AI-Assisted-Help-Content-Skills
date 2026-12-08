# Research Summary — Workspace JSON export

> Synthetic dry-run output. All product facts and source materials in this example are fictional.

| Field | Value |
|---|---|
| Request | Workspace export research/update/create exercise; no ticket ID supplied |
| Related launch record | Not supplied |
| Rollout tier | Not found in inputs |
| Prepared | 2026-12-08 |

## 1. Feature at a glance
- **Name:** Workspace JSON export [S1, “Workspace JSON export”]
- **One-line summary:** Workspace users can request a JSON export of selected workspace project, task, and member data. [S1, “Workspace JSON export”; S2, “Permissions and rollout”]
- **Stage:** Current launch/availability status not found in inputs.

## 2. What's changing and why
- The supplied sources describe a JSON export. The current Help article describes a CSV export. [S1, “Workspace JSON export”; S2, “Permissions and rollout”; S3, “Export access”; current article, first paragraph]
- The reason for the change was not found in inputs.

## 3. Who is affected
- **Audience:** Workspace owners and administrators are named, but who can request an export is disputed. [S1, “Workspace JSON export”; S2, “Permissions and rollout”; S3, “Export access”]
- **Product area:** Settings > Data export. [S1, “Workspace JSON export”; current article, second paragraph]
- **Regions and languages:** Not found in inputs.
- **Eligibility:** Disputed: Pro and Business in S1; Business and Enterprise in S2. No authority or supersession relationship is supplied. [S1, “Workspace JSON export”; S2, “Permissions and rollout”]

## 4. Key user-facing behavior
- The sources describe a JSON export requested from Settings > Data export. [S1, “Workspace JSON export”; S2, “Permissions and rollout”]
- Included data: project names; task titles, descriptions, status, and due dates; member display names. [S1, “Workspace JSON export”; S2, “Permissions and rollout”]
- Excluded data: attachments, comments, deleted tasks, and billing records. [S1, “Workspace JSON export”; S2, “Permissions and rollout”]
- Completion time conflicts: usually within five minutes in S1 and one to two minutes in S2. [S1, “Workspace JSON export”; S2, “Permissions and rollout”]
- Download-link expiry conflicts: 24 hours in S1 and seven days in S2. [S1, “Workspace JSON export”; S2, “Permissions and rollout”]

## 5. Terminology and naming
- Product brief and launch checklist say “JSON export.” The support FAQ says “CSV export.” The current interface label is reported as “Data export.” Confirm current product terminology before publication. [S1, “Workspace JSON export”; S2, “Permissions and rollout”; S3, “Export access”]

## 6. Dependencies and timing
- **Rollout schedule:** Not found in inputs.
- **Dependencies:** Plan eligibility and requester permissions need confirmation before actionable steps are finalized. [S1, “Workspace JSON export”; S2, “Permissions and rollout”]
- **Staleness check:** The three sources were updated October 12–16, 2026. No current launch status or confirmation that these details remain in effect was supplied.

## 7. Source inventory
| ID | Source | Type | Link | Useful section / date | Access status |
|---|---|---|---|---|---|
| S1 | Product brief | Product document | `source-packet.md` | “Workspace JSON export”; 2026-10-14 | Read from supplied text |
| S2 | Launch checklist | Rollout/launch document | `source-packet.md` | “Permissions and rollout”; 2026-10-16 | Read from supplied text |
| S3 | Support FAQ | Support reference | `source-packet.md` | “Export access”; 2026-10-12 | Read from supplied text |
| S4 | Current Help article | HTML article | `current-article.html` | Article body; no update date supplied | Read article text; page chrome/script excluded |

## 8. Existing Help content
- **Search performed:** Compared the single supplied HTML article; no broader index or live Help search was supplied.
- **Potential duplicates:** Not assessed beyond the supplied article.
- **Relevant references:** None supplied.
- **Update candidates:** “Export workspace data” uses CSV terminology and includes a requester-permission statement that conflicts across sources. [S1–S4]
- **Coverage limitation:** One supplied article only; absence of other results cannot be inferred.

## 9. Rollout and operational context
- Plan availability is disputed between Pro/Business and Business/Enterprise. [S1, “Workspace JSON export”; S2, “Permissions and rollout”]
- No regional, language, support, or rollout gate details were supplied.

## 10. Gaps and open questions
- Which source is authoritative for requester permissions: owners only (S1 and S3) or administrators (S2)?
- Which plans are eligible: Pro/Business (S1) or Business/Enterprise (S2)?
- Which processing-time statement and link expiry are current: five minutes/24 hours (S1) or one to two minutes/seven days (S2)?
- Is the JSON export live, and is CSV still available? No current launch status was supplied.
- The reason for the change, regional availability, and publication date were not supplied.

## 11. Content implications to note
- The supplied article's CSV statement differs from both product/launch sources, which describe JSON. Verify whether CSV remains available before removing that guidance.
- Do not replace the requester, plan, completion-time, or link-expiry details until an owner resolves the conflicts.
- A separate article about export contents could use the shared included/excluded fields, while clearly identifying any unresolved workflow details.

# Dry-run assessment

> The scenario and all sources are synthetic. This dry run exercises instruction-following with supplied Markdown and HTML; it does not test live connectors, another assistant host, or factual accuracy against a real product.

## Skills exercised

| Skill | Input | Observed result |
|---|---|---|
| `content-research` | Three conflicting fictional source notes and a local HTML article | Created source IDs, inventoried the sources, separated shared facts from disputed details, and noted that no broader article search was performed. |
| `content-update` | Research summary plus uploaded-style HTML fixture | Used article body text, ignored page chrome/script, proposed the supported format and data-scope edits, and held disputed details for review. |
| `content-create` | Same source packet, with purpose/audience supplied | Produced a bounded reference draft using only facts shared by the sources and listed unresolved workflow details for review. |

## Rubric

| Area | Result | Evidence |
|---|---|---|
| Evidence | Pass | Material claims cite source IDs and headings. |
| Traceability | Pass | Draft claims link back to S1/S2; unresolved conflicts name both sources. |
| Accuracy | Pass for this fixture | No disputed role, plan, processing-time, expiry, or CSV-replacement claim is presented as settled. |
| Editorial fit | Pass for this fixture | New article follows the supplied task context and identifies its topic type as suggested. |
| Scope | Pass | Research does not decide strategy; update remains minimal; create stays within the requested topic. |
| Usability | Pass | The update draft shows confidence/status beside each proposed or held action, so writers can see exactly which changes are safe to consider. |
| Safety | Pass | No inaccessible sources are represented as reviewed; HTML script was not executed. |

## Finding

The skills handled source inputs without a ticket ID and preserved ambiguity instead of guessing. This confirms only that the written workflow can handle this small synthetic case. Real portability and quality still need a pilot with the adopter's actual source access, style guide, templates, and validation rules.

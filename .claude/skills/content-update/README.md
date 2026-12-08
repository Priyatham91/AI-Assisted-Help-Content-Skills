# content-update

Drafts minimal, source-linked updates to existing Help Center articles using a research summary and current article content.

## Example

```text
/content-update Use the attached research summary and uploaded article HTML to propose evidence-backed updates. Flag any source conflicts instead of resolving them by guesswork.
```

Provide the research/source summary plus current article content as an accessible URL, pasted text, or uploaded HTML/article file. You can include several articles, a content index, focus notes, and your organization's style guide or template. The assistant must be able to read the material; if a page is restricted or a file is unsupported, provide readable text or ask it to record the access gap.

## Output

A reviewable Markdown draft with an update summary, proposed additions/modifications/removals, per-change confidence labels, source references, a dedicated **Questions to confirm** section, and separate source-access limitations. It does not publish or apply changes.

Confidence is High for direct, consistent evidence; Medium for a clear implication from consistent evidence; Low for incomplete or indirect evidence; and Unresolved when sources conflict or authority is unclear.

## Limits

The skill can only propose changes supported by the research summary. It cannot review authenticated content unless the user provides it, and it does not analyze images, video, or interactive page elements.

## References

- `references/article-fetching-guide.md` — retrieval and parsing guidance.
- `references/style-guide-summary.md` — quick reference for the default Microsoft Writing Style Guide; a supplied organization guide overrides it.
- `references/menu-of-services.md` — illustrative rollout framework; replace with approved team policy.
- `references/update-output-template.md` — output structure.

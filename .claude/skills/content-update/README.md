# content-update

Drafts minimal, source-linked updates to existing Help Center articles using a research summary and current article content.

## Example

```text
/content-update Draft updates for these articles using the attached research summary:
- https://help.example.com/articles/article-123
- /path/to/article.html
```

Provide the research summary and one or more accessible article URLs, pasted text, or uploaded HTML files. If a page cannot be retrieved, provide its content or ask the skill to record it as unavailable.

## Output

A reviewable Markdown draft with an update summary, proposed additions/modifications/removals, confidence labels, source references, style notes, and open questions. It does not publish or apply changes.

Confidence is High for direct, consistent evidence; Medium for a clear implication from consistent evidence; Low for incomplete or indirect evidence; and Unresolved when sources conflict or authority is unclear.

## Limits

The skill can only propose changes supported by the research summary. It cannot review authenticated content unless the user provides it, and it does not analyze images, video, or interactive page elements.

## References

- `references/article-fetching-guide.md` — retrieval and parsing guidance.
- `references/style-guide-summary.md` — quick reference for the default Microsoft Writing Style Guide; a supplied organization guide overrides it.
- `references/menu-of-services.md` — illustrative rollout framework; replace with approved team policy.
- `references/update-output-template.md` — output structure.

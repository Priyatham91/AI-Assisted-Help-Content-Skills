# content-update

Proposes evidence-backed edits to existing Help Center articles. It keeps current and proposed wording separate and doesn't publish changes.

## Example

```text
/content-update Use the attached research summary and uploaded article HTML to propose evidence-backed updates. Flag any source conflicts instead of resolving them by guesswork.
```

Provide a research summary and the current article as a URL, pasted text, or readable HTML file. You can provide multiple articles, an index, focus notes, and your style guide or template. If the assistant can't open a URL or file, provide readable text or ask it to record the gap.

## Output

A reviewable Markdown draft with an update summary, proposed additions/modifications/removals, per-change confidence labels, source references, a dedicated **Questions to confirm** section, and separate source-access limitations. It does not publish or apply changes.

Confidence is High for direct, consistent evidence; Medium for a clear implication from consistent evidence; Low for incomplete or indirect evidence; and Unresolved when sources conflict or authority is unclear.

## Limits

The skill can only propose changes supported by the research summary. It cannot review authenticated content unless the user provides it, and it does not analyze images, video, or interactive page elements.

## References

- `references/article-fetching-guide.md` — retrieval and parsing guidance.
- `references/style-guide-summary.md` — quick reference for the default Microsoft Writing Style Guide; a supplied organization guide overrides it.
- `references/update-output-template.md` — output structure.

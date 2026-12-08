# content-create

Creates a first draft of a new Help Center article from an approved research summary or supplied source material. By default it uses the current Microsoft Writing Style Guide; a supplied organization style guide takes precedence. It includes a dedicated **Questions to confirm** section for details a product owner or subject-matter expert must resolve, keeps unsupported claims visible for review, and does not publish the result.

## Use it for

- Drafting a new article for a specified reader and purpose.
- Turning supplied, source-linked product facts into a task, concept, or reference draft when the organization uses those types.
- Producing a structured format such as DITA only when the required schema or example is supplied.

## Example

```text
/content-create Draft an article for workspace admins using the attached product brief, support notes, and our writing guide. Cite factual claims and leave unresolved details for review.
```

Provide readable source material such as a research summary, product brief, decision record, release notes, URL, pasted text, or uploaded document. Also give the reader's goal and audience. You can add an organization style guide, terminology list, article template, output format, and required schema or validation rules. The skill can only use sources it can access; provide text or files when a link cannot be opened.

## Output

A reviewable article draft with source references, author-only notes, and a dedicated **Questions to confirm** section for details requiring a product owner or subject-matter expert.

## Limits

The skill does not decide whether an article should exist, invent product behavior, or validate against a DITA schema that was not supplied. A content owner reviews the draft before use.

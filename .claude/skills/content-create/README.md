# content-create

Drafts a new Help Center article from product evidence. It uses the organization's style guide when supplied, flags unsupported details, and includes a **Questions to confirm** section. It doesn't publish the draft.

## Use it for

- Drafting a new article for a specified reader and purpose.
- Turning supplied, source-linked product facts into a task, concept, or reference draft when the organization uses those types.
- Producing a structured format such as DITA only when the required schema or example is supplied.

## Example

```text
/content-create Draft an article for workspace admins using the attached product brief, support notes, and our writing guide. Cite factual claims and leave unresolved details for review.
```

Provide readable product evidence and tell the skill what the reader needs to do and who the reader is. You can also provide a style guide, terminology list, article template, output format, and schema or validation rules. If the assistant can't open a file or link, provide readable text or ask it to record the gap.

## Output

A reviewable article draft with source references, author-only notes, and a dedicated **Questions to confirm** section for details requiring a product owner or subject-matter expert.

## Limits

The skill does not decide whether an article should exist, invent product behavior, or validate against a DITA schema that was not supplied. A content owner reviews the draft before use.

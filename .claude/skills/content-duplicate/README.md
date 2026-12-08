# Content duplicate skill

Use this skill to review a collection of Help articles for duplicate or overlapping guidance and contradictions. Add product research to identify supported content gaps and statements that may need updates.

## Run it

In Claude Code, from the repository folder:

```text
/content-duplicate Review these articles for duplicate coverage and contradictions: [provide article text, file paths, URLs, or an accessible article index]. Compare them with this product research: [provide research, if available]. The supplied set covers [scope/completeness, if known].
```

In GitHub Copilot CLI, use `/content-duplicate` and provide the same inputs. Copilot can include a local file with `@relative/path`.

The assistant can review only material it can access. Ask it to list the articles and sources it read. For PDF, Word, or Excel inputs, follow the file-access guidance in the repository's [adoption guide](../../../ADOPTING.md).

## Output

The audit lists the material reviewed, duplicate and overlap findings, article-to-article contradictions, research-backed update candidates and gaps, confidence or confirmation status, and questions for a writer or product owner. It does not rewrite, consolidate, edit, or publish articles.

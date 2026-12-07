# Article Retrieval and Parsing Guide

Use an authorized browser or web connector for public Help Center pages. Users can also provide article text or upload an HTML file. Retrieval methods vary by environment; do not assume a particular tool is installed.

## Retrieval

For each supplied URL, fetch the page if access is available. If it requires authentication or retrieval fails, ask the user to provide the article text or HTML and mark the limitation in the draft. Do not claim to have reviewed inaccessible content.

For uploaded HTML, inspect the readable article content and ignore scripts, styles, navigation, and unrelated page chrome. Do not execute embedded code.

## Parse the article

Capture:

1. Title and canonical URL or article identifier, when available.
2. Short description and body sections by heading.
3. Steps and results for task-oriented content.
4. Bold interface labels and related links.
5. Last-updated date, when present.

Classify topic type from structure and purpose: task, concept, or reference. Treat the classification as a working interpretation and flag uncertainty.

## Limitations

Page content may be stale, personalized, access-restricted, or incomplete without images and interactive elements. Mention these limits when they affect the comparison. Use the supplied URL as the source citation; do not substitute a local file path for a public article link.

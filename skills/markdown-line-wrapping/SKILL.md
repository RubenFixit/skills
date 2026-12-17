---
name: markdown-line-wrapping
description: Stops hard-wrap behavior allowing better views in editors
disable-model-invocation: false
---

## Markdown line wrapping

- Do not hard-wrap prose or other ordinary text in Markdown files.
- Keep each paragraph on one physical source line, regardless of its rendered length.
- Keep each list item on one physical source line unless its Markdown structure requires multiple lines.
- Preserve line breaks that carry meaning or are required by Markdown structure, such as blank lines, separate headings, separate list items, and block quotes.
- Hard wrapping is allowed inside fenced or indented code blocks.
- Tables may use hard wrapping when it is useful for readability and remains valid in the Markdown dialect being edited.
- Apply this rule to text you add or modify. Do not reformat unrelated existing content solely to remove hard wrapping unless the user asks for that cleanup.

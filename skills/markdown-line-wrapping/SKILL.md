---
name: markdown-line-wrapping
description: Keeps Markdown prose unwrapped, with each paragraph and list item on a single source line. Use whenever writing or editing Markdown files, such as READMEs, documentation, notes, or blog posts.
---

# Markdown line wrapping

Don't hard-wrap prose in Markdown files. Write each paragraph and each list item as a single source line, however long, and let the editor and renderer wrap it for display. Why: many editors and renderers, including Obsidian's default settings and GitHub comments, show each line break literally, so hard-wrapped text appears as ragged, broken lines. Re-flowing a wrapped paragraph after a small edit also turns a one-word change into a many-line diff.

Keep the line breaks that Markdown structure needs: blank lines between blocks, separate headings and list items, block quotes, code blocks, and tables. Code blocks and tables may wrap however suits them.

Apply this to text you add or modify. Leave unrelated existing content as it is unless the user asks for cleanup, because reformatting it adds noise to the change.

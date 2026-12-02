---

# Markdown Formatting Template

This template shows the special characters used to format content in Markdown. Each section has the syntax followed by the rendered result.

---

## 1. Headings (`#`)

```
# Heading 1
## Heading 2
### Heading 3
```

Use 1 to 6 `#` characters followed by a space.

---

## 2. Horizontal Rule (`---`)

Three or more `-`, `*` or `_` on their own line create a divider:

```
---
```

---

## 3. Bold, Italic, Strikethrough

| Syntax | Result |
|--------|--------|
| `**bold**` | **bold** |
| `*italic*` or `_italic_` | *italic* |
| `***bold italic***` | ***bold italic*** |
| `~~strikethrough~~` | ~~strikethrough~~ |

---

## 4. Inline Code and Code Blocks (`` ` ``)

Use single backticks for inline code: `ProjectName.dll`

Use triple backticks for a block, optionally followed by a language:

```csharp
public class Sample { }
```

To show a backtick inside inline code, wrap it in double backticks: ``` `code` ```

---

## 5. Block Quotes (`>`)

```
> This is a quote or note
>> Nested quote
```

> This is a quote or note
>> Nested quote

---

## 6. Lists

Unordered (`-`, `*` or `+`):

- Item one
- Item two
  - Nested item (indent 2 spaces)

Ordered (`1.`):

1. First
2. Second
3. Third

Task list (`- [ ]` / `- [x]`):

- [x] Done
- [ ] Pending

---

## 7. Links and Images

```
[Link text](https://example.com)
![Alt text](path/to/image.png)
```

[Link text](https://example.com)

---

## 8. Tables (`|` and `-`)

```
| Column A | Column B | Column C |
|:---------|:--------:|---------:|
| left     | center   | right    |
```

| Column A | Column B | Column C |
|:---------|:--------:|---------:|
| left     | center   | right    |

`:` in the separator row sets alignment (left `:--`, center `:-:`, right `--:`).

---

## 9. Escaping Special Characters (`\`)

Put a backslash before a character to show it literally:

```
\*not italic\*   \# not a heading   \< \> \| \` \\
```

\*not italic\*   \# not a heading   \< \> \| \` \\

---

## 10. Angle Brackets (`<` `>`)

- Auto link: `<https://example.com>` renders as <https://example.com>
- Use HTML entities to show them literally: `&lt;` `&gt;` renders as &lt;Tag&gt;
- Inline HTML works in most renderers: `<br>` for a line break, `<kbd>Ctrl</kbd>` renders as <kbd>Ctrl</kbd>
- Comment (hidden): `<!-- comment -->`

<!-- This text is not displayed -->

---

## 11. Line Breaks and Paragraphs

- A blank line starts a new paragraph.
- End a line with two spaces or `<br>` for a line break within a paragraph.

---

## 12. Quick Reference

| Character | Purpose |
|-----------|---------|
| `#` | Heading |
| `**` | Bold |
| `*` / `_` | Italic |
| `~~` | Strikethrough |
| `` ` `` | Inline code |
| `` ``` `` | Code block |
| `>` | Block quote |
| `-` / `*` / `+` | Bullet list |
| `1.` | Numbered list |
| `---` | Horizontal rule |
| `\|` | Table column |
| `<` `>` | HTML tags / auto links |
| `\` | Escape character |
| `[]()` | Link |
| `![]()` | Image |

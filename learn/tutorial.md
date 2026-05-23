# Markdown Tutorial

Markdown is a lightweight markup language that uses symbols like `#`, `*`, and `>` to format text quickly. It's great for notes, docs, and README files.

---

## Headings

Use `#` — the more `#`, the lower the level. Add a space after `#`.

```markdown
# Heading 1
## Heading 2
### Heading 3
```

## Bold & Italic

```markdown
*italic*   **bold**   ***bold italic***
```

## Unordered List

```markdown
- Apple
- Banana
- Cherry
  - Nested item (indent 2 spaces)
```

## Ordered List

```markdown
1. First step
2. Second step
3. Third step
```

## Links

```markdown
[display text](https://example.com)
```

## Images

Standard Markdown can't resize images, but you can use the HTML `<img>` tag:

```markdown
<img src="../logo.png" width="200" alt="Logo">
```

<img src="../logo.png" width="200" alt="Logo">

Image wrapped in a link:

```markdown
[<img src="../logo.png" width="100">](https://example.com)
```

## Blockquotes

```markdown
> This is a quote
```

## Inline Code & Code Blocks

Inline: wrap text with backticks `` ` ``.

Code blocks: wrap with triple backticks. Add a language name for syntax highlighting.

````markdown
Use `print("hello")` to output.

```python
print("Hello, World!")
```
````

## Tables

```markdown
| Name  | Age | City  |
|-------|-----|-------|
| Alice | 18  | Beijing |
| Bob   | 20  | Shanghai |
```

| Name  | Age | City  |
|-------|-----|-------|
| Alice | 18  | Beijing |
| Bob   | 20  | Shanghai |

Add `:` in the separator row to align: `:---` left, `:---:` center, `---:` right.

## Task Lists

```markdown
- [ ] Todo
- [x] Done
```

- [ ] Todo
- [x] Done

## Horizontal Rule

Three `---` or `***`.

```markdown
---
```

---

## Recommended Editor: SiYuan Note (思源笔记)

Try all the syntax above in **SiYuan Note** — a WYSIWYG editor that renders Markdown in real time and saves files as `.md` automatically. Perfect for beginners.

---

> *Tutorial done? Flip to the practice tasks! →* `../practice/tasks.md`

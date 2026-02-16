# Markdown-to-HTML Converter in Rapira

A Markdown-to-HTML converter written entirely in Rapira (Рапира) using Russian
syntax. See the [main README](../README.md) for background and Rapture
installation instructions.

## Files

| File | Description |
|------|-------------|
| `mdconv.rap` | Converter library and pipe-based CLI entry point |
| `test.rap` | Self-contained test suite (28 CommonMark test cases) |
| `sample.md` | Sample Markdown file for testing |

## Usage

Convert a Markdown file to HTML via pipe:

```
type sample.md | rapture.bat mdconv.rap
```

On Unix:

```
cat sample.md | rapture mdconv.rap
```

The output is a complete HTML document (`<!DOCTYPE html>`, `<html>`, `<body>`,
etc.) written to stdout.

Note: Rapture prints a `": "` prompt for each line read from stdin. This is a
limitation of the interpreter's use of the Clikt library and cannot be
suppressed from Rapira code. The prompts appear on the first line of output
and can be ignored.

## Running Tests

```
rapture.bat test.rap
```

Expected output:

```
=== Тесты CommonMark ===

  OK 1: ATX h1
  OK 2: ATX h2
  ...
  OK 28: Mixed document

Результат: 28 / 28 тестов пройдено
=== Тесты завершены ===
```

## Supported Markdown Features

**Block-level elements:**
- ATX headings (`#` through `######`, including trailing `#` removal)
- Paragraphs (separated by blank lines, with soft line break preservation)
- Thematic breaks (`---`, `***`, `___`, with spaces allowed)
- Fenced code blocks (`` ``` `` and `~~~`, with optional language tag)
- Blockquotes (`>`, with recursive Markdown processing inside)
- Unordered lists (`-`, `*`, `+`)
- Ordered lists (`1.`, `2.`, etc.)

**Inline elements:**
- Code spans (`` `code` ``)
- Strong emphasis (`**bold**`)
- Emphasis (`*italic*`, with nesting support)
- Links (`[text](url)`)
- Images (`![alt](url)`)
- Backslash escapes (`\*`, `\[`, etc.)
- Hard line breaks (trailing `\` or two spaces before newline)
- HTML entity escaping (`&` `<` `>` `"`)

## Known Limitations

- No underscore emphasis (`_italic_`, `__bold__`)
- No setext headings (underline-style `===` / `---`)
- No nested or multi-paragraph list items
- No lazy blockquote continuation
- No HTML entity pass-through (`&amp;` in input becomes `&amp;amp;` in output)
- No inline HTML pass-through
- Rapture has no file I/O, so input must be piped via stdin

# Rapira Programs Written by an LLM

This repository contains programs written in **Rapira** (Рапира), a Soviet-era
educational programming language from the 1980s. The programs were generated
by an LLM (Claude) as an experiment in testing LLM capability to write code
in a language it has not been explicitly trained on.

## Context

Rapira exists in the LLM's training data in some form — the Wikipedia article,
a few archived specification documents, and scattered references. However, that
information is rather inexact:

- The **language specification** provided to the LLM describes the original
  1985 Agat/Shkolnitsa dialect, which uses `->` for assignment, `ИМЕНА:` for
  local variable declarations, `КНЦ` to end procedures, `ВСЕ` to end loops,
  and `;` as a statement terminator.
- The **actual interpreter** (Rapture) implements a different dialect: `:=` for
  assignment, `свои:`/`чужие:` instead of `ИМЕНА:`, `конец` instead of `КНЦ`,
  `кц` instead of `ВСЕ` for loops, and no semicolons.
- Rapture also introduces its own scoping model where all variables are local
  by default and external names must be explicitly imported with `чужие:` 
  (extern) — including transitive dependencies through the entire call chain.
- Several features from the original spec are unimplemented in Rapture: file
  I/O, graphics, modules, the `ПРИГЛ` function, and more.

The LLM had to discover these discrepancies at runtime and adapt.

## Programs

### Pascal's Triangle (`pascal_triangle.rap`)

Prints the first 20 rows of Pascal's triangle. A simple program that
exercises loops, sequences, and arithmetic.

```
rapture.bat pascal_triangle.rap
```

### Markdown-to-HTML Converter (`md_to_html/`)

A Markdown-to-HTML converter supporting ATX headings, paragraphs, thematic
breaks, fenced code blocks (with language tags), blockquotes, ordered and
unordered lists, emphasis, strong emphasis, code spans, links, images,
backslash escapes, and HTML entity escaping. Tested against 28 CommonMark
test cases (all passing).

See [`md_to_html/README.md`](md_to_html/README.md) for usage instructions.

## Prerequisites

1. **Java Runtime Environment** (JRE 8 or later).

2. **Rapture** — download the latest release from
   [github.com/mattmikolay/rapture](https://github.com/mattmikolay/rapture/releases).
   Extract the archive so that `rapture.bat` (or `rapture` on Unix) and the
   `lib/` folder are in the same directory as the `.rap` files, or add the
   Rapture `bin/` directory to your PATH.

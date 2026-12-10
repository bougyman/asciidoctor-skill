---
name: asciidoc
description: Write and convert AsciiDoc documents and reveal.js slides using Ruby Asciidoctor. Use when creating technical guides, architecture decision records, or presentations in AsciiDoc, or converting AsciiDoc to HTML, PDF, DocBook 5, or DOCX.
version: 1.1.0
author: agent
license: MIT
platforms: [linux, macos]
metadata:
  tags: [asciidoc, asciidoctor, documentation, docx, pdf, publishing]
---

# AsciiDoc

Write and convert AsciiDoc documents. Covers syntax best practices and multi-format output (HTML, PDF, DOCX).

## When to Use

- Writing technical documentation, guides, or structured documents
- Converting AsciiDoc to HTML, PDF, or DOCX
- User says "asciidoc", "adoc", "asciidoctor", or asks to create/convert technical docs

## Environment

- Ruby and Bundler install the gems in the skill's `Gemfile`
- Ruby Asciidoctor includes the HTML5 and DocBook 5 backends
- Asciidoctor PDF converts AsciiDoc directly to PDF
- Pandoc converts DocBook 5 to DOCX and requires a separate installation

### Toolkit Setup

Run these commands from the directory that contains this skill's `Gemfile`.

```sh
export BUNDLE_GEMFILE="$PWD/Gemfile"
bundle install
```

In the same shell, change to the directory that contains the source documents. Bundler uses the skill's Gemfile through `BUNDLE_GEMFILE`.

In a new shell, set `BUNDLE_GEMFILE` to the absolute path of the skill's Gemfile before you run the conversion commands.

## Conversion Commands

### AsciiDoc → reveal.js slides

From the skill directory, build the [example presentation](assets/examples/presentation.adoc).

```sh
bundle exec asciidoctor-revealjs -o /tmp/asciidoc-presentation.html assets/examples/presentation.adoc
```

Open the HTML file in a browser with network access. The example loads reveal.js 6.0.2 from jsDelivr. For offline slides, set `revealjsdir` to a local reveal.js 6 distribution. [Asciidoctor reveal.js Ruby setup](https://docs.asciidoctor.org/reveal.js-converter/latest/setup/ruby-setup/)

### AsciiDoc → HTML5 (default)

```sh
bundle exec asciidoctor -o doc.html doc.adoc

# With table of contents and section numbers
bundle exec asciidoctor -n -a toc -o doc.html doc.adoc

# Custom stylesheet
bundle exec asciidoctor -a stylesheet=my-theme.css -o doc.html doc.adoc
```

### AsciiDoc → DocBook5 (intermediate for DOCX/other pandoc formats)

```sh
bundle exec asciidoctor -b docbook5 -o doc.xml doc.adoc
```

### AsciiDoc → DOCX (two-step via DocBook5)

```sh
bundle exec asciidoctor -b docbook5 -o doc.xml doc.adoc &&
  pandoc -f docbook -t docx doc.xml -o doc.docx
```

### DOCX with Table of Contents

```sh
pandoc -f docbook -t docx doc.xml -o doc.docx --toc --toc-depth=2
```

### AsciiDoc → PDF

Use Asciidoctor PDF for direct conversion.

```sh
bundle exec asciidoctor-pdf -o doc.pdf doc.adoc
```

To print from a browser, convert the document to HTML. Then open the HTML file in the browser and print it to PDF.

```sh
bundle exec asciidoctor -o doc.html doc.adoc
```

If you have Pandoc and XeLaTeX, you can also convert through DocBook 5.

```sh
bundle exec asciidoctor -b docbook5 -o doc.xml doc.adoc &&
  pandoc -f docbook doc.xml -o doc.pdf --pdf-engine=xelatex
```

### Batch Conversion

```sh
# Convert all .adoc files in the current directory to HTML
bundle exec asciidoctor ./*.adoc

# Convert all .adoc files in the current directory to DOCX
(
  tmp_xml=$(mktemp "${TMPDIR:-/tmp}/asciidoc.XXXXXXXX") || exit 1
  trap 'rm -f -- "$tmp_xml"' EXIT
  for f in ./*.adoc; do
    bundle exec asciidoctor -b docbook5 -o "$tmp_xml" "$f" &&
      pandoc -f docbook -t docx "$tmp_xml" -o "${f%.adoc}.docx" || exit 1
  done
)
```

## AsciiDoc Best Practices

### Document Structure

Always start with a level-0 header (document title):

```asciidoc
= Document Title
Author Name
:toc:
:icons: font
:source-highlighter: highlightjs
```

- `= Title` is the **document title** (level 0) — use exactly one per document
- `== Section` is level 1, `=== Subsection` is level 2, etc.
- Don't skip heading levels (no jumping from `=` to `===`)

### Essential Document Attributes

```asciidoc
= My Guide
Jane Doe
:toc:                    # Table of contents
:toclevels: 3            # TOC depth
:icons: font             # Use Font Awesome icons
:source-highlighter: highlightjs  # Syntax highlighting
:sectnums:               # Number sections
:sectanchors:            # Clickable section anchors
:linkattrs:              # Parse link macro attributes
:docdate: 2026-06-03     # Override date
:revnumber: 1.0          # Document version
```

### Sections and Headings

```asciidoc
= Document Title

== Level 1 Section

Content here.

=== Level 2 Subsection

More content.

==== Level 3

Deepest typical level. Avoid going deeper than level 4.
```

**Best practice:** Keep heading text concise and descriptive. Avoid gerunds ("Managing Users" not "Managing Users in the System Dashboard").

### Text Formatting

```asciidoc
*bold text*
_italic text_
`monospace text`
*_bold italic_*
**strong (also bold, identical output in most themes)**
```

Use `*bold*` for emphasis, `_italic_` for terms and titles, `` `code` `` for commands, filenames, and inline code.

### Lists

```asciidoc
// Unordered (bullet)
* First item
* Second item
** Nested item
*** Deeper nested

// Ordered (numbered)
. First step
. Second step
.. Sub-step

// Labeled (definition)
Term 1:: Definition for term 1
Term 2:: Definition for term 2
    Continuation of term 2 definition (indented)

// Checklist (ifchecklist extension)
- [*] Completed task
- [ ] Pending task
```

**Best practice:** Keep list items parallel in structure. Don't mix list types at the same nesting level.

### Tables

```asciidoc
.Table Caption
|===
| Header 1 | Header 2 | Header 3

| Cell 1
| Cell 2
| Cell 3

| Row 2, Cell 1
| Row 2, Cell 2
s| Row 2, Cell 3 (strong)
|===
```

- Use `|===` delimiters (standard)
- Prefix cells with `|` on each line for readability
- `s|` = strong cell, `e|` = emphasized cell, `l|` = literal (monospace)
- For wide tables, use `cols` attribute: `[cols="1,2,1"]` to set relative column widths

**Best practice:** Always add a table title/caption above the table using `.Title` syntax.

### Code Blocks

```asciidoc
[source,python]
----
def hello():
    """A simple greeting."""
    print("Hello, World!")
----
```

- Always specify the language for syntax highlighting: `[source,python]`, `[source,yaml]`, etc.
- Use `----` (4 dashes) for code blocks, `____` (4 underscores) for quote blocks
- For inline code in a list or table, use backticks: `` `code` `` or `pass:[<code>]`

```asciidoc
// Callouts (line-numbered annotations)
[source,ruby]
----
require 'sinatra'    // <1>
get '/hi' do         // <2>
  "Hello World!"     // <3>
end
----
<1> Import the framework
<2> Define a route
<3> Return the response body
```

### Links and Cross-References

```asciidoc
// External links
https://example.com[Display Text]

// Link with attributes (requires :linkattrs:)
https://example.com[Display Text,window=_blank]

// Cross-reference to a section (by ID, auto-generated from title)
<<section-id>>

// Cross-reference with custom text
<<section-id,Custom Link Text>>

// Explicit section ID
[[custom-id]]
== My Section
```

**Best practice:** Use cross-references (`<<>>`) for internal links instead of URLs. They survive restructuring. Use descriptive link text instead of raw URLs.

### Includes and Modular Documents

```asciidoc
// Include another file
include::chapter-01.adoc[]

// Include specific line ranges
include::snippet.adoc[lines=1..10]

// Include with tags
include::config.adoc[tag=snippet]

// Include with level offset (promote/demote headings)
include::chapter.adoc[leveloffset=+1]
```

**Best practice:** Break long documents into chapters and include them from a master document. Use `leveloffset` to adjust heading levels when combining documents.

### Conditional Content

```asciidoc
// Show content only in HTML output
ifdef::backend-html5[]
This appears in HTML only.
endif::backend-html5[]

// Show content only in PDF
ifdef::backend-pdf[]
This appears in PDF only.
endif::backend-pdf[]

// Custom attribute-driven conditions
ifeval::["{platform}" == "linux"]
Linux-specific instructions here.
endif::[]
```

### Admonitions

```asciidoc
// Single-paragraph admonitions
NOTE: Just a note.
TIP: Pro tip here.
WARNING: Be careful!
IMPORTANT: Don't skip this.
CAUTION: Risk of data loss.

// Block admonitions
[NOTE]
====
A longer note that spans multiple paragraphs.
====

[TIP]
====
A helpful tip with more detail.
====
```

**Best practice:** Use block admonitions for multi-line content. Use inline admonitions for single-line callouts. Always use `WARNING` or `CAUTION` for things that could cause data loss or security issues.

#### GitHub admonition icons

For `.adoc` files with admonitions that readers view on GitHub, add this block to the document header. Replace any standalone `:icons: font` setting with the block. GitHub turns the caption shortcodes into emoji. Local Asciidoctor CLI builds use font icons. The settings apply to both single-paragraph and block admonitions. [Asciidoctor admonition documentation](https://docs.asciidoctor.org/asciidoc/latest/blocks/admonitions/)

```asciidoc
ifdef::env-github[]
:icons!:
:note-caption: :information_source: Note
:tip-caption: :bulb: Tip
:important-caption: :exclamation: Important
:warning-caption: :warning: Warning
:caution-caption: :fire: Caution
endif::[]
ifndef::env-github[]
:icons: font
endif::[]
```

### Images

```asciidoc
// Block image
image::screenshot.png[Alt text,800,width]

// Inline image
image:logo.png[Company Logo]

// Image with link
image::screenshot.png[Click to enlarge,link=screenshot-full.png]

// Image with caption
.My Caption
image::diagram.png[Architecture overview,800,width]
```

**Best practice:** Always include alt text. Specify width to prevent layout breaking. Use `image::` (double colon) for standalone images, `image:` (single colon) for inline.

### Example Blocks

```asciidoc
// Basic example
.Example title
====
This is an example block.
It can contain any AsciiDoc content.
====
```

### Sidebar Blocks

```asciidoc
// Sidebar
.Sideboard Title
****
Supplementary information that supports the main content.
Often used for related concepts or digressions.
****
```

### Comments (Author Notes, Not Rendered)

```asciidoc
// Single-line comment (not rendered in output)
// This is a note to the author

// Multi-line comment block
////
This entire block is a comment.
It will not appear in any output format.
////
```

## Common Patterns

### Complete examples

- [Reveal.js presentation](assets/examples/presentation.adoc) with a title slide, code sample, and speaker notes
- [Architecture decision record](assets/examples/adr.adoc) with status, decision date, alternatives, and consequences
- [GitBook-style handbook](assets/examples/gitbook-guide.adoc) with a sidebar table of contents in standalone HTML and links between sections

These examples use the [GitHub admonition icon settings](#github-admonition-icons).

When you revise a document, set `revdate` in its header to the date you complete that revision. Keep the ADR decision date separate from the document revision date. [Revision information](https://docs.asciidoctor.org/asciidoc/latest/document/revision-information/)

### Technical Guide Template

```asciidoc
= {guide-title}
{author}
:toc:
:toclevels: 3
:icons: font
:source-highlighter: highlightjs
:sectnums:
:sectanchors:

== Overview

Brief description of what this guide covers and who it's for.

== Prerequisites

* Item 1
* Item 2

== Quick Start

A minimal working example to get the reader productive quickly.

//include::sections/installation.adoc[]
//include::sections/configuration.adoc[]
//include::sections/usage.adoc[]

== Configuration

Detailed configuration instructions.

== Usage

[source,bash]
----
example-command --flag value
----

== Troubleshooting

[WARNING]
====
Known issue: Description and workaround.
====
```

### Changelog Template

```asciidoc
= Changelog
:toc:

== Version 2.0.0 (2026-06-03)

=== New Features

* Feature description

=== Bug Fixes

* Fix description

=== Breaking Changes

[WARNING]
====
Breaking change description with migration path.
====
```

## Pitfalls

### Bundler cannot find the Gemfile

Set `BUNDLE_GEMFILE` to the absolute path of the skill's Gemfile. If gems are missing, run `bundle install` with that setting.

### Heading levels are 0-indexed

`= Title` is level 0 (document title). `== Section` is level 1. This trips up people used to Markdown where `#` is level 1.

### DOCX conversion is two steps

Asciidoctor creates a DocBook 5 XML file, which Pandoc converts to DOCX. You can remove the XML file after conversion.

If Pandoc reports that `rsvg-convert` is missing for SVG images, install it through your package manager.

### Complex tables in DOCX

Complex AsciiDoc tables (merged cells, nested tables) may lose fidelity in the DOCX conversion. Keep tables simple for best results.

## Quick Reference Card

| Task | Command |
|------|---------|
| adoc → HTML | `bundle exec asciidoctor -o doc.html doc.adoc` |
| adoc → DocBook5 | `bundle exec asciidoctor -b docbook5 -o doc.xml doc.adoc` |
| adoc → DOCX | `bundle exec asciidoctor -b docbook5 -o doc.xml doc.adoc && pandoc -f docbook -t docx doc.xml -o doc.docx` |
| adoc → PDF | `bundle exec asciidoctor-pdf -o doc.pdf doc.adoc` |
| Batch adoc → HTML | `bundle exec asciidoctor ./*.adoc` |

## Agent Compatibility

Clone this repository and symlink the checkout into your agent's skill directory.
See the [installation guide](Readme.adoc#_installation) for commands and agent directories.

The MCP config format differs by agent — check your agent's docs for MCP server configuration.

## References

- [Asciidoctor Ruby documentation](https://docs.asciidoctor.org/asciidoctor/latest/)
- [Asciidoctor PDF documentation](https://docs.asciidoctor.org/pdf-converter/latest/)
- Asciidoctor User Manual: https://docs.asciidoctor.org/asciidoc/latest
- Pandoc Manual: https://pandoc.org/MANUAL.html
- AsciiDoc Quick Reference: https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/

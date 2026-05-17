# Book Documentation Generator

An AI-powered CLI tool that ingests a book and automatically generates comprehensive documentation — summaries, chapter breakdowns, character profiles, thematic analysis, glossaries, and more.

## Overview

Give it a book file; get back a structured documentation package. The tool uses Claude to read and reason about book content in chunks, then synthesizes the results into a cohesive set of reference documents.

**Supported input formats:** PDF, EPUB, plain text (`.txt`), Markdown

**Output formats:** Markdown (default), HTML, JSON (structured data)

## Features

- **Book summary** — concise overview of the full work
- **Chapter breakdowns** — per-chapter summaries with key events and takeaways
- **Character / entity profiles** — profiles for people, organizations, or concepts that recur throughout the book
- **Thematic analysis** — major themes, motifs, and the author's central arguments
- **Glossary** — definitions of domain-specific or unusual terms as used in the book
- **Chronology** — timeline of events (fiction) or progression of ideas (non-fiction)
- **Key quotes** — notable passages with context and significance
- **Study guide** — discussion questions and reading prompts for each chapter

## Installation

Requires Python 3.11+ and an Anthropic API key.

```bash
git clone https://github.com/your-org/docs_generator.git
cd docs_generator
pip install -e ".[dev]"
export ANTHROPIC_API_KEY=your_key_here
```

## Usage

```bash
# Generate full documentation package
bookdoc generate path/to/book.pdf

# Choose specific output sections
bookdoc generate book.epub --sections summary,chapters,glossary

# Set output directory and format
bookdoc generate book.txt --output ./docs --format html

# Stream progress to stdout as sections complete
bookdoc generate book.pdf --stream
```

### Output structure

```
docs/
├── summary.md
├── chapters/
│   ├── 01_chapter_one.md
│   ├── 02_chapter_two.md
│   └── ...
├── characters.md
├── themes.md
├── glossary.md
├── timeline.md
├── key_quotes.md
└── study_guide.md
```

## How it works

1. **Parse** — extract and clean text from the source file, preserving chapter structure where available
2. **Chunk** — split content into overlapping segments that fit within the model's context window
3. **Analyze** — send chunks to Claude with section-specific prompts; collect structured responses
4. **Synthesize** — merge per-chunk results into coherent, deduplicated documents
5. **Render** — write final output in the requested format(s)

The tool uses [prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) to minimize token costs when the same book content is referenced across multiple analysis passes.

## Configuration

Create a `bookdoc.toml` in your project root (or pass `--config path/to/config.toml`):

```toml
[model]
id = "claude-opus-4-7"
max_tokens = 8192

[processing]
chunk_size = 50000       # characters per chunk
chunk_overlap = 2000     # overlap between adjacent chunks
concurrency = 4          # parallel API requests

[output]
format = "markdown"
directory = "./docs"
sections = ["summary", "chapters", "characters", "themes", "glossary", "timeline", "quotes", "study_guide"]
```

## Development

```bash
pip install -e ".[dev]"
pytest
ruff check .
```

## License

MIT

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

The pipeline is split into two phases: **extraction** (parallelizable, cheap, prompt-cached) and **synthesis** (once per entity, with full context). Separating them ensures synthesis always sees the complete picture before writing anything.

### Phase 1 — Extract

1. **Parse** — extract and clean text from the source file, preserving chapter structure where available
2. **Chunk** — split content into overlapping segments (overlap at chapter boundaries to avoid losing context) tagged with `(book, chapter, chunk_id)`
3. **Extract** — for each chunk, LLM extracts `(entity_canonical, section, passage, source)` tuples using a fixed section schema; chunk content is prompt-cached so cost scales with entities, not re-reads
4. **Resolve** — merge entity aliases across chunks ("Einstein" / "Prof. Einstein" → same entity) using fuzzy match against the existing entity registry; flag unresolved ambiguities
5. **Store** — write raw mentions and `(entity_A, relation, entity_B)` relationship tuples to the database

### Phase 2 — Synthesize

6. **Collect** — for each entity, pull all raw mentions from the database
7. **Organize** — LLM groups mentions into sections defined by the schema (`Overview`, `Key attributes`, `Timeline`, `Relationships`, `Source quotes`)
8. **Synthesize** — LLM merges new context with any existing knowledge for that entity already in the database; contradictions between sources are flagged rather than silently overwritten
9. **Render** — write `entities/<name>.md` with cross-links to related entities; feed into Docusaurus build

```
book file
  ↓ parse + clean
chunks (overlapping, tagged with chapter)
  ↓ parallel extraction  ← prompt cache on chunk content
raw mentions table: (entity_canonical, section, passage, source)
  ↓ entity resolution (alias merging)
entity registry in DB
  ↓ per-entity synthesis (full context, existing DB knowledge as system prompt)
entity.md files
  ↓ Docusaurus build
```

The tool uses [prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) to minimize token costs: chunk content is cached once during Phase 1 regardless of how many entities it contains.

### Database schema

Three core tables support the pipeline:

- **entities** — canonical entity registry with category, description, and synthesized markdown
- **raw_mentions** — one row per `(entity, chunk)` pair; stores the passage and section bucket; never overwritten, only appended
- **relationships** — directed `(entity_a, relation, entity_b)` tuples extracted alongside mentions

### Design principles

- **Extract first, synthesize once** — finishing extraction for the whole book before synthesizing any entity prevents redundant LLM calls and produces more coherent output
- **Source provenance** — every passage carries `(book, chapter, chunk_id)` so citations are possible and individual books can be re-processed without corrupting knowledge from other sources
- **Conflict detection** — synthesis prompts explicitly ask the LLM to surface contradictions between the new book and existing DB knowledge; disagreement is a data point, not an error to hide
- **Fixed section schema** — deciding section names upfront (`Overview`, `Key attributes`, etc.) before extraction means synthesis is a structured merge, not open-ended generation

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

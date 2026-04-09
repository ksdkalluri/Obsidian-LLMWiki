# LLMwiki

A personal knowledge base maintained by an LLM, browsed in [Obsidian](https://obsidian.md).

Based on Andrej Karpathy's [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): instead of RAG (re-deriving answers on every query), the LLM **compiles** knowledge into a persistent, interlinked Markdown wiki that gets richer with every source you add.

You curate sources. The LLM handles the bookkeeping — summaries, cross-references, contradiction detection, and synthesis.

## How It Works

### Three-Layer Architecture

```
raw/                    ← YOUR sources (immutable — the LLM never modifies these)
│   papers/             ← PDFs, arXiv clips
│   articles/           ← web clips, blog posts
│   assets/             ← images, diagrams
│
wiki/                   ← LLM-owned pages (the LLM writes and maintains all of this)
│   index.md            ← master catalog of every wiki page
│   log.md              ← chronological record of all operations
│   concepts/           ← topic pages (e.g., FHIR.md, MapReduce.md)
│   entities/           ← people, orgs, tools (e.g., Databricks.md)
│   sources/            ← one summary per ingested source
│   synthesis/          ← filed answers, comparisons, analyses
│
CLAUDE.md               ← the schema — tells the LLM how to operate
```

**Raw sources** are your input. Drop articles, papers, notes, transcripts — anything you want compiled into the wiki.

**Wiki pages** are the LLM's output. Every page has structured frontmatter, cross-references via `[[WikiLinks]]`, and sections for open questions. You browse these in Obsidian and get a rich graph view for free.

**The schema** (`CLAUDE.md`) defines page conventions, domain context, and the three core operations below.

### Three Core Operations

#### 1. Ingest

Add a source to `raw/`, then tell the LLM to ingest it:

```
"Ingest raw/articles/attention-is-all-you-need.md"
```

The LLM will:
- Read the source and present key takeaways
- Create a summary page in `wiki/sources/`
- Create or update relevant concept and entity pages
- Update `wiki/index.md` and `wiki/log.md`

A single source typically touches 5-15 wiki pages. This is where knowledge compounds — each new source enriches existing pages and creates new connections.

#### 2. Query

Ask a question:

```
"Query: What are the tradeoffs between vector search and BM25 for document retrieval?"
```

The LLM will:
- Look up relevant pages via `wiki/index.md`
- Synthesize an answer with `[[wiki page]]` citations
- Offer to file the answer as a new page in `wiki/synthesis/`

Filed answers become first-class wiki pages — your explorations compound just like ingested sources.

#### 3. Lint

Periodically check wiki health:

```
"Lint the wiki"
```

The LLM checks for:
- Orphan pages not listed in `index.md`
- Broken `[[WikiLinks]]` to non-existent pages
- Concepts mentioned repeatedly but lacking their own page
- Stale pages with low source counts
- Missing `## See Also` or `## Open Questions` sections

Run a lint pass after every ~20 ingests. This is when the cross-reference graph starts being genuinely useful.

## Getting Started

### Prerequisites

- [Obsidian](https://obsidian.md) (free)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) or any LLM agent that can read/write files
- Optionally: [Obsidian Web Clipper](https://obsidian.md/clipper) for capturing articles

### Setup

1. **Fork or clone this repo:**

   ```bash
   git clone https://github.com/YOUR_USER/llmwiki.git ~/wiki
   ```

2. **Open as an Obsidian vault:**

   Open Obsidian → "Open folder as vault" → select the cloned directory.

3. **Customize `CLAUDE.md`:**

   Edit the schema to match your domains, tone preferences, and any conventions you want. The included `CLAUDE.md` is a working example — adapt the `## Domains` and `## Tone` sections to your expertise.

4. **Start your LLM agent in the vault root:**

   ```bash
   cd ~/wiki && claude
   ```

5. **Seed the wiki:**

   Drop 3-5 articles or papers into `raw/articles/` or `raw/papers/`, then:

   ```
   "Ingest raw/articles/my-first-article.md"
   ```

   Repeat for each source. After 10+ sources, the wiki starts developing meaningful cross-references.

### Source Ingestion Tips

| Source type | Where to put it | How to capture |
|---|---|---|
| Web articles | `raw/articles/` | Obsidian Web Clipper, or copy-paste |
| Research papers | `raw/papers/` | Download PDF, or clip the abstract page |
| Meeting notes | `raw/` | Dump transcript or your notes |
| Your own docs | `raw/` | Architecture docs, runbooks, design decisions |
| Book chapters | `raw/` | Summarize or transcribe key sections |

### Browsing the Wiki

Open Obsidian's **Graph View** (Ctrl/Cmd+G) to see your knowledge network. As you ingest more sources, the graph grows denser and reveals connections across domains.

Use **Quick Switcher** (Ctrl/Cmd+O) to jump to any wiki page by name.

**Search** (Ctrl/Cmd+Shift+F) works across all wiki pages for full-text lookup.

## Page Format

Every wiki page follows this structure:

```markdown
---
title: Page Title
tags: [domain, topic]
source_count: 3
last_updated: 2025-04-09
confidence: high | medium | speculative
---

# Page Title

Main content with [[WikiLinks]] to related pages.

## See Also

- [[Related Concept]]
- [[Related Entity]]

## Open Questions

- What remains unclear or under-explored
```

The `confidence` field tracks how well-supported a page is:
- **high** — multiple corroborating sources
- **medium** — single source or partial coverage
- **speculative** — inferred or synthesized without direct source support

## Scaling

| Wiki size | Workflow |
|---|---|
| 0-20 pages | Manual ingest, browse in Obsidian |
| 20-100 pages | Run lint passes every ~20 ingests, use index.md for navigation |
| 100+ pages | Consider adding local search ([qmd](https://github.com/tobi/qmd) or similar) for faster lookup |

## What Gets Tracked in Git

This repo tracks the **template and instructions** — everything someone needs to fork and start their own wiki:

- `CLAUDE.md` — the LLM schema
- `README.md` — this file
- `.obsidian/` config (minus workspace files)
- Directory structure (via `.gitkeep` files)

Personal content (`raw/*`, `wiki/*` pages) is gitignored by default. If you want to version your own wiki content, remove the relevant lines from `.gitignore`.

## Acknowledgments

Pattern by [Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (April 2026). This repo is one instantiation — adapt freely.

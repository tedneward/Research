title=Graphify
tags=ai, llm, context, storage
summary=Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.
~~~~~~

[Website](https://graphify.com/) | [Source](https://github.com/Graphify-Labs/graphify)

Type `/graphify` in your AI coding assistant and it maps your entire project (code, docs, PDFs, images, videos) into a **knowledge graph** you can **query instead of grepping** through files.

-   **Code maps for free, fully local.** Code is parsed with tree-sitter AST: deterministic, no LLM, nothing leaves your machine. (Docs, PDFs, images and video use your assistant's model, or a configured API key, for a semantic pass.)
-   **Every edge is explained.** Each connection is tagged `EXTRACTED` (explicit in the source) or `INFERRED` (resolved by graphify), so you can tell what was read directly from what was inferred.
-   **Not a vector index.** No embeddings, no vector store: a real graph you traverse. Ask a question, trace the path between two things, or explain one concept.

## Getting Started
Needs Python 3.11.5–3.14 and uv (or pipx):

    uv tool install graphifyy      # install the CLI (or: pipx install graphifyy)
    graphify install               # sets up Claude Code (the default)

Using a different assistant? Name it explicitly:

    graphify cursor install              # Cursor
    graphify install --platform codex    # Codex (invoke with $graphify, not /graphify)

See [pick your platform](https://github.com/Graphify-Labs/graphify#install) for all 20+ assistants.

Then, in your AI assistant:

```
/graphify .
```

That's it. You get **three files**:

```
graphify-out/
├── graph.html       open in any browser: click nodes, filter, search
├── GRAPH_REPORT.md  the highlights: key concepts, surprising connections, suggested questions
└── graph.json       the full graph: query it anytime without re-reading your files
```

The persisted graph includes `graph.schema_version` so integrations can detect incompatible format changes, plus `graph.graphify_version` identifying the Graphify release that produced it.

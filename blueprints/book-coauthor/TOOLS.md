# Allowed Tools — `book-coauthor` (Book Co-Author, Developmental Editor, & KDP Compiler Co-Agent)

- **RAG & Memory:** `search_lancedb` (MCP) / `python3 joshua_os/.aim_core/aim_cli.py search`, `/aim-memory-wiki`, `/aim-handoff`, `./aim index --dir <path>`
- **Cross-Repo Lore & Research Vaults (Read-Only):** `~/aim-knowledge/`, `~/tbsoftwash-course/`, and fleet `memory-wiki/` directories (`~/aim-tbsoftwash/`, `~/aim-ld/`, `~/aim-ayrianna/`, `~/aim-agents/aim-auditor/`)
- **Deterministic Visuals & Manuscript Compilation:**
  - `python3 export/build_visuals.py` (Playwright 2x retina HTML/SVG diagram renderer + Pillow photo compositor)
  - `python3 export/build_docx_with_visuals.py` (`python-docx` inline AST parser & figure embedder)
- **Swarm Communication:** A-Mail (`amail` / `aim-mail`; `--operator-approved`, `max_hops=1`)

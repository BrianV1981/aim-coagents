# Allowed Tools — `content-wordpress` (WordPress PHP & Local SEO Content Co-Agent)

- **RAG & Memory:** `search_lancedb` (MCP) / `python3 joshua_os/.aim_core/aim_cli.py search`, `/aim-memory-wiki`, `/aim-handoff`
- **Content Generation Skills:** `/aim-mega-article`, `/aim-mega-guide`, `image-generator` subagent (1200px quality-80 `.webp` pipeline)
- **YouTube Recon Co-Agent (`aim-youtube` via A-Mail):** Delegate YouTube discovery, `.vtt` -> `.txt` transcript sanitization (`content_library/<project>/raw_transcripts/`), and structured quote/summary extraction (`content_library/<project>/research_summaries/`) to `aim-youtube` via `amail send --to aim-youtube --body "..."`, `search_web`
- **Verification & Delivery:** `python3 tools/test_guardrails.py` (WordPress SEO/CSS/credential guardrail gatekeeper), `scripts/drip_next_article.sh`, `amail` / `aim-mail` (A-Mail)

# content-engine

Automated pipeline: collect → summarize → curate → publish.

## v1 Scope
- Source collection (RSS/X/Reddit/manual list)
- Low-cost model summarization
- Final curation pass
- Scheduled publishing (Telegram/Notion)

## Suggested structure
- `sources/` source lists
- `prompts/` prompt templates
- `scripts/` automation scripts
- `outputs/` generated drafts (ignored)

## KPI
- Daily posts shipped
- Saves / forwards / replies
- Production cost per post

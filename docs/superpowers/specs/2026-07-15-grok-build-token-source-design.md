# Grok Build Token Data Source

**Date:** 2026-07-15  
**Branch:** `feature/local-grok-build-tokens`  
**Status:** Approved for implementation

## Goal

Add an independent **Grok Build** data source to Token Pet so users can view local Grok Build token usage alongside existing Local (Codex/Claude) and cc-switch sources.

## Non-goals

- Merging Grok tokens into the Local Codex/Claude source
- Official billing accuracy (Grok local files do not expose input/output/cache splits)
- Cost estimation for Grok
- Reading Grok usage from cc-switch DB

## UX

- New tray / native context / HTML menu item: **Grok Build**
- String id: `grok`
- Selection markers match Local / cc-switch (`[x]` / checked)
- Default source remains Local

## Data source

| Item | Value |
|------|--------|
| Home | `%USERPROFILE%\.grok` or `$HOME/.grok`, override `GROK_HOME` |
| Files | `sessions/**/updates.jsonl` |
| Model fallback | sibling `summary.json` → `current_model_id` |

### Counting rule (per inference stream)

For each `updates.jsonl`:

1. Parse lines with `params._meta.totalTokens`.
2. Group by inference stream: `promptId|streamStartMs` (fallback `turnStartMs`, then `prompt:{promptId}`).
3. For each stream emit one `UsageRecord`:
   - `ts`: first observation timestamp in the stream
   - `input_tokens`: `min(totalTokens)` in the stream
   - `output_tokens`: `max(totalTokens) - min(totalTokens)`
   - so **stream total = max(totalTokens)** (matches agent multi-call billing better than prompt-level growth)
   - `model`: content `modelId`, else summary `current_model_id`, else `"grok-build"`

Missing home/sessions: return zero stats (empty records), do not crash.

## Architecture

1. Extend `DataSource` with `GrokBuild` (`"grok"`).
2. Pure helpers (unit-tested): `grok_usage_records_from_jsonl_lines`.
3. Collect snapshot from disk → cache with 30s TTL (`GrokUsageCache`, separate from Local).
4. Wire `get_stats` / `get_models` / menu handlers / tray titles.
5. Document in README (`GROK_HOME`).

## Testing

- Unit: multiple streams under one prompt → sum of maxes
- Unit: missing streamStartMs falls back to one record per prompt
- Existing cache/edge tests still pass

## Risks

- `totalTokens` is runtime context size per stream, not vendor billable usage; numbers are approximate.
- Large session trees: mitigate with short-circuit line filter (`totalTokens`) and TTL cache.

# Gotchas: Yandex search API (johnvc/Scrape-Yandex)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing, on the free plan: a setup fee of about $0.08 per run, charged only once the first page is delivered, plus about $0.05 per page of results. One page fee covers every result type you turned on for that page, so ads or a knowledge graph do not add to the bill. Paid plans pay less (Bronze about $0.07 setup and $0.035 per page). A run that returns nothing is not charged. Confirm the live price with `apify actors info "johnvc/Scrape-Yandex" --json --user-agent apify-awesome-skills/apify-yandex-search-api 2>/dev/null` (look at `pricingInfo`), or on the Store card.

Estimate before running: cost is about $0.08 + (`max_pages` times the per-page price). One page returns all requested result types together; the include flags do not change the price.

- Default 2-page run: about $0.28.
- 10-page deep read: about $1.08.
- 50 queries at 2 pages each: about $14; batch with care.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Empty dataset | Query has no results on that domain or region | Broaden the query; check it manually on the chosen `yandex_domain`. |
| Results in the wrong language | `lr` set without `lang` and domain | Set `yandex_domain`, `lang`, and `lr` together. |
| Fewer pages than `max_pages` | Yandex ran out of results | Expected; check `pagination_limit_reached` in run metadata. |
| Error rows with `error_type` | Transient fetch failure on one page | Re-run; other pages still return. |

## Actor-specific notes

- `text` is the only required input; organic results are on by default.
- Output shape: one dataset item per page per result type, tagged `item_type` (`organic`, `ads`, `knowledge_graph`, `inline_images`, `inline_videos`). The actual results are nested arrays on the item (`organic_results`, `ads_results`, and so on): flatten client-side for CSV or row-level work.
- Organic rows always carry `position`, `title`, `link`, `displayed_link`, `snippet`; `date`, `rich_snippet`, and `sitelinks` appear only when Yandex shows them.
- `lr` region IDs: 213 Moscow, 2 Saint Petersburg, 65 Novosibirsk; any of 123,000 plus location IDs work.
- `sort_mode` "date" plus `period` gives a fresh-results read; default is relevance.
- One skill per vertical: the dedicated Images and Videos verticals (`include_image_search`, `include_video_search`) are covered by the Yandex image search API skill and priced the same way.
- Rank tracking over time uses this same Actor; the companion Yandex rank tracker skill has the workflow.

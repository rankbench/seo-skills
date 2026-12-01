---
name: search-console-quick-wins
description: Find the searches a site almost ranks for (positions 8 to 20) from a Google Search Console export, and group them by the page that should answer them. Use when someone has Search Console data and wants the fastest gains, or asks which pages to improve first.
---

# Search Console quick wins

A page at position 60 needs months. A page at position 12 often needs one good
edit. This skill finds those searches and groups them by page.

## What you need

- A Search Console Performance export for the last 3 months: `Queries.csv`,
  and `Pages.csv` if they have it. In Search Console: Performance, set the
  date range, then Export.
- The brand name, so branded searches can be left out.

If the person has no export, tell them how to get one and stop.

## Steps

1. Read `Queries.csv`. Check it has query, clicks, impressions and position
   columns. If one is missing, say which and stop.
2. Keep queries with an average position between 8 and 20 and at least 50
   impressions. If fewer than 5 remain, lower the threshold to 20
   impressions and say you did.
3. Drop any query containing the brand name.
4. Sort by impressions, highest first.
5. For each query write in a few words what the searcher wants: a how-to, a
   tool, a definition, a comparison or a product.
6. Group queries that one page should answer. Use `Pages.csv` or the
   person's knowledge to name the page; if no page fits, mark the group
   "needs a new page".

## What to hand back

A table per group:

| Query | Impressions | Position | What they want |

Above each table: the page it belongs to, and one line on what that page is
missing. End with the three groups worth doing first, by impressions.

## Rules

- Use only the numbers in the files. Never estimate traffic.
- Do not drop a query because it looks unimportant; only the thresholds
  above remove queries.
- Keep query text exactly as Search Console wrote it.

## Next

Run `match-search-intent` on the top group's page, then `rewrite-titles`.

## If Rankbench is connected

`seo_opportunities` returns these near-page-one searches already grouped,
with estimated click gains, and `seo_search_rows` gives the raw rows. Use them
instead of the export, and say which numbers are estimates.

---
Free from Rankbench: https://rankbench.io/skills. Use it, change it, share it.

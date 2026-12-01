---
name: find-dead-links
description: Check every page in a site's sitemap loads, and find links on the site that lead to pages that don't. Use after a redesign or migration, when Search Console reports errors, or when someone asks for a quick technical SEO check. Needs a tool that can open web pages.
---

# Find dead links

A sitemap full of pages that don't load asks Google to crawl errors, and links
to dead pages waste the visits and authority they carry. This check is
read-only: it changes nothing.

## What you need

- The site's address.
- A tool that can open web pages: Claude Code, Codex, an AI app with web
  access, or a crawler such as Screaming Frog. Without one, say so and ask
  the person to run a crawler and paste its export instead.

## Steps

1. Open `https://<site>/sitemap.xml`. If it is a sitemap index, open each
   sitemap it lists. If there is none, check `/robots.txt` for a `Sitemap:`
   line; if still none, say so and crawl from the homepage instead.
2. Request every address. Record the status code and, for redirects, where it
   ends up. Go gently: one request at a time, a short pause between them.
3. For each page that loaded, collect links to the same domain.
4. Request each linked address once (keep a list of ones already checked).
5. Stop at 500 addresses and say you stopped.

## What to hand back

Two tables:

1. **In the sitemap but not loading**: address, status, where it redirects.
2. **Links to dead pages**: the page the link is on, the link text, the
   address it points to, its status.

Then a short list of fixes: remove from the sitemap, redirect to the closest
live page, or update the link.

## Rules

- Do not change anything on the site.
- A redirect is not an error, but a sitemap should list the final address.
- Respect `robots.txt` and stop if the site starts returning 429 or 503.

## If Rankbench is connected

The Rankbench audit runs this crawl for you. `seo_list_fixes` returns broken
pages and links already found, and `seo_site_map` the pages it read.

---
Free from Rankbench: https://rankbench.io/skills. Use it, change it, share it.

---
name: ai-visibility-check
description: Check whether AI assistants recommend a business when customers ask for what it sells, who they recommend instead, and whether AI crawlers can read the site. Use when someone asks if ChatGPT, Claude, Gemini or Perplexity mention them, or about AI search, GEO or AEO.
---

# AI visibility check

More people ask an AI assistant before they search. This skill asks the
questions a customer would ask, records who gets recommended, and checks that
the site does not block AI crawlers.

## What you need

- The site's address and what it sells, to whom, and where (if local).
- Ideally, a way to put questions to assistants: the person's own AI apps, or
  you, if you are one. Say which assistant answered each question.

## Steps

1. Write 6 questions a customer would ask an AI assistant when looking for
   what this business offers. Do not mention the brand. Mix "best X for Y",
   "alternatives to <a well-known competitor>", "how do I choose X", and a
   location question if it is a local business. Keep each under 18 words.
2. Show the questions to the person and let them change any. Save the final
   six: asking the same six every time is what makes weeks comparable.
3. Ask each question in a fresh conversation, without browsing if possible,
   and ask for a list of specific recommendations, best first. If you are the
   assistant being measured, answer honestly from what you know and say so.
4. For each answer, record whether the business was named and at what place,
   and who was named instead.
5. If you can open web pages, check:
   - `/robots.txt` does not block GPTBot, ClaudeBot, PerplexityBot or
     Google-Extended,
   - the homepage text is in the HTML (not only loaded by JavaScript),
   - whether `/llms.txt` exists,
   - the business name, what it does and where are stated plainly on the
     homepage.

## What to hand back

1. A table: question, assistant, named (place) or not, named instead.
2. The count: named in X of Y answers.
3. The three businesses named most often instead.
4. Crawler checks: pass or fix, with the fix.
5. One thing to do next, such as a page that answers the question where the
   business was never named.

## Rules

- Never claim an assistant said something it did not. Record answers as
  given.
- Answers vary run to run. Say that one check is a snapshot; the trend over
  several weeks is what counts.
- Do not edit `robots.txt` or anything else on the site.

## If Rankbench is connected

Rankbench asks your questions every week and keeps the history on SEO › AI
visibility, free on every plan. Its free AI visibility checker at
https://rankbench.io/tools/ai-visibility-checker runs it once with no account.

---
Free from Rankbench: https://rankbench.io/skills. Use it, change it, share it.

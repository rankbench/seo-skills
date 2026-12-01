# Free SEO skills for Claude and Codex

Eight SEO skills your AI can run, from [Rankbench](https://rankbench.io/skills).
They work in Claude Code, Codex, the Claude app and ChatGPT. Free, no sign-up,
yours to change.

They are the same steps we run on our own site: find the searches you almost
rank for, fix the pages and titles that should win them, link to them, clear
dead links, and check every week what moved. The last one checks whether AI
assistants recommend you.

## The skills, in the order to run them

| # | Skill | What it does | Needs |
|---|---|---|---|
| 01 | [seo-start-here](skills/seo-start-here/SKILL.md) | Three questions about your site, then the order to run the rest in | Your site's address |
| 02 | [search-console-quick-wins](skills/search-console-quick-wins/SKILL.md) | Finds the searches you almost rank for, positions 8 to 20, grouped by page | A Search Console export |
| 03 | [match-search-intent](skills/match-search-intent/SKILL.md) | Checks a page gives searchers what they came for, and outlines the rewrite | The page and its searches |
| 04 | [rewrite-titles](skills/rewrite-titles/SKILL.md) | Three titles under 60 characters per page, built from what people search | Each page's title and top searches |
| 05 | [internal-links](skills/internal-links/SKILL.md) | Five pages that should link to the one you want found, with the sentence to add | Your list of pages |
| 06 | [find-dead-links](skills/find-dead-links/SKILL.md) | Opens every page in your sitemap and every link between them. Changes nothing | An AI that can open web pages |
| 07 | [weekly-seo-check](skills/weekly-seo-check/SKILL.md) | This week against last week, and the one thing to do now | Two weekly Search Console exports |
| 08 | [ai-visibility-check](skills/ai-visibility-check/SKILL.md) | Asks what your customers would ask, records who gets recommended, checks AI crawlers | What you sell, and to whom |

Start with the first. It asks three questions and tells you which of the
others your site needs now.

## Install

### Claude Code, as a plugin

```
/plugin marketplace add rankbench/seo-skills
/plugin install seo-skills@rankbench
```

### Claude Code or Codex, with git

```bash
git clone --depth 1 https://github.com/rankbench/seo-skills.git
mkdir -p ~/.claude/skills && cp -R seo-skills/skills/* ~/.claude/skills/
```

For Codex, copy them to `~/.codex/skills/` instead.

### Claude Code or Codex, without git

```bash
curl -fsSL https://rankbench.io/skills/install.sh | sh
```

Add `-s -- codex` after `sh` for Codex. Read the script first at
[rankbench.io/skills/install.sh](https://rankbench.io/skills/install.sh): it
downloads one `SKILL.md` per skill into your skills folder and nothing else.

### Claude app

Download a skill's ZIP from its page on [rankbench.io/skills](https://rankbench.io/skills),
then in Claude open Settings › Capabilities › Skills and upload it.

### ChatGPT

Copy a skill and paste it into a ChatGPT project's instructions.

## Do I need Rankbench?

No. Each skill works with your Google Search Console exports and your own AI
app. If you have connected Rankbench to your AI, each skill says which of its
tools to use so you can skip the exports.

## Change them, share them

They are plain text under the MIT license. Edit them for your site, your
clients or your team. Issues and pull requests are welcome.

The skills are also published at [rankbench.io/skills](https://rankbench.io/skills),
which is where new ones appear first.

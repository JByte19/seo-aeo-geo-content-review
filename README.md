# SEO / AEO / GEO Content Review — a Claude Code skill

A Claude Code [skill](https://code.claude.com/docs/en/skills) that audits blog
posts, articles, guides, comparison pages, and listicles for **SEO**, **AEO**
(answer-engine optimization), **GEO** (generative-engine optimization),
**E-E-A-T**, helpfulness, originality, and **citability by LLMs and AI
Overviews**.

It reviews content the way a senior content strategist would: it verifies the
facts first (anti-hallucination pass), judges how well the piece serves the
searcher's real intent, grades it against the systems that actually rank and
cite content, scores it honestly, and hands back a prioritized fix plan.

**Output:** a scorecard, a fact-check, lens-by-lens findings, honest ratings, a
humans-first vs. search-engine-first verdict, and a sequenced action plan — an
audit, not a rewrite (it only rewrites if you ask).

## What it covers

- **Fact verification** — every load-bearing claim checked against primary
  sources before grading; provenance tagged (Google-confirmed / study /
  heuristic / unverifiable).
- **Search-intent fit** — paragraph-by-paragraph intent map and query fan-out
  coverage.
- **AEO / GEO** — extractability, authority/citability, schema, machine-readable
  files, and AI-bot access.
- **Google quality** — ranking systems (stated accurately), E-E-A-T, the
  people-first self-assessment, YMYL, and the scaled-content-abuse policy.
- **Reviews system** — the product-review best-practices checklist for buying
  guides.
- **Style & craft** — against your style guide, or a sensible default.
- **Ratings & fix plan** — an honest "ceiling map" of what can realistically
  reach a top score, what can't, and what shouldn't.

## Install (recommended: as a plugin)

In Claude Code:

```
/plugin marketplace add JByte19/seo-aeo-geo-content-review
/plugin install seo-aeo-geo-content-review@jbyte-skills
```

Then start a new session. The skill activates automatically when you ask to
review/audit/grade content, or invoke it explicitly:

```
/seo-aeo-geo-content-review
```

## Install (manual)

Copy the skill into your personal skills directory:

```bash
git clone https://github.com/JByte19/seo-aeo-geo-content-review.git
cp -R seo-aeo-geo-content-review/skills/seo-aeo-geo-content-review \
   ~/.claude/skills/
```

Restart Claude Code and the skill will be available.

## Usage

Share a draft or a URL and ask for a review — for example:

- "Review this blog post for SEO and AEO."
- "Is this people-first? Will it get cited by AI Overviews?"
- "Rate this article and give me a fix plan."

For a narrow question ("how opinionated is it?", "is anything highly citable?")
it answers just that and skips the full report.

## Repository layout

```
.claude-plugin/
  plugin.json          # plugin manifest
  marketplace.json     # single-plugin marketplace manifest
skills/
  seo-aeo-geo-content-review/
    SKILL.md           # the skill (instructions + workflow)
    references/        # detailed rubrics, read on demand per phase
README.md
LICENSE
```

## License

[MIT](LICENSE)

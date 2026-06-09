# AEO / GEO — AI-search optimization review

How to judge whether content is discoverable, extractable, and **citable** by AI
systems (Google AI Overviews and AI Mode, ChatGPT, Perplexity, Claude, Gemini,
Copilot), and whether anything on the page is genuinely *highly* citable.

## Contents
- The core distinction (ranked vs cited)
- Google vs other engines (so you don't perpetuate myths)
- The three pillars: Structure, Authority, Presence
- The authority levers (with provenance)
- Extractability checklist
- Schema for AI
- Machine-readable files and AI-bot access
- Query fan-out
- Citability assessment (is anything *highly* citable?)
- The on-page publishing checklist

---

## Core distinction

Traditional SEO gets you **ranked**. AEO/GEO gets you **cited**. A well-structured
page can be cited by an AI engine even when it ranks on page 2–3, because these
systems select source passages on quality, structure, and relevance, not only on
rank. So extractability and authority matter as much as ranking signals.

## Google vs other engines — state this accurately

Do not tell users to "write for AI." Google's own position:

- **No special markup or files are required** for AI Overviews or AI Mode.
- **Don't chunk content into AI-bait fragments** — Google says write for people
  with normal headings and paragraphs.
- **Don't write separate "for AI" content** — that risks the scaled-content-abuse
  spam policy.
- AI Overviews run on **core Search ranking**; there is **no AI-specific Search
  Console reporting**.

Other engines (ChatGPT, Perplexity, Claude, Copilot) **do** reward extractable
structure, parse `llms.txt` and structured pricing files, and cite third-party
sources (Reddit, Wikipedia, review sites) heavily. So the structural patterns
below help non-Google engines materially and don't hurt Google, because they're
just good organization. Default rule to give authors: **write for people,
organize for clarity** — that satisfies both camps.

## The three pillars

1. **Structure** — make passages extractable (each key claim stands alone).
2. **Authority** — make the page citable (sources, data, named expertise, freshness).
3. **Presence** — be where AI looks (third-party mentions: Wikipedia, Reddit,
   review platforms like G2/Capterra, YouTube, industry roundups). Note: presence
   is usually off-page and can't be judged from the draft — say so, and recommend
   it as a program rather than a page edit.

## Authority levers (provenance-tagged)

A GEO study (KDD 2024, evaluated largely on Perplexity) ranked optimization
methods by visibility lift. Treat these as **study data**, not Google-confirmed
law, and don't over-precise them:

- Cite sources ≈ +40% · Add statistics ≈ +37% · Add quotations ≈ +30%
- Authoritative tone ≈ +25% · Improve clarity ≈ +20% · Domain terms ≈ +18%
- Unique vocabulary ≈ +15% · Fluency ≈ +15–30%
- **Keyword stuffing ≈ −10%** — it actively *hurts* AI visibility.

Practical read: **statistics + fluency** is the strongest pairing; low-authority
sites benefit most from citations. Use these to explain *why* a fix helps, not as
guaranteed multipliers.

## Extractability checklist (Structure)

For each priority section, check:

- [ ] Direct answer leads the section (not buried after preamble).
- [ ] Key answer passages are self-contained and ~40–60 words (snippet-sized).
- [ ] H2/H3 headings match how people phrase the query.
- [ ] Comparison content is a **table**, not prose (tables get cited most).
- [ ] Process content is a numbered list, not a paragraph.
- [ ] Definition block exists for "what is X" intent.
- [ ] FAQ block uses natural-language questions (pulled from real "people also
      ask"/AlsoAsked/AnswerThePublic queries).
- [ ] One clear idea per paragraph.

## Schema for AI

Recommend matching schema to content type, and stress it must reflect **visible**
content (mismatched markup violates policy):

| Content | Schema |
|---|---|
| Article / blog | `Article`, `BlogPosting` |
| Author | `Person` (with `sameAs` to LinkedIn etc. — turns a name into an entity) |
| FAQ | `FAQPage` |
| How-to | `HowTo` |
| Product | `Product` |
| Comparison / ranked list | `ItemList` |
| Reviews | `Review`, `AggregateRating` |
| Org | `Organization` |

Google's note: structured data is **not required** for generative AI search but
is recommended for overall SEO. Non-Google engines reward it more.

## Machine-readable files and AI-bot access (usually off-page — note as such)

- `llms.txt` — short context file for AI systems (what the product is, key links).
- `/pricing.md` or `/pricing.txt` — structured, parseable pricing for AI agents
  that compare products before a human visits. Opaque/JS-only pricing gets
  filtered out of AI-mediated buying journeys.
- **robots.txt AI-bot access** — blocking a bot means that engine cannot cite you:
  GPTBot & ChatGPT-User (OpenAI), PerplexityBot (Perplexity), ClaudeBot &
  anthropic-ai (Anthropic), Google-Extended (Gemini/AI Overviews), Bingbot
  (Copilot). A middle ground is blocking training-only crawlers (CCBot) while
  allowing search-and-cite bots. You usually can't see robots.txt from a draft —
  flag it as a thing to check.

## Query fan-out

Google's AI features generate concurrent related queries under the hood and
synthesize across them. So single-keyword-per-page targeting is weaker than
**topical-cluster coverage**. When reviewing, brainstorm the 5–10 sub-questions
the AI is likely to fan out to and check whether the page (or the site) covers
them. A page that answers the parent topic with its sub-questions is retrieved
more often than narrow per-query pages.

## Citability assessment — is anything *highly* citable?

This is a frequent, high-value question. Be a careful, non-hallucinating reasoner.

"Highly citable" = a self-contained, specific claim an engine would attribute to
**this page** rather than someone else — usually because it's **unique**. The
four things that create it: **original data, proprietary statistics, a coined and
defined framework, or a named authoritative author.**

Grade on this gradient:

- **Highly citable** — the page has at least one of the four above (e.g., its own
  survey/dataset, or a named+defined model backed by criteria/data).
- **Moderately / structurally citable** — useful, extractable assets (a good
  comparison table, a clean answer block, a crisp heuristic) **but** the content
  isn't unique, so an engine cites the more authoritative primary source instead.
  A comparison table is the most *structurally* citable format that exists, but
  its absolute citability is capped if the cells are borrowed and the author is
  anonymous.
- **Low** — generic opinion/prose with nothing standalone.

If the honest answer is "nothing is highly citable," **say no**, then explain the
gradient and what would unlock it (run real data, name + define a real model,
add a credentialed author — see `fixes-playbook.md`, cluster C). Do not invent a
"unique insight" that isn't there.

## Content types that get cited most (study data — directional)

Comparison articles (~33%) > definitive guides (~15%) > original research (~12%)
> best-of/listicles (~10%) ≈ product pages (~10%) ≈ opinion/analysis (~10%) >
how-to (~8%). Underperformers: generic posts without structure, thin product
pages, **gated content** (AI can't read it), undated/unattributed content,
PDF-only content.

## On-page publishing checklist (the concrete "is it optimized" list)

Use this as a fast pass/fail. (Defaults shown; defer to a user-supplied checklist.)

- [ ] Relevant **statistics/trends** included, recent, each with a dated source.
- [ ] **1–2 expert quotations** (named, with title/org).
- [ ] **JSON-LD** present: at least `Article`; add `FAQPage`, `ItemList`,
      `Person` as the content warrants.
- [ ] **Heading structure**: ~4–6 H2, 1–2 H3 under each, matching query phrasing.
- [ ] **Direct, factual tone**; answer-first sections.
- [ ] **3–8 internal links** to genuinely related pages.
- [ ] **2–5 external links**, inline and contextual (not a footnote dump),
      blended to support claims.
- [ ] **Metadata** optimized: descriptive non-clickbait `<title>`, compelling
      meta description built around the differentiating angle, alt text on images.
- [ ] **FAQ** of ~5–6 real questions (from AlsoAsked / AnswerThePublic).
- [ ] **Freshness** shown honestly ("last updated" with real substance, not a
      faked date) and a re-check cadence for time-sensitive facts.

## What NOT to recommend (these hurt across Google and AI)

- Writing separate "for AI" variants, or chunking into fragments (Google says no).
- Mass-generating thin pages for ranking (scaled content abuse).
- Fabricated citations or bulk-spamming Reddit/Wikipedia for "presence."
- Schema that doesn't match visible content.
- Blocking search-and-cite AI bots if citation is the goal.
- Keyword stuffing (ineffective in SEO, *negative* in AEO/GEO).

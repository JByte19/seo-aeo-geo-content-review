---
name: seo-aeo-geo-content-review
description: >-
  Audit and review blog posts, articles, guides, comparison and listicle pages,
  and other content for SEO, AEO (answer engine optimization), GEO (generative
  engine optimization), AI-search visibility, E-E-A-T, helpfulness, originality,
  and citability by LLMs and AI Overviews. Produces a scorecard, gap analysis,
  honest ratings, a humans-first vs search-engine-first verdict, and a
  prioritized fix plan. USE whenever the user shares a draft or URL and asks to
  review, audit, grade, score, or improve content, or mentions content review,
  blog audit, is this people-first, will this get cited, rate this article,
  E-E-A-T, AEO, GEO, LLMO, AI search, AI Overviews, optimize for
  ChatGPT/Perplexity/Claude, content scorecard, or wants content checked against
  Google guidelines, a style guide, or an SEO/LLM checklist. Use it even when the
  user only says "what do you think of this article." Not for keyword research,
  link building, or technical-crawl audits alone.
---

# SEO / AEO / GEO Blog Content Review

Review web content the way a senior content strategist who understands modern
search would: verify the facts first, judge how well it serves the searcher's
real intent, grade it against the systems that actually rank and cite content
(Google's ranking systems, E-E-A-T, the reviews system, and the AI engines),
score it honestly, then hand the author a fix plan that says exactly what to do
and how far each move can realistically take them.

The output is an audit plus an action plan, not a rewrite. Only rewrite if asked.

---

## Core principles (apply in every phase)

These are the difference between a useful audit and slop. Hold them throughout.

1. **Verify before you assert. Never invent.** Any factual claim about the
   present-day world (prices, "current" anything, statistics, who holds a role,
   whether a tool/feature exists) must be checked with web search against a
   primary source before you grade the content's accuracy or repeat the claim.
   If you cannot verify something, say "unverifiable from the text alone" rather
   than guessing. Never fabricate a statistic, a quote, an attribution, or a
   source. This phase is what separates this skill from a vibe check.

2. **Tag the provenance of every claim you make.** Distinguish four tiers, and
   never let a lower tier masquerade as a higher one:
   - **Google-confirmed** (from Google's own docs/guidance)
   - **Study or measured data** (a named study, dataset, or tool report)
   - **Practitioner heuristic** (a sensible rule of thumb, labeled as such)
   - **Unverifiable / can't tell from the text**
   Modeling this discipline is also something you grade the content on.

3. **Be evenhanded. Separate "by design" from "a mistake."** Some weak scores are
   deliberate editorial choices (a soft CTA, a contrarian stance). Flag those as
   choices with tradeoffs, not errors. Do not reward or penalize AI-authorship
   as such — Google judges quality, not production method (see references).

4. **Quality work is not a ranking guarantee.** Everything here raises content
   quality and the *probability* of ranking and being cited. Google states
   plainly that good content does not guarantee placement and that quality-rater
   signals do not directly set rankings. Say so; do not promise positions.

5. **State what you cannot see.** A pasted draft does not reveal the live title
   tag, meta description, structured data, internal-link graph, page speed, or
   whether the page sits inside a thin network. Name these blind spots instead
   of bluffing past them.

6. **The right target is not always 10.** Driving every dimension to a perfect
   score can damage a piece. Maxed opinion becomes a polemic that costs the
   balance the reviews system rewards; maxed conversion becomes a hard sell that
   destroys editorial trust. Recommend the *correct* target, and say when it is
   deliberately below 10. (Full logic in `references/fixes-playbook.md`.)

---

## Phase 0 — Scope the review

Gather (from the conversation first; ask only what's missing, one or two
questions max, then proceed with stated assumptions):

- **Target query / topic** and the **search intent** behind it
  (informational, commercial-investigation, transactional, navigational).
- **Audience** and the publisher's **goal** (traffic, trust, leads, authority).
- **Is it a review or buying guide?** If it recommends, compares, or ranks
  products/services/tools/places, Google's *reviews system* applies — run Phase 5.
- **Any rubric the user supplies** — a brand/house style guide, an SEO/LLM
  checklist, a competitor set. Read it; treat it as authoritative for that lens.
- **Production context** — AI-assisted? Part of a larger set of similar pages?
  (Relevant to the scaled-content-abuse judgment, not to a per-se penalty.)
- **What you can actually see** — text only, or the live URL? If a URL is given,
  fetch it. Note the blind spots from principle 5.

---

## The review workflow (run these in order)

Each phase has a dedicated reference file with the detailed rubric, the accurate
facts, and the checklists. Read the reference when you reach that phase.

**Phase 1 — Verify the facts (anti-hallucination pass).**
Pull out every load-bearing factual claim and check the most important ones
against primary sources. → `references/verification.md`

**Phase 2 — Search-intent fit.**
Does it answer the *real* question behind the query, not just the keyword? Map
it paragraph by paragraph to the intent each section serves, check coverage of
the topical cluster (query fan-out), and find any "user has to search again"
gap. Intent method below; supporting detail in `references/aeo-geo.md` (fan-out)
and `references/google-quality.md` (search-engine-first signals).

**Phase 3 — AEO / GEO (AI-search) review.**
Extractability, authority/citability, schema, machine-readable files, AI-bot
access, and whether anything on the page is *highly* citable.
→ `references/aeo-geo.md`

**Phase 4 — Google quality review.**
The ranking systems (stated accurately — including the MUM and helpful-content
myths), E-E-A-T, the people-first self-assessment, Who/How/Why, YMYL, the
search-engine-first warning signs, and the AI-content / scaled-content-abuse
policy. → `references/google-quality.md`

**Phase 5 — Reviews-system review (only if it's a review/buying guide).**
The product-review best-practices checklist, where the recurring failure is
"tells expertise but shows no evidence." → `references/reviews-system.md`

**Phase 6 — Style & craft review.**
Against the user's style guide if supplied, otherwise the default house style.
Includes the opinionatedness read and the honest-hedge-vs-false-certainty
distinction. → `references/style-craft.md`

**Phase 7 — Ratings & verdict.**
Originality, helpfulness, opinionatedness, citability, and the
"invented-concept" check — each with no-hallucination discipline — plus the
humans-first vs search-engine-first / low-authority verdict and the scorecard.
→ `references/ratings-and-verdict.md`

**Phase 8 — Fixes & action plan.**
The honest ceiling map (what can reach 10, what can't, what shouldn't), the
leverage clusters (one action that lifts many scores), the coverage matrices,
and the sequencing. → `references/fixes-playbook.md`

---

## Phase 2 method — intent mapping (kept here because it ties the audit together)

1. State the dominant query and the intent type, then the *deeper* intent (what
   the searcher actually wants to do or decide).
2. Walk the piece section by section. For each, name **the intent it serves** and
   **the principle it hits or misses** (use one line each: pass / partial / fail).
3. Check **topical-cluster coverage**: AI and Google both fan a query out into
   related sub-questions. A page that answers the neighboring questions in one
   place is retrievable for more of them. List the obvious fan-out questions and
   whether they're covered.
4. Flag the **"search again" gap**: anywhere the reader is sent off to find
   something the page should have given them (e.g., a buying guide that names
   tools but links to none). Google's people-first guidance treats this as a
   negative signal.

---

## Scoring scale (use consistently)

Score each dimension out of 10 and say *why that number, not the one above or
below*. Use this anchoring:

- **9.5–10** — strong on this dimension; little or nothing left to do.
- **7–9** — solid, with specific, nameable gaps.
- **4–6.9** — partially serves the goal; meaningful work needed.
- **<4** — does not meet the bar; structural rework needed.

For checklist items, use **fail / partial / pass / strongly pass** instead of a
number. The goal of Phase 8 is to convert each to the realistic best state.

---

## Output / report structure

Default to this structure unless the user asks for something narrower. Lead with
the fact-check, because accuracy is load-bearing for everything downstream.
Write in prose with compact tables where they aid clarity; avoid bullet soup.

```
1. Bottom line + scorecard table (dimension | score | one-line reason)
2. Fact-check results (what was verified, what's still open)
3. Lens-by-lens findings
   - Search-intent fit (with the paragraph-by-paragraph map)
   - AEO / GEO
   - Google quality (E-E-A-T, people-first, ranking-systems fit)
   - Reviews system (if applicable)
   - Style & craft
4. Ratings + verdict
   - Originality, helpfulness, opinionatedness, citability, invented-concept
   - Humans-first vs search-engine-first / low-authority verdict
5. Fixes & action plan
   - Honest ceiling map (which dimensions can reach 10 / 9.5 / can't / shouldn't)
   - Leverage clusters (the few moves that lift many scores)
   - Coverage matrices (numeric dimensions; pass/fail items)
   - Sequencing
6. Caveats (what could not be assessed from what you were given)
```

If the user asks a narrow question (e.g., "how opinionated is it?", "is anything
highly citable?"), answer just that, with the reasoning, and skip the full report.

---

## Reference files

Read the one for the phase you're in. Each is self-contained.

- `references/verification.md` — the anti-hallucination fact-check method.
- `references/aeo-geo.md` — AI-search optimization: extractability, the authority
  levers (with provenance), schema, machine-readable files, AI-bot access,
  citability assessment, and the on-page publishing checklist.
- `references/google-quality.md` — ranking systems stated accurately (BERT, MUM,
  RankBrain, neural matching, passage ranking, freshness, reviews, spam),
  E-E-A-T, the people-first questions, Who/How/Why, YMYL, search-engine-first
  signals, and the AI-content / scaled-content-abuse policy.
- `references/reviews-system.md` — Google's product-review best practices and how
  to grade a buying guide against them.
- `references/style-craft.md` — the default house style guide, the opinionatedness
  read, and the redundancy and honest-hedge rules.
- `references/ratings-and-verdict.md` — how to rate originality, helpfulness,
  opinionatedness, citability, and invented-concept without hallucinating, and
  how to render the humans-first vs low-authority verdict.
- `references/fixes-playbook.md` — the honest ceiling map, the six leverage
  clusters with operational specifics and traps, the matrix templates, and the
  sequencing. This is the highest-value part of the skill.

# Google quality review — ranking systems, E-E-A-T, people-first, AI policy

Grade the content the way Google's published guidance and ranking systems would.
Several widely repeated SEO claims are **wrong**; this file states the systems
accurately so the audit doesn't perpetuate myths.

## Contents
- Ranking systems (accurate), including the MUM and helpful-content myths
- E-E-A-T and YMYL
- The people-first self-assessment (the three buckets)
- Who / How / Why
- Search-engine-first warning signs
- AI content and the scaled-content-abuse policy

---

## Ranking systems — stated accurately

Google's ranking works at the **page level** with site-wide signals contributing.
Good site signals don't make every page rank; bad ones don't sink every page.

Language/understanding systems — **you do not "optimize for" these; you serve them
by writing naturally and matching intent**:

- **BERT** (2019) — a bidirectional model that reads words in both directions to
  understand context and intent rather than matching keywords (Google's launch
  example was the small word "for" changing meaning). Still core.
- **RankBrain** — relates words to concepts so relevant pages surface even
  without exact-match terms.
- **Neural matching** — matches representations of concepts in queries and pages.

**MUM — the big myth. Correct it whenever it comes up.** MUM is powerful
(multimodal, multilingual, ~1000x BERT) **but Google states it is NOT used for
general ranking.** It is used only for specific applications (e.g., COVID-vaccine
info, some featured-snippet callouts, Google Lens). So "optimize for MUM" or
"review this page against MUM for ranking" is a category error. There is nothing
to *do* for MUM. (By the mid-2020s the AI in Search that people notice is Gemini
powering AI Mode — a separate system, not a MUM ranking layer.)

**Helpful content "system" — the second myth.** The standalone helpful content
system was **retired**; its signals were folded into **core ranking** via the
March 2024 core update. Review against the helpful-content *principles* (below) —
they still apply — but don't describe it as a separate on/off system.

Other systems that touch content:

- **Passage ranking** — Google can rank an individual passage of a page. → reward
  self-contained, answer-first blocks.
- **Freshness / "query deserves freshness"** — for time-sensitive queries,
  recent content is favored. Genuine freshness only; **faking dates without
  substantive change is a documented negative.**
- **Original content systems** — surface original reporting ahead of those who
  merely cite it; canonical markup signals the primary version.
- **Reviews system** — rewards in-depth, evidence-backed, first-hand reviews
  (full checklist in `reviews-system.md`).
- **Site diversity** — generally ≤2 listings per site in top results.
- **Spam systems / SpamBrain** — handle spam "however it is produced," including
  scaled AI spam.

Always note: these descriptions are Google-confirmed where they come from
Google's ranking-systems guide; state state-of-the-art items (Gemini/AI Mode) as
current-but-evolving and verify if precision matters.

## E-E-A-T and YMYL

- **E-E-A-T** = Experience, Expertise, Authoritativeness, **Trust**. E-E-A-T is
  not itself a ranking factor, but Google's systems use many signals that
  correlate with it.
- **Trust is the most important** of the four; the others feed it. Content needn't
  show all four — some wins on demonstrated experience, some on expertise.
- **Experience vs claimed experience**: a first-person voice *claims* experience;
  Google's Experience prong wants it **demonstrated** (evidence of having used the
  product/visited the place). Grade the gap between told and shown.
- **YMYL** ("Your Money or Your Life") — health, finance, safety, civic, major
  decisions get a **higher** E-E-A-T bar. Classify the topic:
  - High YMYL (medical, financial advice, safety) → strict bar.
  - Mild YMYL (a business-tooling purchase, consumer spending) → moderate bar.
  - Non-YMYL (hobbies, entertainment) → ordinary bar.
  Calibrate how hard you grade author identity and sourcing to the YMYL level.

## People-first self-assessment (Google's three buckets)

Grade the content against these. Answer-yes = on track. Hit the items that
produce a clear pass or fail; don't recite every question.

**Content & quality**
- Original information/reporting/research/analysis?
- Substantial, complete, comprehensive for the topic?
- Insightful **beyond the obvious**?
- If it draws on sources, does it add value rather than rewrite them?
- Descriptive, non-exaggerated title/heading?
- Bookmark-worthy / magazine-or-encyclopedia-worthy?
- Substantial value vs other results?
- Free of spelling/style problems; not sloppy or hasty?
- Not mass-produced/outsourced across many creators or a site network?

**Expertise** (the bucket most drafts fail)
- Clear sourcing and evidence of expertise; **background about the author**;
  links to an author page / About page?
- Would researching the site leave an impression of recognized authority?
- Written or **reviewed by an expert/enthusiast** who demonstrably knows the topic?
- Any easily-verified factual errors? (cross-reference your Phase 1 results)

**People-first signals**
- A real intended audience that would value it if they came directly?
- Demonstrated first-hand expertise/depth (used it, visited it)?
- A clear primary purpose/focus?
- Does the reader leave having learned enough to achieve their goal, and feeling
  satisfied (rather than needing to search again)?

## Who / How / Why

- **Who** — Is it self-evident who created it? Is there a **byline** where readers
  expect one, leading to author background? Google "strongly encourages" accurate
  authorship. A personal-experience buying guide with no byline is a textbook
  miss.
- **How** — Would a reader wonder how it was made? For AI-assisted or automated
  content, a disclosure can be "reasonably expected" — a judgment call, not a
  blanket rule. For reviews, "how" = how many things tested, how, with evidence.
- **Why** — The why should be **to help people**, not to rank. A disclosed
  commercial interest is fine if the content is primarily helpful; disclosing
  bias is itself a trust signal. If the why is "to capture search traffic" and AI
  is used to manipulate rankings, that's a spam violation.

## Search-engine-first warning signs (flag any that apply)

- Content primarily made to attract search visits.
- Lots of content across many unrelated topics, hoping some ranks.
- Extensive automation to produce content at scale on many topics.
- Mainly summarizing others without adding value.
- Writing about something only because it's trending, not for your audience.
- **Leaves readers needing to search again** for better info.
- Writing to a word count "because Google likes it" (it doesn't).
- Entering a niche with no real expertise just for traffic.
- Promising answers to unanswerable questions (fake release dates, etc.).
- **Faking freshness** by changing dates without substantive change.

## AI content and the scaled-content-abuse policy — be precise

State these plainly so the user doesn't over-correct:

- **Google does not ban or penalize AI content as such.** It judges quality and
  E-E-A-T **however content is produced**. Using AI gives **no special gain and
  no special penalty**.
- **Scaled content abuse** = using automation to generate **many pages with
  little added value, primarily to manipulate rankings.** It is a *volume + low
  value* test. A **single, accurate, useful, original** page does **not** meet
  that bar, even if AI helped write it.
- The only thing that flips this is context you may not have: if the page is one
  of dozens of near-identical auto-generated pages in a thin network, the policy
  can apply to the *pattern*. Judge the page on the page; flag the network risk
  as conditional.
- The quality-rater guidelines cover this in **section 4.6.5 (scaled content
  abuse)** and **section 4.6.6 (main content with little effort, originality, or
  added value)**. Rater signals **do not directly set rankings** — they validate
  Google's systems.
- For AI-generated content, Google stresses **accuracy, quality, relevance, and
  proper metadata** (`<title>`, meta description, structured data, image alt
  text), plus optional **context disclosures** about how it was made.

## How to phrase the Google-quality verdict

Tie it together honestly: is this **people-first content that serves intent** (and
clears the spam/scaled-content bars), or **search-engine-first / low-effort**? Most
competent, opinionated, accurate pieces are people-first in substance even when
they have fixable E-E-A-T gaps. Name the gaps (usually: anonymous author, claimed-
not-shown experience, missing structured data/links) and route them to Phase 8.

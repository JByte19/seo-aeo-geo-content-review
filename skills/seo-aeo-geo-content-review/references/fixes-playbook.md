# Fixes & action plan — the playbook

This is the highest-value part of the skill. It turns the audit into a plan that
says what to do, how to do it without producing slop, what each move converts,
and how far each dimension can **realistically** go. Do not hand back a flat list
of "add a byline, add stats." Lead with the ceiling map, then the leverage
clusters, then the matrices, then sequencing.

## Contents
- The honest ceiling map (the opener)
- The six leverage clusters (with operational how + traps + what each converts)
- Coverage matrix templates
- Sequencing
- The slop list (what to refuse to recommend)

---

## The honest ceiling map (open with this)

Before any fixes, tell the author the truth about what's reachable. Sort every
dimension into four tiers. This is the most useful and least obvious thing in the
whole audit, and it prevents the author from chasing scores that would hurt the
piece.

- **Tier 1 — reach a true 10 by editing/verifying alone.** Factual accuracy (just
  verify and cite the open claims), the style guide (finite fixes), and any
  **finite checklist** the user handed you (you can literally complete every item).

- **Tier 2 — reach a strong 9.5 with new assets, not new prose.** AEO/GEO fit,
  helpfulness, search-intent fit, people-first, the reviews bar, citability. These
  need author identity, evidence, structure, and links — addable, but not by
  word-tweaking.

- **Tier 3 — cannot reach 10 by editing; requires creating something that doesn't
  exist yet.** Originality, "highly citable," and "an invented concept." The only
  legitimate path is producing **real original data** or a **real, defined
  model**. There is no slop-free shortcut, and faking it backfires with both
  Google and LLMs. Say this plainly.

- **Tier 4 — deliberately do NOT max these.** Opinionatedness (a 10 is a polemic
  that costs balance) and CRO/conversion (a 10 is a hard sell that destroys the
  editorial trust which is often the page's best asset). Recommend the correct
  target and say why it's below 10.

Always restate: these raise quality and the **probability** of ranking/citation,
not a guaranteed position.

---

## The six leverage clusters

Organize fixes by **intervention, not by metric**, because the high-value moves
each lift many scores at once. For each cluster give: the move, the **operational
how** (specific, non-obvious), the **trap to avoid** (the slop version), and
**what it converts**.

### Cluster A — Turn the author from a voice into a verifiable entity

The most common single weakness: the piece claims experience and shows no
identity. The fix is not "add a byline." It's to make the author **resolvable**.

- Byline with **falsifiable specifics**, not seniority claims. "Led CS at
  [company], grew from N to M accounts, owned $X in renewals" beats "10+ years in
  SaaS." Checkable beats impressive.
- **`Person` schema with `sameAs`** to LinkedIn, the company About page, and any
  talk/podcast/quoted-elsewhere URL. This turns a name into an entity the
  Knowledge Graph and LLMs can resolve and attribute to. Most competitors skip it.
- A **reviewed-by / edited-by** line if a second known practitioner vets it (the
  reviews system rewards "written or reviewed by an expert").
- **Link the disclosure** (any commercial interest) to a real role/About page so
  the "Why" is verifiable, not just stated.

**Trap:** an unlinked name, a vague bio, or a "team of experts" with no named
humans. That reads as the opposite of trust.

**Converts:** people-first Expertise (fail→strong), reviews "demonstrate
expertise" (partial→strong), Who/How/Why "Who" (weak→strong), FAQ byline
(resolved), and it gives any heuristics an author to be cited to.

### Cluster B — Show first-hand use, don't assert it

The reviews system asks, in plain words, for evidence of your own experience.
Many drafts have none. Most mechanical large gap.

- **Original annotated screenshots** of the actual screens you used (the real
  dashboards/products), captioned with what to look at. These also double as the
  **missing images with real alt text**, closing a metadata gap at the same time.
- A short **"how I evaluated this" box**: which things you personally used, at
  what scale, over what period, what you tested for. Mirrors Google's product-
  review "How" guidance (how many tested, how, with evidence).
- One **first-hand micro-artifact** that can't be faked convincingly (e.g., the
  actual setup time per tool and where you got stuck). Specificity is the proof.

**Trap:** stock photos of teams collaborating, or vendor marketing screenshots
lifted from the product's own site. Both are the inverse of evidence-of-use.

**Converts:** reviews "evidence/visuals" (fail→strong), reviews "first-hand for
best" (partial→strong), people-first Experience (claimed→demonstrated), the
alt-text metadata item, and it lifts helpfulness and originality.

### Cluster C — Publish one piece of original data and define one real model

The **only** cluster that moves originality, citability, and invented-concept off
the floor. Be most disciplined about honesty here.

- **Run one small, real study you can actually source.** Options: a short survey
  of the relevant audience, or an anonymized aggregate from the author's own
  product/data if it exists and is shareable. The deliverable is **one
  proprietary chart**. Report **only real numbers, with n, date, and method.** If
  the author won't run it, **don't fabricate it — leave it out.** One owned data
  point becomes the most-cited element on the page because no competitor has it.
- **Define the model the piece already gestures at, properly.** A model becomes
  citable and ownable only when it has (a) a name, (b) a crisp definition, (c)
  explicit stage/decision criteria, and ideally (d) data behind it. Use the
  thresholds and triggers already in the piece; back them with the reasoning
  already there plus the new survey data. Present it honestly as **the model you
  use**, not as "the industry standard."

**Trap:** coining a term and calling it the standard, or dressing a relabeled
list as a "framework" with no criteria or data. That's the manipulation pattern
Google penalizes and LLMs decline to cite.

**Converts:** originality (→~9), highly-citable (no→high; the chart and the
defined model are the citable units), invented-concept (none→one legitimate), the
"add statistics" checklist item, and it raises opinionatedness *legitimately* (see
cluster F).

### Cluster D — Make it extractable and finish the technical layer

Independent of the others; do it first as quick wins.

- **JSON-LD quartet:** `Article` + `Person` (author, with `sameAs`) + `FAQPage`
  (for an existing visible FAQ) + `ItemList` (for the comparison table). Validate.
  The `Person` markup is the piece most people omit and ties back to cluster A.
- **Comparison table as semantic HTML + `ItemList`, never an image,** so passage
  ranking and LLMs can extract it.
- **Links:** 3–8 internal to genuinely related pages; 2–5 inline external
  (convert footnotes into contextual links); and **a link to each thing
  recommended**, ideally more than one option per category. The tool/seller links
  close both the intent "search again" gap and the reviews "link to sellers" item.
- **H3 subheads** inside the long sections (helps the checklist, passage ranking,
  and fan-out coverage).
- **Inject the verified statistics inline** at the exact claims they support; each
  stat carries its source link, which also serves as an external link. (Only use
  stats verified in Phase 1.)
- **Metadata:** descriptive `<title>`, meta description built around the
  differentiating angle (the angle earns the click), alt text on the new images.
- **Tighten answer blocks to ~40–60 words** where they're the snippet target.

**Trap:** marking up an FAQ or fields not visibly on the page — a structured-data
policy violation.

**Converts:** AEO/GEO (→~9.5), the SEO checklist (→10; it's a finite list),
search-intent fit (→~9.5 once recommendations are linkable), helpfulness, and
passage-ranking fit.

### Cluster E — Build conversion that fits a trust-first piece

Don't bolt a demo CTA onto an honest guide. Use the piece's **own audience
segmentation** as the conversion logic.

- If the piece already splits readers (e.g., "early-stage vs scaling"), match the
  CTA to each:
  - The **not-ready** reader gets a genuinely useful **content upgrade** (a
    template/checklist the piece implies they need) — low friction, email
    optional. Captures them without contradicting "you don't need us yet."
  - The **ready / ICP** reader gets a **contextual resource** at the relevant
    moment (a teardown/benchmark), not a demo push.
- One **soft, content-matched CTA** repeated at a natural stopping point.
- **Trust signals that fit:** the disclosure, the author entity, the original
  data, and the screenshots **are** the social proof. Don't fake logos/testimonials
  — that weakens the very signal that distinguishes the piece.

**Cap this at ~9 for a top-of-funnel editorial piece.** Engineering it to 9.5 via
pressure tactics damages the trust that is the asset. State this as the call.

**Converts:** CRO/conversion (→~9 for this type), without harming E-E-A-T.

### Cluster F — Craft, opinion, and redundancy

- Kill the clichés and unnecessary jargon named in the style pass. Keep the
  load-bearing domain terms.
- **Distinguish the two hedge types** (see `style-craft.md`): cut false-certainty
  hedges; **keep** honest "rule of thumb" caveats — they're trust assets.
- Make **each FAQ answer add a specific detail** the body didn't, so it's
  non-redundant and independently snippet-eligible.
- **Raise conviction via evidence, not adjectives.** Attaching the cluster B/C
  data to existing claims makes the piece read as both more confident and more
  trustworthy. Target opinionatedness ~8.5–9, not 10.

**Converts:** style (→10), redundancy (resolved), opinionatedness (→8.5–9, the
right target).

---

## Coverage matrix templates

Show the author that every sub-10 dimension and every failing/partial item has a
route. Use both tables.

**Numeric dimensions**

| Dimension | Now | Primary lever | Realistic target | Why that ceiling |
|---|---|---|---|---|
| Factual accuracy | x | Verify/cite open claims | 10 | Fully checkable |
| Style guide | x | F | 10 | Finite fixes |
| SEO/LLM checklist | x | D (+C stats, A author) | 10 | A finite checklist |
| AEO/GEO | x | D, A, C | 9.5 | 10 implies sustained authority over time |
| Helpfulness | x | A, B, D-links | 9.5 | Links/evidence remove "search again" |
| Search-intent | x | D-links, B | 9.5 | 10 needs every intent variant incl. transactional |
| Originality | x | C | ~9 | 10 = category-defining, beyond one article |
| Highly citable | low/mod | C | high | The data/model is the citable unit |
| Invented concept | none | C | one (honest) | Must be created and defined, not coined empty |
| Opinionatedness | x | F via C | 8.5–9 | 10 = polemic, costs balance |
| CRO / conversion | x | E | ~9 | Maxing betrays the trust asset |

**Pass/fail items**

| Item | Now | Action | Result |
|---|---|---|---|
| People-first Expertise | fail | A + B | strong |
| Reviews: demonstrate expertise | partial | A | strong |
| Reviews: evidence/visuals | fail | B | strong |
| Reviews: links to sellers | fail | D | strong |
| Reviews: quantitative | partial | B + scored table row | strong |
| Gen-AI metadata (title/desc/schema/alt) | undone | D + B images | strong |
| Who/How/Why "Who" | weak | A | strong |
| Redundancy | present | F | resolved |
| "Search again" warning | tripped | D-links | resolved |

(Adapt rows to the actual audit.)

---

## Sequencing (order matters; some work unlocks the rest)

- **Phase 0 — hours. Banks the free 10s.** Verify the open facts; do the style
  fixes; complete every mechanical item in cluster D (schema quartet, H3s, meta,
  internal/external/recommendation links, verified stats inline). Alone this moves
  factual accuracy → 10, style → 10, the checklist → 10, intent → ~9, AEO/GEO →
  ~8.5, helpfulness → ~9.

- **Phase 1 — days. Author + evidence (clusters A + B).** Moves people-first
  Expertise, every reviews item, and Who/How/Why to strong; pushes helpfulness and
  AEO/GEO to 9.5.

- **Phase 2 — 1–2 weeks. Original data + defined model (cluster C).** Moves
  originality → ~9, citability → high, gives one legitimate concept, and raises
  opinionatedness to its proper 8.5–9 because the conviction is now evidence-backed.

- **Phase 3 — ongoing. Conversion (cluster E) + freshness cadence.** Tune the
  segment-matched CTAs; re-verify time-sensitive facts on a schedule so the
  freshness edge stays genuine rather than a faked date change.

**Dependencies to state:** cluster F's opinion lift depends on C's evidence; the
reviews-strong state depends on A + B; citability depends on C; cluster D is
independent and goes first.

---

## The slop list — refuse to recommend these

If a "fix" amounts to any of these, don't suggest it; it would lower quality and
trip Google/AI defenses:

- Inventing statistics, quotes, or data the author doesn't actually have.
- Coining an empty buzzword and calling it a framework or "the industry standard."
- Stock photos or lifted vendor screenshots posing as evidence-of-use.
- Faking social proof (logos/testimonials that aren't real).
- Schema that doesn't match visible page content.
- Faking freshness by changing dates without substantive updates.
- Writing separate "for AI" content or chunking into fragments.
- Stripping honest epistemic caveats to sound more authoritative.
- Adding CTAs/pressure that betray a trust-first piece's editorial honesty.

Close every action plan by restating the two honest caveats: quality work raises
probability, not guaranteed ranking; and some things (live metadata, structured
data, the internal-link graph, whether the page sits in a network) can't be
judged from a draft and must be checked on the live page.

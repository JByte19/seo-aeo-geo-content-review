# Verification — the anti-hallucination fact-check pass

This runs **first**, before any grading, because accuracy is load-bearing for
helpfulness, authority, E-E-A-T, and citability. A piece with wrong numbers
cannot score well on any of them, and an audit that trusts the article's own
figures is worthless.

## Why this matters

Modern search and AI systems weight reliability heavily, and a single verifiable
error undermines the whole page's trustworthiness. Equally, *your review* must
not introduce errors. You are checking the content and disciplining yourself at
the same time.

## Step 1 — Extract load-bearing claims

Read the piece and list the claims a reader (or an AI engine) would actually rely
on, especially:

- **Prices, plans, tiers, free-tier limits** ("$X/month", "1M events free").
- **Statistics and benchmarks** ("churn is 3.5%", "45% of searches").
- **"Current"/"latest"/"now" claims** — anything time-sensitive.
- **Who-holds-what** — roles, ownership, "the standard tool is X".
- **Existence/feature claims** — "Tool Y has Z", "platform supports W".
- **Dated claims** — "as of [month]", "checked [date]".
- **Attributed claims** — "according to [source]" — confirm the source says it.

Skip timeless facts (definitions, settled history, math). Those don't need a search.

## Step 2 — Verify the most important ones against primary sources

Search the web. Prioritize the claims the argument leans on hardest. For each:

- Prefer the **primary source** (the vendor's own pricing page, the original
  study, the company filing) over aggregators and SEO'd roundups.
- Note **conflicts** between sources rather than picking one silently. Pricing
  often differs across listing sites; report the spread and what the article's
  own cited source says.
- Use the **actual current date** in queries; "latest [thing] [current year]".
- When a claim is dated ("checked June 2026"), confirm it still holds *now*, and
  note that prices change so it needs a recurring re-check.

## Step 3 — Classify each claim

For the review, mark each checked claim:

- **Verified** — primary source agrees. Credit the article for accuracy.
- **Defensible** — broadly correct, with nuance (e.g., the article gives a range
  the sources support, and reasonably omits an out-of-scope tier).
- **Corroborated but quote-based** — confirmed, and the article correctly
  attributes it (good practice).
- **Wrong / stale** — flag precisely, with the correct figure and source.
- **Unverified** — you could not confirm it. Say so explicitly; do not assume.

## Step 4 — Report

Lead the audit with this. State what you verified, what's still open, and which
specific claims the author should confirm before publishing. Accuracy is the one
place the author can usually reach a perfect score by simply checking and citing,
so name the exact open items.

## Hard rules for yourself

- Never state a price/stat/role/date from memory as fact about the present. Search.
- Never invent a source or an attribution. If you don't have one, omit the claim.
- If asked to suggest statistics to add, only suggest ones you have **verified in
  this session** and can cite, with a date. Do not supply remembered numbers.
- When you genuinely cannot tell something from what you were given, the correct
  output is "unverifiable from the text alone," not a confident guess.

## Example pattern

> Verified: the free tier matches the vendor's pricing page (1M events, 5K
> replays, unlimited seats). Defensible: the "$50–160/mo" range maps to the real
> $49/$99/$160 tiers; the article reasonably omits the $480 enterprise tier.
> Open: the "$200–500 market range" attribution and the "sets up in days" claim
> were not independently confirmed — verify both before relying on them.

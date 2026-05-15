---
name: aeo-scorer
description: Score a piece of content for AI-engine citation likelihood on a locked 6-dimension rubric. Returns total score, letter grade, per-dimension breakdown, 4-engine citation probabilities (Google AIO, ChatGPT, Perplexity, Bing), gaming flags, and prioritized fixes. Use when the user says "score this for AEO," "AEO score," "will AI cite this," "rate this for citations," or pastes a draft or URL with score intent.
---

# /aeo-scorer — AEO Content Scorer

Score any blog post, article, or draft against the rubric AI search engines actually use to pick citation candidates. Calibrated against 37 cited 2026 studies on what Google AI Overviews, ChatGPT, Perplexity, and Bing Copilot reward.

This skill runs entirely locally inside your Claude Code session. No API key, no signup, no rate limit. Claude applies the rubric directly to the content you give it.

## When to use

- "Score this URL for AEO" — paste a public URL
- "Will AI cite this draft?" — paste markdown or HTML
- "Rate this article" — paste plain text
- "Score every post in this folder" — give a folder path and Claude will iterate

## What you get back

```
URL: https://example.com/blog/post
AEO score: 82 / 100 (B)
  Authority      28/30 ✓  · 5 authoritative outbound links + named byline
  Entity         18/20 ✓  · 21 unique entities, 12 numeric specifics
  Structural     16/20 ⚠  · opener too long (88 words)
  Q-Subheadings  10/10 ✓  · 2 question-form H2s (optimal range)
  Clarity         8/10
  Freshness       2/10 ✗  · no publish date detected
Engine citation probability:
  Google AIO     79%
  ChatGPT        84%
  Perplexity     81%
  Bing           76%
Top fixes:
  1. Compress opening sentence to ≤25 words for snippet extraction
  2. Add a publish or updated date to the article
  3. Cite one Tier-1 source for the central data claim
```

## Execution protocol

When invoked, follow these steps in order. Do not skip steps.

### Step 1 — Acquire the content

- If the user pasted text, use it as-is.
- If the user gave a URL, fetch it with WebFetch (or the user's preferred web tool). Prefer rendered HTML so JSON-LD and `<time>` tags are preserved.
- If the user gave a folder path, list the `.md` / `.html` / `.txt` files inside and score each.

### Step 2 — Apply the rubric

Score each of the 6 dimensions using the brackets below. For every sub-score, **pick the exact bracket value shown** — do not interpolate between brackets. Cite the specific evidence (e.g., "3 named entities," "first paragraph 47 words," "no JSON-LD detected") in your reasoning.

### Step 3 — Detect anti-gaming patterns

Scan for the 5 patterns listed in the "Anti-gaming" section. Each detected pattern goes into a `gaming_flags` list.

### Step 4 — Compute the cap

If 2 or more distinct anti-gaming categories triggered, cap the final score at 60 and scale dimension scores proportionally so they sum to ≤60.

### Step 5 — Compute per-engine probability

For each of the 4 engines, multiply each dimension by its engine weight (matrix below), sum, and report as a 0-100%.

### Step 6 — Output

Print the table shown in "What you get back," followed by the top 3 fixes (action-oriented, ≤14 words each), followed by a copy-paste activation prompt.

## The rubric (100 pts, 6 dimensions)

**Letter grades:** A 90+, B 80–89, C 70–79, D 60–69, F <60.

### 1. Authority & E-E-A-T (0-30)

```
A. Byline (0-10):
   Named author + credentials stated in the piece = 10
   Named author, no credentials stated = 5
   Brand/team/editorial/company attribution or none = 0

B. External citations (0-10):
   ≥3 Tier-1 links (.gov/.edu/Reuters/AP/NYT/WSJ/Bloomberg/FT/Nature/Lancet/PubMed) = 10
   1-2 Tier-1 links = 5
   Tier-2 only (industry pubs, non-Tier-1 news, company blogs) = 2
   Zero outbound external links = 0

C. Original data (0-5):
   Proprietary data + disclosed methodology (sample size, timeframe, method) = 5
   Data claimed without methodology = 3
   None = 0

D. JSON-LD schema (0-5):
   Article/BlogPosting schema with author field detected = 5
   No JSON-LD detected = 0
```

### 2. Entity Specificity (0-20)

```
A. Entity density (0-8):
   ≥15 unique named entities topically relevant to content = 8
   8-14 unique named entities = 5
   3-7 unique named entities = 3
   0-2 unique named entities = 0
   Anti-stuffing gate: if >30% of entities are unrelated name-drops, downgrade one tier.

B. Numeric specificity (0-7):
   ≥5 distinct numeric specifics (%, $, multipliers, year+unit) = 7
   3-4 distinct numeric specifics = 4
   1-2 distinct numeric specifics = 2
   Zero = 0

C. Entity depth (0-5):
   Entities used in claims, comparisons, or explanations (analytical) = 5
   Mixed: some analytical, some just listed = 3
   Predominantly listed without analysis = 0
```

### 3. Structural Extractability (0-20)

```
A. Answer-first opener (0-6):
   First paragraph directly answers the page's primary question in ≤60 words = 6
   Addresses topic but >60 words or buries answer after preamble = 3
   Hook/anecdote/context-setter with no direct answer = 0

B. Passage chunk length (0-6):
   Median section length (words between H2/H3 headings) is 100-300 words = 6
   Median is 50-99 or 301-500 words = 3
   Median is <50 or >500 words, or content has no headings = 0

C. Tables or structured lists (0-4):
   ≥1 data table present = 4
   No table, but ≥5 bullet/numbered list items = 2
   Neither tables nor ≥5 list items = 0

D. Heading hierarchy (0-4):
   Sequential hierarchy (single H1 + H2s + H3s, no level skips) = 4
   Headings present but hierarchy broken (multiple H1s or skipped levels) = 2
   No headings or single heading only = 0
```

### 4. Question Subheadings (0-10)

```
1-2 question-form H2/H3 headings = 10  (optimal)
3-4 question-form headings = 5          (diminishing returns)
0 question-form headings, with other headings present = 5  (baseline)
5+ question-form headings = 3           (anti-gaming penalty)
No headings at all = 0

Detection: heading starts with what/how/why/when/where/who/which/is/are/does/do/can/should/will
           OR ends with "?".
```

### 5. Semantic Clarity (0-10)

```
A. Query-intent match (0-4):
   H1/title maps to a plausible search query AND first paragraph answers it = 4
   Topic addressed but framing uses insider jargon mismatched to natural queries = 2
   Framing disconnected from search intent = 0

B. Jargon accessibility (0-3):
   Technical terms avoided or defined on first use = 3
   Some jargon undefined, but context makes meaning inferable = 1
   Jargon-dense, assumes expert reader = 0

C. Information density (0-3):
   Every sentence advances argument/evidence/fact, no filler = 3
   Some filler but majority informative = 1
   Fluffy/repetitive, <50% of sentences carry new info = 0
```

### 6. Freshness (0-10)

```
A. Publication/update recency (0-5):
   Within last 30 days = 5
   31-90 days = 3
   91-180 days = 1
   >180 days or no date detectable = 0

B. Current-year statistics (0-3):
   ≥2 stats anchored to current or prior year = 3
   1 stat = 1
   None = 0

C. Temporal anchoring (0-2):
   References ≥1 specific event/development from last 90 days = 2
   No recent event references = 0
```

## Anti-gaming patterns

Detect and flag each of these. Multiple flags in the same category count as one hit.

1. **keyword_stuffing** — same phrase repeated across paragraphs without semantic variation
2. **entity_namedrop** — named entities listed without analysis or insight
3. **listicle_padding** — bullet items that add no information beyond the parent heading
4. **unsupported_authority** — "studies show" / "experts agree" with no citation
5. **ai_slop_prose** — generic AI markers ("in today's fast-paced world", "leveraging cutting-edge", em-dash overuse)

If 2+ distinct categories trigger, cap the final score at 60.

## Per-engine weight matrix

Multiply each dimension's score-as-percentage by its engine weight, sum, and round to the nearest integer percent.

| Engine | Authority | Entity | Structural | Q-Sub | Clarity | Freshness | Sum |
|---|---:|---:|---:|---:|---:|---:|---:|
| Google AIO | 25 | 15 | 25 | 10 | 10 | 15 | 100 |
| ChatGPT | 30 | 20 | 15 | 5 | 10 | 20 | 100 |
| Perplexity | 35 | 20 | 10 | 5 | 10 | 20 | 100 |
| Bing | 20 | 15 | 25 | 10 | 10 | 20 | 100 |

Example: a piece scoring 24/30 Authority contributes `0.80 × 25 = 20` toward the Google AIO probability.

## Three example invocations

### Example 1 — Score a public URL

```
> Score this for AEO: https://stripe.com/blog/payment-method-types
```

Skill fetches the page, applies the rubric, returns:

```
URL: https://stripe.com/blog/payment-method-types
AEO score: 76 / 100 (C)
  Authority      22/30  · 3 outbound links, no byline credentials detected
  Entity         17/20  · 13 entities, 8 numeric specifics, analytical use
  Structural     18/20  · clean H1→H2 hierarchy + comparison table
  Q-Subheadings  10/10  · 2 question H2s in optimal range
  Clarity          7/10
  Freshness        2/10 · no recent update detected
Engines: Google AIO 75% · ChatGPT 71% · Perplexity 68% · Bing 78%
Top fixes:
  1. Add an "Updated" timestamp to the article header
  2. Cite a Tier-1 source for the central card-decline statistic
  3. Move the methodology note above the fold
```

### Example 2 — Score a Linear blog post

```
> Will AI cite https://linear.app/blog/scope?
```

```
URL: https://linear.app/blog/scope
AEO score: 71 / 100 (C)
  Authority      18/30  · named byline, no credentials, 0 Tier-1 links
  Entity         16/20  · 11 entities, 6 numeric specifics
  Structural     17/20  · short answer-first opener, well-chunked sections
  Q-Subheadings   5/10  · 0 question H2s (baseline credit only)
  Clarity         9/10
  Freshness       6/10
Engines: Google AIO 70% · ChatGPT 73% · Perplexity 69% · Bing 71%
Top fixes:
  1. Reframe ≥1 H2 as a question to match search intent
  2. Link to one Tier-1 source for the productivity-loss claim
  3. Add author credentials inline (e.g., "Senior PM, ex-Notion")
```

### Example 3 — Score an Atlassian post

```
> AEO score https://www.atlassian.com/blog/teamwork/team-collaboration
```

```
URL: https://www.atlassian.com/blog/teamwork/team-collaboration
AEO score: 68 / 100 (D)
  Authority      20/30  · 2 outbound links, brand byline only
  Entity         12/20  · 7 entities, 4 numerics — analytical but sparse
  Structural     16/20  · long opener (88 words), broken H1→H3 hierarchy
  Q-Subheadings  10/10  · 2 question H2s
  Clarity         7/10
  Freshness       3/10  · 91-180 day window
Engines: Google AIO 65% · ChatGPT 63% · Perplexity 60% · Bing 71%
Top fixes:
  1. Compress opening paragraph to ≤60 words with a direct definition
  2. Fix the H1→H3 skip — add the missing H2
  3. Cite one .edu or research source for the collaboration-impact claim
```

## Output template

After scoring, print exactly this structure:

```
URL (or filename): <source>
AEO score: <total> / 100 (<letter>)
  Authority      <s>/30  · <one-line evidence>
  Entity         <s>/20  · <one-line evidence>
  Structural     <s>/20  · <one-line evidence>
  Q-Subheadings  <s>/10  · <one-line evidence>
  Clarity        <s>/10  · <one-line evidence>
  Freshness      <s>/10  · <one-line evidence>
Engines: Google AIO <p>% · ChatGPT <p>% · Perplexity <p>% · Bing <p>%
Gaming flags: <none | list>
Top fixes:
  1. <action, ≤14 words>
  2. <action, ≤14 words>
  3. <action, ≤14 words>

▶ Activate the top fix:
   "<a self-contained prompt the user can paste into a fresh session to act on fix #1>"
```

## Batch mode

If the user gives a folder path, score each file and end with a ranked table:

```
| File | Score | Grade | Top Issue |
|---|---:|---|---|
| post-a.md | 87 | B | Add a comparison table |
| post-b.md | 71 | C | Compress opening |
| post-c.md | 58 | F | No headings, no byline |
```

## Limitations

- JSON-LD detection requires HTML input. Markdown drafts without rendered HTML will not get the +5 schema points.
- Date signals fall back to inline timestamps in the content; if none, recency scores 0.
- LLM-judged sub-scores (byline credentials, entity depth, query-intent match, jargon, info density, temporal anchoring) carry inherent variance of ±3–5 pts. If a score feels off by one bracket, re-run.
- The skill scores the content you give it. If the URL fetcher loses authority signals during HTML→markdown conversion, authority will look lower than the live page actually scores in production AI engines.

## Credits

Rubric calibrated against the 2026 AEO research base, including the Wellows AIO ranking factors study, Quattr freshness benchmarks, AirOps fan-out analysis, Metrics Rule RAG citation study, and 33 others. Anti-gaming patterns derived from a 10-piece test corpus where rule-only scoring was shown to be gameable by structural padding alone.

Built with care. Free to use, modify, and share.

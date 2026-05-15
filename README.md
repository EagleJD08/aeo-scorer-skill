# /aeo-scorer — AEO Content Scorer for Claude Code

Score any blog post, article, or draft against the rubric AI search engines actually use to pick citation candidates.

Free, local, no signup, no rate limit. The skill runs entirely inside your Claude Code session.

## Install in 30 seconds

```bash
mkdir -p ~/.claude/commands && curl -fsSL https://juanminoprio.com/skills/aeo-scorer.md -o ~/.claude/commands/aeo-scorer.md
```

Restart Claude Code and try it:

```
> /aeo-scorer score https://stripe.com/blog/payment-method-types
```

You'll get a 0-100 score, letter grade, 6-dimension breakdown, citation probability for Google AIO / ChatGPT / Perplexity / Bing, and 3 prioritized fixes.

See [INSTALL.md](INSTALL.md) for uninstall instructions.

## What this scores

The locked 6-dimension rubric is calibrated against 37 cited 2026 studies on what Google AI Overviews, ChatGPT, Perplexity, and Bing Copilot actually reward when picking citation candidates.

- **Authority & E-E-A-T** (0-30) — byline, external citations, original data, JSON-LD schema
- **Entity Specificity** (0-20) — entity density, numeric specifics, depth of use
- **Structural Extractability** (0-20) — answer-first opener, chunk length, tables/lists, heading hierarchy
- **Question Subheadings** (0-10) — H2/H3 question framing
- **Semantic Clarity** (0-10) — query-intent match, jargon, info density
- **Freshness** (0-10) — recency, current-year stats, temporal anchoring

Plus per-engine probability weighting (each engine cares about different signals — Google AIO weights structure higher; Perplexity weights authority higher), and a 5-pattern anti-gaming cap.

Full rubric details inside [SKILL.md](SKILL.md).

## Example output

```
URL: https://example.com/blog/post
AEO score: 82 / 100 (B)
  Authority      28/30 ✓  · 5 outbound links + named byline
  Entity         18/20 ✓  · 21 entities, 12 numeric specifics
  Structural     16/20 ⚠  · opener too long (88 words)
  Q-Subheadings  10/10 ✓  · 2 question-form H2s
  Clarity         8/10
  Freshness       2/10 ✗  · no publish date detected
Engines: Google AIO 79% · ChatGPT 84% · Perplexity 81% · Bing 76%
Top fixes:
  1. Compress opening sentence to ≤25 words for snippet extraction
  2. Add a publish or updated date to the article
  3. Cite one Tier-1 source for the central data claim
```

## Why this exists

Most "AEO" guides are vibes. The 2026 research is now solid enough to score content on a real rubric: Wellows ranking correlation (r=0.81), Quattr freshness benchmarks, AirOps fan-out study (n=79K), Metrics Rule RAG citation study, and 33 others.

The scorer turns that research into a checklist you can run on any draft before you publish.

## Requirements

- [Claude Code](https://claude.com/claude-code) installed
- That's it. No API key. No subscription. No signup.

## Contribute / report bugs

Open an issue or PR. The skill is one self-contained markdown file — edit and improve it.

## License

MIT. Free to use, fork, modify, share.

## Credits

Built by [Juan Minoprio](https://juanminoprio.com).

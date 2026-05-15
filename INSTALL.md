# Install /aeo-scorer in Claude Code (30 seconds)

Paste this in your terminal:

```bash
mkdir -p ~/.claude/commands && curl -fsSL https://juanminoprio.com/skills/aeo-scorer.md -o ~/.claude/commands/aeo-scorer.md
```

What this does:
- Creates `~/.claude/commands/` if it doesn't exist
- Downloads one markdown file Claude Code reads at startup
- Adds `/aeo-scorer` as a slash command in your next session
- No API key, no signup, no rate limit — the skill runs entirely inside your Claude Code session

Restart Claude Code, then try it:

```
> /aeo-scorer score https://stripe.com/blog/payment-method-types
```

You'll get a 0-100 score, letter grade, 6-dimension breakdown, citation probability for Google AIO / ChatGPT / Perplexity / Bing, and 3 prioritized fixes.

## Uninstall

```bash
rm ~/.claude/commands/aeo-scorer.md
```

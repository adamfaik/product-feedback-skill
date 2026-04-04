# Product Feedback Skill

A Claude Code skill that collects and analyzes customer feedback from public sources — Reddit, Twitter/X, G2, Capterra, Trustpilot, product forums, and the general web. Produces prioritized, actionable reports for product managers.

Built as a hands-on example of how to create [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills). If you want to learn how this was built step by step, read the [Build Guide](GUIDE.md).

## What it does

You run a slash command. Claude searches 6+ source categories, fetches the most relevant pages, and writes a structured report that separates what you already knew from what's new.

The report includes:
- **Top 3 this week** — concrete Monday-morning actions with links
- **Ranked themes** tagged `[CONFIRMED]` or `[NEW]` — with trend direction (worsening/stable/improving)
- **Evidence-grounded recommendations** — citing specific threads, mention counts, and timeframes
- **Known vs. New findings** — mapped against your product's documented pain points
- **Blind spots** — which sources failed, which customer segments are missing, which features got zero mentions

## Quick start

### 1. Install Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Requires an [Anthropic account](https://claude.ai) with a paid plan (Pro or above). After installing, run `claude` once to authenticate.

### 2. Clone this repo

```bash
git clone https://github.com/YOUR_USERNAME/product-feedback-skill.git
cd product-feedback-skill
```

### 3. Set up your product

**Option A — Auto-generate from web research:**

```bash
claude
```
```
/product-context Slack
```

This researches the product and creates `product-context/slack.md`. Review it and add your own knowledge — especially Known Pain Points and Customer Segments — before running the analysis.

**Option B — Write it manually:**

Copy `product-context/figma.md` as a template and fill in the sections for your product. The required sections are: Description, Key Features, Pricing, Known Pain Points, Customer Segments, Competitors, Community Forum, Additional Search Terms.

### 4. Run the analysis

```
/customer-pulse
```

Or specify a product directly:

```
/customer-pulse slack
```

Claude will search the web (8-12 searches), fetch the top results (up to 20 pages), and write a report to `reports/{product}-pulse-{YYYY-MM-DD}.md`. This takes a few minutes.

## Project structure

```
.claude/skills/
  customer-pulse/           # Main skill — feedback analysis
    SKILL.md
    templates/
      report-template.md
  product-context/          # Helper skill — product research
    SKILL.md
product-context/            # One file per product (input)
  figma.md
  slack.md
reports/                    # Generated reports (output)
  figma-pulse-2026-04-04.md
  slack-pulse-2026-04-04.md
CLAUDE.md                   # Project instructions for Claude Code
GUIDE.md                    # Step-by-step build guide
```

## Two skills, one workflow

| Skill | Command | What it does |
|-------|---------|-------------|
| **Product Context** | `/product-context Slack` | Researches a product on the web and generates a structured context file |
| **Customer Pulse** | `/customer-pulse slack` | Searches public feedback sources and produces a prioritized report |

The first skill's output feeds the second skill's input. You run `/product-context` once to set up, then `/customer-pulse` whenever you want a fresh analysis.

## Iterating on the skill

The real power is in refining the SKILL.md. After each run, read the report and ask Claude to improve the *skill instructions* — not just the output. Improvements we made during development:

1. Added **Blind Spots & Gaps** — surfacing what the research didn't find
2. Added **Known vs. New** — comparing findings against documented pain points
3. Made recommendations **evidence-grounded** — citing specific data, not generic advice
4. Added **Top 3 this week** — concrete actions with links
5. Added **trend assessment** — worsening, stable, or improving per theme

Each change raised the quality floor for every future run, for every product.

## Learn more

- **[Build Guide](GUIDE.md)** — Step-by-step walkthrough of how this was built, from an empty repo to a working skill system. Written for people who may have never opened a terminal.
- **[Claude Code docs](https://docs.anthropic.com/en/docs/claude-code/overview)** — Official documentation
- **[Skills docs](https://docs.anthropic.com/en/docs/claude-code/skills)** — How skills work

# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

Two Claude Code skills that work together to collect and analyze customer feedback from public sources (Reddit, Twitter/X, G2, Capterra, Trustpilot, product forums, general web). Produces prioritized, actionable reports for product managers.

This repo also serves as a hands-on example of how to build Claude Code skills. See `GUIDE.md` for the step-by-step build walkthrough.

## Repository Structure

```
.claude/skills/
  customer-pulse/SKILL.md           — Feedback collection and analysis workflow
  customer-pulse/templates/
    report-template.md               — Markdown template for generated reports
  product-context/SKILL.md           — Product research and context file generator
product-context/                     — One .md file per product (input)
reports/                             — Generated reports (output)
GUIDE.md                             — Step-by-step build guide for learning
```

## Skills

### `/product-context {name}` — Set up a new product
Researches a product on the web and generates `product-context/{name}.md` with features, pricing, customer segments, known issues, competitors, community forum URL, and search terms. Tells the user to review and enrich the output before running `/customer-pulse`.

### `/customer-pulse` or `/customer-pulse {name}` — Run feedback analysis
1. Loads product context via `$ARGUMENTS` or auto-selects if only one context file exists
2. Runs 8-12 WebSearch calls across Reddit, Twitter/X, review sites, product forums, general web, and competitor/churn sources
3. Deduplicates URLs, then fetches top results (max 20 WebFetch calls)
4. Classifies each theme against known pain points (`[CONFIRMED]` vs `[NEW]`)
5. Assesses trajectory per theme (Worsening / Stable / Improving / New)
6. Scores themes: frequency 40%, severity 30%, recency 20%, source breadth 10%
7. Writes evidence-grounded recommendations citing specific data
8. Picks Top 3 Monday-morning actions with links
9. Audits blind spots: source gaps, segment gaps, product area gaps
10. Writes report to `reports/{product}-pulse-{YYYY-MM-DD}.md`

## Skill Conventions

- Skill files must be named `SKILL.md` (uppercase)
- Frontmatter must include `disable-model-invocation: true` for skills with external calls (web search, file writes)
- Frontmatter must include `allowed-tools` to avoid permission prompts during execution
- Use `$ARGUMENTS` placeholder for skill arguments, not implicit inference
- Write descriptive `description` fields with trigger phrases ("Use when the user wants to...")
- Skills must be product-agnostic — read the product name from `product-context/`, never hardcode a specific product

## Adding a New Product

Run `/product-context {product-name}` to auto-generate the context file via web research. Alternatively, create `product-context/{product-name}.md` manually following the structure in existing context files.

Required sections: Description, Key Features, Pricing, Recent Releases, Known Pain Points (with severity), Customer Segments (with segment-specific pain points), Competitors, Community Forum (verified URL), Additional Search Terms.

The **Known Pain Points** section is the most important — it drives the Known vs. New classification in the report. The **Additional Search Terms** section directly affects search quality. Both benefit most from manual enrichment with internal knowledge.

## Report Template

The report template at `.claude/skills/customer-pulse/templates/report-template.md` defines the output structure. If you modify the template, the SKILL.md synthesis steps should stay consistent with the sections defined there.

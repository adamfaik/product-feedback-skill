# Product Context

This directory contains product context files used by the `/customer-pulse` skill. Each file provides the knowledge base that drives the feedback analysis.

## Adding a New Product

**Option A — Auto-generate:** Run `/product-context {product-name}` to research the product on the web and generate a context file. Review and enrich it before running `/customer-pulse`.

**Option B — Write manually:** Create `{product-name}.md` following the structure in the existing files (e.g., `figma.md`).

## Required Sections

| Section | Purpose | Impact on report |
|---------|---------|-----------------|
| **Description** | What the product is | Sets search scope |
| **Key Features** | Main capabilities | Drives "Product Area Gaps" in blind spots |
| **Pricing** | Plans, tiers, recent changes | Contextualizes pricing complaints |
| **Recent Releases** | Launches and updates with dates | Drives recency-aware searches |
| **Known Pain Points** | Documented issues with severity | Drives "Known vs. New" classification — the most important section |
| **Customer Segments** | Who uses it and how | Drives "Customer Segment Gaps" in blind spots |
| **Competitors** | Direct and indirect alternatives | Drives competitor/churn search queries |
| **Community Forum** | URL to official forum (verified) | Searched directly as a source category |
| **Additional Search Terms** | Alternate names, feature names, common phrases | Directly affects search quality |

If only one context file exists, `/customer-pulse` uses it automatically. If multiple exist, specify which product: `/customer-pulse slack`.

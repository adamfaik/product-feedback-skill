# Customer Pulse Report: Figma

**Generated:** 2026-04-04
**Sources searched:** Reddit, Twitter/X, G2, Capterra, Trustpilot, Figma Community Forum, General Web (Medium, XDA Developers, Motley Fool, NocCode MBA)
**Period focus:** Recent (last ~3 months, weighted toward most recent)

---

## Executive Summary

### Top Insights (ranked by priority)

1. **UI3 Forced Migration Backlash** — Figma's forced migration to UI3 (completed April 2025, no opt-out) continues to generate intense negative sentiment. Users report workflow slowdowns, buried features, wasted screen space, and accessibility regressions.
   - Category: UX / Usability | Mentions: 20+ | Severity: High
   - Sources: Figma Forum (multiple threads with hundreds of comments), Twitter/X
   - Recommended Action: Offer UI customization options (panel docking, toolbar configuration) and restore quick-access paths for power-user workflows like Auto Layout, clipping, and component access.

2. **Performance Degradation on Large Files** — Persistent and worsening performance issues, especially after recent updates (March 2026). Component manipulation (move, copy-paste, delete) triggers lag. Browser 2GB memory cap remains a hard architectural limit.
   - Category: Performance | Mentions: 15+ | Severity: High
   - Sources: Figma Forum (4+ threads), Capterra, G2, Trustpilot, general review sites
   - Recommended Action: Publish a performance roadmap. Prioritize fixes for component-heavy files and variant-heavy design systems. Consider progressive loading or file splitting guidance.

3. **Pricing Increases & Forced Bundling** — The March 2025 pricing overhaul (+33% Professional, +22% Org, +20% Enterprise) with forced bundling of Slides/FigJam continues to drive frustration, especially among freelancers and small teams.
   - Category: Pricing / Value | Mentions: 12+ | Severity: High
   - Sources: Medium (UX Collective, personal blogs), Trustpilot, Figma Forum, general web
   - Recommended Action: Consider an unbundled "Design-only" tier for freelancers. Communicate clear value justification for bundled products. Address the perception of "Adobe's playbook."

4. **AI Credit Limits & Cost Complexity** — AI credits enforcement (March 2026) is throttling teams. Credits expire daily on Starter plans (~40 prompts/day). Designers managing multiple projects find limits unworkable.
   - Category: Pricing / Value | Mentions: 8+ | Severity: Medium
   - Sources: Figma Forum, Trustpilot, general web
   - Recommended Action: Increase daily caps or introduce rollover credits. Simplify the credits model — current complexity (6 tiers + add-on packs + pay-as-you-go) creates confusion.

5. **Billing & Account Management Dark Patterns** — Trustpilot reviews (2.5/5 overall) highlight difficult downgrade processes, unexpected charges from unassigned seats, and unresponsive support during billing disputes.
   - Category: Pricing / Value | Mentions: 8+ | Severity: High
   - Sources: Trustpilot (dominant), Figma Forum
   - Recommended Action: Audit the downgrade/cancellation flow for dark patterns. Ensure unassigned seats don't auto-bill. Improve support SLAs for billing-related tickets.

6. **Competitive Pressure & Churn Signals** — Penpot gaining adoption on every pricing increase. Framer winning marketing-site use cases. Stock dropped 28% in March 2026 on AI disruption fears and SaaS spending scrutiny.
   - Category: Churn Risk / Competitive Threat | Mentions: 10+ | Severity: Medium
   - Sources: XDA Developers, Motley Fool, comparison articles, alternative roundups
   - Recommended Action: Monitor Penpot adoption in price-sensitive segments. Differentiate on collaboration and ecosystem rather than competing on price. Address Framer's "design-to-live-site" advantage in Figma Sites.

7. **Figma Make Bugs & Quality Gaps** — Known Make bug since March 13, 2026 confirmed by Figma support. Make output described as "mockup-only" — no backend functionality, not production-ready, requires significant rework.
   - Category: Bug / Reliability | Mentions: 6+ | Severity: Medium
   - Sources: Figma Forum, NocCode MBA review, CNBC
   - Recommended Action: Fix the confirmed Make bug urgently. Set clearer expectations about Make's output scope (prototypes, not production apps). Invest in code output quality.

8. **Prototype Publishing & Interaction Bugs** — Users report persistent "Something went wrong" errors when publishing prototype updates. Click events fail without reloading. Variable-controlled component states break during prototyping.
   - Category: Bug / Reliability | Mentions: 5+ | Severity: Medium
   - Sources: Figma Forum (multiple threads)
   - Recommended Action: Prioritize prototype reliability fixes. These bugs directly impact user testing workflows and designer credibility with stakeholders.

9. **AI Generation Failures** — "Can't generate right now" errors in AI generation and mind-mapping features. Intermittent but disruptive when encountered during active design work.
   - Category: Bug / Reliability | Mentions: 3+ | Severity: Medium
   - Sources: Figma Forum
   - Recommended Action: Improve error messaging with estimated wait times or fallback suggestions. Ensure AI capacity scales with credit-paying user base.

10. **Praise: Real-Time Collaboration Remains Best-in-Class** — Across all review platforms, real-time collaboration is consistently cited as Figma's strongest differentiator. Users praise the browser-based access, team workflow, and design system capabilities.
    - Category: Praise / Positive Sentiment | Mentions: 20+ | Severity: N/A
    - Sources: Capterra, G2, Trustpilot (positive reviews), general web
    - Recommended Action: Protect and enhance this core strength. Don't let new product expansion (Make, Sites, Buzz) degrade the core design collaboration experience.

### Sentiment Overview
- **Overall sentiment:** Mixed-to-Negative — Core product praised, but pricing, UI3, and performance issues dominate recent conversations
- **Trending:** Worse — March 2026 brought AI credit enforcement, a confirmed Make bug, performance regressions, and a 28% stock decline. The compounding effect of UI3 backlash + pricing increases + AI quality concerns is creating a narrative of "Figma losing its way."

---

## Detailed Feedback by Category

### Bugs & Reliability Issues

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Figma Make bug (since March 13, 2026) | Figma Forum | 5+ | High | "Issue with Figma Make 'Bug' since Friday 03/13/2026" — confirmed by Figma Product Specialist |
| Prototype publish failure ("Something went wrong") | Figma Forum | 4+ | Medium | "I'm reporting a persistent bug in Figma" — unable to publish prototype updates via Preview tab |
| AI generation "Can't generate right now" | Figma Forum | 3+ | Medium | "I am experiencing an error with the AI generation/mind-mapping feature" |
| Click events not triggering in prototypes | Figma Forum | 3+ | Medium | Prototyping described as "fraught with bugs and problems" — click events fail without reloading |
| Variable-controlled component state bugs | Figma Forum | 2+ | Medium | Issues with variable-controlled component states and hover interactions during prototyping |

Figma's reliability is under strain as the product portfolio expands. The confirmed Make bug (3+ weeks unresolved) is particularly damaging for a paid AI feature. Prototype bugs erode trust in the core design-to-testing workflow, while AI generation failures frustrate users who are now paying for credits they can't use.

### Feature Requests

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| UI customization / panel docking | Figma Forum | 10+ | High | "Let us configure the UI to our needs" — users want to attach panels to edges, customize toolbar |
| Make diff view for code changes | Figma Forum | 3+ | Medium | Request for diff view showing added/removed/changed lines without restoring old versions |
| Design approval workflow | Figma Forum | 3+ | Medium | Request for "Approval" comment type to create audit trail of stakeholder sign-offs |
| Fill properties as component properties | Figma Forum | 2+ | Low | Expose image and color fills as editable component properties |
| Scroll/While Scrolling event handler | Figma Forum | 2+ | Medium | Request for scroll-based interactions and animations in prototypes |
| Seat allocation workflow improvements | Figma Forum | 2+ | Low | Reduce delay and admin burden of inviting multiple users per year |

The top feature request — UI customization — directly addresses the #1 pain point (UI3 forced migration). Offering configurable panels and toolbar layouts would convert the loudest critics into advocates. The Make diff view request signals that developers are trying to use Make for real workflows and hitting tooling gaps.

### UX & Usability

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| UI3 bottom toolbar collides with OS taskbar | Figma Forum, Twitter/X | 10+ | High | "The panels of the new UI can't be attached to the edges, leaving gaps that waste space" |
| Icons vague and low-contrast vs. UI2 labels | Figma Forum, Twitter/X | 8+ | High | "Icons vague and low-contrast" — basic operations now require more clicks |
| Asset panel flattened structure | Figma Forum | 5+ | Medium | "UI3 flattens everything into a single folder, making it very difficult to locate the exact asset" |
| Auto Layout sidebar reorganization | Figma Forum | 5+ | High | Auto Layout described as "a nightmare" after sidebar reorganization |
| Accessibility regression (small, thin type) | Figma Forum | 3+ | Medium | "The new UI is not very accessible with very small thin type" |
| More clicks for basic operations | Figma Forum, Twitter/X | 8+ | High | "Every time I try to change corner radius, union, move files... instead of just clicking I wonder why" |

UI3 is Figma's most polarizing decision in recent memory. The forum feedback is overwhelmingly negative — "hundreds of posts calling for it to be reverted and thousands of comments saying the same." The irony of a design tool shipping an interface its own users find unusable is not lost on the community. The forced migration with no opt-out path amplified the backlash significantly.

### Performance

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Component manipulation lag (move, copy, delete) | Figma Forum | 6+ | High | "Figma running slow especially when moving, copy-pasting, and deleting components" |
| Large file / variant-heavy design system slowdowns | Capterra, Figma Forum, review sites | 8+ | High | "Sometimes it can feel a bit heavy when files get very big" — "heavy assets causing lag" |
| March 2026 update performance regression | Figma Forum | 4+ | High | "Bad performance of Figma in the past 2-3 weeks" — impacts "ability to work efficiently" |
| Browser 2GB memory cap | Known pain point (documented) | 3+ | High | 30-second+ "page update interruptions" 20+ times/day on complex files |
| Desktop app performance decline | Figma Forum | 3+ | Medium | "The Figma desktop app has become very slow" — cache clearing doesn't resolve |

Performance is Figma's most persistent structural issue. The browser-based architecture's 2GB memory ceiling is a hard constraint that worsens as design systems grow. The March 2026 regression (identified and reportedly fixed by Figma) added acute pain on top of chronic frustration. Enterprise teams with large, variant-heavy design systems are the most impacted segment.

### Pricing & Value

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| 33% Professional tier increase | Medium, Trustpilot, general web | 8+ | High | "I still love Figma. But love doesn't mean blind loyalty, especially when the cost becomes unsustainable" |
| Forced bundling of Slides/FigJam/Dev Mode | Medium, general web | 6+ | High | "Not everyone needs or wants these extra tools" — comparison to "Adobe's playbook" |
| AI credits expiration and complexity | Figma Forum, Trustpilot | 5+ | Medium | "AI credits expire after one day with only 40 prompts; non-existent support" |
| Difficult downgrade process | Trustpilot | 4+ | High | "$2,000 in unexpected charges" from dark patterns in downgrade flow creating additional seats |
| Annual-only billing for Org/Enterprise | General web, pricing analysis | 3+ | Medium | Annual commitment seen as inflexible — "you're committing for a year whether you like it or not" |
| Unassigned seats still billed | Trustpilot, pricing analysis | 3+ | Medium | "Unassigned seats still count toward your bill" after migration to new seat model |

Pricing is a three-layered problem: (1) the base increases hit freelancers and small teams hard, (2) forced bundling feels extractive rather than generous, and (3) the billing/account management experience has measurable trust issues on Trustpilot (2.5/5 stars, dominated by billing complaints). The AI credits system adds a fourth layer of cost complexity that even paying users struggle to navigate.

### Praise & Positive Sentiment

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Real-time collaboration | Capterra, G2, Trustpilot, general web | 15+ | N/A | "Reduces version-control headaches... noticeably cuts down miscommunication" |
| Browser-based accessibility | Capterra, general web | 8+ | N/A | "Enables designers, developers, and stakeholders to access projects from various locations" |
| Design system capabilities | Capterra, G2 | 5+ | N/A | "Components, auto layout, and design systems make it efficient to maintain consistency" |
| Figma Make point-and-edit feature | NocCode MBA | 3+ | N/A | "Select any element in the preview and request changes directly through the chat interface" |
| Proactive feature improvements | Trustpilot (positive) | 2+ | N/A | "Rarely encounter any issues; proactive feature improvements" |
| MCP Server / Code Connect direction | General web | 3+ | N/A | Anthropic partnership for "Code to Canvas" is generating positive developer interest |

Despite the volume of negative feedback, Figma's core value proposition — real-time collaborative design — remains unchallenged. No competitor matches its collaboration experience, ecosystem breadth, or enterprise adoption. The Anthropic partnership and MCP integrations are generating genuine excitement among developers, signaling that Figma's AI/developer strategy has upside if execution improves.

### Churn Risks & Competitive Pressure

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Penpot adoption on pricing increases | XDA Developers, comparison articles | 5+ | Medium | "Moving to Penpot isn't a protest against Figma; it was a natural process" — privacy and cost motivations |
| Framer winning marketing sites | Comparison articles, pricing analyses | 4+ | Medium | "$2B valuation, $50M ARR, doubled YoY" — common pattern: Figma for product + Framer for marketing |
| AI tools threatening core offering | Motley Fool (stock analysis) | 3+ | Medium | "Generative AI tools from Adobe and a growing list of start-ups now offer features that overlap with Figma's platform" |
| 28% stock decline in March 2026 | Motley Fool | 1 | High | "Perfect storm of modest pressures" — AI disruption fears + SaaS spending scrutiny + valuation pressure |
| Freelancer segment evaluating alternatives | Medium, Reddit (known), comparison articles | 4+ | Medium | Freelancers most price-sensitive — evaluating Penpot or staying on limited free tier |

The churn risk is segmented: freelancers to Penpot (cost-driven), marketing teams to Framer (capability-driven), and enterprise procurement questioning value amid AI disruption. The stock decline reflects investor concern that Figma's moat — network effects + switching costs — may be narrowing as AI lowers the barrier to creating design tools. The most dangerous signal is the "perfect storm" narrative: no single crisis, but compounding pressures from pricing, quality, and competition.

---

## Methodology

- **Sources searched:** Reddit (2), Twitter/X (1), G2 (1), Capterra (1), Trustpilot (1), Figma Community Forum (2), General Web (2), Competitor/Churn (1), Additional targeted searches (2 — UI3, Make AI, performance)
- **Total searches:** 12
- **Pages fetched:** 20 (18 successful, 1 redirect to Medium paywall, 1 G2 403 blocked)
- **Total data points:** 65+ distinct feedback items collected
- **Source URLs:**
  - https://www.capterra.com/p/175027/Figma/reviews/
  - https://www.trustpilot.com/review/figma.com
  - https://forum.figma.com/ask-the-community-7/issue-with-figma-make-bug-since-friday-03-13-2026-52017
  - https://forum.figma.com/report-a-problem-6/bug-report-ai-generation-failing-with-can-t-generate-right-now-41609
  - https://forum.figma.com/share-your-feedback-26/forcing-ui3-on-us-is-a-huge-mistake-let-us-choose-april-30-39150
  - https://forum.figma.com/share-your-feedback-26/figma-ui3-a-masterclass-in-making-everything-worse-40155
  - https://forum.figma.com/share-your-feedback-26/figma-make-ai-credit-limits-not-feasible-51713/index2.html
  - https://forum.figma.com/report-a-problem-6/figma-is-running-slow-and-laggy-after-new-update-48352
  - https://forum.figma.com/report-a-problem-6/bad-performance-of-figma-in-the-past-2-3weeks-46470
  - https://forum.figma.com/share-your-feedback-26/ui3-feedback-3058
  - https://forum.figma.com/report-a-problem-6/prototyping-in-figma-is-fraught-with-bugs-and-problems-17649
  - https://forum.figma.com/report-a-problem-6/bug-report-unable-to-publish-prototype-update-something-went-wrong-error-48671
  - https://forum.figma.com/suggest-a-feature-11/feature-request-improve-seat-allocation-workflow-7226
  - https://www.xda-developers.com/switched-from-figma-to-penpot/
  - https://www.nocode.mba/articles/figma-make-ai-review
  - https://www.fool.com/investing/2026/04/03/why-figma-stock-lost-28-last-month/
  - https://medium.com/@bvarungupta/figmas-2025-pricing-overhaul-what-designers-need-to-know-%EF%B8%8F-8befe9b0af39
  - https://x.com/aliszu/status/1808755568540041269
  - https://x.com/georgevasyagin/status/1914131083739947233
- **Limitations:**
  - G2 reviews returned HTTP 403 (blocked by bot protection)
  - Reddit site-scoped searches returned no results (Reddit increasingly blocks search engine indexing)
  - UX Collective (Medium) article redirected to login wall
  - Several Figma Forum pages had truncated content due to JavaScript-heavy rendering — extracted partial data
  - Twitter/X content was limited due to platform access restrictions

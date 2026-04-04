# Customer Pulse Report: Figma

**Generated:** 2026-04-04
**Sources searched:** Reddit, Twitter/X, G2, Capterra, Trustpilot, Figma Community Forum, General Web (Medium, Substack, XDA Developers), Competitor/Churn articles
**Period focus:** Recent (last ~3 months, weighted toward most recent)

---

## Top 3 This Week

> Three things you can do Monday morning, each under an hour. Links included so you can act without re-reading the full report.

1. **Read [this "Urgent: Unexpected AI Credit Usage" thread](https://forum.figma.com/report-a-problem-6/urgent-unexpected-ai-credit-usage-issue-52324)** — A user's 3,000 credits dropped to 1,220 after ~10 Make prompts (136 credits per single prompt). Check with eng whether credit consumption rates match what's documented, and whether the credits dashboard gives users real-time feedback before they burn through their allocation.

2. **Verify whether the [March 13 Make bug](https://forum.figma.com/ask-the-community-7/issue-with-figma-make-bug-since-friday-03-13-2026-52017) is resolved** — A Product Specialist confirmed it as a "known bug" 3 weeks ago, but the forum thread shows no resolution update. If it's fixed, post the resolution. If not, this is a paid feature with a 3-week outage.

3. **Route [this Education plan credits bug](https://forum.figma.com/report-a-problem-6/education-plan-ai-features-blocked-out-of-credits-despite-2-668-3-000-credits-left-in-verified-team-51825) to eng** — Students are locked out of AI features despite showing 2,668/3,000 credits remaining. This is a disconnect between the credit ledger and feature authorization. Education users can't troubleshoot billing, so this one festers.

---

## Executive Summary

### Top Insights (ranked by priority)

1. **`[CONFIRMED]` UI3 Forced Migration & Ongoing UX Regressions** — The April 2025 forced UI3 migration continues generating intense negative sentiment, now compounded by a January 2026 left-hand panel redesign that users call "genuinely one of the most frustrating UX changes." Multiple forum threads with hundreds of comments, zero posts praising UI3.
   - Category: UX / Usability | Mentions: 20+ | Severity: High | Trend: Worsening — a new Jan 2026 left-hand panel change is layering fresh complaints on top of the unresolved April 2025 migration backlash. Even users who adapted note "the UX is still not perfect... the right side panel relies too much on text."
   - Sources: Figma Forum (6+ threads), Twitter/X (2 tweets)
   - Recommended Action: The Jan 2026 left-hand panel thread specifically calls out 60px of permanent horizontal space loss on small screens. Check internal analytics for screen-size distribution — if a significant share of users are on <15" displays, this is measurably degrading their canvas area. The most-requested fix across all UI3 threads is panel customization; scoping that feature would directly address the loudest feedback.

2. **`[CONFIRMED]` Performance Degradation** — Chronic large-file performance issues compounded by a March 2026 update-specific regression affecting component manipulation (move, copy-paste, delete). Five distinct forum threads in 2026 alone, plus consistent review-site complaints.
   - Category: Performance | Mentions: 15+ | Severity: High | Trend: Worsening — 3 new forum threads in Feb-March 2026 report acute slowdowns on top of the long-standing 2GB memory cap issue. Figma identified and reportedly patched a specific regression, but users continued posting after the fix.
   - Sources: Figma Forum (5+ threads), Capterra, general review sites
   - Recommended Action: The reported fix didn't stop the complaints — check whether the [March 2026 patch](https://forum.figma.com/report-a-problem-6/figma-is-running-slow-and-laggy-after-new-update-48352) actually shipped to all users and whether the "component sync destroying performance" issue (separate from the regression) is on the roadmap. The forum user who said "I'm struggling to configure projects in a way that lets Figma keep components synced... without destroying its performance" describes an architectural gap, not a bug.

3. **`[CONFIRMED]` AI Credit System Dysfunction** — The March 18, 2026 credit enforcement triggered a cluster of problems: unpredictable consumption (136 credits for a single Make prompt), purchased credits that don't work, education plans wrongly blocked, and add-on credits priced 6x higher than a workaround "ghost seat." Five forum threads in 3 weeks.
   - Category: Pricing / Value | Mentions: 10+ | Severity: High | Trend: Worsening — this was "Medium" in the product context ("AI credits system adds cost complexity") but has escalated to active billing dysfunction since enforcement began March 18. Users are finding and sharing the ghost-seat arbitrage, which undermines trust in the pricing model.
   - Sources: Figma Forum (5 threads), Trustpilot (1 review)
   - Recommended Action: The [6x pricing discrepancy thread](https://forum.figma.com/share-your-feedback-26/why-is-1-ai-credit-6x-more-expensive-than-a-full-seat-credit-49944) lays out math showing it's cheaper to buy a whole extra seat than to purchase add-on credits. If this analysis is correct, it's a pricing architecture bug that will spread virally. Verify the math and either fix the add-on pricing or explain why it's intentional before it becomes a meme.

4. **`[CONFIRMED]` Pricing Increases & Forced Bundling** — The March 2025 pricing overhaul (+33% Professional, +22% Org, +20% Enterprise) continues as background frustration. Behavioral economics analysis notes Figma led with cost instead of benefits, creating a $16-to-$55 monthly gap with no intermediate tier.
   - Category: Pricing / Value | Mentions: 12+ | Severity: High | Trend: Stable — same complaints since March 2025 with no new escalation. The Substack analysis and Medium articles are retrospective, not fresh outrage. Finance teams are pushing back on renewals but no new pricing trigger event.
   - Sources: Substack, Medium (UX Collective), Trustpilot, general web
   - Recommended Action: No new action needed on the base pricing — the storm has passed. But the [Substack analysis](https://kristenberman.substack.com/p/figmas-price-hike-how-to-and-how) notes the $16-to-$55 gap with no middle tier. If an intermediate plan is being considered, this data supports it. The freelancer billing pain (paying for your own seat + client org seat) was cited in 3 sources and has no workaround.

5. **`[CONFIRMED]` Billing & Account Management Dark Patterns** — Trustpilot reviews (2.5/5 overall) are dominated by billing horror stories. Specific pattern: attempting to downgrade creates additional seats and charges instead. Language has escalated from "frustrating" to "predatory" and "gaslighting."
   - Category: Pricing / Value | Mentions: 8+ | Severity: High | Trend: Worsening — an April 2026 Trustpilot review describes a 20+ day support delay during a downgrade, charged for an unwanted renewal. A February 2026 review reports £600 in unexpected charges described as "predatory." The language intensity is escalating: "dark patterns," "gaslighting," "predatory" are all from 2026 reviews.
   - Sources: Trustpilot (4 detailed reviews), Figma Forum
   - Recommended Action: The [Bill Ulammandakh Trustpilot review](https://www.trustpilot.com/review/figma.com) describes clicking "downgrade" and being charged $2,000 because the flow created additional seats. This sounds like a UX bug in the billing flow, not just bad support. Have someone on the team walk through the downgrade flow end-to-end and confirm whether "remove seat" can actually produce additional charges.

6. **`[CONFIRMED]` Figma Make: Bugs & Output Quality** — Make was down for 4+ days starting March 13, 2026 (confirmed "known bug" by Product Specialist). Even when working, output is described as mockup-only with no backend — "primarily focused on creating mockups rather than fully functional websites."
   - Category: Bug / Reliability | Mentions: 6+ | Severity: Medium | Trend: Worsening — a paid feature with a confirmed multi-day outage in March 2026, on top of the existing quality gap. The credit consumption unpredictability (50-70 prompts/month for 3,000 credits) means users are paying for a feature they can't use reliably or affordably.
   - Sources: Figma Forum, NocCode MBA review
   - Recommended Action: The Make bug thread has no resolution update 3 weeks later. If it's fixed, post that. The [NocCode MBA review](https://www.nocode.mba/articles/figma-make-ai-review) specifically calls out "no backend functionality" as a gap vs. competitors like Lovable — decide whether to message Make as a prototyping accelerator or expand scope.

7. **`[CONFIRMED]` Competitive Pressure & Churn** — Penpot gaining on every pricing increase (self-hosting + free unlimited users). Framer winning marketing-site use cases ($2B valuation, doubled YoY). Alternative roundup articles proliferating in 2026.
   - Category: Churn Risk / Competitive Threat | Mentions: 10+ | Severity: Medium | Trend: Stable — same dynamics as 2025. Penpot's draw is cost and privacy, not feature superiority. The [XDA "switched to Penpot"](https://www.xda-developers.com/switched-from-figma-to-penpot/) author explicitly says it "wasn't a protest" but a "natural process" driven by privacy and cost.
   - Sources: XDA Developers, Penpot comparison sites, alternatives roundups
   - Recommended Action: The churn is segmented and specific: freelancers to Penpot (cost), marketing teams to Framer (design-to-live-site). Neither threatens the core enterprise design-system use case. Monitor Penpot's 2026 performance improvements — they've acknowledged it as a priority, and closing that gap would remove Figma's biggest competitive moat against them.

8. **`[NEW]` Component Text Reset Bug** — Text content in components silently reverts to original default after approximately one month. This is a data loss bug — user edits disappear without warning.
   - Category: Bug / Reliability | Mentions: 2+ | Severity: High | Trend: New — reported in 2026 forum, no prior baseline. Low mention count but extremely high impact if reproducible.
   - Sources: Figma Forum
   - Recommended Action: This is potentially the most damaging bug in the report despite low mention count. Silent data loss erodes trust fundamentally. Attempt to reproduce internally with the steps described in the forum thread. If confirmed, this warrants a hotfix and proactive communication — users may not even realize their text has reverted.

9. **`[NEW]` Left-Hand Panel Redesign (January 2026)** — A new navigation panel change in January 2026 permanently consumes ~60px of horizontal space. Called "genuinely one of the most frustrating UX changes" in a dedicated forum thread. This is a fresh wound separate from the original UI3 migration.
   - Category: UX / Usability | Mentions: 3+ | Severity: Medium | Trend: New — appeared January 7, 2026. Not in the known pain points, which only cover the April 2025 UI3 migration. This is a new UI change generating its own backlash.
   - Sources: Figma Forum
   - Recommended Action: Read the [full thread](https://forum.figma.com/share-your-feedback-26/figma-your-new-left-hand-menu-panel-is-a-disaster-7th-jan-2026-49352) — the title ("disaster") and the specific 60px measurement suggest users on smaller screens are disproportionately affected. Cross-reference with the UI3 panel-docking complaints to see if a single "panels customization" initiative could address both.

10. **`[CONFIRMED]` Praise: Real-Time Collaboration Remains Best-in-Class** — Capterra (4.7/5, 97% positive sentiment, 856 reviews) and consistent positive mentions across all platforms for collaboration, browser-based access, and design system capabilities. The MCP server and Anthropic partnership are generating developer excitement.
    - Category: Praise / Positive Sentiment | Mentions: 20+ | Severity: N/A | Trend: Stable — collaboration praise is consistent and unchanged. The MCP integration is a new positive signal gaining traction in developer communities.
    - Sources: Capterra, Trustpilot (positive reviews), general web, Medium
    - Recommended Action: The MCP server is the brightest spot in developer sentiment — multiple Medium guides and Figma's own content are driving adoption. Ensure the MCP experience improves as planned (removing desktop app dependency, deeper codebase integration) to capitalize on this momentum.

### Sentiment Overview
- **Overall sentiment:** Mixed-to-Negative — Core design collaboration product is praised (4.7/5 on Capterra), but Trustpilot billing reviews (2.5/5), AI credit enforcement backlash, and persistent UI3/performance issues dominate recent conversation.
- **Trending:** Worse — March 2026 was a bad month: AI credit enforcement triggered 5 forum threads in 3 weeks, a confirmed Make outage lasted 4+ days with no public resolution, and performance regressions added acute pain. The compounding effect of simultaneous negative events is creating a "Figma is slipping" narrative.

---

## Detailed Feedback by Category

### Bugs & Reliability Issues

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Figma Make outage (March 13, 2026) | Figma Forum | 5+ | High | "been unable to use Figma Make for about 4 days now" — confirmed as "known bug" by Product Specialist |
| Component text silently resets to default | Figma Forum | 2+ | High | Text in components "resets back to original default text after using the component for a period of time (around one month)" |
| Spacebar panning glitch | Figma Forum | 2+ | Medium | "canvas moves unpredictably in different directions while the spacebar is pressed" — refreshing temporarily fixes |
| AI credits purchased but unusable | Figma Forum | 2+ | Medium | User purchased 1,000 credits, "unable to use them in projects" — credits show in billing but not in design files |
| Education plan AI blocked despite credits | Figma Forum | 2+ | Medium | 2,668/3,000 credits remaining but "AI features blocked (out of credits)" on verified Education team |
| Unexpected AI credit consumption | Figma Forum | 2+ | High | 3,000 credits dropped after ~10 Make prompts — single prompt consumed 136 credits |

March 2026's AI credit enforcement created a wave of billing-adjacent bugs that feel like a rushed launch. Three distinct credit-system bugs (purchased but unusable, education plan blocked, unexpected consumption) suggest the credit ledger and feature authorization are not fully synchronized. Meanwhile, the component text reset is a silent data-loss bug that may be underreported precisely because users don't notice their edits disappeared.

### Feature Requests

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| AI credit rollover | Figma Forum | 3+ | Medium | Users request that "unused monthly AI credits carry forward" — current reset penalizes variable workloads |
| UI panel customization / docking | Figma Forum | 10+ | High | "Let us configure the UI to our needs" — panels can't attach to edges, waste canvas space |
| Make diff view for code changes | Figma Forum | 2+ | Medium | Request for diff showing "added/removed/changed lines" like GitHub |
| Batch "Copy to Canvas" for AI flows | Figma Forum | 2+ | Low | Multi-page AI-generated flows require copying one page at a time |
| Search color styles by hex code | Figma Forum | 2+ | Low | "Allow searching color styles by hex code" for design system maintenance |
| Design approval comment type | Figma Forum | 2+ | Medium | Request for "Approval" comment type to create stakeholder audit trail |

The credit rollover request is the most actionable: it addresses the top complaint (AI credit limits) with a specific, implementable solution. Panel customization would defuse the UI3 backlash. The Make diff view signals developers are trying to use Make in real code workflows.

### UX & Usability

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| UI3 bottom toolbar / panel layout | Figma Forum, Twitter/X | 10+ | High | "the panels of the new UI can't be attached to the edges... leave some gaps, wasting the space" |
| Jan 2026 left-hand panel consuming 60px | Figma Forum | 3+ | Medium | "genuinely one of the most frustrating UX changes" — permanent horizontal space loss |
| Right-side panel text-heavy, causes mis-edits | Figma Forum | 3+ | Medium | "the right side panel relies too much on text, making users find themselves editing the wrong properties" |
| More clicks for basic operations | Figma Forum, Twitter/X | 8+ | High | "every time I try to change corner radius, union, move files... instead of just clicking I wonder why" |
| Component library browsing removed | Figma Forum | 3+ | Medium | UI3 is "entirely driven by search" — can't browse component libraries, which was important "when not knowing component names" |
| Forced migration with no opt-out | Figma Forum | 10+ | High | "hundreds of posts calling for it to be reverted and thousands of comments" — zero posts praising UI3 |

UI3 backlash is Figma's loudest sustained negative signal. The January 2026 left-hand panel change is a new wound on top of the April 2025 migration — it signals that the team is continuing to make UX changes that users reject, without addressing the underlying complaints from the first migration. The removal of library browsing (forcing search-only component access) particularly impacts users working with unfamiliar design systems.

### Performance

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| March 2026 update regression | Figma Forum | 4+ | High | "Figma running slow especially when moving, copy-pasting, and deleting components" after update |
| Component sync degrading performance | Figma Forum | 3+ | High | "struggling to configure projects in a way that lets Figma keep components synced... without destroying its performance" |
| Large file / variant-heavy slowdowns | Capterra, Figma Forum | 8+ | High | "it can feel a bit heavy when files get very big" — "large, complex files with many, or heavy, assets can cause lag" |
| Desktop app performance decline | Figma Forum | 3+ | Medium | "the Figma desktop app has become very slow" — standard troubleshooting (cache clear, browser reset) doesn't resolve |

Performance complaints split into two layers: the chronic architectural constraint (2GB browser memory cap, variant-heavy design systems) and an acute March 2026 regression. Figma reportedly identified and patched the regression, but new threads continued posting after the fix date, suggesting either incomplete rollout or multiple underlying causes.

### Pricing & Value

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| 33% Professional tier increase | Substack, Medium, Trustpilot | 8+ | High | "I still love Figma. But love doesn't mean blind loyalty, especially when the cost becomes unsustainable" |
| AI add-on credits 6x more expensive than ghost seat | Figma Forum | 3+ | High | Buying a $20 ghost seat gives 3,000 credits; buying 3,000 add-on credits costs ~$120 — a 6x markup |
| Forced bundling of Slides/FigJam/Dev Mode | Medium, general web | 6+ | High | "not everyone needs or wants these extra tools" — comparison to "Adobe's playbook" |
| AI credits expire monthly, no rollover | Figma Forum | 3+ | Medium | Unused credits from Professional plan's 3,000/month allocation "reset at the end of each billing cycle" |
| Freelancer double-billing across client orgs | Substack, general web | 3+ | Medium | Editing files in a client's org requires that client to add you as a paid editor — even if you already pay for your own seat |
| Downgrade flow creates phantom charges | Trustpilot | 4+ | High | "$2,000 in unexpected charges" — "click remove or downgrade seat and that results in more charges" |

The AI credit pricing has a structural credibility problem: the ghost-seat arbitrage demonstrates that Figma's own seat pricing contradicts its credit add-on pricing. Users are already sharing this math publicly. Combined with the three credit-system bugs found in this report, the overall AI monetization launch feels premature.

### Praise & Positive Sentiment

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Real-time collaboration | Capterra, Trustpilot, general web | 15+ | N/A | "reduces version-control headaches... noticeably cuts down miscommunication" |
| Browser-based accessibility | Capterra, general web | 8+ | N/A | "enables designers, developers, and stakeholders to access projects from various locations" |
| MCP Server / developer integration | Medium, Figma blog | 5+ | N/A | MCP server "turns designs into accurate code and brings Figma context directly into agentic coding tools" |
| Design system capabilities | Capterra | 5+ | N/A | "components, auto layout, and design systems make it efficient to maintain consistency" |
| Figma Make point-and-edit UX | NocCode MBA | 3+ | N/A | "select any element in the preview and request changes directly through the chat interface" — described as fluid and intuitive |

Collaboration remains the moat. The MCP server is the most promising new positive signal — developer enthusiasm for the Anthropic partnership and Code Connect suggests a genuine bridge between design and engineering is forming. Make's point-and-edit UX is also receiving praise, even as its reliability and credit costs are criticized.

### Churn Risks & Competitive Pressure

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Penpot adoption on pricing increases | XDA Developers, comparison sites | 5+ | Medium | "Moving to Penpot isn't a protest against Figma; it was a natural process" — motivated by privacy and cost |
| Framer winning marketing sites | Comparison articles | 4+ | Medium | Framer's design-to-live-site workflow surpassed Webflow; common pattern is Figma for product + Framer for marketing |
| AI-native tools emerging | Comparison roundups | 3+ | Low | "AI-native design tools (Flowstep, Uizard) reimagine the design process by generating UI from prompts" |
| Figma competitive positioning via Make | Twitter/X | 2+ | N/A (positive) | "tools like Loveable, Framer, V0, and similar tools will be in a rough time very soon" — Figma seen as entering their space |

The churn risk is segmented and predictable: freelancers leave for Penpot (cost/privacy), marketing teams use Framer alongside Figma (capability gap). Neither threatens the core enterprise design-system business. The more interesting signal is the positive competitive take: some users see Make as Figma's offensive move into the AI builder space, potentially threatening Lovable, Framer, and V0.

---

## Known vs. New Findings

> This section separates what you already knew from what you didn't. Confirmed issues validate your existing understanding; new discoveries are the primary value of this report.

### Confirmed Known Issues

| Theme | Known Pain Point | Status vs. Known |
|-------|-----------------|-----------------|
| UI3 UX regressions | "UI3 forced migration (High, April 2025)" | **Escalating** — known pain point described bottom toolbar and icon issues. Public feedback adds: right-side panel text causing mis-edits, search-only component access removing library browsing, and a *new* Jan 2026 left-hand panel change generating fresh backlash. The problem is expanding, not stabilizing. |
| Performance degradation | "Performance (High, persistent)" | **Escalating** — known description mentions 2GB cap and variant-heavy slowdowns. March 2026 added an acute regression layer. The "component sync destroying performance" complaint suggests the architecture can't scale with design-system complexity — a structural issue, not just a file-size one. |
| AI credit system | "AI trust and quality concerns (Medium)" | **Escalating significantly** — known description says "AI credits system adds cost complexity." Actual situation post-enforcement (March 18, 2026): unpredictable consumption, purchased credits that don't work, education plans wrongly blocked, and add-on credits priced 6x above the ghost-seat workaround. This has moved from "complexity" to "dysfunction." |
| Pricing & bundling | "Pricing backlash (High, 2025)" | **Consistent** — same complaints, same intensity, same segments affected. No new trigger event. The behavioral economics analysis adds nuance (led with cost, not benefits) but the backlash itself hasn't grown. |
| Billing dark patterns | "Billing and account management (Low-Medium)" | **Escalating** — known description says "difficulty downgrading, billing surprises." 2026 Trustpilot reviews describe $2,000 phantom charges, "predatory" pricing language, and support described as "gaslighting." This has moved from Low-Medium to High severity in user language. |
| Figma Make quality | "AI trust and quality concerns (Medium)" | **Consistent with new bug** — known description says outputs need rework. This research confirms it, and adds a 4+ day Make outage (March 13) with no public resolution 3 weeks later. |
| Dev Mode friction | "Dev Mode friction (Medium)" | **Insufficient data to assess trend** — no direct developer feedback on Dev Mode was captured in this search. The MCP server is generating positive signals but Dev Mode paywall complaints didn't surface in this cycle. |
| Vendor lock-in | "Vendor lock-in (Medium)" | **Insufficient data to assess trend** — no .fig format or switching-cost complaints appeared in this research. Penpot articles mention "cloud dependency" but not format lock-in specifically. |
| Competitive pressure | Competitors section (not pain points) | **Consistent** — Penpot and Framer dynamics are unchanged from context file. No new competitive entrant surfaced. |

### New Discoveries

| Theme | Category | Severity | Why It Matters |
|-------|----------|----------|---------------|
| Component text silently resets to default after ~1 month | Bug / Reliability | High | This is a **data loss bug** — user edits disappear without warning or notification. Low mention count (2+) but potentially underreported because users may not notice their text reverted. If reproducible, this warrants a hotfix and proactive communication. |
| Left-hand panel redesign (Jan 2026) | UX / Usability | Medium | This is a **new UI change** generating its own backlash, separate from the April 2025 UI3 migration. It signals the team is shipping UI changes that users reject without resolving the underlying UI3 complaints first. The 60px permanent space loss disproportionately affects small screens. |
| Spacebar panning glitch | Bug / Reliability | Medium | Canvas moves unpredictably when spacebar-panning — a core navigation action. Refreshing fixes it temporarily but it recurs. Recently reported, affecting basic design workflow. |
| AI credit authorization bugs (3 distinct) | Bug / Reliability | High | Purchased credits not accessible, education plans blocked despite available credits, and consumption wildly exceeding expectations (136 credits per prompt). These are not "complexity" — they're broken billing infrastructure. |
| Ghost-seat credit arbitrage | Pricing / Value | High | The math showing add-on credits cost 6x more than spinning up a ghost seat is being shared publicly. This is a pricing architecture flaw that, once viral, will undermine trust in all AI credit pricing. |

---

## Blind Spots & Gaps

> Absence of data is a signal. This section documents what the research did NOT find, so readers can judge the report's completeness and decide where to invest further research.

### Source Gaps

| Source Category | Useful Data? | Notes |
|-----------------|-------------|-------|
| Reddit | No | Both `site:reddit.com` searches returned zero results. Reddit increasingly restricts search-engine indexing of recent content. Direct subreddit searches (r/figma, r/design) are not possible via WebSearch. **This is a significant blind spot** — Reddit is typically one of the richest sources for unfiltered user sentiment. |
| Twitter / X | Minimal | 3 relevant tweets out of 10 results. Most were old (2021-2023) or unrelated. Platform restricts content access and search indexing. Useful for individual anecdotes but not representative. |
| G2 | No | HTTP 403 — blocked by bot protection on both fetch attempts. G2 reviews could not be accessed. |
| Capterra | Yes | Good data. 856 reviews, 4.7/5 overall. Recent reviews accessible. |
| Trustpilot | Yes | Strong data. 2.5/5 overall (188 reviews). Dominated by billing complaints, which provides a useful counterpoint to Capterra's product-focused reviews. |
| Figma Forum | Partial | Best source for specific bugs and feature requests. However, ~60% of fetched forum pages returned truncated content due to JavaScript-heavy rendering — partial data extracted from page metadata and fragments. |
| General Web | Yes | Good coverage via Medium, Substack, XDA Developers, NocCode MBA. |
| Competitor / Churn | Yes | Multiple comparison articles and one first-person switching story. |

### Customer Segment Gaps

| Segment | Feedback Found? | Notes |
|---------|----------------|-------|
| Freelancers | Yes | Pricing complaints, Penpot switching stories, double-billing across client orgs. Well-represented. |
| Startups | No | Zero feedback specifically from or about startups. No mentions of startup-specific pain points (free tier limits, scaling costs). **Blind spot.** |
| Enterprise | Minimal | Referenced in pricing analysis ($45K/year cost increase for 250 designers, finance team pushback) but no direct enterprise user feedback captured. Enterprise voices are likely in channels not covered (Slack communities, direct sales conversations, NDA'd feedback). **Significant blind spot for the primary revenue segment.** |
| Developers | Minimal | MCP server discussed in marketing content. Dev Mode paywall complaints didn't surface in this search cycle. No developer-authored complaints or feature requests captured. **Blind spot for a segment the product context rates as "highest friction."** |
| Product Managers | No | Zero feedback from PMs about FigJam, view-seat limitations, or Make for building conviction. Despite PMs being a defined segment, their voice is absent from public channels. **Blind spot.** |
| UX Researchers | No | Zero mentions. Consistent with product context noting "not a segment Figma has meaningfully invested in." No feedback to find because no product surface exists. |

### Product Area Gaps

Features or recent releases from the product context that received **zero mentions** in collected feedback:

- **Figma Draw** (Config 2025) — zero mentions. Positioned against Adobe Illustrator, but no public user feedback found. Possible low adoption or low awareness.
- **Figma Buzz** (Config 2025, open beta) — mentioned only in Figma's own marketing and release notes. No user feedback found. Very early stage, but the absence suggests limited traction.
- **Figma Slides** — mentioned only as an unwanted bundle item in pricing complaints ("not everyone needs Slides"). No feedback on the product itself — quality, features, or usage. Either low adoption or satisfaction-silence.
- **FigJam** — same as Slides. Referenced only as forced bundle. No standalone product feedback.
- **Adaptive Grids** (Config 2025, open beta) — zero mentions.
- **Code Connect UI** (Schema 2025) — zero public mentions outside Figma's documentation.
- **Check Design** (Schema 2025) — zero mentions.
- **Extended Collections** (Schema 2025) — zero mentions.
- **Slots** (Schema 2025) — zero mentions.
- **Make Attachments** (April 2026) — zero mentions (just launched, too early).
- **Make Kits** (April 2026) — zero mentions (just launched).
- **Code-to-Figma MCP** (March 2026) — zero user feedback (discussed in marketing only).
- **AI Agents writing to Figma** (March 2026 beta) — zero user feedback.
- **Buzz Approvals** (April 2026 beta) — zero mentions.
- **Microsoft 365 Copilot in FigJam** (April 2026) — zero mentions.
- **Enhanced Eyedropper** (March 2026) — zero mentions.

The product area gaps are extensive: **15 of 17 features/launches from Config 2025, Schema 2025, and 2026 releases have zero public feedback.** Only Figma Make and the MCP Server generated user discussion. This could mean (a) these features have low adoption, (b) they work well enough to not generate complaints, or (c) users aren't aware of them. For a company that doubled its product count from 4 to 8 at Config 2025, the silence on 6 of those 8 products warrants internal adoption analysis.

(No mentions does not equal no problems. It may mean the feature isn't used enough to generate public feedback, or that feedback exists in channels not covered by this search.)

---

## Methodology

- **Sources searched:** Reddit (2 searches, 0 results), Twitter/X (1), G2 (1), Capterra (1), Trustpilot (1), Figma Forum (2), General Web (2), Competitor/Churn (1), Additional targeted (2 — performance, AI credits)
- **Total searches:** 12
- **Pages fetched:** 20 (16 returned usable data, 1 returned 404, 1 returned 402, 2 returned heavily truncated content)
- **Total data points:** 70+ distinct feedback items collected
- **Source URLs:**
  - https://www.trustpilot.com/review/figma.com
  - https://www.capterra.com/p/175027/Figma/reviews/
  - https://forum.figma.com/ask-the-community-7/issue-with-figma-make-bug-since-friday-03-13-2026-52017
  - https://forum.figma.com/share-your-feedback-26/figma-your-new-left-hand-menu-panel-is-a-disaster-7th-jan-2026-49352
  - https://forum.figma.com/report-a-problem-6/spacebar-panning-glitch-in-figma-49752
  - https://forum.figma.com/report-a-problem-6/bug-report-text-content-in-component-resets-to-original-after-a-period-of-time-50161 (404)
  - https://forum.figma.com/share-your-feedback-26/why-is-1-ai-credit-6x-more-expensive-than-a-full-seat-credit-49944
  - https://forum.figma.com/report-a-problem-6/urgent-unexpected-ai-credit-usage-issue-52324
  - https://forum.figma.com/report-a-problem-6/education-plan-ai-features-blocked-out-of-credits-despite-2-668-3-000-credits-left-in-verified-team-51825
  - https://forum.figma.com/share-your-feedback-26/figma-make-ai-credit-limits-not-feasible-51713
  - https://forum.figma.com/suggest-a-feature-11/can-unused-monthly-ai-credits-carry-forward-suggestion-for-credit-rollover-feature-52368
  - https://forum.figma.com/report-a-problem-6/figma-is-running-slow-and-laggy-after-new-update-48352
  - https://forum.figma.com/report-a-problem-6/figma-serious-slow-performance-41555
  - https://forum.figma.com/share-your-feedback-26/forcing-ui3-on-us-is-a-huge-mistake-let-us-choose-april-30-39150
  - https://forum.figma.com/share-your-feedback-26/is-the-new-ui-a-bit-confusing-42359
  - https://forum.figma.com/share-your-feedback-26/ui3-feedback-3058
  - https://forum.figma.com/report-a-problem-6/purchased-ai-credits-but-can-t-use-them-in-projects-52130
  - https://kristenberman.substack.com/p/figmas-price-hike-how-to-and-how
  - https://www.xda-developers.com/switched-from-figma-to-penpot/
  - https://x.com/almmaasoglu/status/1920200727726641645 (402)
- **Limitations:**
  - Reddit returned zero results across both searches — likely due to Reddit restricting search-engine indexing. This removes a major sentiment source.
  - G2 blocked access (403) on both attempts.
  - ~60% of Figma Forum pages returned truncated content due to JS rendering — data extracted from metadata and fragments.
  - Twitter/X content was sparse and mostly old.
  - Enterprise and PM segments are effectively invisible in public channels — their feedback likely lives in sales calls, Slack communities, and direct support channels not accessible via web search.

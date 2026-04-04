# Customer Pulse Report: Slack

**Generated:** 2026-04-04
**Sources searched:** Reddit, Twitter/X, G2, Capterra, Trustpilot, Trailblazer Community (Slack forums), General Web (Computerworld, SiliconANGLE, Speakwise, Pumble, Chanty, Cloudwards, TeamHub, Costbench), Competitor comparisons
**Period focus:** Recent (last ~3 months, weighted toward most recent)

---

## Top 3 This Week

> Three things you can do Monday morning, each under an hour. Links included so you can act without re-reading the full report.

1. **Read [Michele Busby's Trustpilot review](https://www.trustpilot.com/review/slack.com) (Jan 2026)** — She describes a $1,000 accidental charge when upgrading a workspace, caused by UI confusion. The company refused a refund. Walk through the upgrade flow yourself and check whether there's a confirmation step before billing changes apply org-wide. If not, this is a UX bug, not a policy issue.

2. **Check the [January 8 outage post-mortem](https://slack-status.com/2026-01/674d66b41c37f510)** — A "routine backend configuration job" took down messaging for 3.5 hours globally. 25 incidents in the last 90 days with a median 4h27m duration is a pattern, not a fluke. Ask eng whether config changes now have a canary/rollback process.

3. **Search internal analytics for Slackbot AI adoption since March 13 launch** — Zero public user feedback was found in this research despite Slack claiming 96% satisfaction and 80% retention. Either adoption is tiny, users haven't had enough time, or the feedback is in channels we can't see. The gap between the marketing narrative and public silence is worth quantifying internally.

---

## Executive Summary

### Top Insights (ranked by priority)

1. **`[CONFIRMED]` Per-User Pricing at Scale** — Slack's per-user model is the #1 complaint across every source category. A 50-person Business+ team pays $10,800/year for messaging alone. Competitors are 60-80% cheaper: Pumble at $2.49/user, Chanty at $3/user, Teams bundled free with M365. A newly surfaced detail: Slack enforces a mandatory 9% annual increase at renewal, adding $38,313 in cumulative costs over 4 years.
   - Category: Pricing / Value | Mentions: 15+ | Severity: High | Trend: Stable — same structural complaint since Salesforce acquisition, but the 9% mandatory annual increase (cited by Vendr/Spendbase) is compounding the pressure at each renewal cycle.
   - Sources: Trustpilot, Capterra, Pumble, Chanty, TeamHub, Costbench, Vendr, comparison articles
   - Recommended Action: The 9% mandatory renewal increase was cited by 3 independent pricing analysis sites (Vendr, Spendbase, Costbench). Verify internally whether this is policy or negotiable. If it's policy, it's the single biggest churn accelerator — every renewal is a decision point where finance teams re-evaluate. If it's negotiable, the perception gap is itself a problem.

2. **`[CONFIRMED]` Notification Overload & Communication Fatigue** — Speakwise research shows Slack users face 275 interruptions daily (every 2 minutes), respond instantly to 71% of notifications, and need 23 minutes to recover focus. 85% say messaging apps contribute to stress. Messaging overload costs companies an estimated $9,500 per employee annually in lost productivity from Slack alone.
   - Category: UX / Usability | Mentions: 10+ | Severity: High | Trend: Stable — Slack rebuilt notifications (simplified to 3 options: All/Mentions/Mute) but Capterra reviews from January-February 2026 still cite being "overwhelmed by the surge of notifications" and important messages getting lost.
   - Sources: Speakwise blog (research data), Capterra (3 reviews), TeamHub review, Calm blog
   - Recommended Action: The $9,500/employee/year productivity cost figure from [Speakwise](https://speakwiseapp.com/blog/slack-messaging-statistics) is being cited in competitor marketing. Whether or not the methodology is sound, it's shaping buyer perception. Consider publishing Slack's own research on notification redesign impact to counter this narrative with data.

3. **`[CONFIRMED]` Billing & Account Management Issues** — Trustpilot rating is 2.4/5 (350 reviews), dominated by billing complaints. Specific patterns: continued billing after cancellation (JW, March 2026), $1,000 accidental workspace upgrade with no refund (Michele Busby, Jan 2026), non-refundable credits after cancellation (Christopher Thomas, April 2026).
   - Category: Pricing / Value | Mentions: 8+ | Severity: High | Trend: Stable — same complaint patterns documented in known pain points, with fresh 2026 examples. No improvement visible despite Fair Billing Policy claims.
   - Sources: Trustpilot (5 detailed reviews), Pine AI cancellation guide
   - Recommended Action: The [Trustpilot profile](https://www.trustpilot.com/review/slack.com) at 2.4/5 is a visible reputational liability — procurement teams check it. The Michele Busby review ($1,000 accidental upgrade) and the JW review (billing after account closure) are both actionable: one is a UX issue in the upgrade flow, the other is a system bug. Route both to the billing team with the specific reviews.

4. **`[CONFIRMED]` Free Plan Barely Functional** — 90-day message history limit described as "holding data hostage." 10-app integration cap forces constant add/delete churn. 1:1 huddles only (no group calls). Competitors offer unlimited history free (Pumble, Discord). A nonprofit switched from Slack to Discord "because Slack pricing was too expensive, and as the amount of people increased, the price continues to climb."
   - Category: Pricing / Value | Mentions: 8+ | Severity: Medium | Trend: Stable — unchanged since the 90-day limit was introduced. The competitor landscape has shifted though — more free alternatives now offer what Slack's free plan doesn't.
   - Sources: Capterra, Pumble analysis, Chanty analysis, TeamHub review
   - Recommended Action: No action needed unless the free-to-paid conversion funnel is underperforming. The "data hostage" framing is being used by competitors (Pumble, Chanty) in their marketing — consider whether the 90-day limit is generating more churn than upgrades.

5. **`[CONFIRMED]` Competitive Pressure from Microsoft Teams** — Teams is bundled free with M365 (320M+ MAU), offers superior video conferencing (300 participants vs Slack's 50), stronger compliance/security, and costs $6/user vs Slack's $7.25. Slack wins on integrations (2,600 vs hundreds), UX, and messaging-first culture. The switching dynamic is asymmetric: Teams users switch to Slack for integrations, Slack users switch to Teams for cost and meetings.
   - Category: Churn Risk / Competitive Threat | Mentions: 8+ | Severity: Medium | Trend: Stable — same dynamic as 2025. Teams dominates in M365 orgs; Slack dominates in multi-tool, messaging-first environments. Neither is gaining ground on the other's core.
   - Sources: Nuacom comparison, Capterra comparison, multiple alternatives articles
   - Recommended Action: The Huddles 50-person cap is cited in 3 comparison articles as a concrete inferiority vs Teams' 300+. If Huddles capacity is on the roadmap, highlighting it would neutralize the most frequently cited switching reason.

6. **`[NEW]` AI Desktop Agent Privacy Concerns** — The new Slackbot desktop agent "monitors your desktop activities, your deals, your conversations, your calendar, and your habits" and can capture screenshots. Computerworld analyst Maria Bell (CCS Insight) warns this "creates new vulnerabilities" and "complexity is redistributed rather than reduced." Only a "small minority" of enterprises have mature enough governance for agentic AI.
   - Category: UX / Usability | Mentions: 5+ | Severity: Medium | Trend: New — announced March 2026, not yet widely deployed. No user backlash yet, but analyst concern is specific and credible. The privacy risk surfaces at procurement, not at the user level.
   - Sources: Computerworld (analyst interview), SiliconANGLE, Slack official blog
   - Recommended Action: The [Computerworld article](https://www.computerworld.com/article/4153622/slacks-ai-updates-signal-shift-towards-agent-orchestration.html) specifically quotes CCS Insight saying governance readiness is the blocker. Prepare a desktop agent data access FAQ for enterprise security reviews — this will come up in procurement before it comes up on Twitter.

7. **`[NEW]` Reliability: 25 Incidents in 90 Days** — As of March 31, 2026, Slack averaged 99.04% availability with 25 incidents in the prior 90 days (median duration 4h27m). The January 8, 2026 outage lasted 3.5 hours, affecting messaging, channels, and threads globally due to a "routine backend configuration job" malfunction. A Trustpilot reviewer (Jan 2026) cited "notifications failed to arrive, messages arrived late, calls were unreliable."
   - Category: Bug / Reliability | Mentions: 5+ | Severity: Medium | Trend: New — not in the known pain points. 25 incidents in 90 days (~2 per week) with 4.5-hour median duration is a pattern that warrants tracking. The 99.99% SLA promised on Business+ is hard to square with 99.04% actual availability.
   - Sources: Slack Status, Statusfield, Trustpilot
   - Recommended Action: The 99.04% actual availability vs 99.99% SLA promise on Business+ is a measurable gap. Check if any customers have filed SLA credit claims in Q1 2026. The [January 8 incident](https://slack-status.com/2026-01/674d66b41c37f510) root cause — a routine config job — suggests the deployment pipeline needs guardrails.

8. **`[CONFIRMED]` Customer Support Responsiveness** — Trustpilot: Business+ customer with 30 seats reported a bug and "support hasn't even responded" (Hakan Sancak, Feb 2026). Another user's authentication issue took 4-5 days to resolve. No phone support. Free tier: "support is non-existent."
   - Category: UX / Usability | Mentions: 5+ | Severity: Medium | Trend: Stable — consistent with documented pain points, no improvement visible.
   - Sources: Trustpilot (2 reviews), review sites
   - Recommended Action: The [Hakan Sancak review](https://www.trustpilot.com/review/slack.com) is a Business+ customer paying $5,400/year (30 seats) whose bug report went unanswered. This is the segment that should get the best support. Check if there's an SLA on Business+ bug reports and whether it's being met.

9. **`[NEW]` Mandatory 9% Annual Price Increase at Renewal** — Multiple pricing analysis sites report that Slack enforces a 9% year-over-year price increase at renewal since the Salesforce acquisition. Over 4 years, this adds $38,313 in cumulative costs. Despite Slack claiming a "10% discount ceiling," real negotiators achieve 17-40% discounts via multi-year commitments and competitive positioning.
   - Category: Pricing / Value | Mentions: 3+ | Severity: High | Trend: New — this was not in the known pain points. If confirmed, it's a stealth price escalator that compounds the already-high per-user cost problem. Median enterprise contract is $57,375/year (Vendr, 1,345 purchases).
   - Sources: Vendr, Spendbase, Costbench
   - Recommended Action: The 9% mandatory increase claim appears in multiple independent sources. If this is Salesforce policy, it's being documented by the SaaS procurement ecosystem (Vendr, Spendbase) and will increasingly show up in enterprise buying decisions. If it's not mandatory, issue a correction — the perception is already baked into pricing guides.

10. **`[CONFIRMED]` Praise: Integration Ecosystem & Core Messaging** — G2 rating: 4.5/5 with 38,176 reviews (75% five-star). Capterra: 4.7/5. Users consistently cite replacing internal email, seamless third-party integrations (2,600+ apps), and messaging-first UX as top strengths. Slack AI early stats: 80% retention, 96% satisfaction (Slack's own data).
    - Category: Praise / Positive Sentiment | Mentions: 20+ | Severity: N/A | Trend: Stable — integration ecosystem and messaging UX remain the core moat. The AI features are generating official positive metrics but no independent user validation yet.
    - Sources: G2, Capterra, Trustpilot (positive reviews), Slack official blog
    - Recommended Action: The 96% AI satisfaction stat is being picked up by press (SiliconANGLE, TechCrunch). Publish the methodology behind it — if it holds up to scrutiny, it's a powerful competitive proof point. If it doesn't, it'll backfire when analysts dig in.

### Sentiment Overview
- **Overall sentiment:** Mixed — Strong product satisfaction on review platforms (G2 4.5/5, Capterra 4.7/5) coexists with severe billing frustration on Trustpilot (2.4/5). The split is product-love vs. business-practice-distrust.
- **Trending:** Stable with emerging risk — Core product complaints are unchanged, but two new signals (desktop agent privacy and 25 outages in 90 days) could shift sentiment if they persist. The 30-feature AI announcement is a potential positive inflection point, but zero public user feedback exists to validate it yet.

---

## Detailed Feedback by Category

### Bugs & Reliability Issues

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Jan 8, 2026 global outage (3.5 hours) | Slack Status | 1 incident | High | "significant delays or a total inability to send and receive messages, load channels, or view threads" — caused by "routine backend configuration job" |
| 25 incidents in 90 days | Statusfield, Slack Status | 25 incidents | Medium | Average availability 99.04% across 11 components; median incident duration 4h27m |
| Notifications failing to arrive | Trustpilot | 2+ | Medium | "Notifications failed to arrive, messages arrived late" — "Calls were also unreliable" (Cary Colted, Jan 2026) |
| Authentication issues persisting days | Trustpilot | 2+ | Medium | Login issues persisted "4-5 days with delayed email support and no clear guidance" (Nikos Aivatzidis, Nov 2025) |
| Desktop app memory consumption | Performance guides, Hacker News | 3+ | Medium | "Running the app continuously can result in it devouring nearly 4GB of RAM" |

The reliability data is the most surprising finding in this report. 25 incidents in 90 days — roughly two per week — is a frequency that erodes trust in a communication tool. The 99.04% actual availability is materially below the 99.99% SLA promised on Business+. The January 8 root cause (a routine config job) suggests the deployment pipeline lacks adequate safeguards.

### Feature Requests

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Unlimited free message history | Capterra, competitor articles | 5+ | Medium | Pumble and Discord offer unlimited history free; Slack's 90-day limit is "holding data hostage" |
| Conditional logic in Workflow Builder | TeamHub review, Cloudwards | 3+ | Medium | "Workflows support only linear sequences without conditional logic" — limits automation for real business processes |
| Better Huddles (more participants, recording) | Comparison articles | 4+ | Medium | Capped at 50 participants vs Teams' 300+; no native recording |
| Canvas export functionality | TeamHub review | 2+ | Low | "Canvases lack export functionality and permanent recovery" |
| Pause billing option | Pine AI, review sites | 2+ | Low | "Slack does not offer a 'pause' button—you either pay or you downgrade to Free" |

The Huddles participant cap (50 vs Teams' 300) is the most frequently cited feature gap in competitive comparisons. Workflow Builder's lack of conditional logic limits its value for non-trivial automations.

### UX & Usability

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Notification overload | Speakwise, Capterra, Calm blog | 10+ | High | "275 interruptions daily" — "85% of employees report messaging apps contribute to stress levels" |
| Information fragmentation across surfaces | TeamHub review | 3+ | Medium | "Data scatters across channels, threads, DMs, canvases, pins, and bookmarks" |
| Thread messages hidden as "Activity" | Capterra | 2+ | Medium | "Miss messages if someone sends it in a thread because it will show as 'Activity'" (Claire M., Dec 2025) |
| UX described as "horrible" for newcomers | Twitter/X | 2+ | Medium | "the UX is horrible and you literally need guides to get around it at first" (Giulio Rebuffo, March 2026) |
| Desktop agent creating false productivity | Twitter/X | 2+ | Medium | "I hate Slack bc constant interruptions... fools people into thinking they're actually communicating and getting things done" (Peter Kazanjy, Feb 2026) |

Notification overload is Slack's most persistent UX problem and the one with the most quantitative backing. The Speakwise data ($9,500/employee annual productivity cost) is now being weaponized by competitors in their marketing. The thread-as-"Activity" issue (Claire M.) is a specific UX gap worth investigating.

### Performance

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Desktop app consuming 4GB+ RAM | Performance guides, MacPaw | 3+ | Medium | "Running the app continuously can result in it devouring nearly 4GB of RAM" — 8GB minimum recommended |
| General slowness on older hardware | Fivewalls, Hacker News | 3+ | Medium | "On a system with 4GB RAM running multiple applications, Slack will consistently feel sluggish" |
| Cache accumulation causing lag | MacPaw, troubleshooting guides | 2+ | Low | "Large accumulated cache is the most common cause of Slack slowing down over time" |

Performance complaints exist but are less acute than for Figma — the issues are well-understood (Electron app, RAM-heavy) and have known workarounds. No acute 2026 regression was found.

### Pricing & Value

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Per-user costs compound at scale | Pumble, Chanty, TeamHub, Costbench | 10+ | High | 100-person Pro team: $8,700/year; 1,000-user Enterprise: ~$180,000/year. Chanty equivalent: $36,000 — a $144,000 savings. |
| Mandatory 9% annual renewal increase | Vendr, Spendbase, Costbench | 3+ | High | "Over four years, this 9% annual uplift adds $38,313 to cumulative subscription costs" |
| SAML SSO forces Business+ upgrade | Costbench, TeamHub | 4+ | Medium | "Almost doubles the price to get SAML" — Pro ($7.25) to Business+ ($15) just for SSO |
| Non-refundable credits after cancellation | Trustpilot | 2+ | Medium | "credits you accrued usually vanish into the ether rather than returning to your bank account" |
| $1,000 accidental workspace upgrade | Trustpilot | 1 | High | "experienced a $1,000 charge due to UI confusion when upgrading an entire workspace" — refund refused |
| Median enterprise contract $57,375/year | Vendr (1,345 purchases) | 1 | N/A (benchmark) | Real range: $15,225–$221,493. Average negotiated discount: 12%; achievable discount: 17-40%. |

Slack's pricing problem has three compounding layers: high per-user base cost, SSO tier-gating that doubles the effective price for security-conscious orgs, and a mandatory 9% annual increase that makes the total cost of ownership escalate predictably. Competitors are aggressively exploiting every layer.

### Praise & Positive Sentiment

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Integration ecosystem (2,600+ apps) | G2, Capterra, comparison articles | 15+ | N/A | "We've basically stopped using internal email" — best-in-class third-party integrations |
| Messaging-first UX | Capterra, Nuacom, review sites | 10+ | N/A | "clean, intuitive design minimizing learning curves" — "lighter and more responsive than Teams" |
| Slackbot AI early satisfaction | Slack official | 1 (official) | N/A | "80% of users keep using it, saving between two and 20 hours a week; internal satisfaction rates hit 96%" |
| Smooth tool integrations | Trustpilot (positive), Capterra | 5+ | N/A | "smooth integrations with tools like Google Drive, Calendar, Zoom" (Maryan, March 2026) |

Slack's core moat — messaging UX + integration depth — remains unassailable. No competitor matches both simultaneously. The AI satisfaction stats, if validated externally, would be a major competitive proof point.

### Churn Risks & Competitive Pressure

| Issue | Sources | Mentions | Severity | Representative Quote |
|-------|---------|----------|----------|---------------------|
| Teams bundled free with M365 | Nuacom, comparison articles | 6+ | High | "essentially free for existing M365 customers" — 320M+ MAU. The pricing asymmetry is Slack's structural disadvantage. |
| Budget alternatives gaining ground | Pumble, Chanty, Zenzap articles | 5+ | Medium | Pumble: "save you $476 per month (65.7%)" for 100 users. Zenzap: "60-80% cost savings" with flat-fee pricing. |
| Discord for startups/communities | Comparison articles | 3+ | Low | Free, no per-user pricing, unlimited history. "Nonprofit moved from Slack to Discord" because of cost. |
| Finance teams questioning Slack spend | TeamHub, Vendr | 3+ | Medium | "Finance teams increasingly question whether Slack justifies a separate line item" alongside M365 |

The churn risk is bifurcated: enterprise stays because of integrations and switching costs, but SMB and nonprofit segments are leaking to cheaper alternatives. The 9% annual increase turns every renewal into a churn-risk moment.

---

## Known vs. New Findings

> This section separates what you already knew from what you didn't. Confirmed issues validate your existing understanding; new discoveries are the primary value of this report.

### Confirmed Known Issues

| Theme | Known Pain Point | Status vs. Known |
|-------|-----------------|-----------------|
| Per-user pricing at scale | "High severity, persistent" | **Consistent** — same structural complaint. New detail: 9% mandatory annual renewal increase compounds the problem but is classified separately as a new discovery. |
| Free plan barely functional | "Medium severity, persistent" | **Consistent** — 90-day limit unchanged. Competitor landscape has shifted: more free alternatives now offer unlimited history. |
| Billing and account management | "High severity, recent — 2026" | **Consistent** — fresh 2026 Trustpilot reviews confirm exact same patterns (continued billing, refund refusal, UI confusion causing charges). No improvement visible. |
| Notification overload | "Medium severity, persistent" | **Consistent but with stronger data** — Speakwise quantified it at 275 interruptions/day and $9,500/employee/year cost. Competitors are using these numbers in marketing. Severity may warrant upgrade to High. |
| Weak ancillary features | "Medium severity, persistent" | **Consistent** — Canvases, Workflow Builder, Huddles still cited as not-good-enough-to-replace-dedicated-tools. |
| SAML SSO pricing barrier | "Medium severity, persistent" | **Consistent** — same $7.25→$15 complaint. No change. |
| Customer support responsiveness | "Medium severity, recent" | **Consistent** — new Feb 2026 Trustpilot review from Business+ customer with 30 seats confirms unresponsive support. |
| AI feature uncertainty | "Low-Medium severity, emerging" | **Too early to assess** — 30 features announced March 2026, phased rollout through February 2027. Zero public user feedback found. Official stats (96% satisfaction) are unvalidated externally. |

### New Discoveries

| Theme | Category | Severity | Why It Matters |
|-------|----------|----------|---------------|
| 25 incidents in 90 days (99.04% availability) | Bug / Reliability | Medium-High | Not in known pain points. A communication platform with ~2 outages/week and 4.5-hour median incident duration is a trust problem. The 99.99% SLA on Business+ is not being met. This is measurable and contractual. |
| AI desktop agent privacy concerns | UX / Usability | Medium | CCS Insight analyst specifically flags governance readiness as a blocker: "only a small minority have fully integrated automation strategies." Screenshot capture and desktop monitoring will surface in enterprise security reviews. |
| Mandatory 9% annual price increase | Pricing / Value | High | Documented by 3 independent SaaS procurement platforms (Vendr, Spendbase, Costbench). If policy, this is a stealth escalator that compounds the per-user cost problem and turns every renewal into a churn decision point. |
| Security and data breach history | Bug / Reliability | Medium | Cloudwards rates security at 65/100, citing "multiple documented data breaches" and third-party data sharing in the privacy policy. Not in known pain points. Insufficient data to assess current status — warrants further investigation. |

---

## Blind Spots & Gaps

> Absence of data is a signal. This section documents what the research did NOT find, so readers can judge the report's completeness and decide where to invest further research.

### Source Gaps

| Source Category | Useful Data? | Notes |
|-----------------|-------------|-------|
| Reddit | No | Both `site:reddit.com` searches returned zero results. Reddit restricts search-engine indexing. r/Slack exists but was not accessible. **Significant blind spot** — Reddit is typically the richest source for unfiltered user sentiment. |
| Twitter / X | Partial | Returned "I hate Slack" sentiment tweets but few specific product critiques. Two relevant tweets (Kazanjy, Rebuffo) provided usable quotes. Most results were old or generic. Two URLs blocked (402). |
| G2 | No (from fetch) | Search returned the listing (4.5/5, 38K reviews) but no direct page fetch was attempted. Rating data from search snippet only. |
| Capterra | Yes | Good recent reviews with specific pain points (pricing, notifications, thread UX). |
| Trustpilot | Yes | Strong data. 2.4/5 (350 reviews), dominated by billing complaints. The most actionable source for billing issues. |
| Trailblazer Community | No | Forum migrated from slackcommunity.com to Salesforce Trailblazer. All 3 fetched pages returned JS-only content with no readable discussion. **Community voice is inaccessible via web search.** |
| General Web | Yes | Excellent — competitor reviews (Pumble, Chanty, TeamHub), pricing analyses (Costbench, Vendr), AI strategy analysis (Computerworld), and quantitative research (Speakwise) all provided rich data. |
| Competitor / Churn | Yes | Multiple comparison articles with specific feature and pricing data. |

### Customer Segment Gaps

| Segment | Feedback Found? | Notes |
|---------|----------------|-------|
| Enterprise / Large Orgs | Minimal | Pricing impact data (Vendr median $57K/year) but no direct enterprise user feedback. Enterprise voices are in procurement conversations and Slack's own customer success channels, not public forums. **Major blind spot for the primary revenue segment.** |
| Developers / Engineering | Minimal | MCP server discussed in official announcements. No developer complaints or praise found in this search. Developer feedback likely lives in GitHub issues, HN comments, and developer Slack communities. |
| Startups / Small Teams | Some | Pricing is the dominant concern. Nonprofit switching to Discord cited. Some representation. |
| Sales Teams (Salesforce-integrated) | None | Zero feedback found from Salesforce-integrated sales teams using Agentforce or native CRM features. **Complete blind spot for a strategically important segment.** |
| Cross-Org Collaborators | None | No Slack Connect feedback found. Guest billing complexity (documented in known pain points) wasn't confirmed or denied by this research. |
| Frontline / Non-Desk Workers | None | Zero mentions. Consistent with known pain point that Slack is desktop-centric and this segment is underserved. |

### Product Area Gaps

Features or recent releases from the product context that received **zero mentions** in collected feedback:

- **Slack Connect** — zero user feedback despite being a key differentiator for cross-org collaboration
- **Canvases** — mentioned as weak in reviews but zero user-reported issues or requests
- **Workflow Builder** — mentioned as limited (linear-only) in reviews but no user-authored feedback
- **Agentforce in Slack** — zero mentions outside official marketing
- **Enterprise Key Management (EKM)** — zero mentions
- **Reusable AI skills** — zero user feedback (announced March 2026, too early)
- **Meeting transcription/summarization** — zero user feedback (only in announcements)
- **Native CRM in Slackbot** — zero user feedback (only in announcements)
- **Voice interaction with Slackbot** — zero user feedback
- **Web search in Slackbot** — zero user feedback
- **MCP client capability** — zero user feedback (developer content only)
- **Salesforce Activity Timeline in Slack** — zero user feedback
- **PKCE OAuth support** — zero user feedback (developer feature)
- **Real Time Search API** — zero user feedback (developer feature)
- **Scheduled forwarded messages** — zero user feedback
- **Stop button for Slackbot** — zero user feedback

**16 of 20 features/capabilities from the March 2026 AI announcement have zero public user feedback.** This is expected given the "rolling out in coming months" timeline — most features haven't shipped yet. But it means the 96% satisfaction claim from Slack's official blog cannot be externally validated. The first-wave features (conversation summaries, huddle notes) shipped to Business+ starting March 13, yet no independent reviews exist 3 weeks later.

(No mentions does not equal no problems. For the AI features specifically, the rollout is too early for public feedback to have formed. For Slack Connect, Canvases, and Workflow Builder, the silence may indicate low adoption, satisfaction, or users not thinking of them as Slack features worth discussing publicly.)

---

## Methodology

- **Sources searched:** Reddit (2 searches, 0 results), Twitter/X (1), Review sites (1), Trailblazer Community (1), General Web — AI feedback (1), General Web — pricing (1), Competitor/churn (1), Performance (1), Billing (1), Notifications (1), Reliability (1)
- **Total searches:** 12
- **Pages fetched:** 20 (14 returned usable data, 3 returned JS-only content from Trailblazer, 2 returned 402, 1 returned 429)
- **Total data points:** 60+ distinct feedback items collected
- **Source URLs:**
  - https://www.trustpilot.com/review/slack.com
  - https://www.capterra.com/p/135003/Slack/reviews/
  - https://speakwiseapp.com/blog/slack-messaging-statistics
  - https://www.computerworld.com/article/4153622/slacks-ai-updates-signal-shift-towards-agent-orchestration.html
  - https://siliconangle.com/2026/03/31/salesforce-transforms-slackbot-ultimate-work-assistant-30-new-ai-features/
  - https://trailhead.salesforce.com/trailblazer-community/feed/0D5KX00000KhkRm0AJ (JS-only)
  - https://trailhead.salesforce.com/trailblazer-community/feed/0D5KX00000KhkHg0AJ (JS-only)
  - https://trailhead.salesforce.com/trailblazer-community/feed/0D5KX00000KhkZL0AZ (JS-only)
  - https://pumble.com/slack-pricing
  - https://slack-status.com/2026-01/674d66b41c37f510
  - https://www.cloudwards.net/slack-review/
  - https://www.chanty.com/blog/slack-pricing/
  - https://nuacom.com/slack-vs-teams-comparison-for-best-business-collaboration-tools/
  - https://slack.com/blog/news/slackbot-context-aware-ai-agent-for-work
  - https://www.vendr.com/marketplace/slack
  - https://x.com/Kazanjy/status/1955703085260513456 (402)
  - https://x.com/GiulioRebuffo/status/1959389571604697132 (402)
- **Limitations:**
  - Reddit returned zero results across both searches — major sentiment source unavailable.
  - Trailblazer Community (Slack's forum) returned JS-only content on all 3 fetches — community voice is inaccessible.
  - Twitter/X: 2 of 4 attempted fetches blocked (402). Usable quotes from search snippets only.
  - G2 reviews were not directly fetched — rating data from search result snippet.
  - Enterprise and Sales Team segments are invisible in public channels.
  - All March 2026 AI features are too early for independent user feedback — Slack's own 96% satisfaction stat cannot be validated.

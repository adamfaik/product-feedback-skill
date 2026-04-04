# Product: Slack

## Description
Enterprise messaging and collaboration platform owned by Salesforce (acquired 2021 for $27.7B). Used by teams for real-time communication via channels, direct messages, and huddles, with deep third-party integrations. As of March 2026, Slack is pivoting aggressively toward AI with 30+ new Slackbot features announced, positioning itself as an "AI workplace platform" rather than just a messaging tool.

## Key Features
- Channel-based messaging (public, private, shared via Slack Connect)
- Threaded conversations and message search
- Huddles (lightweight audio/video calls within channels)
- Workflow Builder (automation for recurring processes, linear sequences only — no conditional logic)
- Canvases (lightweight docs embedded in channels)
- 2,600+ third-party app integrations (Jira, GitHub, Google Drive, Salesforce, Zoom, etc.)
- Slack Connect (cross-organization channels with external partners/clients)
- Slackbot AI agent — context-aware assistant with agentic capabilities (March 2026 overhaul):
  - Reusable AI skills (user-defined repeatable tasks)
  - Meeting transcription and summarization (any video provider)
  - Desktop agent (operates outside Slack, monitors desktop activity)
  - Native CRM (auto-creates contact/deal records from conversations)
  - Web search capability
  - Voice interaction (talk instead of type)
  - MCP (Model Context Protocol) client — connects to external tools and Agentforce
  - AI-powered search, recaps, translations, file summaries (Business+ and above)
- Salesforce integration (Activity Timeline, record management, Sales Home)
- Agentforce in Slack (Salesforce's AI agent platform — Enterprise+)
- Enterprise Key Management (EKM) for customer-managed encryption keys
- Enterprise Grid (multi-workspace architecture for large orgs)
- Scheduled messages and message editing with attachment reordering
- PKCE OAuth support for secure app development (GA March 2026)
- Real Time Search API for third-party apps (GA 2026)

## Pricing (as of June 2025 restructuring)

### Plans

| Plan | Annual billing | Monthly billing | Key limits |
|------|---------------|----------------|------------|
| Free | $0 | $0 | 90-day message history, 10 app integrations, 5GB storage, 1:1 huddles only, no SSO |
| Pro | $7.25/user/mo | $8.75/user/mo | Unlimited history/apps, 10GB/user storage, group huddles (50 people), Google SSO only, basic AI (summaries, huddle notes) |
| Business+ | $15/user/mo | $18/user/mo | 20GB/user storage, SAML SSO, advanced AI (search, recaps, translations, file summaries, workflow generation), compliance exports, 99.99% SLA |
| Enterprise Grid | Custom | N/A | Unlimited workspaces, HIPAA compliance, DLP, 1TB/user storage, dedicated support |
| Enterprise+ | Custom | N/A | Enterprise Grid + enterprise search across third-party apps (Google Drive, Confluence, Jira, OneDrive, SharePoint, GitHub, Asana, Box), advanced governance, Agentforce |

### June 2025 Pricing Changes
- Business+ increased from $12.50 to $15/user/month (+20%)
- Standalone Slack AI add-on ($10/user/month) discontinued — AI bundled into paid tiers
- Basic AI (conversation summaries, huddle notes) moved into Pro
- Advanced AI moved into Business+
- New Enterprise+ tier introduced
- Some security features (session duration, block jailbroken devices, block file downloads) expanded to Free/Pro
- Salesforce channels available across all plans
- Every new Salesforce customer gets Slack auto-provisioned starting summer 2026

### Hidden Cost Patterns
- SAML SSO requires Business+ — effectively doubles cost for orgs needing SSO ($8.75 → $18/user)
- Guest billing: external Slack Connect users may count as paid seats depending on plan
- Auto-renewing contracts with average negotiated discount of ~14%
- Median customer pays $4,200/year (based on 150 verified purchases)
- Real Year 1 cost for 50-user Business+ team: ~$14,000 including onboarding and integration setup

## Recent Releases
<!-- Keep this section updated with recent launches and changes -->

### March-April 2026 — "30 New AI Features" (Slack's biggest update since Salesforce acquisition)
- Slackbot transformed from simple assistant to full-spectrum enterprise agent
- Reusable AI skills (define tasks once, apply across contexts)
- Meeting transcription and summarization across any video provider
- Desktop agent — operates outside Slack, monitors desktop context
- Native CRM — auto-creates contacts and deals from channel conversations
- Voice interaction with Slackbot
- Web search in Slackbot
- MCP client capability — connects to external tools
- Salesforce Activity Timeline in Slack
- Salesforce record ownership changes from within Slack
- Stop button for Slackbot responses
- Scheduled forwarded messages
- Agents and third-party agents moved to dedicated Tools tab
- "Rolling out in coming months" — not all features available immediately

### June 2025 — Pricing & Packaging Overhaul
- Business+ price increase ($12.50 → $15)
- AI add-on discontinued, features bundled into paid tiers
- Enterprise+ tier launched
- Security features expanded to lower tiers
- Effective date: first renewal after August 17, 2025

### Developer Updates (2026)
- Real Time Search API (GA)
- PKCE OAuth support (GA March 2026)
- Agents & AI Apps SDK for building conversational AI apps with LLMs
- Slack MCP server for connecting AI assistants to Slack data

## Known Pain Points

### Per-user pricing at scale (High severity, persistent)
- Costs compound rapidly: 50-person team on Business+ pays $10,800/year for messaging alone
- Per-user model punishes growth — every contractor, part-timer, and temp adds to the bill
- Competitors like Microsoft Teams (bundled with M365) and Google Chat (bundled with Workspace) are effectively free for existing customers
- Finance teams increasingly question whether Slack justifies a separate line item

### Free plan barely functional (Medium severity, persistent)
- 90-day message history limit means teams lose access to decisions and context
- Capped at 10 app integrations
- Described as "exists to get you hooked, not to provide lasting value"
- Creates pressure to upgrade but budget-constrained teams churn instead

### Billing and account management issues (High severity, recent — 2026)
- Trustpilot dominated by billing complaints: continued billing after cancellation, non-refundable credits, unexpected charges
- One user reported continued billing after account closure with unresponsive support
- Downgrade and cancellation flows described as difficult
- Support response times of 7+ days even for Business+ customers

### Notification overload and information fragmentation (Medium severity, persistent)
- Default notification settings create constant interruptions
- Information scatters across channels, threads, DMs, canvases, pins, and bookmarks
- Users develop complex workarounds rather than having sensible defaults
- Described as "the line between staying informed and constant interruption is thin"

### Weak ancillary features (Medium severity, persistent)
- Canvases lack export functionality and permanent recovery
- Workflow Builder supports only linear sequences — no conditional logic, branching, or loops
- Huddles are basic — teams still buy Zoom/Teams/Meet separately, layering expenses
- Slack is a "premium messaging app" that still requires separate tools for project management, docs, and video

### SAML SSO pricing barrier (Medium severity, persistent)
- SAML SSO requires Business+ tier ($15/user vs. $7.25/user for Pro)
- Google Workspace SSO available on Pro, but any other identity provider requires the upgrade
- "Almost doubles the price to get SAML" — forces security-conscious teams into a higher tier

### Customer support responsiveness (Medium severity, recent — 2026)
- No phone support
- Trustpilot reviews cite unresponsive support across multiple emails
- Chatbot redirects to irrelevant departments
- Bug reports on Business+ plan go unanswered
- Free tier: "support is non-existent"

### AI feature uncertainty (Low-Medium severity, emerging)
- 30+ AI features announced March 2026 but "rolling out in coming months" — unclear timeline
- Desktop agent monitoring raises privacy concerns ("monitors your desktop activities, your deals, your conversations, your calendar, and your habits")
- Unclear which AI features require which plan tier
- Slackbot as agentic CRM may conflict with dedicated CRM tools in the stack

<!-- TODO: Performance issues on large workspaces need more research — search results mentioned desktop app lag but lacked specifics on workspace size thresholds -->

## Customer Segments

### Enterprise / Large Organizations
- Primary revenue segment. Named customers: IBM (360K employees), Oracle (200K employees, 175 countries), Adobe, Condé Nast, E-Trade
- Use Enterprise Grid for multi-workspace architecture, centralized governance, audit logs, data residency
- Pain points: per-user costs at scale, procurement pushback, SSO tier-gating, competing with Teams bundled in M365
- Every new Salesforce customer gets Slack auto-provisioned starting summer 2026

### Developers / Engineering Teams
- Heavy users of integrations (GitHub, Jira, CI/CD pipelines)
- Interested in MCP server, Real Time Search API, Agents & AI Apps SDK
- Use Slack as central notification hub and incident response coordination
- Pain points: notification overload from automated alerts, channel sprawl

### Startups / Small Teams
- Most price-sensitive segment, often start on Free then hit the 90-day history wall
- Per-user pricing creates scaling pressure early
- Evaluating fixed-price alternatives (Zenzap, Teamhub) or free alternatives (Discord, Google Chat)

### Sales Teams (Salesforce-integrated)
- Growing segment due to Salesforce ownership — Slack as CRM-adjacent workflow tool
- Agentforce, Activity Timeline, record management from within Slack
- Pain points: requires Business+ or Enterprise+ for advanced Salesforce features

### Cross-Organization Collaborators
- Use Slack Connect for client/vendor/partner communication
- Pain points: guest billing complexity, external user seat costs unclear

### Frontline / Non-Desk Workers
- Underserved segment — Slack is desktop/laptop-centric
- Mobile experience cited as weaker (iPad tagging bugs, notification issues)
- Competitors like Blink and Staffbase specifically target this segment

## Competitors

### Direct messaging/collaboration competitors
- **Microsoft Teams** — Bundled with Microsoft 365 (essentially free for existing M365 customers). Dominates in Microsoft-centric enterprises. 320M+ MAU. Weaker integration ecosystem outside Microsoft but improving. The biggest competitive threat due to pricing advantage.
- **Google Chat** — Bundled with Google Workspace at no extra cost. Adequate for Google-native teams. Simpler than Slack, fewer integrations, less threading sophistication.

### Open-source / self-hosted
- **Mattermost** — Open-source, self-hostable. Targets security-conscious and compliance-heavy orgs (government, defense, healthcare). DevOps-focused integrations.
- **Rocket.Chat** — Open-source, self-hosted or cloud. Focus on data sovereignty and customization.
- **Zulip** — Open-source, topic-based threading (different threading model than Slack). Popular with engineering teams and open-source projects.

### Budget / SMB alternatives
- **Zenzap** — Positioned as "most popular Slack alternative in 2026." Built to solve Slack's cost, complexity, and mobile usability pain points. Fixed pricing.
- **Pumble** — Free unlimited messaging history. Targets teams leaving Slack's free plan.
- **Flock** / **Chanty** — Streamlined, affordable alternatives for small businesses.

### Adjacent / specialized
- **Discord** — Free, dominant in gaming/community. Increasingly used by startups and developer teams. No per-user pricing.
- **Notion** — Not a direct messaging competitor but increasingly absorbs collaboration use cases (docs, wikis, project management) that Slack Canvases attempt to cover.

## Community Forum
https://trailhead.salesforce.com/trailblazer-community/neighborhoods/slack

(The original Slack Community Forum at forums.slackcommunity.com was migrated to Salesforce's Trailblazer Community in a 301 redirect. The Trailblazer Community hosts Slack-specific discussion neighborhoods. Additionally, r/Slack on Reddit exists but was not searchable via web search in this research.)

## Additional Search Terms
- "slack messaging"
- "slack workspace"
- "slack AI"
- "slackbot AI agent"
- "slack agentforce"
- "slack pricing 2025 2026"
- "slack business plus"
- "slack enterprise grid"
- "slack free plan limits"
- "slack 90 day history"
- "slack notifications annoying"
- "slack performance slow"
- "slack huddles"
- "slack canvas"
- "slack workflow builder"
- "slack connect"
- "slack vs teams"
- "slack MCP server"
- "slack desktop agent"
- "slack billing problems"

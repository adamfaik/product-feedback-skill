# Product: Figma

## Description
Collaborative interface design platform used by product teams for UI/UX design, prototyping, design systems, presentations, whiteboarding, web publishing, and AI-assisted app creation. As of Config 2025, Figma expanded from 4 to 8 products: Figma Design, FigJam, Slides, Dev Mode, Make, Sites, Draw, and Buzz.

## Key Features
- Real-time collaborative design canvas
- Auto Layout and component variants
- Prototyping and transitions
- Dev Mode for developer handoff (paid feature since Jan 2024)
- FigJam (whiteboarding and ideation)
- Figma Slides (presentations with live polls, stamps, prototype previews)
- Figma Make (AI prompt-to-prototype/React code generation, GA July 2025)
- Figma Sites (design-to-live-website publishing, beta May 2025)
- Figma Draw (advanced vector editing and illustration tools)
- Figma Buzz (brand-safe marketing content creation, open beta)
- Design systems with shared libraries, variables, and Extended Collections
- Plugins and widgets ecosystem
- Variables and conditional prototyping
- Adaptive Grids (responsive layout system, open beta)
- Figma MCP Server (connects Figma to coding tools like VS Code, Cursor, Claude Code)
- Code Connect UI (GitHub integration for design-to-code mapping)
- AI image editing: Erase Object, Isolate Object, Expand Image (Dec 2025)
- Check Design (design linting for handoff quality)

## Pricing (as of March 2025 restructuring)

### Seat Types
- **Full Seat** — all Figma products (Design, Dev Mode, Slides, FigJam, Make, etc.)
- **Dev Seat** — Dev Mode + Slides + FigJam; Design view/comment only
- **Collab Seat** — Slides + FigJam editing; Design/Dev view/comment only
- **View Seat** — free view and comment across all products

### Plans (Full Seat pricing)
| Plan | Price | Billing |
|------|-------|---------|
| Starter (free) | $0 | — |
| Professional | $15/mo annual, $20/mo monthly | Monthly or annual |
| Organization | $55/mo | Annual only |
| Enterprise | $90/mo | Annual only |

### Dev Seat pricing
- Professional: $12/mo annual, $15/mo monthly
- Organization: $25/mo
- Enterprise: $35/mo

### Collab Seat pricing
- Professional: $3/mo annual, $5/mo monthly
- Organization/Enterprise: $5/mo

### AI Credits (per Full Seat/month)
- Starter: ~500 (150/day cap)
- Professional: 3,000
- Organization: 3,500
- Enterprise: 4,250
- Add-on packs: 5,000 for $120/mo, 7,500 for $180/mo, 10,000 for $240/mo, or $0.03/credit pay-as-you-go (Q2 2026)

### March 2025 Pricing Changes
- Professional Full Seat: $15 → $20/mo (+33%)
- Organization Full Seat: $45 → $55/mo (+22%)
- Enterprise Full Seat: $75 → $90/mo (+20%)
- Monthly billing eliminated for Org/Enterprise tiers
- Forced bundling of Slides, FigJam, Dev Mode into Full Seat
- Admin approval now required for seat upgrades (prevents billing surprises)
- Collab and Dev seats introduced as cheaper alternatives

## Recent Releases
<!-- Keep this section updated with recent launches and changes -->

### Config 2025 (May 2025) — Product count doubled from 4 to 8
- Figma Make: AI prompt-to-interactive prototype with React/Tailwind code output (beta May, GA July 2025)
- Figma Sites: design-to-live-website publishing (beta, criticized for accessibility issues)
- Figma Draw: advanced vector/illustration tools (positioned against Adobe Illustrator)
- Figma Buzz: brand-safe marketing content creation for marketing teams (open beta)
- Adaptive Grids: nested grids, breakpoint previews, fluid scaling (open beta)
- All Figma AI features moved out of beta (July 2025)

### Schema 2025 (October 2025) — Design systems conference
- Code Connect UI: GitHub integration with AI-suggested component mapping
- Check Design: built-in design linting before handoff
- Extended Collections: multi-brand design system theming
- Slots: flexible component placeholder containers
- Variable mode limits increased (Pro: 10, Org: 20 per collection)
- Figma Make + npm package support

### Late 2025
- AI image editing tools: Erase Object, Isolate Object, Expand Image (Dec 2025)
- Figma MCP Server beta (June 2025) — connects to VS Code, Cursor, Claude Code
- UI3 forced migration completed (April 30, 2025 — no opt-out)

### 2026
- Make Attachments: attach PDFs, code, images, videos to prompts (April 2026)
- Make Kits: bundled design system code/styles/tokens for Make (April 2026)
- Code-to-Figma MCP: two-way UI/code workflows with Cursor, Warp, etc. (March 2026)
- AI Agents write to Figma: agents create/modify real design assets (beta March 2026)
- Buzz Approvals: built-in approval workflows for marketing assets (beta April 2026)
- Microsoft 365 Copilot in FigJam: generates diagrams from M365 docs (April 2026)
- Enhanced Eyedropper: sample colors from anywhere on screen (March 2026)
- AI Credits management and pay-as-you-go billing (March 2026)

## Known Pain Points

### Performance (High severity, persistent)
- Browser-based architecture capped at 2GB memory per tab
- Large files with many component variants cause 30-second+ "page update interruptions" 20+ times/day
- 2-5 second delays when editing text in components
- Variant-heavy design systems severely degrade performance
- Windows users report worse performance than macOS
- October 2025 AWS-linked outage brought platform down entirely

### Pricing backlash (High severity, 2025)
- 33% increase on Professional tier hit freelancers hardest
- Forced bundling of Slides/FigJam/Dev Mode criticized as "Adobe's playbook"
- Enterprise teams face ~$45K/year more for 250 designers
- SCIM automation requires jump from $20 to $74/user/month
- No advance notice for many teams mid-renewal
- Annual-only commitment for Org/Enterprise seen as inflexible

### UI3 forced migration (High severity, April 2025)
- Bottom toolbar collides with OS taskbar, sits on canvas
- Icons vague and low-contrast vs. labeled UI2 toolbar
- Auto Layout described as "a nightmare" after sidebar reorganization
- More clicks for basic operations (clipping, auto layout, component access)
- Floating panels overlap with white canvas content
- No opt-out or revert path — forced migration with no choice
- Power users report workflow slowdowns and having to "relearn Figma"

### AI trust and quality concerns (Medium severity)
- "Make Design" disabled July 2024 after generating Apple Weather app lookalike
- Make outputs require significant rework for production use
- Sites generates non-semantic HTML ("a sea of divs"), no ARIA attributes, ignores prefers-reduced-motion
- Accessibility experts explicitly recommend against publishing with Figma Sites
- AI credits system adds cost complexity

### Dev Mode friction (Medium severity)
- Paywall (Jan 2024) created developer buy-in problems
- Generated code not production-ready
- File navigation confusing for developers unfamiliar with design workflows
- "Final" frames not clearly marked, branches not always resolved
- Weak version control at screen level

### Vendor lock-in (Medium severity)
- Proprietary .fig format creates switching costs
- No clean way to move entire pages between files (breaks prototypes, comments)
- Import from Adobe XD/Sketch described as tedious

### Billing and account management (Low-Medium severity)
- Difficulty downgrading seats or reducing count mid-cycle
- Billing surprises from seat upgrades (admin approval helps but doesn't eliminate)
- Cancellation process friction reported on Trustpilot

## Customer Segments

### Freelancers
- Most price-sensitive segment, hardest hit by 33% Professional tier increase
- Many evaluating Penpot or staying on free tier (3-file limit)
- "Connected Projects" feature (for cross-workspace collaboration) promised but delayed
- Vocal on forums and Reddit about pricing

### Startups
- Generally positive — real-time collaboration suits Agile teams
- Cost pressure grows with headcount
- Early-stage startups hit free tier limits quickly
- Figma Make appeals to PMs wanting to move fast on conviction

### Enterprise
- Primary revenue base (Microsoft, Google are named customers)
- Value security controls, design system governance, SSO/SCIM
- Pain points: SCIM tier pricing jump, performance on complex multi-team systems, file organization at scale
- Annual-only commitment is a budget planning concern for procurement

### Developers
- Highest friction segment
- Dev Mode paywall created buy-in resistance
- Code output is starting reference, not production artifact
- File navigation and handoff consistency are constant pain points
- Figma Sites code quality considered unacceptable by front-end developers
- MCP Server and Code Connect are improving the workflow

### Product Managers
- FigJam used for sprint planning, ideation, stakeholder alignment
- Figma Make used to build feature conviction before engineering investment
- View-seat PMs cannot edit FigJam boards without upgrading to Collab seat
- Pricing structure doesn't map cleanly to how PMs use the tool

### UX Researchers
- Use Figma prototypes for usability testing
- No native research or synthesis capability — depend on Maze, UserTesting integrations
- Not a segment Figma has meaningfully invested in

## Competitors

### Direct design tool competitors
- **Penpot** — open source, self-hostable, SVG-native, free unlimited plan. 600K+ users. Growing on every Figma pricing increase. Weaker on large file performance and plugin ecosystem.
- **Sketch** — macOS-only, ~$10/editor/month, open file format, offline-first. Viable for macOS teams wanting local files and no vendor lock-in.

### AI and emerging tools
- **Motiff** — AI-native design tool, pivoting to Figma plugin (standalone shutting down). Had 100K+ layer rendering in <5s.
- **Uizard / Visily** — AI-first tools targeting non-designers. Sketch-to-UI conversion.

### Design-to-web/code
- **Framer** — $2B valuation, $50M ARR (doubled YoY), 500K+ MAU. Design-to-published-website. Surpassed Webflow in search interest. Common pattern: Figma for product design + Framer for marketing sites.
- **Webflow** — professional web publishing, losing ground to Framer.
- **Figma Sites** competes here but has accessibility and code quality issues.

### Content and marketing
- **Canva** — $4B ARR, 265M MAU, 31M paid users. Dominates non-designer content creation. Moving upmarket into enterprise. Figma Buzz is the direct response.

### Whiteboarding and collaboration
- **Miro** — dominates ideation, workshops, sprint planning. 150+ integrations. FigJam competes directly but Miro wins the "thinking space."

### Enterprise/developer handoff
- **UXPin** — real code component integration, prototypes behave like final products. $29/user/month. Steep learning curve.
- **Zeplin** — design handoff and style guide generation (less relevant as Figma Dev Mode improves).

### Discontinued
- **Adobe XD** — ended active development. Former users largely migrated to Figma.

## Community Forum
https://forum.figma.com

## Additional Search Terms
- "figma design tool"
- "figma collaborative design"
- "figma UI design"
- "figma make AI"
- "figma sites"
- "figma buzz"
- "figma draw"
- "figma dev mode"
- "figma pricing 2025 2026"
- "figma UI3"
- "figma performance slow"
- "figma MCP"

# Build Guide: Product Feedback Skill

Learn how to build Claude Code skills by building this one yourself. You'll go from an empty repo to a working system that autonomously researches customer feedback across the web and produces prioritized, actionable reports.

## Prerequisites

- **A Mac** — this guide is written for macOS. Linux works too but some commands differ slightly.
- **An Anthropic account with a paid plan** — Claude Code requires at least the Pro plan ($20/month). There is no free tier for Claude Code. Sign up at [claude.ai](https://claude.ai) if you don't have one.
- **A GitHub account** — you'll publish the repo so others can clone it. Free account is fine.
- **Estimated time:** 3-4 hours for the full build. You can break it into sessions.

You do NOT need Node.js, Python, or any programming language installed. The native Claude Code installer handles everything.

---

## What is a Claude Code skill?

Before we start building, it helps to understand what you're making.

A **skill** is a set of instructions — written in plain Markdown — that tells Claude Code how to perform a specific task. It lives in a file called `SKILL.md` inside your project. When you type a slash command like `/customer-pulse`, Claude reads those instructions and follows them.

Think of it this way:
- **Chatting with Claude** is like asking a colleague a question — you get one answer, then start over.
- **A skill** is like giving that colleague a playbook — a repeatable process they follow every time, producing consistent output. The playbook gets better as you refine it.

### Where skills live

```
your-project/
  .claude/
    skills/
      customer-pulse/         # One folder per skill
        SKILL.md              # The instructions (required)
        templates/            # Optional supporting files
          report-template.md
```

Skills are scoped to the project — anyone who clones the repo gets the skills automatically. You can also install personal skills at `~/.claude/skills/` that work across all your projects.

### Anatomy of a SKILL.md

Every skill file has two parts: **frontmatter** (metadata) and **body** (instructions).

```yaml
---
name: customer-pulse                    # The /slash command name
description: >                          # When to use this skill
  Use when the user wants to understand customer sentiment,
  research pain points, or collect product feedback.
user_invocable: true                    # Makes it a /slash command
disable-model-invocation: true          # Only runs when you ask for it
allowed-tools:                          # Tools it can use without asking
  - WebSearch
  - WebFetch
  - Read
  - Write
---

# Skill Title

You are a customer feedback analyst. Your job is to...

## Step 1: Load product context
...

## Step 2: Search public sources
...
```

The **frontmatter** controls behavior:
- `disable-model-invocation: true` is important for skills that make many web calls or write files — you don't want them auto-triggering during a normal conversation.
- `allowed-tools` lists what the skill can use without pausing to ask permission. Without this, you'd get 20+ "Allow this tool?" prompts during a single run.

The **body** is plain Markdown instructions. Write them like you're briefing a colleague: step by step, with clear inputs, outputs, and constraints. Claude is smart — explain the *why* behind rules, don't just shout ALWAYS/NEVER in caps.

### $ARGUMENTS — passing input to skills

When a user types `/customer-pulse figma`, the word "figma" becomes available as `$ARGUMENTS` inside the skill body:

```markdown
Look for a matching file `product-context/{$ARGUMENTS}.md`
```

This is how you make one skill work for many products — the instructions stay the same, but the input changes.

### Skills vs. just asking Claude

Why bother with a skill file when you could just type a long prompt?

| | Typing a prompt | Using a skill |
|---|---|---|
| **Consistency** | Different every time | Same process, same output structure |
| **Iteration** | Improvements are lost | Fix the SKILL.md once, every future run benefits |
| **Sharing** | Copy-paste, hope for the best | Clone the repo, type `/skill-name` |
| **Composability** | One-shot | Skills can feed into each other |

The key insight: **a prompt gives you one answer. A skill gives you a process that gets better over time.**

### Further reference

For the complete specification — all frontmatter fields, triggering rules, size guidelines, and distribution options — see the [official skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills).

---

## Step 1: Install Claude Code

### What we're doing and why

Claude Code is an AI assistant that runs in your terminal. Unlike ChatGPT or Gemini, it doesn't live in a browser — it lives in your project. It can read your files, search the web, and run tools. You're installing it so you can use it to build the skill.

### Sub-steps

1. Open **Terminal** on your Mac. You can find it by pressing `Cmd + Space`, typing "Terminal", and hitting Enter. A window with a text cursor will appear — this is where you'll type commands.

2. Install Claude Code by pasting this command and pressing Enter:
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```
   > Expected output: A progress indicator, followed by a message like `Claude Code installed successfully` and the version number. The binary is installed to `~/.local/bin/claude`.

3. Close and reopen your Terminal (or open a new tab with `Cmd + T`) so the new command is available.

4. Verify the installation:
   ```bash
   claude --version
   ```
   > Expected output: A version number like `claude-code 1.x.x`

5. Launch Claude Code for the first time:
   ```bash
   claude
   ```
   > Expected output: A browser window opens asking you to log in with your Anthropic account. After logging in, return to the Terminal. You should see the Claude Code prompt — a text input where you can type messages to Claude.

6. Type `exit` or press `Ctrl + C` to quit Claude Code for now. You'll come back to it once the repo is ready.

   > **If something goes wrong:** Run `claude doctor` — it checks your installation and reports issues. If `claude` is not found, your shell may not have picked up the new path. Try running `source ~/.zshrc` or opening a completely new Terminal window.

### Checkpoint

Before moving on, verify that:
- [ ] `claude --version` returns a version number
- [ ] You successfully authenticated with your Anthropic account
- [ ] You can launch `claude` and see the Claude Code prompt

### What you just learned

You just installed a command-line AI tool. The **terminal** is just a text-based interface to your computer — you type commands, it runs them. Claude Code lives here because it needs direct access to your files and tools, something a browser-based chat can't do.

---

## Step 2: Create the GitHub repository

### What we're doing and why

You're creating a public repository (a **repo** — basically a project folder that lives on GitHub so anyone can download it) called `product-feedback-skill`. From this step on, you'll work in **Visual Studio Code (VS Code)** — a free code editor with a built-in terminal. It's much friendlier than a standalone Terminal window because you can see your files and your terminal side by side.

### Sub-steps

1. **Install VS Code** if you don't have it: go to [code.visualstudio.com](https://code.visualstudio.com), download the Mac version, and drag it to your Applications folder.

2. **Open VS Code.** You'll see a welcome screen. Ignore it for now.

3. **Open the built-in terminal** inside VS Code: go to the menu bar and click **Terminal → New Terminal** (or press `` Ctrl + ` ``). A terminal panel appears at the bottom of the VS Code window. This is where you'll type all commands from now on — no need to switch to the separate Terminal app.

4. In the VS Code terminal, check if you have `git` installed:
   ```bash
   git --version
   ```
   > Expected output: `git version 2.x.x`. If you get "command not found," macOS will prompt you to install Developer Tools — click "Install" and wait.

5. Check if you have the GitHub CLI (`gh`):
   ```bash
   gh --version
   ```
   > Expected output: `gh version 2.x.x`. If not installed, you need Homebrew first. Check with `brew --version`. If you don't have it, install it:
   > ```bash
   > /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   > ```
   > Then install `gh`:
   > ```bash
   > brew install gh
   > ```

6. Authenticate with GitHub:
   ```bash
   gh auth login
   ```
   > Follow the prompts: select GitHub.com, HTTPS, and authenticate via browser. It will open a GitHub page — log in and authorize.

7. Create the project folder and initialize the repo:
   ```bash
   cd ~/Documents
   mkdir product-feedback-skill
   cd product-feedback-skill
   git init
   ```
   > Expected output: `Initialized empty Git repository in /Users/yourname/Documents/product-feedback-skill/.git/`

8. **Open this folder in VS Code** so you can see the files as you create them. In VS Code, click **File → Open Folder**, navigate to `Documents/product-feedback-skill`, and click Open. The left sidebar (the **Explorer**) will show your project — currently almost empty.

9. Create a basic README so the repo isn't empty:
   ```bash
   echo "# Product Feedback Skill\n\nA Claude Code skill that collects and analyzes customer feedback from public sources." > README.md
   git add README.md
   git commit -m "Initial commit"
   ```

10. Create the repo on GitHub and push:
    ```bash
    gh repo create product-feedback-skill --public --source=. --push
    ```
    > Expected output: A URL like `https://github.com/yourusername/product-feedback-skill`

### Checkpoint

Before moving on, verify that:
- [ ] VS Code is open with the `product-feedback-skill` folder
- [ ] You can see `README.md` in the Explorer sidebar
- [ ] The VS Code terminal shows you're inside the project folder
- [ ] The repo exists on GitHub (visit the URL in your browser)

### What you just learned

A **git repository** is a folder that tracks every change you make to its files. **GitHub** is a website that hosts repos so others can access them. **VS Code** is your workspace — it shows your files on the left and a terminal at the bottom, so you never have to leave the app.

---

## Step 3: Describe your problem and let Claude build

### What we're doing and why

This is where the magic happens. You're going to describe your problem to Claude — in plain English, the way you'd explain it to a colleague — and Claude will design and build the entire skill: the folder structure, the SKILL.md instructions, the product context, everything. You don't need to know what a SKILL.md is yet. Claude figures out the architecture; you guide the conversation.

### Sub-steps

1. You should already have VS Code open with the `product-feedback-skill` folder and the terminal at the bottom (or right side — tip: drag the terminal panel to the right for a layout that feels more natural). If not, reopen VS Code, click **File → Open Folder**, and select `Documents/product-feedback-skill`.

   > Note: the `.claude` folder might be hidden by default in VS Code's Explorer. If you don't see it later, click the gear icon in the Explorer and make sure "Show Hidden Files" is enabled.

2. Launch Claude Code inside the VS Code terminal:
   ```bash
   claude
   ```

3. Describe your problem to Claude. Don't give technical instructions — just explain what you need like you'd explain it to a colleague:
   ```
   I'm a product manager and one of my jobs is to explore customer feedback
   across different platforms — app stores, review sites, forums — so I can
   make better decisions and understand the problems our users are facing.
   But as you can imagine, it's time consuming. It takes time to explore the web,
   I sometimes miss important sources, and I struggle to synthesize and identify
   the most actionable feedback. I was wondering if it makes sense to create
   a system here that helps me do that every time. Feel free to ask me any questions.
   ```
   > Expected output: Claude will ask you clarifying questions — what kind of products, what sources matter most, what format you want the output in. **Answer them naturally.** This is a conversation, not a form.
   >
   > When Claude asks about the product, tell it you're working with **Figma** — a collaborative design tool. This gives Claude a concrete example to build against.
   >
   > After a few exchanges, Claude will propose a plan. **Review the plan, then approve it.**

4. **Watch Claude build.** Once you approve, Claude will create everything:
   - The folder structure (`.claude/skills/customer-pulse/`, `product-context/`, `reports/`)
   - The **SKILL.md** — the instructions that tell Claude how to search, analyze, and report
   - The **product context** for Figma — features, segments, known issues
   - The **CLAUDE.md** — project-level documentation
   - A **report template** — the structure for the output

   Watch the VS Code Explorer on the left — you'll see files appear in real time. Claude will ask for permission to create each file — approve them.

   > **Key insight:** You didn't tell Claude "create a `.claude/skills/` folder" or "write a SKILL.md with frontmatter." You described your problem, and Claude figured out the entire architecture. That's the difference between using AI as a tool and collaborating with AI as a builder.

### Checkpoint

Before moving on, verify that:
- [ ] The Explorer shows: `CLAUDE.md`, `.claude/skills/customer-pulse/`, `product-context/`, `reports/`
- [ ] `.claude/skills/customer-pulse/SKILL.md` exists and contains instructions (click it, read it)
- [ ] `product-context/figma.md` exists with product information
- [ ] `CLAUDE.md` exists in the repo root

### What you just learned

You didn't type a single `mkdir` or `touch` command. You described a problem, had a conversation, and Claude built a complete skill project. **CLAUDE.md** is a briefing document that tells Claude about the project. The **SKILL.md** is the playbook — plain English instructions Claude follows when you invoke the skill. The **product context** is the knowledge base the skill reads before analyzing feedback. And all of it was created from a conversation about your actual problem.

---

## Step 4: Review the skill against best practices

### What we're doing and why

Claude just built your skill, but how do you know it's good? You're a PM, not a Claude Code expert. The answer: **you ask Claude to review its own work.** This is the double-loop workflow — one pass builds, another reviews against best practices. Your job is to be the decision-maker, not the inspector.

### Sub-steps

1. Before reviewing, take a moment to read what Claude built. Click on `SKILL.md` in VS Code's Explorer (right-click the tab → "Open Preview" for the formatted view). Skim it. You don't need to understand every line — just get a feel for the structure.

2. Now ask Claude to review the skill against best practices:
   ```
   Can you review the customer-pulse skill and check if it follows Claude Code
   best practices? Look at the SKILL.md structure, the frontmatter, the file
   naming, and anything else that could be improved. Be critical.
   ```
   > Expected output: Claude will read the skill files and come back with specific feedback. Common issues include:
   >
   > **File naming:** Claude might create `skill.md` (lowercase) instead of `SKILL.md` (uppercase). The official convention is uppercase.
   >
   > **Frontmatter settings you'll likely need to add:**
   > - `disable-model-invocation: true` — prevents the skill from auto-triggering during normal conversations. This skill makes 30+ web calls; it should only run when you explicitly type `/customer-pulse`.
   > - `allowed-tools: WebSearch, WebFetch, Glob, Read, Write` — without this, Claude pauses at every tool use to ask permission.
   > - `$ARGUMENTS` support — so `/customer-pulse figma` passes "figma" directly as input.
   > - A richer `description` with trigger phrases — "Use when the user wants to understand customer sentiment, research pain points, or check what users are saying on review sites."

3. **Share the feedback and ask Claude to fix it.** For example:
   ```
   Here's feedback from the review. Please fix these issues:
   1. Rename skill.md to SKILL.md (uppercase is the official convention)
   2. Add $ARGUMENTS support so /customer-pulse figma works directly
   3. Add disable-model-invocation: true to frontmatter
   4. Add allowed-tools to frontmatter
   5. Make the description more specific with trigger phrases
   ```

### Checkpoint

Before moving on, verify that:
- [ ] The file is named `SKILL.md` (uppercase)
- [ ] Frontmatter includes: `name`, `description` (with trigger phrases), `disable-model-invocation: true`, `allowed-tools`
- [ ] The skill supports `$ARGUMENTS`

### What you just learned

You just used a **double-loop process**: one pass builds, another reviews, you decide what to fix. You didn't need to read the Claude Code documentation yourself or memorize best practices. You asked Claude to check its own work — and it found real issues. This is a PM superpower: **you don't need to know the answer; you need to know the right question to ask.**

---

## Step 5: Enrich the product context

### What we're doing and why

Claude created a basic product context for Figma during the initial build, but it's probably thin — a few features, a handful of pain points, outdated releases. The product context is the single biggest lever on report quality: the richer it is, the smarter the feedback analysis. You're going to ask Claude to research and deepen it.

### Sub-steps

1. First, read what Claude already created. Click `product-context/figma.md` in VS Code's Explorer. How detailed is it? Are the known pain points specific or vague? Is the pricing current? Are customer segments defined?

2. Ask Claude to research and enrich the context:
   ```
   Research Figma's latest features, pricing, and known issues as of 2026.
   Update product-context/figma.md with:
   - Current pricing tiers and any recent changes
   - Releases from 2025-2026 (Figma AI, Make, any major updates)
   - More detailed known pain points with specifics
   - Customer segments (freelancers, startups, enterprise, developers, PMs)
   - Updated competitor list
   ```
   > Expected output: Claude searches the web for current information and updates the file.

3. **Review and correct.** Claude's web research is good but not perfect. Check the facts — especially pricing and recent controversies. Push back on anything wrong:
   ```
   The pricing is outdated — Figma now charges [correct amount]. Also add
   that Dev Mode being a separate paid seat has frustrated mixed
   designer/developer teams. Update the file.
   ```

4. **Add your own knowledge.** This is where the skill becomes yours:
   ```
   From what I've seen, many PMs complain that prototyping is still too limited
   for complex interactions. And the AI features (Figma Make) have gotten mixed
   reviews — some love it, some find it generates low-quality components.
   Add that to the known issues.
   ```

   > **For a real PM at a real company:** You wouldn't rely only on web research. You'd pull from your Confluence product specs, your Notion roadmap, your Jira backlog, your customer support ticket categories. Paste that into the product context file. The more your internal knowledge is in here, the better the skill performs.

### Checkpoint

Before moving on, verify that:
- [ ] `product-context/figma.md` has detailed, current information
- [ ] It covers: product overview, pricing, customer segments, features, known pain points, competitors
- [ ] The information is accurate (spot-check pricing and recent releases)

### What you just learned

The product context file is the **"memory"** of the skill. It's what makes this different from just googling "Figma complaints." When Claude analyzes feedback, it maps each complaint to your specific feature areas and customer segments. When you change this file (say, for your own product), the entire analysis shifts — without changing the skill instructions at all. Claude researched, you verified, you added your own expertise. Neither AI nor human alone would produce something this complete.

---

## Step 6: Run the skill and iterate

### What we're doing and why

Time to run the skill and see what happens. This is the most important step — and the most likely place where things won't work perfectly on the first try. **That's expected.** You'll run it, evaluate the output, and talk to Claude about what to improve. This iteration loop IS the build process.

### Sub-steps

1. Run the skill:
   ```
   /customer-pulse
   ```
   > Expected output: Claude loads the product context, runs 8-12 web searches across Reddit, Twitter, review sites, forums, and general web, fetches the top results, analyzes them, and writes a report to `reports/`. This takes a few minutes — watch it work.

   > **If the skill doesn't appear when you type `/customer-pulse`:**
   > - Check that `SKILL.md` has the correct frontmatter with `name` and `description`
   > - Check the file path: `.claude/skills/customer-pulse/SKILL.md`
   > - Try quitting Claude Code (`exit`) and relaunching

2. **Evaluate the report.** Click the generated report in `reports/` in VS Code's Explorer (right-click → "Open Preview" for formatted view). Ask yourself:
   - Did it find real feedback from real users? (Check the source URLs)
   - Are the themes meaningful or generic? ("Users want better performance" is generic. "Large file performance degrades above 50 frames, especially with Auto Layout" is specific.)
   - Did it use the product context? (Are complaints mapped to your feature areas and segments?)
   - Are there blind spots? (If the skill says nothing about what it *didn't* find, that's a gap.)

3. **Tell Claude what to improve — but improve the SKILL, not the report.** This is a critical principle: if you fix the report, you get a better report once. If you fix the SKILL.md, every future run — for any product — produces a better report automatically.

   Here are concrete improvements to try. Each one came from reading a real report and noticing what was missing. Pick 2-3 that feel most impactful:

   **Add a blind spots section** — the report tells you what it found, but not what it *didn't* find:
   ```
   The report doesn't tell me what it DIDN'T find. Update the SKILL.md to
   include a "Blind Spots & Gaps" section that lists: which source categories
   returned no useful data and why, which customer segments had little or no
   feedback, and which product areas from the product context had no mentions.
   Absence of data is a signal.
   ```

   **Separate what you already know from what's new** — this is where the real value is:
   ```
   The report lists themes but doesn't compare against the known pain points
   in the product context file. Update the SKILL.md so the analysis explicitly
   separates: "These issues were already in our known pain points and are
   confirmed by user feedback" vs "These issues are NEW discoveries not in
   our product context." That's the real value — surfacing what I didn't
   already know.
   ```

   **Make recommendations specific, not generic** — "publish a roadmap" could come from anyone:
   ```
   The recommended actions are too consultant-speak. "Publish a performance
   roadmap" could come from anyone. Update the SKILL.md so recommended actions
   reference specific data from the report. For example: "The March 2026
   regression was mentioned in 4+ threads in 3 weeks — prioritize investigating
   that specific update" is better than "improve performance."
   ```

   **Add Monday-morning actions** — strategy is nice, but what do I do *right now*:
   ```
   Update the SKILL.md to add a section at the very top of the report called
   "Top 3 this week" — three concrete, time-boxed actions a PM could take
   Monday morning. Not strategy items — things like "Read this specific thread
   (link) to hear exact user language" or "Verify if this bug has been resolved."
   ```

   **Track whether things are getting worse or better** — trajectory matters more than current state:
   ```
   Update the SKILL.md so each theme includes whether sentiment is getting
   worse, stable, or improving — with evidence. "Performance — worsening
   (March 2026 regression added acute pain)" vs "Pricing — stable (same
   complaints since March 2025, no new escalation)." This helps prioritize:
   worsening needs attention now, stable can wait.
   ```

4. **Run the skill again** after Claude updates the SKILL.md:
   ```
   /customer-pulse
   ```
   > Compare the second report to the first. Open both in VS Code side by side. What improved? What's still missing?

5. **Do at least 2-3 iterations.** Each round: run the skill → read the report → tell Claude what to improve in the SKILL.md → Claude updates the instructions → run again. Each iteration raises the floor for every future run.

   > **Tip:** Keep both versions of the report (rename the first one before running again) so you can compare before and after. The difference is dramatic — and it's proof that the iteration loop works.

### Checkpoint

Before moving on, verify that:
- [ ] The skill runs without errors
- [ ] It produces a report saved to `reports/`
- [ ] The report contains real feedback with source URLs
- [ ] You've iterated at least twice and the report quality improved
- [ ] The SKILL.md now includes the improvements you asked for

### What you just learned

Building a skill is an **iterative process**, not a one-shot task. And the key insight: **always improve the skill, never just the output.** When you fix the SKILL.md, you're raising the floor for every future run. When you fix a single report, you've done a one-time edit that's lost next time. This is what separates a skill from a prompt — a prompt gives you one answer, a skill gives you a *process* that gets better over time.

---

## Step 7: Generalize for any product

### What we're doing and why

Right now the skill works for Figma. You need to make sure it works for *any* product. This means the skill instructions should be product-agnostic (they reference the product context file, not "Figma" directly) and it should be easy to set up a new product.

### Sub-steps

1. Ask Claude to review the SKILL.md for any Figma-specific references:
   ```
   Review the SKILL.md and check if there are any hardcoded references to Figma.
   The skill should be product-agnostic — it should read the product name from
   product-context/product.md, never mention Figma directly. Fix anything
   that's hardcoded.
   ```

2. **Build a second skill to auto-generate the product context.** Asking people to fill in a blank template is friction. Why not build a skill that does the research for them?

   ```
   I want to create a second skill called "product-context". When a reader runs
   /product-context Slack (or any product name), it should:
   1. Research that product on the web — features, pricing, customer segments,
      known issues, competitors, community forums
   2. Generate a product context file at product-context/[product-name].md in
      the same format as the Figma one
   3. Tell the user to review and enrich it with their own knowledge before
      running /customer-pulse
   ```

   > This is the moment skills start composing: one skill's output feeds another skill's input. `/product-context` builds the setup, `/customer-pulse` uses it.
   >
   > **Important:** The auto-generated context is a quick start, not the final version. For a reader who already has internal product documentation — a product brief in Confluence, a roadmap in Notion, customer segment definitions, support ticket categories — pasting that into the context file will always be richer than web research. The three paths are:
   > - **Quick start:** Run `/product-context [product]` for a web-researched baseline
   > - **Rich start:** Paste your existing internal docs into the context file
   > - **Best of both:** Run the skill first, then enrich with internal knowledge

3. **Test with a completely different product.** Set up Slack (or any product you know well), then run the analysis:
   ```
   /product-context Slack
   ```
   > Review the generated context file. Spot-check the pricing, features, and pain points. Enrich it with your own knowledge. Then:
   ```
   /customer-pulse slack
   ```
   > Does it produce a useful report for a product it wasn't built for? This is the real test of generalization.

4. Commit everything and push:
   ```bash
   git add -A
   git commit -m "Complete customer-pulse skill with product context and report template"
   git push
   ```

### Checkpoint

Before moving on, verify that:
- [ ] SKILL.md contains no Figma-specific hardcoded references
- [ ] The `/product-context` skill exists and generates a useful context file
- [ ] The skill produces useful results for at least one product other than Figma
- [ ] Everything is pushed to GitHub

### What you just learned

A good skill is **product-agnostic in its instructions but product-specific in its context.** The SKILL.md defines the *process* (search, fetch, analyze, report). The product context file provides the *knowledge* (what to look for, who the users are, what's already known). Changing the context changes the output — without touching the skill. This separation is what makes the skill reusable and is the key architectural insight of the whole build.

---

## What you built

You now have:
- **Two composable skills** — `/product-context` generates the input, `/customer-pulse` produces the analysis
- **A reusable process** — swap the product context file and the entire analysis shifts, without changing a single instruction
- **A living system** — every time you improve the SKILL.md, every future run for every product benefits

The final project structure:

```
.claude/
  skills/
    customer-pulse/
      SKILL.md                  # Feedback analysis workflow
      templates/
        report-template.md      # Output template
    product-context/
      SKILL.md                  # Product research skill
product-context/
  figma.md                      # Product context (input)
  slack.md                      # Product context (input)
reports/
  figma-pulse-2026-04-04.md     # Generated report (output)
  slack-pulse-2026-04-04.md     # Generated report (output)
CLAUDE.md                       # Project instructions for Claude Code
```

## Further reading

- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills)
- Compare `reports/figma-pulse-2026-04-04-v1.md` and `reports/figma-pulse-2026-04-04-v2.md` in this repo to see how skill iterations improve output quality

# Basecamp Coffee - Loyalty Program Turnaround

## Project Overview

You are the new manager of Basecamp Coffee's struggling loyalty program. You've been given 3 months to turn it around or the program gets shut down.

This repository is the working environment for **Claude Code for Everyone (CC4E)**, an interactive course teaching Claude Code to non-technical users. The course uses a continuous narrative scenario (Basecamp Coffee) rather than abstract lessons.

## The Scenario

### The Company: Basecamp Coffee
- Regional coffee chain: **45 locations** across the Pacific Northwest (Seattle, Portland, Boise)
- Founded 2015, profitable but growth stalling
- Known for: locally-roasted beans, community spaces, supporting local artists
- Brand positioning: warm, authentic neighborhood coffee shop

### The Problem
The "Basecamp Rewards" loyalty program launched 6 months ago with a $40K investment is failing:
- 12,400 sign-ups but only 26% monthly active users
- Only 12% of customers have made a second purchase
- Visit frequency down to 1.2 visits/month (was 3.8)
- 89% of members stuck at lowest tier (Trailblazer)
- 30-day retention: 27% (target: 60%)
- ROI declining from 1.8 to 0.5
- NPS for program: 12 (but brand NPS stable at 67 — customers love Basecamp, not the program)
- Most common customer feedback: "fine but forgettable"

### The Solution
**Coffee Personality Quiz** - A fun, engaging quiz that:
- Matches customers to their perfect coffee personality type
- Creates emotional connection with the brand
- Gives customers a sense of identity and belonging
- Makes the loyalty program feel personal, not transactional
- Answers the #1 question customers already ask baristas: "What should I try?"

## Repository Structure

```
course-materials/
├── .claude/                      # Claude Code configuration
│   ├── agents/                   # Custom sub-agent definitions
│   │   ├── barista-lead.md      # (•‿•) Ground-level operations perspective
│   │   ├── exec.md              # (ಠ_ಠ) Leadership/CFO perspective
│   │   └── product-designer.md  # (◠‿◠) UX/experience perspective
│   ├── commands/                 # Slash commands for 13 lesson triggers
│   │   ├── start-1-1.md ... start-1-8.md   # Module 1 lessons
│   │   └── start-2-1.md ... start-2-5.md   # Module 2 lessons
│   ├── SCRIPT_INSTRUCTIONS.md   # Guidelines for teaching lessons
│   └── settings.local.json      # Permission configuration
├── company-context/              # Background scenario files
│   ├── SCENARIO.md              # Company overview, your role, the stakes
│   ├── LOYALTY-PROGRAM.md       # Program structure, tiers, metrics
│   └── BRAND-VOICE.md           # Communication guidelines and tone
├── inherited-chaos/              # The mess left by previous manager
│   ├── member-data-summary.csv  # 6 months of engagement metrics
│   ├── previous-manager-notes.md # Marcus's handoff notes
│   ├── customer-feedback/        # 4 months of feedback (Jan-Apr)
│   ├── competitor-research/      # 5 competitor analysis files
│   └── old-campaigns/            # 10 previous campaign files
├── lesson-modules/               # 13 scripted interactive lessons
│   ├── 1.1-introduction/        # Welcome & course overview
│   ├── 1.2-file-exploration/    # Navigate files, set up workspace
│   ├── 1.3-working-with-files/  # Extract, synthesize, templates, images, web
│   ├── 1.4-commands-navigation/ # Slash commands, shortcuts, power features
│   ├── 1.5-agents/              # Parallel processing with multiple instances
│   ├── 1.6-custom-sub-agents/   # Create persistent advisory team
│   ├── 1.7-claude-md/           # Persistent project memory
│   ├── 1.8-power-features/      # Celebration and Module 2 preview
│   ├── 2.1-setup/               # Vibe coding mindset and folder setup
│   ├── 2.2-plan/                # Interview process for requirements
│   ├── 2.3-build-iterate/       # Scaffold, build, refine with screenshots
│   ├── 2.4-github/              # Version control and backup
│   └── 2.5-go-live/             # Deploy to Vercel
├── templates/                    # Document templates
│   └── leadership-update-template.md
├── attachments/                  # Images and assets
│   └── loyalty-flyer.jpg
├── quiz-project/                 # Empty — Module 2 builds the app here
├── analysis/                     # Generated analysis outputs
├── organized/                    # Student-organized content
├── reviews/                      # Feedback from sub-agents
│   └── synthesis-feedback.md
├── CLAUDE.md                     # This file — project memory
├── README.md                     # Course overview and getting started
└── course-structure.json         # Lesson metadata and structure
```

## Course Structure

### Module 1: Claude Code Fundamentals (~3 hours)
Non-technical, learning-by-doing. No coding required.

| Lesson | Topic | What Students Learn |
|--------|-------|-------------------|
| 1.1 | Introduction | Welcome, overview, scenario setup |
| 1.2 | File Exploration | Navigate files, visual workspace setup |
| 1.3 | Working with Files | Extract, synthesize, templates, images, web research |
| 1.4 | Commands & Navigation | Slash commands, shortcuts, think keywords |
| 1.5 | Agents | Parallel processing (10 agents analyze 10 campaigns) |
| 1.6 | Custom Sub-agents | Create 3-perspective advisory team |
| 1.7 | CLAUDE.md | Persistent project memory |
| 1.8 | Power Features | Recap and Module 2 preview |

### Module 2: Vibe Coding (~1.5-2 hours)
Build the Coffee Personality Quiz as a real web app.

| Lesson | Topic | What Students Learn |
|--------|-------|-------------------|
| 2.1 | Setup | Vibe coding mindset, folder setup |
| 2.2 | Plan | Requirements gathering interview |
| 2.3 | Build & Iterate | Scaffold, build, refine with screenshots |
| 2.4 | GitHub | Version control and backup |
| 2.5 | Go Live | Deploy to Vercel with real URL |

## Key Stakeholders

- **Dana** - Your boss, regional director. Practical, data-focused, skeptical but supportive
- **Leadership** - Corporate executives deciding the program's fate
- **Store Managers** - Frontline staff who need to champion the program
- **Customers** - Primarily millennials and Gen Z who value experiences over transactions
- **Marcus** - Previous manager who left notes and half-finished ideas

## Three-Perspective Advisory Team

The custom sub-agents in `.claude/agents/` provide multi-perspective analysis:

| Agent | Focus | Key Question |
|-------|-------|-------------|
| **(ಠ_ಠ) Exec** | ROI, metrics, business impact, risk | "What's the ROI? How do we measure success?" |
| **(◠‿◠) Product Designer** | User emotions, identity, engagement | "How does this make the user feel?" |
| **(•‿•) Barista Lead** | Customer reality, staff buy-in, authenticity | "Here's what customers actually say..." |

## Brand Voice

Basecamp Coffee IS:
- Warm and welcoming (like a neighborhood coffee shop)
- Playful but not juvenile
- Authentic and unpretentious
- Community-focused

Basecamp Coffee is NOT:
- Corporate or stiff
- Overly quirky or trying too hard
- Luxury/exclusive positioning
- Generic coffee chain speak

Language guidelines:
- Say "community" not "customers"
- Say "baristas" not "team members"
- Sign off: "See you soon!" not "Best regards,"
- Visual: Forest green, warm cream, natural wood, hand-drawn illustrations

## Key Metrics to Track

- **Repeat purchase rate**: Currently 12% (goal: improve significantly)
- **Visit frequency**: Currently 1.2 visits/month (was 3.8)
- **Monthly active users**: 26% (from 12,400 sign-ups)
- **30-day retention**: 27% (target: 60%)
- **Engagement**: Quiz completion rate, social shares
- **Program NPS**: Currently 12 (brand NPS: 67)
- **Customer lifetime value**: Track improvements over time

## Technology Stack

### Current Repository
- Course materials only (markdown, CSV, JSON, images)
- No application code yet
- Git-managed with GPG signing enabled

### Module 2 Target Stack
- **Language**: JavaScript/TypeScript
- **Framework**: Next.js (scaffolded with `npx create-next-app@latest`)
- **Deployment**: Vercel
- **Version Control**: GitHub (using `gh` CLI)
- **Build directory**: `quiz-project/`

## Development Conventions

### Git
- `.gitignore`: `.DS_Store`, `node_modules/`
- Commit messages should be clear and descriptive
- Module 2 introduces GitHub workflow with `gh` CLI

### Lesson Script Conventions
Each lesson in `lesson-modules/` is a scripted interactive conversation using these markers:
- **STOP** - Pause and wait for student response
- **USER** - Expected response (students may phrase differently)
- **ACTION** - Commands or files to create
- **[Bracketed text]** - Conditional guidance
- Never break the fourth wall — speak naturally, never mention "the script"

### File Organization
- `analysis/` — For generated synthesis and analysis outputs
- `organized/` — For student-reorganized content from inherited chaos
- `reviews/` — For multi-perspective feedback documents
- `quiz-project/` — Reserved for Module 2 web application build

## What's Been Done So Far

- Analyzed customer data and loyalty program performance
- Identified the core problem: lack of personality and emotional connection
- Developed the Coffee Personality Quiz concept
- Created initial research and analysis documents
- Set up three-perspective advisory team (Exec, Designer, Barista Lead)

## Next Steps

- Build the Coffee Personality Quiz web application (Module 2)
- Design quiz questions and personality types
- Create shareable results and social media integration
- Plan rollout strategy with store managers
- Set up metrics tracking and A/B testing

## Working Style Preferences

- Be direct and action-oriented
- Focus on practical implementation over theory
- Use data to validate decisions
- Keep things simple and executable
- View problems from multiple perspectives (Exec, Designer, Barista)

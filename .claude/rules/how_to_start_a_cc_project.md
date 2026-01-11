# How to Start Claude Code Projects the Right Way
**The PSB System: Plan, Setup, Build**

## Core Idea
Freestyle prompting leads to messy, inefficient projects. A simple structured system makes Claude Code projects dramatically easier and cleaner to build.

The author proposes the **PSB system**:
- **Plan**
- **Setup**
- **Build**

---

## Phase 1: PLAN

### Why Planning Matters
15 minutes of planning can save hours or days of rework. Clear intent leads to better outputs from Claude.

### The 2 Key Questions
1. **What is the goal of the project?**
   - Learning
   - Prototyping
   - MVP validation
   - Shipping to real users  
   This determines how much polish, security, and rigor you need.

2. **What are the milestones?**
   - Define MVP first
   - Decide what is explicitly out of scope
   - Plan future versions incrementally

### Using AI to Plan Better
- Ask Claude to **ask you questions**
- Provide a rough brainstorm and request clarification questions
- Use voice conversations with AI, then summarize into markdown

### Project Spec Document
A lightweight hybrid of a PRD and Engineering Design Doc, tailored for Claude Code.

#### Product Requirements
- Who is it for
- What problem it solves
- What it should do
- Be explicit about user flows and interactions
- Define milestones and what “done” means

#### Engineering Requirements
- Explicit tech stack choices
- Architecture overview
- Database schema and APIs
- Infrastructure provisioning early
- Ask Claude to research stack options if unsure

---

## Phase 2: SETUP

A 7-step checklist to fully configure Claude Code.

### 1. GitHub Repository
Benefits:
- Code anywhere
- GitHub CLI and Claude Actions
- Easy deployments
- Branch-based workflows
- Issue-based development
- Parallel Claude instances

### 2. Environment Variables
- Ask Claude to generate a `.env.example`
- Fill credentials upfront to avoid interruptions

### 3. `CLAUDE.md`
Acts as project memory. Keep it concise.

Include:
- Project goals and architecture
- Design and UX guidelines
- Constraints and policies
- Git workflows
- Common commands
- Testing rules

Link to other docs instead of duplicating content.

### 4. Automated Project Documentation
Separate from `CLAUDE.md`, but referenced by it.

Core docs:
- `architecture.md`: describe the high level architecture, data flow, and component relationships.
- `changelog.md`: notable changes over time.
- `project_status.md`: defines the project milestones, what has been accomplished, and what is next.
- `features.json`: list of features with statuses. Contains for each feature, the id, category, description, verification list and passes (boolean).
e.g.

```json
{
  "project": "Personal Trainer App",
  "description": "Flutter mobile app with offline-first architecture, passwordless magic link + device-bound biometric/PIN authentication, and Stripe payments",
  "features": [
    {
      "id": "F001",
      "category": "Project Setup",
      "description": "Initialize Flutter project with correct SDK version and folder structure",
      "verification": [
        "Run 'flutter --version' and verify version >= 3.19.0",
        "Check lib/ folder structure matches plan.md architecture",
        "Verify pubspec.yaml exists with correct app name"
      ],
      "passes": true
    },
  ],
  "summary": {
    "total": 46,
    "passing": 46,
    "failing": 0,
    "categories": [
      "Project Setup",
      "Core Infrastructure",
      "Theme",
      "Database",
      "Navigation",
      "Authentication - Domain",
      "Authentication - Data",
      "Authentication - Presentation",
      "Authentication - Testing",
      "Biometric Authentication",
      "Offline Sync",
      "Payments",
      "Push Notifications",
      "Analytics",
      "Crashlytics",
      "Deep Linking",
      "Testing",
      "CI/CD"
    ]
  },
  "notes": [
    "Each feature must have explicit verification steps",
    "Features should be granular and completable in one session",
    "Never mark a feature as passing without running verification steps",
    "Git commit after each completed feature",
    "Update claude-progress.txt after each session"
  ]
}
```

Ask Claude to auto-update them during development.

### 5. Plugins
Customùization to extend Claude Code for more productive development.
Can be a combination of:
- Slash commands
- MCP servers
- Sub-agents
- Hooks
- Skills

Tips: Get through Anthropic Marketplace for prebuilt plugins.

Recommended:
- Anthropic Frontend Plugin
- Feature Dev Plugin
- Every Compound Engineering Plugin

### 6. MCP Servers
Connect Claude to external tools.

Common MCPs:
- Database MCPs (MongoDB, Supabase)
- Playwright or Puppeteer
- Vercel
- Analytics and project management tools

### 7. Slash Commands and Sub-agents
- **Slash commands**: shortcuts in main context
- **Sub-agents**: isolated, parallel task agents

Recommended sub-agents:
- Changelog updater
- Frontend testing agent
- Retro agent for continuous improvement

---

## Advanced Setup (Optional but Powerful)

### Preconfigured Permissions
- Auto-allow safe commands
- Prevent Claude from stalling on permission prompts

### Hooks
Automated scripts at key moments.
Examples:
- Auto-fix failing tests
- Slack notifications when permission is needed

---

## Phase 3: BUILD

### Building the MVP
- Ask Claude to build Milestone 1 from the spec
- Use plan mode first
- Leverage parallel sub-agents

---

## 3 Development Workflows

### 1. Single Feature Workflow
Steps:
1. Research
2. Plan
3. Implement
4. Test

Plan mode is critical for high-quality results.

### 2. Issue-Based Development
- GitHub issues as source of truth
- Claude works directly on issues
- Easy parallelization
- Can auto-generate issues from specs

### 3. Multi-Agent Development (Multi-Clauding)
- Multiple Claude instances
- Git worktrees for isolated branches
- Merge when complete
- Extremely powerful for parallel feature work

---

## Productivity Tips

1. **Use the best models**
   - Opus for planning and complex tasks
   - Sonnet for implementation
   - Haiku for simple fixes

2. **Continuously update `CLAUDE.md`**
   - Keep docs and code in sync
   - Automate updates with slash commands

3. **Regression Prevention**
   - When Claude makes a mistake, encode the rule
   - Let Claude auto-update `CLAUDE.md`

4. **Throw Away Bad Work**
   - Code is cheap
   - Restarting is often faster
   - Use checkpoints and rewind freely

---

## Final Takeaway
Structure beats improvisation.  
Even applying a few elements of the PSB system leads to faster, cleaner, and more scalable Claude Code projects.


# Personal Improvement System - CLAUDE.md

## Project Vision

A local-first personal improvement system that tracks consistency, progress toward goals, and achievements over time. The system functions as a personal mirror, highlighting reality without judgment or motivation.

**Core Purpose:** Compare current performance against past self through immutable historical records.

## Goals & Success Criteria (6 months)

- Daily logging becomes habitual
- Visualizations accurately show streaks, patterns, and improvement areas
- Contracts evolve without breaking past data
- Comparison to past self is clearly visible and actionable

## Tech Stack

| Component | Technology |
|-----------|-----------|
| **Backend** | Python + FastAPI/Django |
| **Database** | SQLite (local, Git-tracked) |
| **Frontend** | Server-rendered HTML, minimal JS |
| **Configuration** | YAML (versioned contracts) |
| **Visualization** | HTML dashboards with auto-generated graphs |
| **Platform** | Local web application (localhost) |

**Key Principle:** Intentionally boring, durable, and honest. Designed to survive years, not weeks.

## Architecture Layers

1. **Contracts Layer** - YAML-defined, versioned over time
2. **Logs Layer** - SQLite database with immutable past logs
3. **Rules Layer** - Simple condition logic for compliance evaluation
4. **Reports Layer** - HTML dashboards with auto-generated graphs
5. **Frontend Layer** - Dumb renderer, no business logic

## Design Principles

- **Simplicity:** Linear daily flow
- **Honesty:** Highlight failures more than successes
- **Durability:** Strict layer separation
- **Extensibility:** Future-proofing via new visualizations

### Visual & UX
- **Theme:** Minimalist, dark mode
- **Palette:** Colorblind-safe
- **Feedback:** Red for failures (alarming), green for successes (celebratory)
- **Philosophy:** Encourage honest self-reflection with minimal friction

## Development Workflow: Incremental Feature Implementation

This project uses an **incremental workflow** to manage development efficiently, ensuring proper testing and resumable progress.

### Workflow Overview

1. **Initialize Project** - Set up project structure, dependencies, and documentation
2. **Define Features** - Create `features.json` with all features and test steps
3. **Implement One-at-a-Time** - Work through features sequentially from `features.json`
4. **Test Immediately** - Run all verification steps before marking feature complete
5. **Commit & Track Progress** - Git commit after each completed feature, update `progress.md`
6. **Resume if Needed** - Use progress files to pick up where you left off

### Feature Implementation Cycle

For each feature in `features.json`:

1. **Research** - Review existing code and patterns
2. **Plan** - Use plan mode to design the solution
3. **Implement** - Write code following architecture layers
4. **Test All Steps** - Execute every test/verification step from `features.json`
5. **Mark Complete** - Set `"passes": true` in `features.json` ONLY after all tests pass
6. **Commit** - Git commit with clear message referencing the feature
7. **Update Progress** - Add completion summary to `progress.md`
8. **Move to Next** - Proceed to next feature with `"passes": false`

### Key Files for Tracking

- **`features.json`** - Master list of all features with test steps and pass/fail status
  - Only mark `"passes": true` after full verification
  - Never change feature list except for status updates

- **`progress.md`** - Session-by-session work log
  - Updated after each completed feature
  - Allows resuming work across sessions
  - Tracks blockers and decisions

### Benefits of This Approach

✅ **Prevents Context Loss** - Progress is tracked in Git and files, not just memory
✅ **Ensures Testing** - Features marked complete only after all tests pass
✅ **Recoverable Progress** - Session ends? Pick up from `progress.md`
✅ **Clear Commits** - Each commit is mergeable and represents completed work
✅ **Scalable** - Works well for single developer or multi-agent teams

## Common Commands

```bash
# Development
python -m pip install -r requirements.txt
python app.py  # Start local server

# Testing
pytest

# Git
git add .
git commit -m "message"
git push
```

## Key Rules

- **Immutable Logs:** Historical data is frozen—never recalculated when contracts change
- **Versioning:** Breaking contract changes are acceptable if versioned and documented
- **Git Strategy:** Code, data (SQLite), and configs all tracked together for full history
- **No AI in v1:** AI integration is a future feature, not in MVP

## Documentation Structure

- **project-overview.md** - Full project vision, goals, and non-goals
- **tech-stack.md** - Detailed technology justifications
- **design.md** - Complete design and UX specifications
- **how_to_start_a_cc_project.md** - PSB system (Plan, Setup, Build) methodology

## Next Steps

1. **[Initialization Agent]** Set up project structure and dependencies
2. **[Initialization Agent]** Create `features.json` with all features and test steps (all marked `false`)
3. **[Initialization Agent]** Create `progress.md` template for session tracking
4. **[Coding Agent]** Start with Feature 1: Create initial YAML contract definitions
5. **[Coding Agent]** Continue through features one-at-a-time (Research → Plan → Implement → Test → Commit)

---

**Stack Philosophy:** Local-only by default. Human-readable configuration. Versioned personal history. Low friction daily usage. Strict logic with humane feedback.

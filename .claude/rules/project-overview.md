# Project Overview

## Project Vision

A local-first personal improvement system that tracks consistency, progress toward goals, and achievements over time. The system functions as a personal mirror, highlighting reality without judgment or motivation, with the core purpose of comparing current performance against past self.

## Goals

* Track execution of daily habits, training, food, and short-term goals.
* Provide visual feedback via HTML dashboards and graphs.
* Preserve a historical record of contracts and logs for reflection.
* Maintain a clean, linear flow in the system for simplicity.
* Support reflection, journaling, and decision-making over time.

### Success Criteria (6 months)

* Daily logging is habitual.
* Visualizations accurately show streaks, patterns, and areas for improvement.
* Contracts evolve without breaking past data.
* Comparison to past self is clearly visible and actionable.

## Non-Goals

* Motivational or coaching messages.
* AI intervention in v1.
* Social sharing.
* Cloud syncing.

## Architecture Overview

**Style:** Monolithic, clean architecture with strict layer separation.

**Layers:**

1. **Contracts Layer**

   * YAML-defined contracts
   * Versioned over time
2. **Logs Layer**

   * SQLite database
   * Immutable past logs
3. **Rules Layer**

   * Simple condition logic for evaluating compliance
4. **Reports Layer**

   * HTML dashboard, graphs automatically generated
   * Full-page refresh acceptable
5. **Frontend Layer**

   * Dumb renderer, no business logic

### Data Flow

1. **Log first**

   * User inputs daily logs (training, food, tasks, etc.)
2. **Evaluate**

   * Rules layer evaluates compliance with contracts
3. **Visualize later**

   * Reports layer generates updated dashboards, streaks, and historical views

### Versioning and Data Philosophy

* Historical data is **frozen**; never recalculated when contracts change.
* Breaking changes to contracts are acceptable if **versioned and documented**.
* Past logs remain immutable, preserving a trustworthy history.

## Design Principles

* **Simplicity:** Linear daily flow.
* **Honesty:** Highlight failures more than successes.
* **Durability:** Maintain clean separation of layers.
* **Extensibility:** Future-proofing primarily for new visualizations.

## MVP Scope

* Daily execution and tracking of contracts.
* Logging and immutable history.
* HTML dashboards with automatic graphs.
* Versioned YAML contracts.

This document serves as the north star for project decisions, guiding architecture, features, and future expansions.


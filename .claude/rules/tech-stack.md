# Tech Stack

## Overview

This project is a local-first personal improvement system running on localhost. It focuses on discipline, contracts, and long-term self-tracking rather than task management. The stack prioritizes speed of execution, simplicity, and transparency.

---

## Core Principles

* Local-only by default
* Human-readable configuration
* Versioned personal history
* Low friction daily usage
* Strict logic with humane feedback

---

## Platform

**Type:** Local web application (localhost)

**Access:** Browser-based

**Rationale:**

* Rich visualization (dashboards, graphs)
* Comfortable daily usage
* No deployment or hosting overhead

---

## Backend

**Language:** Python

**Framework (proposed):**

* FastAPI or Django (lightweight setup)

**Why Python:**

* Fast to implement
* Strong ecosystem for data, dates, and stats
* Easy future AI integration

---

## Frontend

**Type:** Server-rendered HTML or lightweight JS

**Initial approach:**

* Minimal frontend logic
* HTML templates
* CSS for clarity

**Evolution path:**

* Optional React or HTMX later if complexity grows

---

## Data Persistence

**Database:** SQLite

**Characteristics:**

* Local file
* Simple backup via Git
* Reliable querying for stats

---

## Configuration

**Format:** YAML

**Used for:**

* Contract definitions
* Rules and thresholds
* Scoring logic

**Versioning:**

* Contracts are versioned over time
* Old contracts remain immutable
* Changes create new versions

---

## Validation Philosophy

**Type:** Soft validation

**Behavior:**

* Invalid or missing data allowed
* System flags issues visually
* Missed days automatically logged as failures

**Goal:**

* Avoid friction
* Preserve honesty

---

## Visualization

**Output:** HTML dashboard

**Features:**

* Calendar heatmaps
* Streak tracking
* Automatic graphs
* Weekly and monthly summaries

**Generation:**

* Graphs generated automatically on page load or refresh

---

## Automation

**Execution:**

* Manual daily usage
* Optional cron or scheduler for reminders or pre-processing

**Notifications:**

* None initially
* System reacts only when opened

---

## Version Control

**Git strategy:**

* Code and data tracked together
* SQLite database committed
* YAML configs committed

**Purpose:**

* Full personal history
* Auditability
* Long-term reflection

---

## AI Integration (Future)

**v1:** No AI

**Later:**

* External API for summaries
* Reflection assistance
* Pattern detection

---

## Time Budget

**Daily interaction:** 10+ minutes acceptable

**Implication:**

* Reflection fields encouraged
* Deeper weekly reviews

---

## Non-Goals

* Mobile app
* Cloud sync
* Social or sharing features
* Gamification for others

---

## MVP Summary

* Python backend
* SQLite database
* YAML-defined contracts
* Local web dashboard
* Git-tracked personal history

This stack is intentionally boring, durable, and honest. It is designed to survive years of usage, not weeks of motivation.


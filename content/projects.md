---
title: "Projects"
description: "Personal tooling — simulation, and agentic workflows built on the Anthropic API and Claude Code."
hideMeta: true
ShowBreadCrumbs: false
---

## Simulation

### Silmulator · *closed source*

A polyglot **C++/Python/C** simulator for SIL, HIL and CIL testing, with **SCPI** command simulation and a **PyQt6** UI; most of the tooling is Python. Next up: HIL timing instrumentation, starting with deadline monitoring and frame-time measurement.

## Agentic engineering

### Multi-Agent Autonomous Builder

An Orchestrator/Executor pipeline on the **Anthropic API**: agents take alternating turns, every change is auto-committed with **role-attributed Git commits**, prompts are logged, and API calls go through **token-bucket rate limiting** with retry. I have used it for overnight autonomous builds on AWS EC2.

### PR Desk

A pull-request tracker where several "scout" agents test and propose changes while I review, approve and comment. Used on my personal projects.

### Autonomous-agent Docker sandbox

A persistent sandbox for unattended Claude Code runs: no host mounts, a prebaked toolchain, with WSL and macOS variants.

### `/make-tickets` and `jira_to_claude_md.py`

A Claude Code slash command that files JIRA Cloud tickets — Atlassian Document Format conversion, idempotency by writing issue keys back, and a dry-run mode — plus a script that injects JIRA ticket descriptions into `CLAUDE.md` so an agent starts with the ticket's context.

### Watch-video skill

Extracts frames and transcripts from YouTube videos for an agent to read: a duration-aware frame budget, a Whisper fallback when there are no captions, and map-reduce chunking for long videos.

## Learning

### [software-lessons](https://github.com/bjl14710/software-lessons)

A lesson and drill generator: shuffled multiple choice, keyword-checked written recall, and an integrity guard that rejects drills made only of multiple choice.

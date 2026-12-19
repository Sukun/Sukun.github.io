---
title: "auto_research: A Personal AI Research Lab"
excerpt: "Orchestration system that turns a research idea into a researched, implemented and verified result by coordinating existing AI products as a virtual research team.<br/>"
collection: portfolio
---

**Role:** Designer and developer (personal project)  
**Period:** July 2026–present  
**Code:** private repository (over 1,500 commits)

## Overview

auto_research is a file-backed orchestration system for a one-person AI research lab. It asks a practical question: how can a vague idea be developed into a researched, reviewed, implemented, tested and verified result while keeping human attention and metered token cost low?

Instead of building another multi-agent framework, it treats existing AI products (Claude Code, Codex, ChatGPT, Perplexity and others) as members of a virtual research team. Its job is to run the lab around them: assign roles, pass work between them, check the results and stop when a human decision is needed.

## Design

- **Artifact-driven hand-offs:** the AI products work through explicit files (goal, research evidence, final plan, code diff, test evidence, review decision) rather than one ever-growing shared chat history. This makes each step auditable, recoverable and independent of any single model.
- **Human gates:** the person acts like a PI. They set the goal, decide key design trade-offs and review the outcome; routine research, coding, testing and revision run automatically.
- **Reliability first:** every hand-off is saved, the scheduler stops on an uncertain state instead of guessing, and work is never silently deleted. Runs are archived in Git and checked by an automated test suite.
- **Subscription-first:** uses AI subscriptions the user already has, with APIs, command-line tools, browser products and local models as interchangeable resources.
- **Multi-stage research loop:** a monitoring script advances research stages, and a reviewing agent is called only at checkpoints, on errors or to set the next goal.

This project applies my experience with large, multi-step scientific workflows (validation, provenance and reproducibility) to AI-assisted research and software development.

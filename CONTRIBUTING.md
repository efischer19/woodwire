# Contributing to Woodwire

> **Note:** Woodwire was built for personal use. While you're welcome to clone, fork, and use it, expect limited maintenance and active support. This project is shared "as-is" for educational purposes and personal projects. If you find bugs or have ideas, feel free to open an issue—but understand that responses may be infrequent.

Thank you for your interest in contributing! If you choose to help improve this project, please follow the guidelines below.

## Development Philosophy

This project adheres to the principles documented in [`meta/DEVELOPMENT_PHILOSOPHY.md`](./meta/DEVELOPMENT_PHILOSOPHY.md). Please read and understand these principles before contributing.

## Development Workflow

Planned work and backlog items live in [`issues/todo/`](./issues/README.md) as plain markdown files (prefer these over GitHub Issues for day-to-day planning and agent tasks):

1. An **issue** in `issues/todo/<slug>.md` defines a bug, task, or feature with clear `Done when` criteria.
2. Work happens on a branch and is submitted via a **Pull Request**, moving the completed issue to `issues/done/<slug>.md` with `git mv`.
3. The PR is reviewed, tested, and **merged by a human maintainer**.

See [`AGENTS.md`](./AGENTS.md) for coding conventions, test commands, and PR guidelines.

## How You Can Help

### 🐛 Report Bugs or Suggest Features

If you find a bug, have an idea for a feature, or think something could be improved, please **open an issue**! Clear issues are the starting point for the entire workflow.

### 💬 Provide Feedback

Have thoughts on the project's direction, architecture, or process? Feel free to open an issue to start a discussion.

### 📖 Improve Documentation

If you find a typo, feel something is unclear, or have a question that could be answered in the docs, please let us know by opening an issue.

## Code Contributions

For now, code generation and merging is handled through the AI-assisted workflow described above. As the project matures, this process will likely evolve.

## Architecture Decision Records

When making significant decisions, we use [Architecture Decision Records (ADRs)](./meta/adr/ADR-001-use_adrs.md). Please review existing ADRs before proposing changes that may conflict with accepted decisions.

## Code of Conduct

All participants are expected to follow our [Code of Conduct](./CODE_OF_CONDUCT.md). Please be respectful and considerate in all your interactions.

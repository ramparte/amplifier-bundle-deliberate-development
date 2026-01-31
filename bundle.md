---
bundle:
  name: deliberate-development
  version: 1.2.0
  description: Deliberate development workflow - decomposition-first thinking, ephemeral workspaces, validation-implicit implementation, and systematic research

includes:
  # NOTE: Foundation include removed - this bundle is meant for composition
  # into bundles that already have foundation (like amplifier-dev)
  # Mode behaviors
  - bundle: deliberate-development:behaviors/planning-mode
  - bundle: deliberate-development:behaviors/research-mode

agents:
  include:
    - deliberate-development:deliberate-planner
    - deliberate-development:deliberate-implementer
    - deliberate-development:deliberate-reviewer
    - deliberate-development:deliberate-debugger
---

# Deliberate Development

A mindful, decomposition-first approach to software engineering with AI assistance.

@deliberate-development:context/DELIBERATE_PHILOSOPHY.md

---

## Core Principles

**1. Decomposition Before Implementation**
Think first, code second. Break complex problems into small, clear specifications.

**2. Ephemeral Workspaces**
Clean environments for each task. No accumulation of state or cruft.

**3. Validation-Implicit Implementation**
Every implementation includes its validation criteria. Success is measurable.

**4. Reflection Over Reaction**
Pause, assess, then act. Systematic thinking beats reactive coding.

**5. Systematic Research**
When exploring new domains, brainstorm FIRST with multiple agents, then research SECOND. Organize findings by topic, iterate deeply, and spend tokens liberally until time/budget exhausted. You WIN by overwhelming with useful content.

---

## Available Agents

- **deliberate-planner**: Breaks down tasks into specifications
- **deliberate-implementer**: Builds from specs with validation built-in
- **deliberate-reviewer**: Assesses work against philosophy and quality
- **deliberate-debugger**: Systematic hypothesis-driven debugging

---

## Recipes

- `deliberate-design`: Full design cycle (plan → implement → review)
- `feature-development`: Complete feature workflow
- `issue-resolution`: Systematic bug fixing

---

## Usage

This bundle is designed to be composed into your main bundle:

```yaml
includes:
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main
  - bundle: git+https://github.com/ramparte/amplifier-bundle-deliberate-development@main
```

The agents and recipes will be available in your session.

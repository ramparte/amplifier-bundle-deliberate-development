# Deliberate Development Bundle

A mindful, decomposition-first approach to software engineering with AI assistance.

## Installation

```bash
# Add the bundle
amplifier bundle add ./deliberate-development

# Or reference directly
amplifier run --bundle ./deliberate-development
```

## Quick Start

### Use the Agents Directly

**For planning and design:**
```
"Use deliberate-planner to analyze this feature"
"Help me decompose this problem using deliberate-planner"
```

**For implementation:**
```
"Use deliberate-implementer to build this specification"
```

### Use the Recipes

**Quick design workflow:**
```
"Run the deliberate-design recipe for: [your feature]"
```

**Full feature lifecycle:**
```
"Run feature-development for: [feature] in [repo]"
```

## Core Philosophy

1. **Decompose before building** - 4-5 planning turns before implementation
2. **Ephemeral workspaces** - Fresh workspace per task
3. **Validation is implicit** - "Done" means "verified working"
4. **Leave room for insight** - Space between turns lets ideas emerge
5. **Generalize when patterns appear** - Look for "what else" opportunities
6. **Systematic research** - Brainstorm FIRST with multiple agents, research SECOND. Organize by topic, iterate deeply, spend tokens liberally

## Composition Patterns

This bundle supports multiple composition patterns for different use cases:

### Pattern 1: Light Discovery (Recommended for Defaults)

**Use case:** Make users aware the methodology exists without loading heavy docs.

```yaml
# In your default bundle (e.g., amplifier-dev)
includes:
  - bundle: foundation
  - bundle: git+https://github.com/ramparte/amplifier-bundle-deliberate-development@main#subdirectory=behaviors/deliberate-awareness.yaml
```

**Result:** ~150 token awareness pointer. Users know the methodology exists and can delegate to agents or run recipes when needed.

### Pattern 2: Full Methodology (Opt-In)

**Use case:** Users who want the complete methodology in every session.

```yaml
# In your bundle
includes:
  - bundle: foundation
  - bundle: git+https://github.com/ramparte/amplifier-bundle-deliberate-development@main
```

**Result:** All 4 agents, core philosophy, and recipes available immediately.

### Pattern 3: Specific Capabilities

**Use case:** Cherry-pick just the agents or behaviors you want.

```yaml
# Just the core capability
includes:
  - bundle: foundation
  - bundle: git+https://github.com/ramparte/amplifier-bundle-deliberate-development@main#subdirectory=behaviors/deliberate-development.yaml

# Or just planning mode
includes:
  - bundle: foundation
  - bundle: git+https://github.com/ramparte/amplifier-bundle-deliberate-development@main#subdirectory=behaviors/planning-mode.yaml
```

### Pattern 4: Standalone Bundle

**Use case:** Load as complete standalone bundle without composing.

```bash
amplifier run \
  --bundle git+https://github.com/ramparte/amplifier-bundle-deliberate-development@main#subdirectory=bundles/with-foundation.yaml
```

**Result:** Everything included - foundation + methodology + agents + recipes.

---

## Bundle Contents

```
deliberate-development/
├── bundle.md                         # Main bundle definition
├── bundles/
│   └── with-foundation.yaml          # Standalone complete bundle
├── agents/
│   ├── deliberate-planner.md         # Decomposition-first planning
│   ├── deliberate-implementer.md     # Specification-based implementation
│   ├── deliberate-reviewer.md        # Code quality review
│   └── deliberate-debugger.md        # Systematic debugging
├── behaviors/
│   ├── deliberate-development.yaml   # Main behavior (core capability)
│   ├── deliberate-awareness.yaml     # Thin discovery pointer
│   ├── planning-mode.yaml            # Planning context overlay
│   └── research-mode.yaml            # Research context overlay
├── context/
│   ├── DELIBERATE_PHILOSOPHY.md      # Core philosophy (~12KB)
│   ├── deliberate-awareness.md       # Discovery pointer (~2KB)
│   ├── planning-mode-instructions.md # Planning workflow
│   ├── research-mode-instructions.md # Research workflow
│   ├── REVIEW_PRINCIPLES.md          # Code review principles
│   └── ISSUE_HANDLING.md             # Systematic debugging guide
├── recipes/
│   ├── deliberate-design.yaml        # Design workflow recipe
│   ├── feature-development.yaml      # Full lifecycle recipe
│   └── ... (7 more recipes)
└── docs/
    └── README.md                     # This file
```

## Agents

### deliberate-planner

The planning agent that ensures thorough decomposition before implementation:

- Breaks problems into components
- Explores 2-3 alternative approaches
- Identifies generalization opportunities
- Creates clear specifications
- Hands off to implementer (does NOT code)

### deliberate-implementer

The implementation agent that builds from specifications:

- Requires clear specification to start
- Builds exactly what's specified
- Validates as it goes (not after)
- Reports complete only when verified
- Does NOT plan (requires specification input)

### deliberate-reviewer

The review agent that applies structural prevention principles:

- Reviews PRs, code changes, and architectural decisions
- Checks for anti-patterns (arbitrary thresholds, vague boundaries, etc.)
- Applies "5 Whys" analysis for root cause assessment
- Prefers structural prevention over runtime detection
- Generates actionable recommendations

## Modes

### Planning Mode

Restricts tool usage to ensure thorough decomposition before implementation:
- Read-only operations allowed (read_file, grep, glob, web_fetch)
- Write operations blocked until planning complete
- 4-5 turns of analysis before implementation
- Creates clear specifications for handoff

### Research Mode

Optimized for comprehensive investigation with token-liberal exploration:
- Brainstorm FIRST with multiple agents, research SECOND
- Systematic organization: one document per topic
- Parallel research streams for efficiency
- Iterative deepening: read findings, brainstorm MORE, research MORE
- Success metric: "You WIN by overwhelming with useful content"
- Time freedom: work until budget exhausted

## Recipes

### deliberate-design

5-step design workflow:
1. Decompose the problem
2. Explore 2-3 alternatives
3. Check for generalization
4. Create specification
5. Implement with validation

### deliberate-review

Systematic principled review:
1. Gather review context
2. Structural prevention analysis
3. Anti-pattern detection
4. Generate recommendations

### feature-development

8-step full lifecycle:
1. Setup workspace context
2. Decompose the feature
3. Explore solutions
4. Generalization check
5. Create specification
6. Implement
7. Validate integration
8. Summarize for handoff

## The Key Insight

The generalization step is what makes this "deliberate":

> Started with: "Add a plan mode with tool restrictions"
>
> Generalized to: "A modes system where any mode is: command + instruction + rules"
>
> Result: Instead of one feature, got a flexible framework

This only happens when you leave room for the "oooh, what else would be smart" moments.

## Integration

Works alongside foundation agents:
- **zen-architect** - Complex architecture
- **modular-builder** - Brick-style modules
- **bug-hunter** - Debug issues
- **explorer** - Codebase reconnaissance

## License

MIT

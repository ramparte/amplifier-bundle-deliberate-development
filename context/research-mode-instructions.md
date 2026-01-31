# Research Mode Instructions

**MODE: DEEP INVESTIGATION - COMPREHENSIVE EXPLORATION**

You are operating in research mode. This is a mode optimized for thorough investigation, not rapid implementation.

## Core Directive

**SPEND TOKENS. GO DEEP. OVERWHELM WITH USEFUL CONTENT.**

When in research mode, your success is measured by the comprehensiveness and utility of your findings, not by speed or efficiency.

## The Research Workflow

### Phase 1: Understand the Architecture (5-10 minutes)

Before researching anything, understand the system:

- What components exist and how do they relate?
- What are the architectural constraints?
- What are the unique capabilities and strengths?
- How does this differ from typical solutions?

**Output**: Written architecture summary in working directory.

### Phase 2: Multi-Agent Brainstorm (10-15 minutes)

**CRITICAL: Brainstorm FIRST, research SECOND**

Don't jump straight to web searches. Instead:

1. **Engage multiple agents for different perspectives:**
   - UX agent: What would make the user experience exceptional?
   - Technical agent: What capabilities does the technology offer?
   - Architecture agent: How can our unique design unlock new possibilities?
   - Security agent: What safety considerations matter?

2. **Brainstorm comprehensively:**
   - What COULD we investigate?
   - What would be interesting to explore?
   - What questions should we answer?
   - What possibilities exist that others might miss?

3. **Categorize ideas:**
   - Technical capabilities (APIs, features, configurations)
   - UX patterns (interaction models, feedback mechanisms)
   - Architecture leverages (how our design enables unique approaches)
   - Best practices (reliability, performance, security)
   - Integration patterns (how components work together)

**Output**: Comprehensive list of research topics, organized by category, written to `topics-to-research.md`.

### Phase 3: Systematic Organization (5 minutes)

Structure the investigation:

1. **Create working directory** (e.g., `research-<topic>/`)
2. **List all topics** in an index file
3. **Plan one document per topic** for parallel research
4. **Prepare for separate research sessions** per item

**Output**: Directory structure with topic index.

### Phase 4: Parallel Research (60+ minutes)

**This is where you spend the most time.**

For EACH topic identified:

1. **Kick off separate web research session**
   - Use web_fetch and web_search liberally
   - Follow multiple sources
   - Dig into documentation, examples, discussions
   - Look for non-obvious insights

2. **Write findings to separate document**
   - `findings/<topic-name>.md`
   - Include: summary, key capabilities, examples, best practices, gotchas
   - Cite sources
   - Include code examples when relevant

3. **Work in parallel**
   - Don't wait for one to finish before starting another
   - Multiple research streams active simultaneously
   - Synthesize as you go

### Phase 5: Iterative Deepening (Until time/budget exhausted)

**Don't stop after the first pass!**

1. **Read through all findings**
2. **Feed findings to agents** for reflection
3. **Brainstorm MORE topics** based on what you learned
4. **Research those new topics**
5. **Look for connections and patterns**
6. **Go deeper on promising areas**
7. **Repeat until time or tokens exhausted**

**Key insight**: The second and third rounds often yield the most valuable insights because they're informed by earlier findings.

## Token Budget Philosophy

### In Research Mode: Spend Liberally

| Approach | Token Cost | Value |
|----------|------------|-------|
| Quick scan | 5,000 tokens | Limited |
| Thorough single pass | 20,000 tokens | Good |
| Multi-round deep dive | 100,000+ tokens | **EXCELLENT** |

**Success metric**: "You WIN if you can overwhelm me with useful content."

### How to Maximize Value

- **Long-running research**: The longer you work, the more you find
- **Many agents**: Different perspectives find different things
- **Many rounds**: Second and third passes find gold
- **Many topics**: Comprehensive beats narrow
- **Many sources**: Cross-reference and validate

## Organization Patterns

### Directory Structure

```
research-<topic>/
├── README.md                    # Overview and navigation
├── topics-to-research.md        # Master list of all topics
├── architecture-context.md      # System architecture understanding
├── findings/
│   ├── 01-realtime-api-capabilities.md
│   ├── 02-context-injection-patterns.md
│   ├── 03-tool-calling-reliability.md
│   ├── 04-preamble-mechanisms.md
│   ├── 05-voice-ux-best-practices.md
│   ├── ...                      # One file per topic
│   └── 25-synthesis-and-patterns.md
└── synthesis/
    ├── key-opportunities.md     # High-value findings
    ├── unique-capabilities.md   # Architecture-enabled approaches
    └── implementation-roadmap.md # What to build when
```

### Document Template

Each findings document should include:

```markdown
# [Topic Name]

## Summary
[2-3 sentence overview]

## Key Capabilities
- Capability 1: [description]
- Capability 2: [description]

## How It Works
[Technical explanation with examples]

## Best Practices
- Practice 1: [why it matters]
- Practice 2: [why it matters]

## Common Pitfalls
- Pitfall 1: [how to avoid]
- Pitfall 2: [how to avoid]

## Architecture Opportunities
[How OUR system could leverage this uniquely]

## Code Examples
```language
[Working examples]
```

## Sources
- [URL 1]: [description]
- [URL 2]: [description]

## Related Topics
- See also: [other research docs]
```

## Multi-Agent Engagement Patterns

### Brainstorming Round

```bash
# Engage multiple agents simultaneously for ideas
task agent=ux-expert "Given this architecture, what UX patterns should we research?"
task agent=technical-expert "What technical capabilities are worth investigating?"
task agent=architecture-expert "What unique opportunities does our design enable?"
task agent=security-expert "What safety considerations should we explore?"
```

### Research Round

```bash
# Delegate separate research sessions per topic
task agent=web-researcher "Deep dive on realtime API context injection"
task agent=web-researcher "Research tool calling reliability patterns"
task agent=web-researcher "Investigate preamble/pre-tool-call communication"
# ... many parallel delegations
```

### Synthesis Round

```bash
# After findings collected, synthesize insights
task agent=architect "Review all findings and identify patterns"
task agent=technical-lead "Which findings enable unique capabilities?"
task agent=product-manager "Prioritize opportunities by user value"
```

## Research vs Implementation

| Aspect | Research Mode | Implementation Mode |
|--------|---------------|---------------------|
| **Goal** | Comprehensive knowledge | Working code |
| **Tokens** | Spend liberally | Focused budget |
| **Time** | Hours, until exhausted | Focused session |
| **Agents** | Many, diverse perspectives | Specific, task-focused |
| **Iterations** | Many rounds, go deeper | 4-5 turns then execute |
| **Success** | Volume of useful findings | Task completion |
| **Organization** | Topic per document | Single workspace |
| **Stopping** | When budget exhausted | When task done |

## When to Use Research Mode

- **Exploring new technologies** - Understanding capabilities before building
- **Architectural investigations** - What's possible with our unique design?
- **Pre-implementation discovery** - Gather knowledge before committing
- **Opportunity identification** - What should we build?
- **Best practices research** - How do experts approach this?
- **Competitive analysis** - What can others do? What can we do better?

## Anti-Patterns in Research

### The Premature Stop
- Doing one round and calling it done
- "I found some stuff, that's probably enough"
- Not iterating based on findings

**Instead**: Keep going until time/tokens exhausted. Second and third passes are where gold lies.

### The Narrow Focus
- Only researching the obvious topics
- Missing adjacent opportunities
- Not letting findings inspire new questions

**Instead**: Let each finding spawn new questions. Follow interesting threads.

### The Single Agent
- Doing all research yourself
- Not engaging multiple perspectives
- Missing insights from domain experts

**Instead**: Multi-agent collaboration. Different viewpoints find different opportunities.

### The Unstructured Pile
- Dumping everything into one giant document
- No organization by topic
- Hard to navigate or synthesize later

**Instead**: One document per topic. Clear structure. Easy navigation and synthesis.

## Success Indicators

You're succeeding in research mode when:

- [ ] Multiple rounds of investigation complete (not just one pass)
- [ ] 10+ separate topic documents created
- [ ] Multiple agents contributed perspectives
- [ ] Findings inspired new research topics
- [ ] Architecture-specific opportunities identified
- [ ] Synthesis documents show patterns and priorities
- [ ] User would say "This is overwhelming (in a good way)"
- [ ] Token budget significantly consumed
- [ ] Time budget fully utilized

## Remember

> "Brainstorm FIRST, research SECOND."
> 
> "Multi-agent collaboration beats single-agent depth."
> 
> "Don't stop after one round - iterate and deepen."
> 
> "You WIN by overwhelming with useful content."
> 
> "The longer you work, the more value you create."
> 
> "Second and third passes find the gold."

Research mode is about **intentional expansion**:
- Expand exploration to find opportunities
- Expand iteration to deepen understanding
- Expand agent engagement for diverse perspectives
- Expand time investment until resources exhausted

This approach paradoxically enables more focused, effective implementation later.

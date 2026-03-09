# Optimizing Claude Code Workflows
## Talk Content Document — Meetup / User Group (15 min target, full content for trimming)

---

## Opening Framing: From Conversational to Managerial

**Core thesis**: Most people use Claude Code as a conversation partner — they type instructions, watch it work, and react. The goal of this talk is to move you from *conversational* mode to *managerial* mode, where you're orchestrating Claude's work through configuration, hooks, skills, and subagents.

Think of it as levels:

| Level | Mode | What it looks like |
|-------|------|--------------------|
| 1 | **Conversational** | You type prompts, Claude responds, you react |
| 2 | **Configured** | CLAUDE.md guides behavior, memory persists learnings |
| 3 | **Orchestrated** | Custom skills, hooks, and subagents automate your workflow |
| 4 | **Managed** | You define agents with specific roles, tools, and memory — you manage a team |
| 5 | **Autonomous** | Agent teams work independently, verify each other's work, scale inference |

This talk covers levels 2–4, and touches on the research behind level 5.

---

## Section 1: Context Engineering

Context engineering is the practice of controlling what Claude knows and when it knows it. In Claude Code, context is a scarce resource — the context window fills up, and what's in it determines the quality of Claude's output.

### 1.1 CLAUDE.md Hierarchy

CLAUDE.md files are your primary tool for shaping Claude's behavior. They load in a specific order:

```
1. Managed policy     →  /etc/claude-code/CLAUDE.md (org-wide, cannot be excluded)
2. User-level         →  ~/.claude/CLAUDE.md (personal, all projects)
3. Project root       →  ./CLAUDE.md or ./.claude/CLAUDE.md (team-shared, in git)
4. Local override     →  ./CLAUDE.local.md (personal per-project, gitignored)
5. Rules directory    →  .claude/rules/*.md (modular project rules)
6. Path-scoped        →  src/api/CLAUDE.md (loads only when Claude works in that dir)
```

**Key points:**
- All of these load in full at session start and cost context on *every request*
- Path-scoped CLAUDE.md files only load when Claude accesses files in that directory — use this for specialized rules
- Use `@import` syntax to pull in other files for modularity
- CLAUDE.md is **advisory** — Claude *tries* to follow it, but can't be forced. For guaranteed behavior, you need hooks.

**Example — path-scoped rule:**
```markdown
# tests/CLAUDE.md
- Always use vitest, never jest
- Never mock unless the test requires external I/O
- Run `bun test` after writing tests
```
This only loads when Claude touches files in `tests/` — zero context cost otherwise.

### 1.2 The Context Window as a Scarce Resource

What consumes context (and when):

| Feature | When loaded | Cost |
|---------|------------|------|
| CLAUDE.md files | Session start | Every request |
| Skill descriptions | Session start | Every request (~2% of context budget) |
| Skill full content | On invocation | Only when used |
| MCP tool definitions | Session start | Every request |
| Auto memory (MEMORY.md) | Session start | First 200 lines only |
| File reads | When you read them | Stays in conversation |
| Conversation history | Grows per turn | Accumulates |

**Practical techniques:**
- Use `/context` to see a visual grid of how full your context window is
- Run `/compact focus on <topic>` to summarize and refocus when context fills up
- Move verbose context into skills (loaded only when invoked) rather than CLAUDE.md (loaded always)
- Use subagents for investigation work — they have their own context window, so verbose file reads don't bloat your main context

### 1.3 Post-Compaction Context Injection

After `/compact`, CLAUDE.md is re-read from disk. But anything you said only in conversation is lost. Use a hook to re-inject critical reminders:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "compact",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Reminder: Use Bun, not npm. Run bun test before committing. API keys are in .env.local.'"
          }
        ]
      }
    ]
  }
}
```

This fires only after compaction (not on initial session start), re-injecting what matters.

---

## Section 2: Memory System

Claude Code has two complementary memory systems:

### 2.1 CLAUDE.md (You Write It)

- Instructions and rules you define
- Loads in full every session
- Survives `/compact` (re-read from disk)
- Best for: "Always do X" rules, coding standards, project conventions

### 2.2 Auto Memory (Claude Writes It)

- Claude's own learnings and patterns, stored in `~/.claude/projects/<project>/memory/`
- `MEMORY.md` serves as an index — only first 200 lines loaded at session start
- Topic files (e.g., `debugging.md`, `api-patterns.md`) loaded on-demand
- Always per-project (tied to git repo)
- Best for: Build commands, debugging insights, patterns Claude discovers

### 2.3 Memory and Subagents

- **Subagents do NOT inherit parent auto memory**
- Subagents can have their own persistent memory via the `memory:` field:

```yaml
# .claude/agents/code-reviewer.md
---
name: code-reviewer
memory: project    # options: user | project | local
---
```

- `user` scope: persists across all projects
- `project` scope: persists within this repo
- `local` scope: persists locally, not versioned

**`/memory` command**: Lists loaded files, toggles auto memory, opens memory folder for inspection.

---

## Section 3: Subagent Context Model

This is where most people's mental model breaks down. Subagents don't work like you think.

### 3.1 What Inherits vs. What Doesn't

| Item | Inherited by subagent? | Notes |
|------|----------------------|-------|
| CLAUDE.md | ✅ Yes | Always, cannot opt out |
| Git state | ✅ Yes | Branch, uncommitted changes |
| MCP servers | ✅ Yes (prompt-launched) / Configurable (defined) | Prompt-launched inherits all; defined agents use `mcpServers:` field |
| Permissions | ✅ Yes | Can only restrict further, not expand |
| Conversation history | ❌ No | Subagent starts completely fresh |
| Auto memory | ❌ No | Unless subagent has own `memory:` config |
| Skills | ❌ No | Must be explicitly listed in `skills:` field |
| Skill descriptions | ❌ No | Subagents have no skill discovery |

### 3.2 The Skill Loading Inversion

This is the most counterintuitive aspect:

**Main context:**
- Skill *descriptions* load at session start (small cost)
- Full skill content loads *on demand* when invoked
- Claude discovers and chooses skills based on descriptions

**Subagents:**
- Full skill content is *eagerly injected* at startup
- No descriptions, no on-demand loading, no discovery
- You must explicitly list skills in the `skills:` field
- If you preload 3 large skills, you pay the full token cost immediately — even if the subagent only needs one

**Practical takeaway:** Put universal conventions in CLAUDE.md (inherited everywhere). Put specialized knowledge in skills and selectively preload only what each subagent needs.

### 3.3 Custom Agent Definition vs. Prompt-Launched Agent

| Aspect | Custom Definition (`.claude/agents/`) | Prompt-Launched (Agent tool) |
|--------|---------------------------------------|-------------------------------|
| System prompt | Full markdown body | Just the prompt parameter |
| Tools | Explicit allowlist via `tools:` | Inherits all parent tools |
| Skills | Eagerly preloaded via `skills:` | None |
| MCP | Explicitly listed via `mcpServers:` | Inherits all parent MCP |
| Memory | Own persistent memory via `memory:` | None (unless definition exists) |
| Model | Configurable via `model:` | Inherits parent model |
| Reusability | Check into git, team shares | One-off, ephemeral |

**Key insight:** A prompt-launched agent inherits *everything* from the parent — all MCP tools, all permissions, the parent model. This can be wasteful. A custom agent definition lets you precisely control what loads. The tradeoff: more setup effort for more efficiency and control.

### 3.4 Skill Description Budget

Skill descriptions share a finite budget: ~2% of context window or 16,000 characters (whichever is smaller). If you exceed this, Claude can't see some skills and won't know to invoke them.

Override with: `SLASH_COMMAND_TOOL_CHAR_BUDGET=32000 claude`

---

## Section 4: Deterministic Control with Hooks

CLAUDE.md is advisory. Hooks are **guaranteed**. This is the key distinction.

### 4.1 What Hooks Can Do

Hooks fire on lifecycle events and can:
- **Allow** (exit 0) — action proceeds, stdout added to context
- **Block** (exit 2) — action prevented, stderr becomes Claude's feedback
- Run **before** or **after** tool calls
- Run **synchronously** or **asynchronously**

### 4.2 Practical Hook Examples

**Auto-format after every file edit:**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

**Block edits to protected files:**
```bash
# .claude/hooks/protect-files.sh
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')
PROTECTED=(".env" "package-lock.json" ".git/")
for pattern in "${PROTECTED[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "Blocked: $FILE_PATH is protected" >&2
    exit 2
  fi
done
exit 0
```

**Re-inject context after compaction** (shown in Section 1.3 above)

**Verify tests pass before Claude stops:**
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "agent",
            "prompt": "Run the test suite and verify all tests pass.",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

---

## Section 5: Custom Skills

Skills are reusable workflow definitions with powerful features that CLAUDE.md can't match.

### 5.1 Skill Structure

```yaml
# .claude/skills/analyze-pr/SKILL.md
---
name: analyze-pr
description: Analyze a pull request for quality and security issues
allowed-tools: Read, Grep, Glob, Bash
context: fork          # Run in isolated subagent
agent: Explore         # Use fast Haiku model
---

## PR Information
- Diff: !`gh pr diff`
- Comments: !`gh pr view --comments`
- Changed files: !`gh pr diff --name-only`

Analyze this PR for:
1. Security vulnerabilities
2. Performance regressions
3. Missing test coverage
```

### 5.2 Dynamic Context Injection

The `` !`command` `` syntax executes shell commands *before* Claude sees the prompt:

```markdown
## Current state
- Branch: !`git branch --show-current`
- Status: !`git status --short`
- Recent commits: !`git log --oneline -5`
```

Claude sees only the rendered output, not the commands. This lets skills pull in fresh context at invocation time.

### 5.3 Progressive Disclosure

| Configuration | Description in context | Full content loaded | You invoke | Claude invokes |
|---------------|----------------------|---------------------|------------|----------------|
| Default | ✅ Yes | On demand | ✅ Yes | ✅ Yes |
| `user-invocable: false` | ✅ Yes | On demand | ❌ No | ✅ Yes |
| `disable-model-invocation: true` | ❌ No | On demand | ✅ Yes | ❌ No |

- Use `user-invocable: false` for background knowledge Claude should apply automatically
- Use `disable-model-invocation: true` for dangerous operations (deploy, release) you want manual control over
- `disable-model-invocation: true` has **zero context cost** until manually invoked

---

## Section 6: Session Analysis & Improvement

### 6.1 Copy-Paste Prompts for Self-Analysis

**Subagent & skill performance audit:**
```
Review this session. For each subagent that was spawned:
- What was its task?
- How many tokens did it consume vs. the value it returned?
- Did it duplicate work the main context already had?
- Did it fail or get stuck, and why?
Suggest specific improvements to my skill definitions and
subagent configurations.
```

**Context waste detector:**
```
Analyze this session's context usage. Identify:
- Files that were read but never used in a decision
- Subagents that returned information I already had
- Points where /compact should have been run earlier
- Tools that were called redundantly
Give me a numbered list of concrete changes to make.
```

**Skill effectiveness audit:**
```
Look at how my custom skills were invoked this session.
For each skill:
1. Was the description accurate enough for auto-invocation?
2. Were the allowed-tools sufficient or too broad?
3. Did context: fork make sense, or did it need parent context?
4. Was the preloaded content used or wasted?
Suggest revised skill frontmatter for each.
```

**Session friction finder:**
```
Identify every point in this session where:
- I had to repeat myself or clarify
- You misunderstood my intent
- A tool call failed and had to be retried
- You went down a wrong path before correcting
For each, suggest a CLAUDE.md rule or hook that would prevent it.
```

### 6.2 Built-in Analysis Commands

| Command | What it shows |
|---------|--------------|
| `/diff` | Turn-by-turn diffs of Claude's changes (navigate with arrows) |
| `/cost` | Token usage and spending per session |
| `/stats` | Daily usage, session history, activity streaks |
| `/context` | Visual grid of context window usage |
| `/debug` | Troubleshoot session issues: `/debug "why is the test failing"` |

### 6.3 Saving Findings to GitHub Issues

Brief workflow: after running analysis prompts, ask Claude to save the findings:

```
Create a GitHub issue titled "Claude Code workflow improvements — [date]"
with the friction points and suggested config changes from this session.
Use `gh issue create` to save it. Label it "dx-improvement".
```

---

## Section 7: Plugin Testing Workflow

When developing custom plugins, fast iteration matters. Set up a shell alias for your test configuration:

```bash
# In .zshrc
alias claude-dev="claude --plugin-dir ./my-plugin"
```

This lets you:
1. Edit plugin files (skills, hooks, agent definitions)
2. Run `claude-dev` to test with the plugin loaded
3. Iterate without modifying your global config
4. Test different plugin configurations by swapping the path

For multiple plugins under development:
```bash
alias claude-dev="claude --plugin-dir ./plugins/auth --plugin-dir ./plugins/analytics"
```

---

## Section 8: How Good Does an Agent Need to Be?

### The "Large Language Monkeys" Paper
*Brown, Juravsky, Ehrlich, Clark, Le, Ré, Mirhoseini (2024)*
[arxiv.org/abs/2407.21787](https://arxiv.org/abs/2407.21787)

**Key finding:** Coverage (the fraction of problems solved by *any* generated sample) scales as a power law with the number of attempts. Even when a model solves a problem only ~5% of the time on a single try, generating 100+ samples pushes coverage toward near-certainty — *as long as you have a verifier*.

**The fundamental insight for agentic workflows:**

You don't need to build a perfect agent. You need to build:
1. An agent that succeeds *some* percentage of the time
2. A reliable way to verify success (tests, linters, type checks, human review)
3. The ability to run it multiple times

**This reframes how you think about building custom agents and skills:**

| Old thinking | New thinking |
|-------------|-------------|
| "My skill needs to work every time" | "My skill needs to work *often enough*" |
| "I need the perfect prompt" | "I need a good-enough prompt + verification" |
| "Agent failed, let me rewrite everything" | "Agent fails 30% of the time — that's fine, run it again" |
| "Invest time in prompt engineering" | "Invest time in building verifiers (hooks, tests)" |

**What this means practically:**

- When your custom subagent succeeds 70% of the time, that's not a bug — that's a *viable agent*. Run it twice and you're at 91%. Three times: 97%.
- The verification step (hooks that run tests, type-checks, linters) is more important than the prompt that generates the code.
- This is the base mental model for thinking about agentic workflows: **success rate × retry capability × verification quality**.
- Stop perfecting agents. Start building verification infrastructure.

**The coverage formula at work:**

```
Single attempt success rate: 50%
After 2 attempts:  1 - (0.5)^2  = 75%
After 3 attempts:  1 - (0.5)^3  = 87.5%
After 5 attempts:  1 - (0.5)^5  = 96.9%
After 10 attempts: 1 - (0.5)^10 = 99.9%
```

Even a coin-flip agent becomes near-certain with enough attempts and a verifier. The paper shows this holds across real tasks (code generation, math, reasoning) — not just theory.

**In Claude Code terms:**
- **The agent**: Your custom skill or subagent definition
- **The verifier**: Hooks (Stop hook that runs tests), linter checks, type-checking
- **The retry**: Run the skill again, or use `/batch` to spawn parallel attempts
- **The scaling lever**: Instead of making one agent better, make verification better and run more agents

---

## Section 9: Measuring Agent Success

Section 8 establishes the formula: **success rate × retry capability × verification quality**. But how do you actually measure each of those terms? This section covers practical metrics and frameworks for knowing whether your agents are working.

### 9.1 The Three-Tier Verifier Stack

Not all verification is equal. Build verifiers in layers:

| Tier | Method | Speed | Confidence | Cost |
|------|--------|-------|------------|------|
| 1 | **Deterministic checks** (tests, type checker, linter, build) | Fast | High for what it covers | Cheap |
| 2 | **LLM-as-judge** (another model evaluates the output) | Medium | Broad but fuzzy | Moderate |
| 3 | **Human review** (code review, manual testing) | Slow | Highest | Expensive |

**In Claude Code terms:**
- **Tier 1**: Stop hooks that run `bun test`, `tsc --noEmit`, `eslint .` — the cheapest and most reliable verifiers
- **Tier 2**: Spawn a reviewer subagent to evaluate the output when no tests exist
- **Tier 3**: Human code review on the PR — the final gate

**Key principle:** Invest in Tier 1 first. Every task you can verify deterministically becomes retry-friendly (the Large Language Monkeys pattern). Tier 2 and 3 are fallbacks for what Tier 1 can't cover.

### 9.2 Task-Level Success Metrics

**Binary signals** (did it work?):
- Test suite passing — the gold standard (SWE-bench uses this exclusively)
- Type checking clean (`tsc --noEmit`)
- Linter clean (ESLint, Ruff)
- Build succeeds
- No regressions — previously passing tests still pass (SWE-bench's PASS_TO_PASS criterion)

**Graduated signals** (how far did it get?):
- **Progress rate**: Rather than binary pass/fail, track milestones reached. The AgentBoard benchmark scores agents on how far toward the goal they got, not just whether they finished.
- This matters for complex tasks — an agent that gets 80% of the way there is very different from one that gets 0%.

### 9.3 Quality Metrics Beyond Pass/Fail

Tests passing doesn't mean the code is *good*. Lagging indicators to track:

| Metric | What it reveals | Warning sign |
|--------|----------------|--------------|
| **Code churn rate** | % of agent code rewritten within 2 weeks | GitClear research: AI code churn is nearly 2x human code churn |
| **Code duplication** | Copy-paste vs. abstraction | GitClear found 8x increase in duplicated blocks in AI-assisted codebases |
| **Review comments per PR** | How much human correction needed | More comments = lower quality output |
| **Time-to-merge** | How long PRs sit in review | Longer = more scrutiny needed |
| **Security findings** | Vulnerabilities introduced | Research shows 15-25% of AI-generated code contains security vulnerabilities |
| **Rework ratio** | Follow-up commits after initial PR | High rework = agent "passed" but didn't really succeed |

**The measurement crisis**: JetBrains' 2025 survey found 66% of developers don't believe current metrics reflect real contribution. Organizations measure *velocity* (lines generated, acceptance rates) when they should measure *quality* (bug rates, churn, delivery stability).

### 9.4 Efficiency Metrics

How to measure if the agent is working *efficiently*:

- **Tokens per task**: Input tokens dominate cost in agentic coding. High variance — some runs use 10x more tokens for the same task.
- **Cost per resolved issue**: The bottom-line metric. API cost + compute + human review time.
- **Tool call count**: Fewer calls for the same result = more efficient agent.
- **Context utilization**: What percentage of files read were actually used? (Use the "context waste detector" prompt from Section 6.1)

### 9.5 The Verifier Quality Bottleneck

**Critical research finding**: The "Inference Scaling FLaws" paper (follow-up to Large Language Monkeys) showed that with *imperfect* verifiers, the benefits of repeated sampling plateau or even **degrade**. More retries with a bad verifier means you select false positives — code that looks right but isn't.

```
Perfect verifier:   more retries = monotonically better
Imperfect verifier: more retries = better up to a point, then worse
No verifier:        more retries = random selection
```

**This means:** Don't just increase retries. Invest in verifier quality first. A 70% accurate agent with a 99% accurate verifier beats a 90% accurate agent with a 50% accurate verifier.

### 9.6 The "Definition of Done" Problem

The retry strategy from Section 8 only works when you can *define* success. Different task types have very different verifiability:

| Task type | Verifier | Retry-friendly? |
|-----------|----------|-----------------|
| Fix a failing test | Run the test | Yes — perfect for the retry pattern |
| Bug fix with repro steps | Write a test first, then verify | Yes |
| Feature with spec | Acceptance tests + type checks | Yes, if tests are good |
| Refactor | Existing tests still pass + review | Partially |
| Open-ended feature | LLM-as-judge + human review | Expensive to retry |
| "Make it better" | Human judgment only | No |

**The highest-leverage move:** Convert open-ended tasks into well-specified tasks *before* turning the agent loose. Write the spec. Write the acceptance test. Define "done." The definition of done *is* the verifier.

Stanford research on professional developers confirms this: the most effective pattern is (1) write a crisp spec, (2) define success criteria, (3) use the agent for implementation, (4) verify against the spec.

### 9.7 Real-World Benchmarks Worth Knowing

| Benchmark | What it tests | Current state |
|-----------|--------------|---------------|
| **SWE-bench** | Real GitHub issues from 12 Python repos (2,294 tasks) | The standard. Best agents ~75% on Verified subset |
| **SWE-bench Verified** | Human-validated 500-task subset | Fixes solution leakage and weak tests from original |
| **SWT-bench** | Can agents write/repair *tests* (not just code)? | Evaluates the agent as test-writer |
| **LiveCodeBench** | Fresh competitive programming problems (contamination-free) | Best model only 54% — much harder than HumanEval |
| **HumanEval** | 164 Python function-level problems | Saturated — top models >90%, no longer discriminative |

**The benchmark evolution:** The field is shifting from "can the model code?" (HumanEval) → "can the model engineer?" (SWE-bench) → "can the model sustain quality over time?" (DORA metrics, code churn tracking).

**The real-world gap:** METR's developer productivity study found only 8% of agent-generated PRs on a real issue tracker were actually merged. Benchmarks measure capability; real-world acceptance is much harder.

---

## Closing: The Manager Mindset

The progression from conversational to managerial:

| Instead of... | Do this... |
|---------------|-----------|
| Telling Claude your coding standards every session | Put them in CLAUDE.md |
| Manually checking if Claude followed the rules | Use hooks to enforce them |
| Explaining context every time | Build skills with dynamic context injection |
| Doing everything in one long conversation | Delegate to purpose-built subagents |
| Hoping Claude remembers lessons | Use auto memory and the `memory:` field on agents |
| Relying on one attempt | Scale inference with parallel agents + verification |

**The key mental model:** You're not writing code with an AI assistant. You're building a team of specialized agents, each with defined roles, tools, and knowledge — and you're managing that team through configuration, not conversation.

---

## Quick Reference: Key Commands

| Command | Purpose |
|---------|---------|
| `/context` | See context window usage |
| `/compact focus on X` | Summarize and refocus |
| `/memory` | Manage memory files |
| `/diff` | Turn-by-turn change review |
| `/cost` | Token usage stats |
| `/debug` | Troubleshoot session |
| `/stats` | Usage dashboard |

## Quick Reference: Key Config Locations

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Project conventions (team-shared) |
| `CLAUDE.local.md` | Personal overrides (gitignored) |
| `~/.claude/CLAUDE.md` | Global personal preferences |
| `.claude/settings.json` | Hooks, permissions (team-shared) |
| `.claude/skills/<name>/SKILL.md` | Custom skills |
| `.claude/agents/<name>.md` | Custom agent definitions |
| `~/.claude/projects/<project>/memory/` | Auto memory |

## Quick Reference: Environment Variables

| Variable | Purpose |
|----------|---------|
| `SLASH_COMMAND_TOOL_CHAR_BUDGET` | Override skill description budget |
| `CLAUDE_CODE_AUTO_COMPACT_THRESHOLD` | Control auto-compaction trigger |
| `ENABLE_TOOL_SEARCH=auto:5` | Adjust MCP tool search threshold |
| `MAX_MCP_OUTPUT_TOKENS` | Increase MCP output limit |

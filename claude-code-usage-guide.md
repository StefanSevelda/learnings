# How I Use Claude Code for Data Engineering at N26

A practical guide for peers who want to start using Claude Code effectively. Based on real workflows from baku (our ETL framework) and related data platform work.

---

## Part I: Introduction

### What Is Claude Code?

Claude Code is Anthropic's CLI tool that gives you an AI pair programmer directly in your terminal. Unlike chat-based tools, it:

- **Reads your codebase** — understands project structure, conventions, and dependencies
- **Runs commands** — executes builds, tests, git operations
- **Edits files** — makes targeted changes with full project context
- **Manages tasks** — tracks work items across sessions

Think of it less as "autocomplete" and more as a junior developer who knows your entire codebase, never forgets context, and can do 5 things in parallel.

### Philosophy: Claude as a Peer, Not an Autopilot

Claude amplifies your ideas and does the heavy lifting, but every decision is curated by you. You bring the intent, domain knowledge, and judgment; Claude brings speed, breadth, and tireless exploration. The workflows below all have human checkpoints where you review, redirect, or approve before Claude continues.

### Closing the Feedback Loop

Don't stop when the code works. After completing a task, turn findings into concrete improvements:

- Update `CLAUDE.md` with conventions Claude kept getting wrong
- Create a `lessons.md` file with patterns to avoid
- Build skills (reusable prompts) for workflows that Claude struggled with
- Add hooks to catch mistakes automatically next time

This creates a compounding effect: every session makes the next one better.

### The Big Picture

```
                        ┌──────────────────────────────────────────────────┐
                        │               Claude Code Session                │
                        │                                                  │
  CLAUDE.md ──────────> │   ┌───────────┐  ┌───────────┐  ┌────────────┐  │
  (project context)     │   │ Plan Mode │  │ Subagents │  │   Hooks    │  │
                        │   │           │  │           │  │            │  │
                        │   │ Think     │  │ Explore   │  │ Auto-format│  │
                        │   │ before    │  │ in        │  │ Auto-test  │  │
                        │   │ building  │  │ parallel  │  │ on save    │  │
                        │   └─────┬─────┘  └─────┬─────┘  └──────┬─────┘  │
                        │         │              │               │         │
  .beads/ ────────────> │         v              v               v         │
  (task tracking)       │   ┌──────────────────────────────────────────┐   │
                        │   │         Code / Research / Commit         │   │
  Worktree A ─────────> │   └──────────────────────────────────────────┘   │
  Worktree B ─────────> │                                                  │
                        └──────────────────────────────────────────────────┘
```

---

## Part II: Use Cases

### Use Case 1: Feature Implementation — Clear Goal, Clear Design

**When**: You have a Jira ticket with a well-defined spec. You know what to build. The design is known — the work is decomposition and execution.

#### Real Example: DWH-6353 — IAM Automation

This was a Python tool to automate IAM onboarding: create 1Password vaults, update Jira, notify GChat, modify YAML configs, open GitHub PRs, and run pre-commit hooks — all orchestrated from a single command.

#### The Flow

```
  Jira ticket (DWH-6353)
       │
       v
  Create git worktree (isolate the feature branch)
       │
       v
  Create beads epic + subtasks (decompose the work)
       │
       v
  ┌──────────────────────────────────┐
  │         Plan Mode                │
  │                                  │
  │  Read requirements               │
  │  Explore existing patterns       │
  │  Validate module structure       │
  │  Present approach for approval   │
  └──────────┬───────────────────────┘
             │ approved
             v
  ┌──────────────────────────────────┐
  │         Implement                │
  │                                  │
  │  Write code                      │──> Hook: isort + black (auto-format)
  │  Edit code                       │──> Hook: pytest (auto-test)
  │  Iterate until tests pass        │
  └──────────┬───────────────────────┘
             │
             v
  Commit (DWH-6353: ...) ──> Push ──> Open PR
```

#### Step-by-Step

**1. Setup** — Create worktree and initialise beads:

```bash
git worktree add ../baku-worktrees/DWH-6353-IAM-automation DWH-6353-IAM-automation
bd init --stealth
bd create --type=epic "DWH-6353: IAM Automation"
bd create "Add 1Password vault creation"   # IAM-2
bd create "Add Jira client integration"    # IAM-3
bd create "Implement orchestrator module"  # IAM-4
bd dep add IAM-4 --blocks IAM-2            # orchestrator depends on clients
```

**2. Start Claude** and tell it what to do:

```
> Implement the IAM automation orchestrator. Check bd ready for the next task.
```

Claude reads CLAUDE.md, checks beads for the next unblocked task, enters plan mode to validate the approach, then implements.

**3. Hooks run automatically** — Every time Claude writes or edits a `.py` file, isort, black, and pytest run silently. Claude sees failures immediately and fixes them in the same session. See [Hooks in Part III](#hooks--automated-code-quality) for the full config pattern.

---

### Use Case 2: Discovery — Creating a Problem Statement

**When**: You have a vague concern or question, not a solution. You need to understand the landscape before you can even write a ticket.

#### Real Example: DDL/DML Separation in Geneva dbt Project

The question: "Can we separate DDL (schema changes) and DML (data loading) into different Airflow jobs?" — you don't know the answer yet, you need to explore.

This use case has a **Claude Code → NotebookLM → Claude Code** feedback loop.

#### The Flow

```
  Vague question / concern
       │
       v
  ┌──────────────────────────────────────────────┐
  │    Claude Code: Initial investigation         │
  │                                               │
  │  Parallel subagents explore:                  │
  │  - Current SQL patterns in codebase           │
  │  - Pipeline configurations                    │
  │  - Relevant documentation / web               │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  ┌──────────────────────────────────────────────┐
  │    NotebookLM: Deep Research & Synthesis      │
  │                                               │
  │  Consolidate findings, identify patterns,     │
  │  challenge assumptions, produce structured    │
  │  problem statement                            │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  ┌──────────────────────────────────────────────┐
  │    Claude Code: Apply to specific project     │
  │                                               │
  │  Feed problem statement back to Claude        │
  │  Map general problem to your codebase,        │
  │  constraints, and context                     │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  Deliverable: Project-specific problem statement
```

#### How It Works in Practice

**Step 1: Claude Code does the initial heavy lifting.** Frame the vague question and ask Claude to explore multiple things in parallel using subagents:

```
> Research whether DDL and DML can be separated in the Geneva dbt project.
  Explore: (1) the SQL patterns in Geneva dbt models, (2) how pipelines
  are configured in YAML, (3) what dbt supports natively for this split.
```

Claude spawns three explore agents simultaneously. Results come back and Claude synthesises them into a raw investigation report.

**Step 2: NotebookLM consolidates and deepens.** Upload the raw investigation output. NotebookLM can:

- Spot patterns across findings that Claude missed
- Challenge assumptions in the raw output

**Step 3: Claude Code applies it back.** Feed the consolidated problem statement back in a new session. Ask: "Given this problem statement, what does this mean specifically for our Geneva project?" Claude maps the general problem to your actual code, dependencies, and constraints.

**Deliverable:**
- Current state (what exists today in YOUR code)
- Pain points (what's wrong for YOUR use case)
- Constraints (what can't change in YOUR system)
- Open questions (what needs deciding)

---

### Use Case 3: Research Alternatives + Solution Design

**When**: You have a problem statement (from Use Case 2 or from a team discussion). You need to research alternative approaches, evaluate trade-offs, and propose a solution.

Same feedback loop as Use Case 2, but now focused on solutions. NotebookLM is especially powerful here when there's external documentation (library docs, framework guides, blog posts) you can feed directly via links.

#### The Flow

```
  Problem statement (from Use Case 2 or team discussion)
       │
       v
  ┌──────────────────────────────────────────────┐
  │    Claude Code: Codebase-specific research    │
  │                                               │
  │  Subagents explore implementation patterns,   │
  │  existing constraints, prior art              │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  ┌──────────────────────────────────────────────┐
  │    NotebookLM: Documentation-heavy research   │
  │                                               │
  │  Upload: problem statement + research +       │
  │  links to external docs (library docs, RFCs)  │
  │  Compare approaches, challenge assumptions,   │
  │  generate audio overview for team sharing     │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  ┌──────────────────────────────────────────────┐
  │    Claude Code: Apply to specific project     │
  │                                               │
  │  "Given our codebase, which approach fits?    │
  │  What would the implementation look like?     │
  │  What breaks?"                                │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  Deliverable: Solution proposal
```

#### How It Works in Practice

Follow the same three-step loop as Use Case 2, but with a solution-oriented frame:

1. **Claude Code** — subagents explore codebase constraints and find prior art
2. **NotebookLM** — upload problem statement + research + links to external docs; runs deep research comparing approaches against real documentation; generate audio overview for team sharing
3. **Claude Code** — feed alternatives back; ask "Given our codebase, which approach fits? What would the implementation look like? What breaks?"

**Deliverable:**
- Recommended approach + rationale
- Alternatives considered + why rejected
- Implementation sketch (mapped to your codebase)
- Risks and mitigations

#### What Makes This Different from Use Case 2

| Aspect | Use Case 2: Discovery | Use Case 3: Solution Design |
|--------|----------------------|----------------------------|
| Starting point | Vague question | Clear problem statement |
| Goal | Understand the problem | Propose a solution |
| NotebookLM focus | Synthesize findings | Compare alternatives against documentation |
| Claude Code focus | Explore current state | Map solutions to your codebase |
| Output | Problem statement | Solution proposal with implementation sketch |

The output of Use Case 3 feeds directly into Use Case 1 when you're ready to build.

---

## Part III: The Tooling — Managing Claude Code at Scale

These are tools I built to get consistent, high-quality results from Claude Code across many sessions and features. Each one addresses a specific aspect of the fundamental constraint: **context window management**.

### Why Context Window Management Matters

Claude's context window is finite (~200K tokens). As it fills up, quality degrades. Symptoms of a bloated context:

- Claude "forgets" conventions from CLAUDE.md
- Repeats work it already did
- Makes inconsistent decisions
- Produces lower-quality code

### CLAUDE.md — Persistent Project Context

**What**: A markdown file in your repo root that tells Claude about your project — build commands, architecture, conventions, coding standards.

**Context window benefit**: Loaded once at session start — no need to re-explain build commands, conventions, or architecture every session.

**Minimal** (enough to get started):

```markdown
# CLAUDE.md

## Build & Test
make test           # Run all tests
make lint           # Run linter
make format         # Format code

## Conventions
- Python 3.13
- Black formatter, 120 char lines
- Commit messages: DWH-XXX: Description
```

**Architecture section** (the key addition — what baku adds on top):

```markdown
## Architecture
### Core ETL Framework (src/baku/)
Pipelines are declarative YAML files defining a DAG of jobs...
- pipeline/ — Pipeline loader and DAG-based orchestrator
- jobs/ — ~30 job types, all implement JobInterface
- handlers/ — Reusable resource handlers
```

Architecture sections are especially valuable — they let Claude understand *why* code is structured the way it is, not just *where* things are.

### Beads — Task Management & Session Memory

**What**: A git-backed issue tracker (`bd`) that runs locally. Think of it as a lightweight Jira that lives in your repo and that Claude can read and update.

**Context window benefit**: Claude runs `bd ready` instead of you re-explaining task state each session. Persists in git across sessions.

**Setup:**

```bash
bd init                    # In any repo
bd init --stealth          # In N26 repos (don't commit .beads/ to the org repo)
```

**Lifecycle:**

```bash
bd ready                                  # What can I work on right now?
bd update IAM-3 --status in_progress      # Starting a task
# ... implement ...
bd close IAM-3                            # Done
bd ready                                  # What's next?
bd sync                                   # Persist state to git before ending session
```

### Git Worktrees — Session Isolation

**What**: Separate working directories per feature branch from the same repository. No stashing, no switching.

**Context window benefit**: Each worktree = fresh Claude session with only that feature's context — no cross-branch pollution.

**Layout:**

```
~/PycharmProjects/
├── baku/                            # main repo (master)
└── baku-worktrees/
    ├── DWH-6353-IAM-automation/     # feature branch
    ├── DWH-6357-gchat-integration/  # feature branch
    └── DWH-6360-documentation/      # feature branch
```

**Setup:**

```bash
git worktree add ../baku-worktrees/DWH-6353-IAM-automation DWH-6353-IAM-automation
git worktree add -b DWH-6353-IAM-automation ../baku-worktrees/DWH-6353-IAM-automation  # new branch
git worktree remove ../baku-worktrees/DWH-6353-IAM-automation                          # cleanup
```

**With Claude Code**, each worktree gets its own Claude session:
- **Separate context** — Claude in worktree A doesn't know about worktree B's changes
- **Separate beads state** — Each worktree tracks its own tasks
- **Separate hooks** — Tests run against that branch's code
- **No interference** — Multiple tickets in parallel, no cross-contamination

### Hooks — Automated Code Quality

**What**: Shell commands that run automatically when Claude uses specific tools (Write, Edit, Bash, etc.).

**Context window benefit**: Hooks run silently; only failures surface. Saves ~100 tokens per file edit vs. manually invoking formatters.

**Example config** (`.claude/settings.json`):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "isort --quiet \"$FILE\" 2>&1 || true",
            "timeout": 30
          },
          {
            "type": "command",
            "command": "black --quiet \"$FILE\" 2>&1 || true",
            "timeout": 30
          },
          {
            "type": "command",
            "command": "pytest tests/ -x -q 2>&1 | tail -20",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

**Key concepts:**
- `PostToolUse` — runs after Claude uses a tool (Write, Edit, Bash, etc.)
- `matcher` — regex to match which tool triggers the hook
- The hook command receives `$TOOL_INPUT` with the tool's arguments
- `timeout` — kill the hook if it takes too long (important for test suites)
- Hooks run sequentially; Claude sees the output of each one

You can also use hooks for running `mypy` type checking, `sqlfluff` on SQL changes, or sending notifications when Claude finishes a task.

### Subagents — Parallel Exploration Without Context Pollution

**What**: Autonomous sub-processes that Claude spawns to do focused work. Each one gets its own context window, runs independently, and reports results back to the main session.

**Context window benefit**: An explore agent might read 50 files — all stays in the agent's context; only a concise summary comes back to the main session.

**Types of agents:**

| Agent Type      | Purpose                                      | Example                                                |
|-----------------|----------------------------------------------|--------------------------------------------------------|
| `Explore`       | Codebase search and understanding            | "Find all dbt models that use DDL operations"          |
| `Plan`          | Design implementation approaches             | "Design the module structure for IAM automation"       |
| `Bash`          | Run build/test/deploy commands               | "Run make test-baku-core-unit"                         |
| `general-purpose` | Complex multi-step research                | "Research Google Chat API webhook authentication"      |

Claude runs multiple agents in parallel — each explores a different part of the codebase or web simultaneously, then merges results back into the main session.

**When to use:**
- Exploring unfamiliar code — let agents map out the landscape
- Researching multiple approaches — compare libraries, patterns, APIs
- Running parallel analyses — check multiple codebase areas for the same pattern
- Keeping main context clean — offload deep dives instead of filling your session with search results

### Skills — Reusable Workflows

**What**: Saved prompts and workflows that encapsulate complex multi-step processes into a single invocation.

**Context window benefit**: One invocation replaces 200+ tokens of repeated instructions — e.g., `/commit` instead of explaining the full commit + push + PR workflow every session.

**Examples:**
- `/commit` — Create a properly formatted git commit
- `/worktree` — Set up an isolated worktree for a feature branch
- `/code-review` — Run a multi-agent code review against project standards

Skills compound over time. Every workflow you repeat becomes a candidate for a skill.

---

## Part IV: Getting Started — Progressive Adoption

Don't try to adopt everything at once. Here's a practical ramp-up:

### Week 1: Foundation — Claude understands your project

1. Create CLAUDE.md with build commands, conventions, and a brief architecture overview.
2. Use Claude for straightforward tasks: adding parameters, writing unit tests, explaining pipelines.

### Week 2: Guardrails — Claude auto-formats and auto-tests

1. Add hooks for your formatter and linter in `.claude/settings.json` (isort + black on Write/Edit; pytest on file changes).
2. Start using plan mode for multi-step tasks — review the plan before approving.

### Week 3: Task Management — Work persists across sessions

1. Initialize beads (`bd init --stealth` for N26 repos).
2. Plan a feature by creating an epic with subtasks and dependencies.
3. Try worktrees for parallel work on different tickets.

### Week 4: Advanced — Claude does heavy lifting autonomously

1. Use subagents for codebase exploration and research.
2. Create your first skill for a workflow you repeat often (e.g., a custom code review checklist).
3. Chain workflows: beads task → plan mode → implement → hooks auto-test → commit.

### Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Not giving Claude enough context | Write a thorough CLAUDE.md — architecture is key |
| Letting Claude explore when you have a plan | Say "execute, don't explore" — Claude respects this |
| Not verifying Claude's work | Add test hooks; always check diffs before committing |
| Trying to adopt everything at once | Follow the weekly ramp-up above |
| Skipping plan mode for complex tasks | If it's 3+ steps, plan first — saves more time than it costs |
| Not using beads for multi-session work | Without persistent task state, every session starts from scratch |
| Running all tests instead of impacted ones | Configure `make run-test <specific-file>` in CLAUDE.md |

---

## Part V: Resources

- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code)
- Run `/help` inside Claude Code for available commands
- Check `~/.claude/CLAUDE.md` for the global config format
- Beads: `bd --help` for all commands, `bd workflow` for the guided workflow

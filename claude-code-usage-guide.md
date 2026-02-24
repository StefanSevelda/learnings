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

Claude amplifies your ideas and does the heavy lifting, but every decision is curated by you. It's continuous pair programming and pair ideating. You bring the intent, domain knowledge, and judgment; Claude brings speed, breadth, and tireless exploration.

This framing matters because it sets expectations: the workflows below all have human checkpoints where you review, redirect, or approve before Claude continues. You're not handing off work — you're collaborating with something that can hold your entire codebase in its head.

### Learning on the Way

An underrated benefit: throughout the process I ask Claude to explain its reasoning and teach me about the topic. When it proposes an approach, I ask "why this over X?" When it finds a pattern in the codebase, I ask it to explain the design rationale.

This means every feature I build and every research session I run also deepens my understanding of the domain. Claude isn't just a productivity tool — it's a learning accelerator that adapts to your current knowledge level.

### Closing the Feedback Loop

Don't stop when the code works. After completing a task, ask Claude: "What went wrong during this session? What patterns should we avoid next time? What could be improved?" Then turn those answers into concrete improvements:

- Update `CLAUDE.md` with conventions Claude kept getting wrong
- Create a `lessons.md` file with patterns to avoid
- Build skills (reusable prompts) for workflows that Claude struggled with
- Add hooks to catch mistakes automatically next time

You can also use the `/insights` command at any point during a session to ask Claude to surface educational observations about the codebase, patterns, or technology it encountered — turning implementation work into learning moments.

This creates a compounding effect: every session makes the next one better. Claude's mistakes become permanent guardrails instead of repeated frustrations.

### The Big Picture

Here's how all the pieces fit together:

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

**CLAUDE.md** tells Claude about your project — build commands, architecture, conventions.
**Hooks** auto-run formatters and tests whenever Claude writes code.
**Plan mode** forces Claude to think through an approach before writing anything.
**Subagents** let Claude explore multiple things in parallel without losing context.
**Beads** gives Claude a task list it can read and update across sessions.
**Worktrees** let you run separate Claude sessions on separate branches simultaneously.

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

**1. Jira ticket exists** — DWH-6353 describes the feature.

**2. Create worktree** — Isolate this work from other branches:

```bash
cd ~/PycharmProjects/baku
git worktree add ../baku-worktrees/DWH-6353-IAM-automation DWH-6353-IAM-automation
cd ../baku-worktrees/DWH-6353-IAM-automation
```

**3. Initialize beads** — Track subtasks:

```bash
bd init --stealth          # --stealth keeps .beads/ out of git (N26 repo)
bd create --type=epic "DWH-6353: IAM Automation"
bd create "Implement orchestrator module"
bd create "Add 1Password vault creation"
bd create "Add Jira client integration"
bd create "Add GChat notification"
bd create "Add YAML config modifier"
bd create "Add GitHub PR creation"
bd create "Add pre-commit hook runner"
bd dep add IAM-2 --blocks IAM-1   # orchestrator depends on clients
```

**4. Start Claude session** and tell it what to do:

```
> Implement the IAM automation orchestrator. Check bd ready for the next task.
```

Claude reads CLAUDE.md, sees the baku architecture, checks beads for the next unblocked task, enters plan mode to validate the approach (not discover — the design is known), then implements.

**5. Hooks run automatically** — Every time Claude writes or edits a `.py` file:
- `isort` sorts imports
- `black` formats code
- `pytest` runs the test suite

Claude sees test failures immediately and fixes them in the same session.

**6. Claude commits with the right prefix** — Because CLAUDE.md says commit messages must start with `DWH-XXX:`, Claude follows that convention automatically.

#### What the Hooks Look Like

This is the actual `.claude/settings.json` from the IAM automation worktree:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(echo \"$TOOL_INPUT\" | grep -oE 'scripts/iam_automation/[^\"]+\\.py') && [ -n \"$FILE\" ] && [ -f \"$FILE\" ] && .venv/bin/isort --quiet \"$FILE\" 2>&1 || true",
            "timeout": 30
          },
          {
            "type": "command",
            "command": "FILE=$(echo \"$TOOL_INPUT\" | grep -oE 'scripts/iam_automation/[^\"]+\\.py') && [ -n \"$FILE\" ] && [ -f \"$FILE\" ] && .venv/bin/black --quiet \"$FILE\" 2>&1 || true",
            "timeout": 30
          },
          {
            "type": "command",
            "command": "if echo \"$TOOL_INPUT\" | grep -q 'scripts/iam_automation/.*\\.py'; then .venv/bin/python -m pytest tests/ -x -q 2>&1 | tail -20; fi",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

**How this works:**
- `matcher: "Write|Edit"` — triggers only when Claude writes or edits files
- The first two hooks extract the file path and run isort/black on it
- The third hook runs pytest whenever a Python file in the project is touched
- Claude sees the output and reacts — if tests fail, it fixes the code

#### Key Takeaways

- **Plan mode here is about validating and decomposing**, not discovering — the design is already known from the Jira ticket
- **Beads breaks the work into parallelizable subtasks** with explicit dependencies — Claude knows what's blocked and what's ready
- **Hooks provide continuous quality feedback** — formatting and tests run silently, only surfacing failures
- **Worktree isolates the feature branch** — no interference with other work in progress

---

### Use Case 2: Discovery — Creating a Problem Statement

**When**: You have a vague concern or question, not a solution. You need to understand the landscape before you can even write a ticket.

#### Real Example: DDL/DML Separation in Geneva dbt Project

The question: "Can we separate DDL (schema changes) and DML (data loading) into different Airflow jobs for the Geneva dbt project?" — you don't know the answer yet, you need to explore.

This use case has a **Claude Code → NotebookLM → Claude Code** feedback loop:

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
  Raw investigation output (markdown / gdoc)
       │
       v
  ┌──────────────────────────────────────────────┐
  │    NotebookLM: Deep Research & Synthesis      │
  │                                               │
  │  Upload: raw investigation output             │
  │  Run deep research to:                        │
  │  - Consolidate scattered findings             │
  │  - Identify patterns you missed               │
  │  - Challenge assumptions                      │
  │  - Produce a structured problem statement     │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  Consolidated problem statement
       │
       v
  ┌──────────────────────────────────────────────┐
  │    Claude Code: Apply to specific project     │
  │                                               │
  │  Feed problem statement back to Claude        │
  │  Ask: "What does this mean for [project]?"    │
  │  Claude maps the general problem to your      │
  │  specific codebase, constraints, and context  │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  Deliverable: Project-specific problem statement
  - Current state (what exists today in YOUR code)
  - Pain points (what's wrong for YOUR use case)
  - Constraints (what can't change in YOUR system)
  - Open questions (what needs deciding)
```

#### How It Works in Practice

**Step 1: Claude Code does the initial heavy lifting.** You frame the vague question and ask Claude to explore. Instead of Claude exploring one thing at a time (slow, loses context), you tell it to explore multiple things in parallel:

```
> Research whether DDL and DML can be separated in the Geneva dbt project.
  Explore: (1) the SQL patterns in Geneva dbt models, (2) how pipelines
  are configured in YAML, (3) what dbt supports natively for this split.
```

Claude spawns three explore agents that run simultaneously. Each one searches a different part of the codebase or the web. Results come back to the main session where Claude synthesizes them into a raw investigation report.

**Step 2: NotebookLM consolidates and deepens.** Upload the raw investigation output to NotebookLM. NotebookLM is good at synthesizing large amounts of scattered information into a coherent narrative. It can:

- Spot patterns across findings that you and Claude missed
- Challenge assumptions in the raw output
- Produce a structured problem statement with clear categories

**Step 3: Claude Code applies it back.** Feed the consolidated problem statement back to Claude Code in a new session. Now Claude has both deep codebase knowledge AND a well-structured problem frame. Ask it: "Given this problem statement, what does this mean specifically for our Geneva project?" Claude maps the general problem to your actual code, dependencies, and constraints.

#### Key Takeaways

- **Claude Code does the initial exploration** — parallel codebase analysis across multiple dimensions
- **NotebookLM consolidates and deepens** — synthesizing scattered findings into a coherent problem statement
- **Claude Code grounds it in your codebase** — mapping the general problem back to your specific code and constraints
- **The goal is NOT a solution** — it's a well-framed, project-specific problem
- **The output feeds the team** — a document you can share in Confluence or Slack, or take into Use Case 3

---

### Use Case 3: Research Alternatives + Solution Design

**When**: You have a problem statement (from Use Case 2 or from a team discussion). You need to research alternative approaches, evaluate trade-offs, and propose a solution.

Same feedback loop as Use Case 2, but now focused on solutions. NotebookLM is especially powerful here when there's a lot of external documentation available (library docs, framework guides, blog posts) that you can feed directly via links.

#### The Flow

```
  Problem statement (from Use Case 2 or team discussion)
       │
       v
  ┌──────────────────────────────────────────────┐
  │    Claude Code: Codebase-specific research    │
  │                                               │
  │  Subagents explore implementation patterns    │
  │  Analyze existing codebase constraints        │
  │  Find relevant internal code / prior art      │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  Raw codebase research output (markdown)
       │
       v
  ┌──────────────────────────────────────────────┐
  │    NotebookLM: Documentation-heavy research   │
  │                                               │
  │  Upload:                                      │
  │  - Problem statement                          │
  │  - Claude Code research output                │
  │  - Links to external documentation            │
  │    (library docs, framework guides, RFCs)     │
  │                                               │
  │  Deep research across all sources:            │
  │  - Compare approaches with documentation      │
  │  - Challenge assumptions against real docs    │
  │  - Identify gaps between what exists and      │
  │    what documentation recommends              │
  │  Generate audio overview for team sharing     │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  Consolidated alternatives analysis
       │
       v
  ┌──────────────────────────────────────────────┐
  │    Claude Code: Apply to specific project     │
  │                                               │
  │  Feed alternatives back to Claude Code        │
  │  Ask: "Given our codebase, which approach     │
  │  fits? What would the implementation look     │
  │  like? What breaks?"                          │
  │  Claude maps each alternative to your actual  │
  │  code, dependencies, and constraints          │
  └──────────────────────┬────────────────────────┘
                         │
                         v
  Deliverable: Solution proposal
  - Recommended approach + rationale
  - Alternatives considered + why rejected
  - Implementation sketch (mapped to your codebase)
  - Risks and mitigations
  - Links back to Use Case 1 when ready to build
```

#### What Makes This Different from Use Case 2

| Aspect | Use Case 2: Discovery | Use Case 3: Solution Design |
|--------|----------------------|----------------------------|
| Starting point | Vague question | Clear problem statement |
| Goal | Understand the problem | Propose a solution |
| NotebookLM focus | Synthesize findings | Compare alternatives against documentation |
| Claude Code focus | Explore current state | Map solutions to your codebase |
| Output | Problem statement | Solution proposal with implementation sketch |

#### Key Takeaways

- **Claude Code excels at codebase-specific research** — finding patterns, constraints, and prior art in YOUR code
- **NotebookLM excels at synthesizing external documentation** — when there are library docs, framework guides, RFCs to digest, feed them directly via links
- **The combination**: Claude Code grounds everything in your codebase reality, NotebookLM broadens the research with external knowledge
- **The feedback loop back to Claude Code is critical** — NotebookLM doesn't know your code, so you need Claude to reality-check the alternatives against your actual system
- **The output feeds directly into Use Case 1** when you're ready to implement

---

## Part III: The Tooling — Managing Claude Code at Scale

These are tools I built to get consistent, high-quality results from Claude Code across many sessions and features. Each one addresses a specific aspect of the fundamental constraint: **context window management**.

### Why Context Window Management Matters

Claude's context window is finite (~200K tokens). As it fills up, the model's ability to follow instructions, maintain coherence, and produce quality output degrades. Long sessions accumulate tool outputs, exploration results, and intermediate reasoning that crowd out the important context — your CLAUDE.md, the actual task, the code being modified.

Symptoms of a bloated context:
- Claude "forgets" conventions from CLAUDE.md
- Repeats work it already did
- Makes inconsistent decisions
- Produces lower-quality code

Every tool below is designed to keep the context window focused on what matters.

### CLAUDE.md — Persistent Project Context

**What**: A markdown file in your repo root that tells Claude about your project — build commands, architecture, conventions, coding standards.

**Context window benefit**: Loaded once at session start, gives Claude everything it needs without you typing it. Instead of spending 200+ tokens every session explaining "we use black, commit messages start with DWH-XXX, the pipeline module is in src/baku/pipeline/", CLAUDE.md provides this automatically.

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

**Full** (what baku actually uses — excerpt):

```markdown
# CLAUDE.md

## Project Overview
Baku 2.0 is N26's ETL framework for self-service data pipeline creation,
execution, and management. Python 3.13, version defined in src/baku/version.py.

## Build & Development Commands
make docker-up                  # Build and start all local containers
make test                       # Run ALL test suites
make test-baku-core-unit        # Unit tests with coverage
make run-test tests/unit/...    # Run specific test file
make lint                       # Ruff linter
make format                     # Black formatter

## Architecture
### Core ETL Framework (src/baku/)
Pipelines are declarative YAML files defining a DAG of jobs...
- pipeline/ — Pipeline loader and DAG-based orchestrator
- jobs/ — ~30 job types, all implement JobInterface
- handlers/ — Reusable resource handlers
...

## Conventions
- Commit messages: Must start with DWH-XXX:
- Branch naming: DWH-123-description-of-change
- Folders/files: kebab-case
- Pipeline names: PascalCase with underscores
```

The more context you give Claude in CLAUDE.md, the less you have to explain in each session. Architecture sections are especially valuable — they let Claude understand *why* code is structured the way it is, not just *where* things are.

### Beads — Task Management & Session Memory

**What**: A git-backed issue tracker (`bd`) that runs locally. Think of it as a lightweight Jira that lives in your repo and that Claude can read and update.

**Context window benefit**: Instead of re-explaining "what am I working on, what's done, what's next" (easily 500+ tokens each session), Claude runs `bd ready` and gets a structured answer. Task state persists in git, so every session picks up exactly where the last one left off.

**Setup:**

```bash
bd init                    # In any repo
bd init --stealth          # In N26 repos (don't commit .beads/ to the org repo)
```

**Planning a feature:**

```bash
# Create an epic for the feature
bd create --type=epic "DWH-6353: IAM Automation"

# Create subtasks
bd create "Implement orchestrator module"          # IAM-2
bd create "Add 1Password vault creation"           # IAM-3
bd create "Add Jira client integration"            # IAM-4

# Set dependencies
bd dep add IAM-3 --blocks IAM-2    # orchestrator needs clients first

# Link to epic
bd epic add IAM-1 IAM-2 IAM-3 IAM-4
```

**Dependency graph:**

```
  IAM-1: DWH-6353 IAM Automation (Epic)
    │
    ├── IAM-3: 1Password vault creation ─────┐
    │                                         │
    ├── IAM-4: Jira client integration ──────┤
    │                                         │
    ├── IAM-5: GChat notification ───────────┤
    │                                         ├──> IAM-2: Orchestrator module
    ├── IAM-6: YAML config modifier ─────────┤    (blocked until all clients done)
    │                                         │
    ├── IAM-7: GitHub PR creation ───────────┤
    │                                         │
    └── IAM-8: Pre-commit hook runner ───────┘
```

**During development:**

```bash
bd ready                          # What can I work on right now?
bd update IAM-3 --status in_progress  # Starting 1Password client
# ... implement ...
bd close IAM-3                    # Done
bd ready                          # What's next?
```

**Session handoff** — Always sync before ending a session:

```bash
bd sync
```

This writes beads state to git. Next session — whether it's you, another terminal, or another Claude instance — picks up exactly where you left off.

**Cross-repo dependencies** — Beads can track dependencies across repositories:

```
  baku repo                            infra repo
  ┌──────────────────────┐             ┌───────────────────────┐
  │ IAM-6: YAML config   │             │ INFRA-12: Add new     │
  │ modifier              │──blocks──> │ IAM config schema     │
  └──────────────────────┘             └───────────────────────┘
```

### Git Worktrees — Session Isolation

**What**: Separate working directories per feature branch from the same repository. No stashing, no switching.

**Context window benefit**: Each worktree = fresh Claude session with only that feature's context. No pollution from other features, no accidentally referencing code from a different branch.

**Layout:**

```
~/PycharmProjects/
├── baku/                            # main repo (master)
└── baku-worktrees/
    ├── DWH-6353-IAM-automation/     # feature branch
    ├── DWH-6357-gchat-integration/  # feature branch
    └── DWH-6360-documentation/      # feature branch
```

Each directory is a full working copy. You can open them in separate IDE windows, run separate Docker containers, and run separate Claude sessions.

**Setup:**

```bash
# From the main repo
cd ~/PycharmProjects/baku

# Create a worktree for your feature branch
git worktree add ../baku-worktrees/DWH-6353-IAM-automation DWH-6353-IAM-automation

# If the branch doesn't exist yet
git worktree add -b DWH-6353-IAM-automation ../baku-worktrees/DWH-6353-IAM-automation

# Clean up when done
git worktree remove ../baku-worktrees/DWH-6353-IAM-automation
```

**With Claude Code**, each worktree gets its own Claude session:
- **Separate context** — Claude in worktree A doesn't know about worktree B's changes
- **Separate beads state** — Each worktree tracks its own tasks
- **Separate hooks** — Tests run against that branch's code
- **No interference** — You can have Claude working on IAM automation in one terminal and answering a GChat integration question in another

### Hooks — Automated Code Quality

**What**: Shell commands that run automatically when Claude uses specific tools (Write, Edit, Bash, etc.).

**Context window benefit**: Instead of Claude manually running formatters and tests (which adds tool calls and their output to context), hooks run silently and only surface failures. A formatting hook saves ~100 tokens per file edit that would otherwise be spent on "let me run black" → tool call → output.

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
- The hook command gets environment variables like `$TOOL_INPUT` with the tool's arguments
- `timeout` — kill the hook if it takes too long (important for test suites)
- Hooks run sequentially in order; Claude sees the output of each one

You can also use hooks for:
- Running `mypy` type checking after edits
- Triggering `sqlfluff` on SQL file changes
- Sending notifications when Claude finishes a task

### Subagents — Parallel Exploration Without Context Pollution

**What**: Autonomous sub-processes that Claude can spawn to do focused work. Each one gets its own context window, runs independently, and reports results back to the main session.

**Context window benefit**: This is the big one. An explore agent might read 50 files and search 200 patterns — all of that stays in the agent's context, and only a concise summary comes back to the main session. Without subagents, all that exploration would fill the main context window with search results, file contents, and intermediate reasoning.

**Types of agents:**

| Agent Type      | Purpose                                      | Example                                                |
|-----------------|----------------------------------------------|--------------------------------------------------------|
| `Explore`       | Codebase search and understanding            | "Find all dbt models that use DDL operations"          |
| `Plan`          | Design implementation approaches             | "Design the module structure for IAM automation"       |
| `Bash`          | Run build/test/deploy commands               | "Run make test-baku-core-unit"                         |
| `general-purpose` | Complex multi-step research                | "Research Google Chat API webhook authentication"      |

**Parallel execution:**

```
Main session
  │
  ├──> Agent 1: Explore dbt model SQL patterns
  │              (searching src/dbt/models/**)
  │
  ├──> Agent 2: Explore pipeline YAML configs
  │              (searching pipelines/**)
  │
  └──> Agent 3: Research dbt-native DDL/DML separation
       │         (web search + documentation)
       │
       v
Results merged back into main session
  │
  v
Synthesized analysis with recommendations
```

**When to use:**
- **Exploring unfamiliar code** — let agents map out the landscape
- **Researching multiple approaches** — compare libraries, patterns, APIs
- **Running parallel analyses** — check multiple parts of the codebase for the same pattern
- **Keeping main context clean** — offload deep dives to agents instead of filling your main session with search results

### Skills — Reusable Workflows

**What**: Saved prompts and workflows that encapsulate complex multi-step processes into a single invocation.

**Context window benefit**: A skill encapsulates a complex multi-step workflow into a single invocation instead of explaining it every time. Instead of typing 200 tokens of instructions for "format commit message, check conventions, run pre-commit hooks, push, open PR", you type `/commit`.

**Examples:**
- `/commit` — Create a properly formatted git commit
- `/worktree` — Set up an isolated worktree for a feature branch
- `/code-review` — Run a multi-agent code review against project standards

Skills compound over time. Every workflow you find yourself repeating becomes a candidate for a skill. The investment is a one-time prompt design; the payoff is consistent, high-quality execution across every session.

---

## Part IV: Getting Started — Progressive Adoption

Don't try to adopt everything at once. Here's a practical ramp-up:

### Week 1: Foundation

**Goal**: Claude understands your project.

1. **Create a CLAUDE.md** in your repo root with:
   - Build and test commands (`make test`, `make lint`, etc.)
   - Key conventions (formatting, commit message format)
   - Brief architecture overview (where is what)

2. **Use Claude for straightforward tasks**:
   - "Add a new parameter to this function"
   - "Write a unit test for this module"
   - "Explain what this pipeline does"

### Week 2: Guardrails

**Goal**: Claude auto-formats and auto-tests.

1. **Add hooks** for your formatter and linter in `.claude/settings.json`:
   - isort + black (or ruff format) on Write/Edit
   - pytest on file changes
   - Claude will see failures and fix them automatically

2. **Start using plan mode** for multi-step tasks:
   - Tell Claude to plan before implementing
   - Review the plan, then approve
   - This prevents Claude from going down the wrong path

### Week 3: Task Management

**Goal**: Work persists across sessions.

1. **Initialize beads** (`bd init --stealth` for N26 repos)
2. **Plan a feature** by creating an epic with subtasks and dependencies
3. **Try worktrees** for parallel work on different tickets

### Week 4: Advanced

**Goal**: Claude does heavy lifting autonomously.

1. **Use subagents** for codebase exploration and research
2. **Create your first skill** for a workflow you repeat often (e.g., a custom code review checklist)
3. **Chain workflows**: beads task → plan mode → implement → hooks auto-test → commit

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

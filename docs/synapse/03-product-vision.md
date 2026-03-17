# Synapse Product Vision

## Thesis

Synapse should be a project-native AI software building tool for coders.

Its job is not to simulate a company and not just to launch coding agents.

Its job is to help someone go from:

- idea
- or existing repository

to:

- structured plan
- executable task graph
- AI-driven implementation
- validation
- and a shippable increment

inside a workflow that stays legible.

## The Core Problem

Today the tooling landscape is split badly:

- issue trackers are good at organization, weak at execution
- coding agents are good at execution, weak at project structure
- autonomous agents can do tasks, but often assume the task graph already exists

The gap is a product that helps coders let AI take on larger chunks of delivery work without losing the thread of the project.

## Product Promise

`Synapse turns a repo or product idea into structured, AI-driven delivery.`

The promise is:

- more autonomy than normal copilot tools
- more structure than normal agent runners
- less abstraction and ceremony than heavier orchestration systems

## Anti-Goals

Synapse v1 should not try to be:

1. an autonomous company
2. a generic issue tracker
3. an IDE replacement
4. a heavy enterprise governance system
5. a giant plugin platform

## Target User

Primary target:

- ambitious solo builders
- technical founders
- senior engineers driving a repo with AI help

Secondary target later:

- small engineering teams that want a shared AI-native delivery workflow

## The Core Model

The proposed first-class objects are:

### 1. Project

The top-level container.

Can start from:

- blank project
- imported repo
- existing repo with loose backlog

### 2. Workstream

A major thread of work inside a project.

Examples:

- onboarding and auth
- payments
- search
- ingestion pipeline
- mobile shell

### 3. Task

The unit of execution.

A task is what an AI runtime or human actually works on.

### 4. Artifact

The durable thinking and evidence layer.

Synapse should be semi-opinionated here.

It should have a small first-class set of artifact types because structure is part of the product value, but it should still allow generic documents when a project does not fit the happy path.

Recommended first-class artifacts:

- brief
- spec
- plan
- implementation notes
- validation report
- release notes

Recommended escape hatches:

- note
- reference

### 5. Execution Context

The repo, branch/worktree, files, and constraints for a task run.

This should always exist as an explicit object, even when Synapse chooses not to create a separate git worktree.

### 6. Run

One concrete AI or human execution attempt against a task.

### 7. Review Gate

An explicit point where a human re-enters:

- approve plan
- resolve blocker
- approve risky change
- approve release

## The Default Workflow

The core Synapse workflow should look like this:

1. Create or import a project.
2. Write or generate a project brief.
3. Generate a first-pass workstream map.
4. Break workstreams into tasks with explicit definitions of done.
5. For each task, generate or update the needed artifacts.
6. Run AI execution in the appropriate execution context, using isolated worktrees when the task warrants it.
7. Produce a validation report.
8. Put only the right tasks back in front of a human.
9. Ship the increment and update project state.

This is the main loop Synapse should make effortless.

## The USP

The strongest current USP candidate is:

`Synapse is the structured layer between your project and your coding agents.`

In more detail:

- project-native, not agent-native
- artifact-first, not chat-first
- execution-aware, not just planning-aware
- AI-forward, but reviewable

That means Synapse should feel different from:

- Conductor: great execution layer, less project structure
- OpenHands / Devin / Copilot coding agent: great task execution, less project orchestration
- high-ceremony orchestration systems: strong auditability patterns, too much company/governance abstraction for this wedge

## What Makes Synapse Different

### 1. Project-first instead of company-first

Everything roots in building a software project faster.

### 2. Artifact-first instead of ticket-first

The workflow is not just "here is a ticket."

It is:

- what are we building
- what is the spec
- what is the plan
- what changed
- what evidence says it works

### 3. Execution-aware instead of passive planning

Tasks are connected to:

- worktrees
- runs
- logs
- validation
- review outcomes

### 4. Runtime-agnostic instead of tied to one agent

Synapse should be able to use a small number of strong execution runtimes without becoming one of them.

## MVP Scope

Synapse does not need to support every feature category found in heavier orchestration systems.

The MVP should likely include:

### Core

- project creation/import
- workstream and task system
- typed artifacts
- simple human review gates

### Execution

- one or two local execution runtimes
- explicit execution contexts with optional worktree isolation
- task runs with logs and outcomes
- resumable task sessions

### Validation

- test and command result capture
- validation report artifact
- explicit unresolved-risk reporting

### Memory and Context

- task context packs
- linked artifacts
- repo-aware file/context selection

It should likely exclude initially:

- company hierarchy
- budgets and finance
- complex permissions
- large extension ecosystems
- distributed execution
- external SaaS connectors as a core product bet

## Suggested V1 Execution Backends

The first runtimes should be narrow and practical.

Recommended initial support:

1. `codex`

Optional later:

- `claude-code`
- GitHub PR automation
- browser/session agents
- hosted runners

The point is not backend breadth. The point is a great structured workflow on top of a few strong runtimes.

## Proposed Stack Direction

Assumption for now:

- single-node
- local-first
- solo-first
- collaboration later
- map-first workspace, board second
- locally runnable web app first

Recommended stack:

### App shell

- locally runnable web app
- implemented as a local control-plane process plus a React UI
- optimized to feel like a local project studio rather than a hosted SaaS dashboard
- desktop wrapper can come later if local OS integrations become important enough

### Frontend

- TypeScript monorepo
- React frontend
- Vite
- TanStack Router + Query
- Tailwind

### Local control plane

- Node.js backend
- Fastify or Hono
- Zod-validated APIs
- Drizzle ORM
- SQLite

### Execution

- local runner process
- git worktrees or isolated branches
- structured run logs in NDJSON or DB-backed event form
- small adapter layer for runtime backends

### Job coordination

- DB-backed queue / local leases
- explicit run rows
- startup recovery hooks

### Search/context

- start with relational metadata + simple full-text
- add embeddings only where they clearly improve context retrieval

Why SQLite first:

- fits solo/local-first distribution better
- reduces setup friction dramatically
- still supports the relational execution model Synapse needs
- can be swapped later if collaboration becomes a core requirement

## The Key Product Principles

1. AI should do more real work, not just suggest.
2. Every meaningful task should leave behind useful artifacts and evidence.
3. Human review should happen at explicit gates, not everywhere.
4. Repo and execution context are first-class.
5. The product should make progress legible, not magical.
6. Start narrow and opinionated before becoming extensible.
7. New ideas and existing repos should enter the same underlying project model.

## Primary UX Direction

Synapse should not be board-first and should not be document-first.

The better model is:

- one project workspace
- multiple synchronized views over the same underlying model

The default frame should help users understand a project, not just sort tasks.

That is especially important for large existing products.

The first shell for this experience should be a local web app. The important thing is that Synapse behaves like a local control plane with fast repo-aware execution, not that it ships in a desktop wrapper on day one.

## Athena As The First Dogfood Test

Athena is a good benchmark because it forces Synapse to handle:

- integration-heavy work
- multi-surface apps
- AI + non-AI workstreams
- concrete product artifacts
- validation and grounded evidence

If Synapse can help build Athena measurably faster, it is solving a real problem.

## Near-Term Product Focus

The near-term focus should stay narrow:

1. local project import and project creation
2. project map plus workstream/task generation
3. artifact-first planning and validation
4. `codex` execution in explicit local execution contexts
5. human review at clear gates

Important non-focus areas for now:

- rich external connectors
- write-back into third-party systems
- multi-user collaboration
- hosted execution

## First Success Criteria

Synapse v1 is working if it can help a coder:

1. import an existing repo or start a new one
2. generate a useful project map
3. break work into realistic tasks
4. run AI on those tasks in controlled execution contexts
5. produce validation evidence
6. keep the human involved only where that adds real value
7. handle both a new idea and a complex imported repo without changing the fundamental workflow

## Bottom line

Synapse should be built from scratch around a different center than company-scale orchestration systems.

Not company orchestration.

Not just agent execution.

The center should be:

- project
- task
- artifact
- execution
- validation

That is the level where AI can take the wheel more often while the work still feels structured and trustworthy.

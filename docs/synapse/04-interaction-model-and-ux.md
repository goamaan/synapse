# Interaction Model And UX

## Thesis

Synapse should not force a false choice between:

- board-first project management
- document-first planning
- or agent-first chat

The right UX is a project workspace with several synchronized views over the same model.

That is what lets Synapse work for:

- greenfield ideas
- messy existing repos
- multiple active projects at once

## The Core UX Recommendation

The main Synapse experience should be:

### 1. Projects Desk

The portfolio/home layer.

It should show:

- all active projects
- current focus items
- active Codex runs
- review-required items
- blocked or failed work

This is how a solo builder can work across several products without losing the thread.

Because the product is local-first and web-based, this should feel more like a local studio workspace than a cloud PM dashboard.

### 2. Project Workspace

The main inside-a-project experience.

This should be the real center of the product.

### 3. Task/Run Detail

The execution layer where a specific task, artifact, or run is inspected and acted on.

## The Project Workspace

The project workspace should have four synchronized surfaces:

### A. Map

The project understanding surface.

This is the default.

It should show:

- workstreams
- major artifacts
- risks
- blocked areas
- active execution clusters

Think of this as a structured project map, not a blank infinite canvas.

It should be useful for:

- understanding an imported repo
- seeing how a greenfield idea has been decomposed
- navigating complex products

### B. Board

The execution surface.

This should be the main execution subview, not the default mental model for the whole product.

This is where tasks are moved through states like:

- ready
- in progress
- review
- blocked
- done

The board is still important, but it should not be the only representation.

### C. Artifacts

The thinking and evidence surface.

This is where the project brief, specs, plans, validation reports, and release notes live.

### D. Runs

The AI execution surface.

This is where the user sees:

- active Codex runs
- recent runs
- run logs
- validation status
- worktree/branch context

## Recommended Layout

The most promising default layout is:

- top bar: project switcher, quick actions, active-run indicator, global inbox
- left rail: workstreams, sources, and project navigation
- center: toggle between Map / Board / Artifacts
- right panel: selected task, artifact, or source context
- bottom dock: active runs and run logs

This is intentionally more like a control room than a kanban-only app.

In implementation terms, this should be a local web app shell, not a desktop wrapper requirement. The UX should earn its "local studio" feel through responsiveness, repo awareness, and run visibility.

## Why The Map Should Be The Default

A pure board works fine once the task graph already exists.

But Synapse also needs to support:

- starting from a vague product idea
- importing a complex existing repo

In both cases, the first problem is not "which column is this card in?"

It is:

- what are the main parts of this project
- what workstreams exist
- what is already understood
- what is missing
- where should AI work next

That is why a structured map should be the primary frame.

In practice, the project workspace should open on the map, while letting the user move into board view immediately once they are in execution mode.

## How Greenfield And Existing Repos Fit The Same UX

### Greenfield

Start from:

- project brief
- high-level goals
- seed artifacts

Synapse then generates:

- initial workstreams
- initial task graph
- first specs and plans

### Existing repo

Start from:

- repo import
- codebase scan
- docs/manual imports
- current backlog if available

Synapse then generates:

- project map
- candidate workstreams
- key artifact gaps
- suggested execution tasks

Different entry, same destination:

- one project workspace
- one task/artifact/run model

## Multi-Project Use

The local-first solo case means multi-project behavior matters a lot.

Synapse should support:

1. fast project switching
2. project pinning
3. a global inbox across projects
4. a global active-run dock
5. per-project memory and sources

The user should feel like they are moving among projects in one studio, not opening unrelated apps.

## The Out-Of-The-Box Element

The most out-of-the-box but still grounded interaction idea is:

### A structured flow map

Not a generic whiteboard.

Instead, a constrained canvas where nodes are typed:

- workstream
- task
- artifact
- risk
- run

This gives the user spatial understanding without turning the product into a design tool.

Then the same objects are visible in board and detail views.

## Where External Knowledge Fits In The UX

External knowledge should live in the project workspace as a `Sources` surface, not as a separate product.

The user should be able to:

- connect a source
- see which workstreams or artifacts it informs
- pull it into task context
- inspect citations back to the original source

That keeps external knowledge useful without making Synapse feel like a wiki.

This is explicitly a later layer, not part of the first product slice.

## Bottom line

The best current UX direction is:

- Projects Desk for switching and oversight
- Project Workspace as the core
- Map as the default understanding surface
- Board as the main execution subview
- Artifacts for thinking
- Runs dock for AI activity

That gives Synapse a different feel from both kanban tools and low-level agent runners.

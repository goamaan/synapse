# Open Questions

The most foundational product-shape questions are now resolved.

What remains open is mostly implementation detail, not product identity.

## Resolved For Now

### 1. Solo-first or team-first?

Decision:

- solo-first

### 2. Local-first or hosted-first?

Decision:

- local-first single-node

### 3. What are the first execution runtimes?

Decision:

- `codex` first
- `claude-code` later

### 4. What should the first shell be: local web app or desktop wrapper?

Decision:

- locally runnable web app first

### 5. Should external sources be read-only in their first iteration, or should Synapse write back to them?

Decision:

- read-only first
- and not part of the near-term product focus

### 6. What should the primary project workspace be?

Decision:

- map-first
- with board as the main execution subview

### 7. How much branch/worktree isolation should Synapse own in v1?

Decision:

- make execution context explicit immediately
- support optional worktree isolation
- do not require full isolation by default

### 8. How opinionated should artifact types be?

Decision:

- semi-opinionated

First-class artifact types:

- brief
- spec
- plan
- implementation notes
- validation report
- release notes

Escape hatches:

- note
- reference

## Still Open Later

### 1. What exact heuristics should trigger automatic worktree creation versus reuse of the current checkout?

This is now an implementation decision inside the chosen execution model, not an open question about product identity.

### 2. How strict should artifact lifecycle rules be?

Examples:

- which artifact types are required before a task can run
- when validation reports are mandatory
- when release notes should be auto-generated

### 3. What exact visual form should the map take in v1?

The decision is already map-first.

What remains open is whether the first implementation looks more like:

- a structured graph
- a grouped systems map
- or a constrained spatial board with typed nodes

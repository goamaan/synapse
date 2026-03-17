# Synapse Docs

Status: Vision draft 4 on 2026-03-17

This folder contains Synapse-specific product docs derived from external landscape research and Athena dogfooding analysis.

## Docs

- [01-market-landscape.md](./01-market-landscape.md): category map, competitor comparison, and positioning opportunities.
- [02-athena-dogfooding.md](./02-athena-dogfooding.md): how Athena can serve as a real anchor project for shaping Synapse.
- [03-product-vision.md](./03-product-vision.md): first-pass product vision, core model, MVP scope, and stack direction.
- [04-interaction-model-and-ux.md](./04-interaction-model-and-ux.md): recommended primary UX, multi-project behavior, and why Synapse should be neither board-only nor doc-only.
- [05-knowledge-sources-and-connectors.md](./05-knowledge-sources-and-connectors.md): future external knowledge-source model for Jira, Confluence, Notion, local docs, and repo context.
- [open-questions.md](./open-questions.md): the key decisions that most affect Synapse's shape.

## Current Direction

The currently locked assumptions are:

- locally runnable web app first
- solo-first, local-first
- `codex` first as the only execution backend in v1
- map-first project workspace, with board as the main execution subview
- explicit execution contexts, with optional worktree isolation instead of full isolation by default
- semi-opinionated artifacts, with first-class delivery docs plus generic note/reference escape hatches
- external connectors are future-facing and read-only, but not part of the near-term product focus

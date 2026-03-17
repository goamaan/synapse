# Athena Dogfooding

## Thesis

Athena is a strong dogfooding project for Synapse because it is:

- ambitious but concrete
- multi-surface
- integration-heavy
- AI-assisted
- and already organized around real product boundaries

It is exactly the kind of project where "more autonomous coding, but inside a structured workflow" would matter.

## What Athena Is Building

From the product docs and repo, Athena is a macOS-first Student OS / academic control center with:

- Canvas-first course and assignment sync
- grounded Ask threads as the main product surface
- background ingestion and classification of course materials
- review fallback when confidence is low
- course and assignment workspaces
- a marketing/distribution site with auth, billing, and downloads

High-signal sources:

- [README.md](/Users/amaan/code/athena/README.md)
- [PRODUCT.txt](/Users/amaan/code/athena/PRODUCT.txt)
- [AGENTS.md](/Users/amaan/code/athena/AGENTS.md)
- [2026-03-16-athena-initial-roadmap.md](/Users/amaan/code/athena/plans/2026-03-16-athena-initial-roadmap.md)

## Why Athena Is A Good Synapse Testbed

Athena contains several kinds of work that a useful Synapse must handle well:

1. greenfield product definition
2. existing-repo feature buildout
3. external integration hardening
4. AI and indexing workflows
5. desktop-native platform constraints
6. parallel surfaces across desktop app and web distribution

That makes it much better dogfood than a tiny demo app.

## Athena's Natural Workstreams

If Athena were run through Synapse, the top-level workstreams would likely look like:

### 1. Canvas onboarding and sync

Repo signals:

- [provider.ts](/Users/amaan/code/athena/apps/desktop/src/main/services/lms/provider.ts)
- [AGENTS.md](/Users/amaan/code/athena/AGENTS.md)

Likely tasks:

- token onboarding UX
- sync reliability
- assignment/course/resource mapping
- error handling and retries
- data reconciliation and refresh policies

### 2. Ask and grounded answers

Repo signals:

- [ai/service.ts](/Users/amaan/code/athena/apps/desktop/src/main/services/ai/service.ts)
- [router.tsx](/Users/amaan/code/athena/apps/desktop/src/renderer/src/router.tsx)
- [AGENTS.md](/Users/amaan/code/athena/AGENTS.md)

Likely tasks:

- chat thread model
- citation model
- jump-back links
- source ranking
- answer quality and guardrails
- fallback behavior when hosted AI is unavailable

### 3. Background ingest pipeline

Repo signals:

- [AGENTS.md](/Users/amaan/code/athena/AGENTS.md)
- [PRODUCT.txt](/Users/amaan/code/athena/PRODUCT.txt)

Likely tasks:

- PDF extraction
- OCR/image intake
- transcript/audio ingestion
- chunking and indexing
- confidence scoring
- review queue integration

### 4. Course and assignment workspaces

Repo signals:

- [router.tsx](/Users/amaan/code/athena/apps/desktop/src/renderer/src/router.tsx)
- [PRODUCT.txt](/Users/amaan/code/athena/PRODUCT.txt)

Likely tasks:

- course workspace structure
- assignment context packs
- launch surfaces
- resource organization
- work item prioritization

### 5. Site, billing, and distribution

Repo signals:

- [README.md](/Users/amaan/code/athena/README.md)
- [package.json](/Users/amaan/code/athena/package.json)
- [AGENTS.md](/Users/amaan/code/athena/AGENTS.md)

Likely tasks:

- marketing site
- auth
- pricing
- payment flow
- desktop download resolution
- release/distribution reliability

## The Biggest Delivery Risks Athena Exposes

These are the kinds of risks Synapse should help surface and structure.

### 1. Integration uncertainty

Canvas sync and ingestion both have real-world messiness:

- partial data
- inconsistent resources
- flaky or rate-limited requests
- confidence and classification ambiguity

### 2. Cross-surface coordination

Athena spans:

- Electron main
- preload contracts
- renderer UI
- Cloudflare Worker site

That means tasks often require coordinated changes across boundaries, not one-file edits.

Athena is especially good dogfood here because the implementation already spans those layers heavily:

- Canvas sync and workspace hydration
- Ask threads and grounded retrieval
- indexing and monitored-folder ingestion
- site auth, billing, and distribution

### 3. AI quality with graceful degradation

Athena explicitly requires the product to remain useful when hosted AI is missing or degraded.

That means Synapse should handle:

- fallback planning
- validation criteria
- evidence capture
- non-AI substrate tasks alongside AI tasks

### 4. Spec drift and orchestration sprawl

Athena also exposes a common product-delivery problem:

- the product spec promises more than the current implementation
- some key orchestration logic is concentrated in a few very large files

Examples visible from the repo:

- calendar
- study-session behavior
- large coordination files in DB/workspace/AI services

This is exactly where structured artifact flow matters.

### 5. Trust-critical data behavior

One especially important Athena-style risk is trust loss around local data.

If onboarding, sync, or local workspace handling can clear or strand data at the wrong time, the product feels brittle even if the code mostly works.

Synapse should make these risks explicit as:

- trust-critical tasks
- migration or data-safety checks
- validation gates before merge

## What Synapse Would Need To Help Athena

If Synapse is going to help build Athena faster, the most valuable features would be:

### 1. Artifact-first planning

Athena work should naturally produce:

- feature brief
- technical spec
- rollout plan
- validation checklist
- QA notes

### 2. Workstream and task decomposition

Synapse should be able to turn a feature like "Ship Ask citations" into:

- product tasks
- backend tasks
- UI tasks
- test tasks
- migration tasks

### 3. Repo-aware execution contexts

Athena has multiple surfaces. Synapse should be able to run tasks with explicit context like:

- desktop main only
- renderer only
- site only
- cross-cutting desktop + contracts

### 4. Validation and evidence

For a project like Athena, every meaningful task should end with evidence such as:

- tests run
- screenshots
- cited files changed
- unresolved risks
- product-spec gaps confirmed or closed

### 5. Human review at the right moments

For Athena, the most useful human gates are likely:

- approve feature plan
- approve risky integration behavior
- approve release-ready increment

Not constant micro-approval.

## What Athena Suggests About Synapse's Core Model

Athena strengthens the case that Synapse should center on:

- projects
- workstreams
- tasks
- typed artifacts
- execution contexts
- validation reports
- risk and evidence tracking

More than:

- chats
- generic tickets
- agent conversations alone

## Bottom line

Athena is a good dogfooding project because it is exactly the kind of product where normal issue trackers are too passive and low-level agent runners are too unstructured.

If Synapse can make Athena meaningfully easier to build, it is probably on the right track.

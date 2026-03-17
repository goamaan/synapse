# Market Landscape

## Thesis

The current landscape splits into three broad layers:

1. low-level agent runners
2. issue-to-PR autonomous agents
3. broader orchestration/control planes

Synapse should not compete by being the best terminal agent, and it should not try to be an autonomous company simulator.

Its opening is a different layer:

- structured project building for coders
- idea or repo to validated increment
- with more AI autonomy than a normal issue tracker
- but more workflow structure than a low-level agent runner

## The Main Categories

### Low-level agent runners

Representative tools:

- [Conductor](https://www.conductor.build/)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)
- Cursor background agents

What they are good at:

- launching and supervising coding agents
- managing branches/worktrees or isolated workspaces
- keeping a human close to execution

Conductor is the clearest example of the lower abstraction layer relevant here. Its docs position it around isolated workspaces, todo/task tracking, slash commands, and running multiple coding agents on your machine:

- [Conductor docs](https://docs.conductor.build/)
- [First workspace](https://docs.conductor.build/first-workspace)
- [Workflow](https://docs.conductor.build/workflow)
- [Todos](https://docs.conductor.build/core/todos)

Why Synapse should not stop here:

- this layer is still agent-native more than project-native
- it helps execute work, but does not define a clear end-to-end product workflow
- the project brief, task graph, artifact flow, and review gates are usually still outside the tool

### Issue-to-PR autonomous agents

Representative tools:

- [GitHub Copilot coding agent](https://docs.github.com/copilot/concepts/agents/coding-agent/about-coding-agent)
- [OpenHands](https://docs.all-hands.dev/usage/cloud/cloud-ui)
- [Devin](https://docs.devin.ai/essential-guidelines/when-to-use-devin)

What they are good at:

- taking a concrete ticket or request
- running a task in a workspace or cloud session
- producing code changes or pull requests

Useful official references:

- [GitHub Copilot coding agent overview](https://docs.github.com/copilot/concepts/agents/coding-agent/about-coding-agent)
- [OpenHands Cloud UI](https://docs.all-hands.dev/usage/cloud/cloud-ui)
- [OpenHands Cloud API](https://docs.all-hands.dev/usage/cloud/cloud-api)
- [OpenHands CLI mode](https://docs.all-hands.dev/usage/how-to/cli-mode)
- [Devin: when to use Devin](https://docs.devin.ai/essential-guidelines/when-to-use-devin)
- [Devin knowledge](https://docs.devin.ai/product-guides/knowledge)

Why Synapse should not stop here:

- this layer usually assumes the task already exists
- planning, decomposition, artifact handoff, and project-level steering are still weak
- most of these tools optimize for "do a task" rather than "build a project in a structured way"

### Broader orchestration/control planes

Representative category:

- high-ceremony orchestration systems

What it is good at:

- explicit runs, sessions, workspaces, approvals, logs, and auditability
- turning AI execution into something governed and visible

Why Synapse should not copy it directly:

- it carries company/org-chart abstractions you do not want
- it includes governance surface area that is not part of Synapse's first wedge
- it is more infrastructure-heavy than you need for an MVP

## Where Synapse Should Sit

Synapse should sit between low-level agent runners and high-ceremony orchestration systems:

- higher-level than "run agents in workspaces"
- lower-level and simpler than "operate an autonomous company"

The clearest way to say it is:

`Synapse is a project-building control plane for coders.`

Not:

- a general AI employee system
- a bare agent launcher
- a generic issue tracker

## The Best Positioning Gap

The strongest positioning gap looks like this:

### Conductor / Claude Code / similar

- great at execution surfaces
- weak at project structure and artifact flow

### OpenHands / Devin / GitHub Copilot coding agent

- strong at autonomous task execution
- still task-first, not project-first

### Linear / Jira / Notion

- strong at planning and visibility
- weak at AI-native execution

### High-ceremony orchestration systems

- strong at orchestration and auditability
- over-abstracted for your use case

### Synapse

- should connect project planning, artifact flow, and AI execution in one structured loop

## Proposed USP

The clearest current USP candidate is:

`Synapse helps coders turn an idea or existing repo into a validated shipped increment through an artifact-first, AI-native project workflow.`

Shorter versions:

- `Project-native AI software builder`
- `Structured AI delivery for coders`
- `From repo or idea to done, with AI driving inside a clear workflow`

The key differentiation is not "we have agents too."

It is:

- explicit project structure
- explicit artifact flow
- explicit execution contexts
- explicit human review gates

## What Synapse Should Optimize For

1. New project bootstrap from a vague idea.
2. Existing repo acceleration with AI taking larger chunks of work.
3. Clear decomposition into workstreams and tasks.
4. Repeatable artifact progression:
   brief -> spec -> plan -> build -> validate -> ship.
5. Legibility for a coder who wants AI to do more without losing control.

## What Synapse Should Avoid

1. Becoming just another chat shell over Codex or Claude Code.
2. Becoming another issue tracker with AI bolted on.
3. Starting with company, budgets, or heavy governance abstractions.
4. Taking on too many runtimes, integrations, or enterprise surfaces before the core workflow is great.

## Near-Term Positioning Statement

The most promising near-term framing is:

`Synapse is the structured layer between your repo and your coding agents.`

It gives you:

- the project map
- the task graph
- the artifacts
- the execution context
- the validation trail

So AI can take the wheel more often without the work turning into agent chaos.

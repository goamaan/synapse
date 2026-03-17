# Knowledge Sources And Connectors

## Thesis

External knowledge should be a future strength of Synapse, but not by turning the product into a giant global RAG bucket.

The right model is:

- project-bound sources
- synced snapshots
- explicit citations
- context packs for tasks and artifacts

This is a later-layer capability, not part of the current core product focus.

## Why This Matters

For real software projects, useful context often lives outside the repo:

- Jira tickets
- Confluence docs
- Notion pages
- internal manuals
- local markdown docs
- architecture notes
- customer requirements

If Synapse is going to help with existing products especially, it eventually needs a clean way to use that context.

## What The Research Suggests

### Jira

Atlassian's Jira APIs are strongly search- and permission-oriented. JQL is the main query layer, and visibility depends on the user's access to projects and issues.

Useful references:

- [Jira Cloud JQL APIs](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-jql/)

Implication for Synapse:

- Jira is a good future source of tasks, comments, and linked context
- but should be treated as an external source of truth, not copied blindly into Synapse

### Confluence

Confluence provides page APIs plus CQL-based search. Returned content is also permission-scoped to what the user can see.

Useful references:

- [Confluence page APIs](https://developer.atlassian.com/cloud/confluence/rest/v2/api-group-page/)
- [Confluence CQL search](https://developer.atlassian.com/cloud/confluence/advanced-searching-using-cql/)
- [Confluence search API](https://developer.atlassian.com/cloud/confluence/rest/v1/api-group-search/)

Implication for Synapse:

- Confluence is a good future source for specs, runbooks, and architecture docs
- but Synapse should preserve canonical links and source lineage instead of flattening everything into plain text

### Notion

Notion is especially interesting because it now exposes both traditional API surfaces and official MCP flows for AI tools.

Useful references:

- [Notion API docs](https://developers.notion.com/)
- [Notion search API](https://developers.notion.com/reference/post-search)
- [Notion MCP](https://developers.notion.com/docs/mcp)
- [Connecting to Notion MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp)

Important practical detail:

- Notion's hosted MCP is OAuth-based and works well for interactive tools
- Notion explicitly notes that this is not ideal for fully headless automation

That suggests Synapse should treat Notion more like a user-authorized interactive source than a fully autonomous backend at first.

## Recommended Source Model

Synapse should model external knowledge with a small set of primitives:

### 1. Source Connection

The credentialed or configured link to a system.

Examples:

- local folder
- repo docs
- Jira site
- Confluence space
- Notion workspace

### 2. Source Scope

The narrowed region inside the connection.

Examples:

- specific Jira project
- specific Confluence space
- specific Notion database or section
- selected local docs folder

### 3. Source Item

One external item.

Examples:

- Jira issue
- Confluence page
- Notion page
- markdown file
- PDF
- URL

### 4. Snapshot

The synced representation Synapse uses for indexing and citations.

This should include:

- title
- canonical URL
- last synced time
- normalized text/excerpts
- metadata
- permissions or visibility hints when available

### 5. Citation

The evidence link back from a task/artifact/run into the source item.

## Product Principles For Sources

### 1. Project-bound first

Sources should attach to projects, not float globally by default.

### 2. Read-only first

V1 and early future connectors should focus on:

- read
- sync
- cite

Not:

- write-back
- status mutation
- automated edits to external tools

That should remain true for a long time unless there is a very strong product reason to expand it.

### 3. Preserve source lineage

Synapse should always show:

- where the information came from
- what snapshot/version it used
- when it was synced

### 4. Curated context beats raw ingestion

The user should be able to bind a source to:

- a project
- a workstream
- a specific artifact
- a task context pack

This is better than one giant undifferentiated context pool.

### 5. Human authorization matters

Especially for tools like Notion and Atlassian, permission and OAuth shape the real connector behavior.

Synapse should respect that instead of pretending all sources are equally machine-readable.

## Recommended V1 And Later

### V1

Do not prioritize external connectors yet.

If any source model exists in early versions, keep it minimal:

- repo files
- local docs folders
- manual URLs
- manual pasted notes or imported markdown/PDFs

This is enough to validate the source model without taking on SaaS integration complexity.

### Later

Add:

- Jira
- Confluence
- Notion

Only after the core project/task/artifact/run workflow is working well.

## How This Fits The UX

Inside the project workspace, a `Sources` surface should let the user:

1. connect a source
2. scope it
3. sync it
4. attach it to workstreams or artifacts
5. pull it into task context
6. inspect citations back to the original

That keeps sources useful without making them the whole product.

## Bottom line

Future knowledge integration should make Synapse better at understanding projects, not turn it into a generic knowledge manager.

The right future architecture is:

- source connections
- scoped sync
- normalized snapshots
- project-bound context packs
- explicit citations

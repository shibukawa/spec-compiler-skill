# Spec Compiler Skill

Use this skill through an AI agent prompt to initialize, create, update, validate, compile, search, analyze, and maintain an AI-friendly Markdown specification corpus.

Users normally do not run the bundled scripts directly. Ask the AI agent to use `$spec-compiler`; the agent will inspect the project, run deterministic helpers when useful, edit Markdown files, validate results, and summarize what changed.

## What This Skill Does

- Initializes a spec project with configuration, document folders, project-local assets, generated-output paths, and a Markdown backlog.
- Creates canonical Markdown specification documents from type-aware templates.
- Updates existing specs while preserving stable document IDs, frontmatter facts, Markdown links, and compact sections.
- Validates metadata, duplicate IDs, document links, declared facts, and generated-output freshness.
- Compiles the corpus into JSONL records, backlinks, indexes, and relation data for AI retrieval.
- Searches and packs the smallest useful context for implementation, review, or question answering.
- Performs impact analysis across linked specs and declared relations.
- Runs an initial wizard to create thin blueprints and a first implementation handoff.
- Manages backlog items for documentation gaps, implementation tasks, decisions, validation findings, audits, and cleanup.

## Basic Usage

Mention `$spec-compiler` in your prompt and describe the outcome you want.

```text
Use $spec-compiler to initialize this repository as a spec project.
Inspect the existing docs first, create the local configuration and backlog,
and tell me what was created.
```

```text
Use $spec-compiler to create a new API spec for "Refresh access token".
Ask only for missing required information, create the canonical Markdown doc,
validate it, and compile generated outputs.
```

```text
Use $spec-compiler to update the auth component spec with the new dependency
on the token refresh API. Preserve existing IDs and links, then validate and
summarize the affected files.
```

```text
Use $spec-compiler to analyze what is affected if the auth API changes.
Return the impacted document IDs, relation paths, and any active backlog items
that should be reviewed.
```

## Common Prompt Patterns

Initialize a project:

```text
Use $spec-compiler to initialize a spec corpus in this repo. Prefer the
default document set unless the existing structure suggests better boundaries.
Create or locate the Markdown backlog.
```

Run the first-project wizard:

```text
Use $spec-compiler to run the initial wizard for this project. Inspect source,
docs, manifests, and tests; classify the entry point; recommend the first
runnable slice; create thin blueprint docs and backlog tasks if appropriate.
```

Create a document:

```text
Use $spec-compiler to create a data model spec for "User session". Include
known fields, mark unknown details as TODO, link related specs when discoverable,
and add backlog items for missing decisions.
```

Update documents from intent:

```text
Use $spec-compiler to update the relevant specs for this change: users can
revoke all active sessions from the account security screen. Find affected
UI, API, component, and data model docs, edit the canonical docs, then validate.
```

Prepare implementation context:

```text
Use $spec-compiler to pack context for implementing token revocation. Include
only the smallest useful spec sections, related facts, active backlog items,
and omitted context that may matter.
```

Audit drift:

```text
Use $spec-compiler to audit API specs against the current implementation.
Keep AI advisory findings separate from deterministic validation errors and
create backlog tasks for findings that are not fixed immediately.
```

Improve the corpus:

```text
Use $spec-compiler to review corpus feedback. Identify oversized sections,
missing links, orphan documents, weak aliases, and repeated common details.
Apply only safe repairs automatically and propose semantic changes for review.
```

## Expected Workflow

1. The agent inspects the repository and existing docs before asking questions.
2. The agent asks only for missing decisions that affect the requested outcome.
3. The agent edits canonical Markdown specs or project-local assets as needed.
4. The agent validates and compiles the corpus when practical.
5. The agent reports changed files, validation results, generated outputs, and remaining backlog items.

## Important Rules

- Canonical truth lives in detailed Markdown documents, not generated indexes.
- Generated indexes and compiled artifacts can guide edits, but the agent should update canonical source documents.
- Project-local assets override skill-provided assets.
- Installed skill assets are read-only defaults; customization belongs in project-local asset folders.
- Meaning-changing edits, inferred facts, and semantic restructures should be accepted by the user or calling agent before being applied.
- Incomplete documentation should be represented as blueprints plus backlog items, not hidden as vague prose.

## Files In This Skill

- `SKILL.md`: instructions loaded by the AI agent when the skill triggers.
- `scripts/speccompiler.py`: deterministic helper used by the agent for initialization, validation, compilation, search, context packing, and backlog operations.
- `assets/templates/`: starter Markdown templates for common spec types.
- `assets/type-definitions/`: baseline document type metadata.
- `references/`: detailed product requirements used by the agent only when deeper context is needed.


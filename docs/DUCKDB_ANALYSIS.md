# DuckDB Analysis for Spec Compiler JSONL

This document lists analysis that is possible today from the current `spec-compiler` generated JSONL artifacts. It describes direct DuckDB queries over generated files; it does not require a persisted `.duckdb` database.

## Inputs

Run compile first so `.speccompiler/generated/` is current. The current compiler emits:

- `.speccompiler/generated/documents.jsonl`
- `.speccompiler/generated/sections.jsonl`
- `.speccompiler/generated/links.jsonl`
- `.speccompiler/generated/relations.jsonl`

Recommended view names:

- `documents`
- `sections`
- `links`
- `relations`

## DuckDB CLI Setup

Use the DuckDB CLI with `read_json_auto`:

```sql
CREATE OR REPLACE VIEW documents AS
SELECT * FROM read_json_auto('.speccompiler/generated/documents.jsonl');

CREATE OR REPLACE VIEW sections AS
SELECT * FROM read_json_auto('.speccompiler/generated/sections.jsonl');

CREATE OR REPLACE VIEW links AS
SELECT * FROM read_json_auto('.speccompiler/generated/links.jsonl');

CREATE OR REPLACE VIEW relations AS
SELECT * FROM read_json_auto('.speccompiler/generated/relations.jsonl');
```

From a shell:

```bash
duckdb -c "SELECT count(*) FROM read_json_auto('.speccompiler/generated/documents.jsonl');"
```

## Document Catalog

List canonical documents:

```sql
SELECT id, type, title, path, document_set
FROM documents
ORDER BY type, title;
```

Count by type:

```sql
SELECT type, count(*) AS documents
FROM documents
GROUP BY type
ORDER BY documents DESC, type;
```

Count by document set:

```sql
SELECT document_set, count(*) AS documents
FROM documents
GROUP BY document_set
ORDER BY documents DESC, document_set;
```

## Section And Retrieval Quality

Find oversized sections by estimated token cost:

```sql
SELECT document_id, document_title, section, estimated_tokens
FROM sections
ORDER BY estimated_tokens DESC
LIMIT 20;
```

Find documents with high total estimated token cost:

```sql
SELECT document_id, document_title, sum(estimated_tokens) AS estimated_tokens
FROM sections
GROUP BY document_id, document_title
ORDER BY estimated_tokens DESC
LIMIT 20;
```

Find TODO-heavy sections:

```sql
SELECT document_id, document_title, section, text
FROM sections
WHERE lower(text) LIKE '%todo%'
ORDER BY document_title, section;
```

Search section text:

```sql
SELECT document_id, document_title, section, estimated_tokens
FROM sections
WHERE lower(text) LIKE '%token refresh%'
ORDER BY estimated_tokens ASC;
```

## Link And Navigation Health

Count inbound and outbound relations:

```sql
WITH outbound AS (
  SELECT source_id AS id, count(*) AS outbound_count
  FROM relations
  GROUP BY source_id
),
inbound AS (
  SELECT target_id AS id, count(*) AS inbound_count
  FROM relations
  WHERE target_id IS NOT NULL AND target_id <> ''
  GROUP BY target_id
)
SELECT
  d.id,
  d.title,
  coalesce(i.inbound_count, 0) AS inbound_count,
  coalesce(o.outbound_count, 0) AS outbound_count
FROM documents d
LEFT JOIN inbound i ON i.id = d.id
LEFT JOIN outbound o ON o.id = d.id
ORDER BY inbound_count + outbound_count DESC, d.title;
```

Find orphan documents with no inbound or outbound relations:

```sql
WITH connected AS (
  SELECT source_id AS id FROM relations
  UNION
  SELECT target_id AS id FROM relations WHERE target_id IS NOT NULL AND target_id <> ''
)
SELECT d.id, d.title, d.type, d.path
FROM documents d
LEFT JOIN connected c ON c.id = d.id
WHERE c.id IS NULL
ORDER BY d.type, d.title;
```

Find unresolved relation targets:

```sql
SELECT source_id, relation, section, target_path
FROM relations
WHERE target_id IS NULL OR target_id = ''
ORDER BY source_id, section, target_path;
```

## Relation Graph Analysis

Count relations by type:

```sql
SELECT relation, count(*) AS relation_count
FROM relations
GROUP BY relation
ORDER BY relation_count DESC, relation;
```

List direct dependencies for one document:

```sql
SELECT r.source_id, r.relation, r.target_id, d.title AS target_title
FROM relations r
LEFT JOIN documents d ON d.id = r.target_id
WHERE r.source_id = 'auth-api'
ORDER BY r.relation, target_title;
```

Find reverse dependencies for one document:

```sql
SELECT r.source_id, d.title AS source_title, r.relation, r.target_id
FROM relations r
LEFT JOIN documents d ON d.id = r.source_id
WHERE r.target_id = 'auth-api'
ORDER BY r.relation, source_title;
```

Traverse impact paths with a recursive CTE:

```sql
WITH RECURSIVE impact(depth, start_id, source_id, relation, target_id, path) AS (
  SELECT
    1,
    'auth-api',
    source_id,
    relation,
    target_id,
    source_id || ' -> ' || target_id
  FROM relations
  WHERE source_id = 'auth-api' OR target_id = 'auth-api'

  UNION ALL

  SELECT
    i.depth + 1,
    i.start_id,
    r.source_id,
    r.relation,
    r.target_id,
    i.path || ' -> ' || CASE
      WHEN r.source_id = i.target_id THEN r.target_id
      ELSE r.source_id
    END
  FROM impact i
  JOIN relations r
    ON r.source_id = i.target_id OR r.target_id = i.source_id
  WHERE i.depth < 3
    AND position(r.source_id IN i.path) = 0
    AND position(r.target_id IN i.path) = 0
)
SELECT *
FROM impact
ORDER BY depth, path;
```

## Product-Oriented Queries

Screens invoking APIs:

```sql
SELECT s.id AS screen_id, s.title AS screen_title, a.id AS api_id, a.title AS api_title
FROM relations r
JOIN documents s ON s.id = r.source_id
JOIN documents a ON a.id = r.target_id
WHERE s.type IN ('ui-screen', 'ui-flow')
  AND a.type = 'api'
  AND r.relation IN ('invokes', 'links_to')
ORDER BY screen_title, api_title;
```

Components reading or writing data models:

```sql
SELECT c.id AS component_id, c.title AS component_title, r.relation, d.id AS data_id, d.title AS data_title
FROM relations r
JOIN documents c ON c.id = r.source_id
JOIN documents d ON d.id = r.target_id
WHERE c.type IN ('server-component', 'batch-component')
  AND d.type = 'data-model'
  AND r.relation IN ('reads', 'writes', 'uses_data', 'links_to')
ORDER BY component_title, r.relation, data_title;
```

Requirements linked to architectural decisions:

```sql
SELECT req.id AS requirement_id, req.title AS requirement_title, dec.id AS decision_id, dec.title AS decision_title
FROM relations r
JOIN documents req ON req.id = r.source_id
JOIN documents dec ON dec.id = r.target_id
WHERE req.type IN ('requirement', 'business-rule')
  AND dec.type = 'architectural-decision'
ORDER BY requirement_title, decision_title;
```

Common-detail reuse:

```sql
SELECT source_id, relation, target_id, target_path
FROM relations
WHERE relation = 'uses_common_detail'
ORDER BY source_id, target_id, target_path;
```

Cross-document-set relations:

```sql
SELECT
  s.document_set AS source_set,
  r.source_id,
  r.relation,
  r.target_id,
  t.document_set AS target_set
FROM relations r
JOIN documents s ON s.id = r.source_id
JOIN documents t ON t.id = r.target_id
WHERE s.document_set <> t.document_set
ORDER BY source_set, target_set, relation;
```

## Current Limitations

- `facts.jsonl` is not generated yet. Query facts through nested `documents.facts` JSON where DuckDB can infer it.
- Backlog items are not emitted as JSONL yet, so backlog analysis still requires reading `BACKLOG.md`.
- Per-document-set local JSONL outputs are not generated yet; the current implementation emits one merged artifact set under `.speccompiler/generated/`.
- A persisted `.duckdb` database is not generated. Use direct JSONL reads or create local DuckDB views as needed.
- Relation quality depends on Markdown links and heading-derived relation inference. Missing links or generic headings reduce graph quality.

# DuckDB Analysis

Read this reference when using DuckDB to analyze `spec-compiler` generated JSONL artifacts, relation graphs, corpus quality, or impact paths.

Run `compile` first so `.speccompiler/generated/` is current. Use `python3 <skill-dir>/scripts/speccompiler.py compile --project .` unless `python3` is unavailable.

## Inputs And Views

Current generated inputs:

- `.speccompiler/generated/documents.jsonl`
- `.speccompiler/generated/sections.jsonl`
- `.speccompiler/generated/links.jsonl`
- `.speccompiler/generated/relations.jsonl`

Recommended DuckDB view setup:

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

Shell smoke test:

```bash
duckdb -c "SELECT count(*) FROM read_json_auto('.speccompiler/generated/documents.jsonl');"
```

## Available Analyses

Document catalog:

```sql
SELECT id, type, title, path, document_set
FROM documents
ORDER BY type, title;
```

Type and document-set counts:

```sql
SELECT type, count(*) AS documents
FROM documents
GROUP BY type
ORDER BY documents DESC, type;

SELECT document_set, count(*) AS documents
FROM documents
GROUP BY document_set
ORDER BY documents DESC, document_set;
```

Oversized sections:

```sql
SELECT document_id, document_title, section, estimated_tokens
FROM sections
ORDER BY estimated_tokens DESC
LIMIT 20;
```

TODO-heavy sections:

```sql
SELECT document_id, document_title, section, text
FROM sections
WHERE lower(text) LIKE '%todo%'
ORDER BY document_title, section;
```

Inbound and outbound relation counts:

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

Orphan documents:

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

Unresolved relations:

```sql
SELECT source_id, relation, section, target_path
FROM relations
WHERE target_id IS NULL OR target_id = ''
ORDER BY source_id, section, target_path;
```

Relation counts by type:

```sql
SELECT relation, count(*) AS relation_count
FROM relations
GROUP BY relation
ORDER BY relation_count DESC, relation;
```

Direct and reverse dependencies:

```sql
SELECT r.source_id, r.relation, r.target_id, d.title AS target_title
FROM relations r
LEFT JOIN documents d ON d.id = r.target_id
WHERE r.source_id = 'auth-api'
ORDER BY r.relation, target_title;

SELECT r.source_id, d.title AS source_title, r.relation, r.target_id
FROM relations r
LEFT JOIN documents d ON d.id = r.source_id
WHERE r.target_id = 'auth-api'
ORDER BY r.relation, source_title;
```

Recursive impact traversal:

```sql
WITH RECURSIVE impact(depth, source_id, relation, target_id, path) AS (
  SELECT 1, source_id, relation, target_id, source_id || ' -> ' || target_id
  FROM relations
  WHERE source_id = 'auth-api' OR target_id = 'auth-api'

  UNION ALL

  SELECT
    i.depth + 1,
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

Product-oriented relationship checks:

```sql
-- screen -> API
SELECT s.id AS screen_id, s.title AS screen_title, a.id AS api_id, a.title AS api_title
FROM relations r
JOIN documents s ON s.id = r.source_id
JOIN documents a ON a.id = r.target_id
WHERE s.type IN ('ui-screen', 'ui-flow')
  AND a.type = 'api'
  AND r.relation IN ('invokes', 'links_to')
ORDER BY screen_title, api_title;

-- component -> data model
SELECT c.id AS component_id, c.title AS component_title, r.relation, d.id AS data_id, d.title AS data_title
FROM relations r
JOIN documents c ON c.id = r.source_id
JOIN documents d ON d.id = r.target_id
WHERE c.type IN ('server-component', 'batch-component')
  AND d.type = 'data-model'
  AND r.relation IN ('reads', 'writes', 'uses_data', 'links_to')
ORDER BY component_title, r.relation, data_title;

-- requirement -> decision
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

- `facts.jsonl` is not generated yet; query facts through nested `documents.facts` JSON where DuckDB can infer it.
- Backlog items are not emitted as JSONL; read `BACKLOG.md` for backlog analysis.
- Per-document-set local JSONL outputs are not generated yet; current outputs are merged under `.speccompiler/generated/`.
- A persisted `.duckdb` database is not generated; use direct JSONL reads or create local DuckDB views.
- Relation quality depends on Markdown links and heading-derived relation inference.

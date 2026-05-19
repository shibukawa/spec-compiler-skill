# Spec Compiler Skill

このスキルは、AI エージェントへのプロンプトを通じて使います。Markdown 仕様書コーパスの初期化、作成、更新、検証、コンパイル、検索、分析、保守を行うためのスキルです。

通常、ユーザーが同梱スクリプトを直接実行する必要はありません。エージェントに `$spec-compiler` を使うよう依頼してください。エージェントがプロジェクトを調査し、必要に応じて補助ツールを実行し、Markdown を編集し、検証し、変更内容を要約します。

## 主なプロンプト例

プロジェクトを初期化する:

```text
Use $spec-compiler to initialize this repository as a spec project.
Inspect existing docs first, create the local configuration and backlog,
and tell me what was created.
```

canonical な仕様書を作成する:

```text
Use $spec-compiler to create a new API spec for "Refresh access token".
Ask only for missing required information, create the canonical Markdown doc
under specs/, validate it, and compile generated outputs.
```

既存仕様書を更新する:

```text
Use $spec-compiler to update the auth component spec with the new dependency
on the token refresh API. Preserve existing IDs and links, then validate and
summarize affected files.
```

影響分析を行う:

```text
Use $spec-compiler to analyze what is affected if the auth API changes.
Return impacted document IDs, relation paths, and any active backlog items
that should be reviewed.
```

実装用コンテキストをまとめる:

```text
Use $spec-compiler to pack context for implementing token revocation.
Include only the smallest useful spec sections, related facts, active backlog
items, and omitted context that may matter.
```

## デフォルトの場所

- `specs/`: canonical な対象仕様書。
- `specs/shared/`: 共有仕様書や common-detail 仕様書。
- `.speccompiler/generated/`: 生成された JSONL、バックリンク、インデックス、関係データ。
- `BACKLOG.md`: プロジェクトローカルのバックログ。
- `spec-assets/`: プロジェクトローカルのテンプレート、タイプ定義、検索レシピ、フィードバックルール。
- `speccompiler.json`: プロジェクトローカル設定。

生成物は編集の参考になりますが、真実のソースとして編集する対象は `specs/`、`specs/shared/`、またはプロジェクトローカル資産です。

## スキル内のファイル

- `SKILL.md`: AI エージェントが読む指示。
- `scripts/speccompiler.py`: エージェントが使う決定的な補助ツール。
- `assets/templates/`: Markdown の初期テンプレート。
- `assets/type-definitions/`: ベースラインのドキュメントタイプ情報。
- `references/`: 必要なときだけ読む詳細なプロダクト要求。
- `LICENSE`: GNU Affero General Public License v3 の本文。


# Spec Compiler Skill

このスキルは、AI エージェントへのプロンプトを通じて使います。Markdown 仕様書コーパスの初期化、作成、更新、検証、コンパイル、検索、分析、保守を行うためのスキルです。

通常、ユーザーが同梱スクリプトを直接実行する必要はありません。AI エージェントに `$spec-compiler` を使うよう依頼してください。エージェントがプロジェクトを調査し、必要に応じて決定的な補助ツールを実行し、Markdown を編集し、検証し、変更内容を要約します。

## このスキルでできること

- 仕様プロジェクトを初期化し、設定、文書フォルダ、プロジェクトローカル資産、生成物の出力先、Markdown バックログを作成します。
- ドキュメントタイプに応じたテンプレートから canonical な Markdown 仕様書を作成します。
- 安定した文書 ID、frontmatter の facts、Markdown リンク、コンパクトなセクションを保ちながら既存仕様書を更新します。
- メタデータ、重複 ID、文書リンク、宣言された facts、生成物の鮮度を検証します。
- コーパスを JSONL レコード、バックリンク、インデックス、関係データへコンパイルし、AI が検索しやすい形にします。
- 実装、レビュー、質問回答に必要な最小限のコンテキストを検索してまとめます。
- リンクされた仕様書と宣言された関係をたどって影響分析を行います。
- 初期ウィザードを実行し、薄い blueprint 仕様書と最初の実装ハンドオフを作成します。
- ドキュメントの不足、実装タスク、意思決定、検証結果、監査、クリーンアップを Markdown バックログで管理します。

## 基本的な使い方

プロンプトで `$spec-compiler` を指定し、実現したい結果を説明します。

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

## よく使うプロンプト例

プロジェクトを初期化する:

```text
Use $spec-compiler to initialize a spec corpus in this repo. Prefer the
default document set unless the existing structure suggests better boundaries.
Create or locate the Markdown backlog.
```

初期ウィザードを実行する:

```text
Use $spec-compiler to run the initial wizard for this project. Inspect source,
docs, manifests, and tests; classify the entry point; recommend the first
runnable slice; create thin blueprint docs and backlog tasks if appropriate.
```

仕様書を作成する:

```text
Use $spec-compiler to create a data model spec for "User session". Include
known fields, mark unknown details as TODO, link related specs when discoverable,
and add backlog items for missing decisions.
```

意図から関連文書を更新する:

```text
Use $spec-compiler to update the relevant specs for this change: users can
revoke all active sessions from the account security screen. Find affected
UI, API, component, and data model docs, edit the canonical docs, then validate.
```

実装用コンテキストを準備する:

```text
Use $spec-compiler to pack context for implementing token revocation. Include
only the smallest useful spec sections, related facts, active backlog items,
and omitted context that may matter.
```

仕様と実装のずれを監査する:

```text
Use $spec-compiler to audit API specs against the current implementation.
Keep AI advisory findings separate from deterministic validation errors and
create backlog tasks for findings that are not fixed immediately.
```

コーパスを改善する:

```text
Use $spec-compiler to review corpus feedback. Identify oversized sections,
missing links, orphan documents, weak aliases, and repeated common details.
Apply only safe repairs automatically and propose semantic changes for review.
```

## 期待される流れ

1. エージェントは質問する前に、リポジトリと既存ドキュメントを調査します。
2. エージェントは、依頼された結果に必要な未確定事項だけを質問します。
3. エージェントは必要に応じて canonical な Markdown 仕様書やプロジェクトローカル資産を編集します。
4. 実行可能な場合、エージェントはコーパスを検証し、コンパイルします。
5. エージェントは変更ファイル、検証結果、生成物、残っているバックログ項目を報告します。

## 重要なルール

- canonical な真実は生成インデックスではなく、詳細な Markdown 文書に置きます。
- 生成インデックスやコンパイル済み成果物は編集の手がかりになりますが、更新対象は canonical なソース文書です。
- プロジェクトローカル資産は、スキル同梱の資産より優先されます。
- インストール済みスキル資産は読み取り専用のデフォルトです。カスタマイズはプロジェクトローカル資産フォルダに置きます。
- 意味を変える編集、推測した facts、意味的な再構成は、ユーザーまたは呼び出し元エージェントの承認後に適用します。
- 未完成のドキュメントは曖昧な文章で隠さず、blueprint とバックログ項目として明示します。

## このスキル内のファイル

- `SKILL.md`: スキルが発火したときに AI エージェントが読む指示です。
- `scripts/speccompiler.py`: 初期化、検証、コンパイル、検索、コンテキスト作成、バックログ操作のためにエージェントが使う決定的な補助ツールです。
- `assets/templates/`: 代表的な仕様書タイプ向けの Markdown テンプレートです。
- `assets/type-definitions/`: ベースラインのドキュメントタイプ情報です。
- `references/`: より深い文脈が必要なときにだけエージェントが読む詳細なプロダクト要求です。


# agent-alignment-schema

人間 × AI エージェント実装で発生する失敗ログの**共有スキーマ配布専用**リポジトリ。

## Included

- `schema/failure-log.schema.json`: JSON Schema
- `templates/failure-log.md`: 記入テンプレート
- `examples/failure-log.sample.json`: サンプルログ
- `CHANGELOG.md`: スキーマ変更履歴

## Versioning

- ログには `schema_version` を必須とします。
- このリポジトリは SemVer で管理します。
  - 互換維持の追加: minor
  - 互換破壊変更: major

## Quick Use

1. `schema/failure-log.schema.json` を取得
2. 失敗ログJSONをバリデーション
3. `schema_version` を固定して運用

## Raw URL

公開後、この形式で直接参照できます。

`https://raw.githubusercontent.com/<owner>/agent-alignment-schema/main/schema/failure-log.schema.json`

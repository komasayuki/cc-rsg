# codex-rsg

`codex-rsg` は、既存のコードベースから保守・監査・納品向けの仕様書を生成するための Codex スキルです。

コードを起点に、根拠付きの仕様書を段階的に作成します。推測は推測として明示し、ソースコード参照と検証結果を残すことで、実務で確認できる成果物にします。

## 目的

`codex-rsg` は次の状況で使います。

- 仕様書がない既存システムを理解したい
- 保守担当者向けの設計・実装仕様を整理したい
- 納品先や監査担当者に提示する説明資料を作りたい
- 現行コードと既存ドキュメントの差分を把握したい
- 属人化した知識を、根拠付きの仕様として残したい

## 基本方針

- **根拠を残す**: 仕様書本文には `[REF: path:start-end]` 形式でソースコード参照を付ける
- **推測を隠さない**: `[CONFIDENCE: ...]`、`[ASSUMED: ...]`、`[ASK SME]` で確度を明示する
- **抜け漏れを検証する**: 抽出したインベントリと仕様書の対応を機械的に確認する
- **段階的に深める**: 偵察、構成設計、章ごとの調査、検証、対話による精緻化の順に進める
- **中断と再開に対応する**: 作業状態を `.codex-rsg/state.json` に保存する

## インストール

プロジェクト単位で使う場合:

```bash
mkdir -p .codex/skills/
cp -r skills/codex-rsg .codex/skills/
```

ユーザー単位で使う場合:

```bash
mkdir -p ~/.codex/skills/
cp -r skills/codex-rsg ~/.codex/skills/
```

## 使い方

対象コードベースのルートで Codex を開き、`codex-rsg` を指定して仕様書生成を依頼します。

基本の流れ:

1. 対象プロジェクトと出力言語を確認する
2. 読者、用途、粒度、重視観点、既存ドキュメントの扱いを決める
3. コードベースを浅く調査し、仕様書テンプレートを選ぶ
4. インベントリと作業分解を作成する
5. 章ごとにソースコードを調査してドラフトを書く
6. カバレッジ、参照形式、未解決事項を検証する
7. 利用者との対話で不確実な点を解消する
8. 最終成果物を `.codex-rsg/final/` に出力する

## 出力先

対象プロジェクトの直下に `.codex-rsg/` が作成されます。

```text
.codex-rsg/
├── state.json
├── goal.json
├── recon-report.md
├── inventory.json
├── wbs.json
├── questions.json
├── source-map.json
├── trace.json
├── drafts/
└── final/
```

主な成果物:

- `final/00-metadata.md`: 生成条件と対象情報
- `final/*.md`: 仕様書の各章
- `final/99-unresolved.md`: 未確定事項
- `final/traceability.md`: 仕様書とソースコードの対応表

## フェーズ

| Phase | 名称 | 主な内容 |
|---|---|---|
| 0 | Setup & Goal | 対象範囲、読者、用途、粒度、出力言語を確定 |
| 1 | Recon & Template | コードベースを調査し、テンプレートと深度を選定 |
| 2 | Plan & WBS | インベントリ、章構成、作業分解を作成 |
| 3 | Investigate | 章ごとにソースコードを読み、ドラフトを作成 |
| 4 | Verify | 参照、網羅性、品質条件、未解決事項を検証 |
| 5 | Refine via Dialogue | 利用者との対話で疑問点を解消 |
| 6 | Deliver | 最終仕様書と対応表を出力 |
| 6.5 | Interactive Deep-Dive | 必要な章だけ追加で深掘り |

## 深度モード

| モード | 用途 | 章の形式 |
|---|---|---|
| `comprehensive` | 監査、規制対応、完全な網羅が必要な場合 | 章ごとの詳細調査、十分な参照、図表を含む |
| `outline` | 大規模コードベースの全体把握 | 一覧表、構成図、深掘り候補を中心に整理 |
| `interactive` | 継続的に参照しながら必要箇所を深掘り | `outline` に加えて追加調査を受け付ける |

200ファイル以下のコードベースでは `comprehensive` を標準とします。200ファイルを超える場合は、目的に合わせて深度を選びます。

## 対応範囲

インベントリ抽出の参照定義は [skills/codex-rsg/references/inventory-units.md](skills/codex-rsg/references/inventory-units.md) にあります。

主な対象:

- PHP
- COBOL と JCL
- Python
- Java と Kotlin
- JavaScript と TypeScript
- C#
- Go
- Ruby on Rails

概要表の定義は [skills/codex-rsg/references/outline-tables.md](skills/codex-rsg/references/outline-tables.md) にあります。

## テンプレート

同梱テンプレート:

- [Webアプリケーション仕様書](skills/codex-rsg/templates/web-app.md)
- [バッチ処理システム仕様書](skills/codex-rsg/templates/batch-system.md)
- [APIサービス仕様書](skills/codex-rsg/templates/api-service.md)
- [ライブラリ・SDK仕様書](skills/codex-rsg/templates/library-sdk.md)

利用者が指定したテンプレートも使えます。

## 質問管理

調査中に発生した疑問は `.codex-rsg/questions.json` に保存します。

標準カテゴリ:

1. `business_rule`
2. `architecture_decision`
3. `data_model_intent`
4. `external_integration`
5. `naming_history`
6. `operational_requirement`
7. `security_compliance`

深刻度:

- `critical`: 解消しないと章を書けない
- `important`: 推測で書けるが確度が低い
- `nice-to-have`: 仕様の精度を上げるための確認事項

回答できない疑問は `abandoned` として扱い、最終仕様書の未確定事項に記録します。

## ディレクトリ構成

```text
codex-rsg/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── codex-rsg/
        ├── SKILL.md
        ├── agents/
        ├── references/
        ├── scripts/
        ├── templates/
        └── variants/
```

## 検証スクリプト

`skills/codex-rsg/scripts/` には、生成物を検証するための補助スクリプトがあります。

- `source-map.py`: ソース単位を抽出して `source-map.json` を作成
- `build-trace.py`: `[REF: ...]` から `trace.json` を作成
- `build-traceability.py`: `traceability.md` を作成
- `coverage-check.py`: 章品質、参照、網羅性、質問状態を検証

## ライセンス

MIT License。詳細は [LICENSE](LICENSE) を参照してください。

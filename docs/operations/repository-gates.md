# リポジトリ運用ゲート

## 目的

このrepoは、実験の設計・実装・結果・公開判断を混ぜない。以下のゲートは品質や公開可否を一つで保証するものではなく、それぞれ異なる失敗を早く検出する。

| 資産 | このrepoでの役割 | 導入状態 |
|---|---|---|
| `github-ops-skills` | private PRの事前確認、readback、レビューとmergeを分離 | 運用手順として使用 |
| `worktree-lifecycle-control` | branchごとの隔離、他の作業中変更の保護 | worktree運用として使用 |
| `engineering-brain` | 原典・設計・結果・未解決事項を分離した知識索引 | `docs/knowledge/`へ反映 |
| FDE | 目的、反証、判断境界を先に固定する考え方 | 原則のみ参照。コードや文言を流用しない |

## 実行順

1. 専用branchとworktreeで変更する。
2. ローカルで設計契約・公開境界・ユニットテストを実行する。
3. PRへpushし、同一HEADのCI・レビュー・差分をreadbackする。公開repoへのpushは事前の人間確認を必須にする。
4. human review後にのみmergeを検討する。

workflowの弱体化、CIのskip、公開・merge・releaseは自動で行わない。

## 必須チェック

`main` の必須チェック `all-green` は `verify.yml` が出し、`deterministic-core` が成功した時だけ成功する。

## deterministic coreのruntime契約

`verify.yml` は `pull_request` と `main` への `push` で実行する。PR作成後の作業branchへのpushではPRの同期イベントで検査し、push起点との重複を避ける。PR未作成の `codex/**` branchへのpushでは製品CIを実行しないため、共有前のローカル検査とPR上の検査を必須の運用経路とする。

自動検査のjobは30分で打ち切る（`timeout-minutes: 30`）。処理が止まっても、既定の6時間まで動き続けない。

`verify.yml` の `deterministic-core` jobは、`src` layoutのpackageをpytestだけでなく設計・公開・IPの各検証スクリプトからも同じ条件でimportできるよう、job全体へ `PYTHONPATH=src` を設定する。検証stepごとにruntime設定を重複させず、新しいPython gateを追加したときも同じpackage境界を継承させる。

このruntime契約はローカル検証でも再現し、`PYTHONPATH=src python -c "import tests.test_design_contract_guard, tests.test_ip_boundary"`、`PYTHONPATH=src python tests/check_design_contract.py`、全pytestを実行する。`tests` は明示packageとして補助moduleを `tests.<module>` から参照し、pytestの収集時path注入やOS固有の区切り文字へ依存しない。CIだけでimport経路を特別扱いせず、Linux runnerとWindows worktreeの環境差を検知可能に保つ。

## PR #3の採否（2026-11-09）

[原案PR #3](https://github.com/nexus-ai-2045/ghost-in-the-sim/pull/3)のheadは `bab3432a79f406f7ba65b87391448a27047fc801`。現main `0bda6c59101d62c52900e509c05c6f2a3e46b87b` と比較して以下のように扱う。

| 原案 | 採否 | 理由 |
|---|---|---|
| 候補側とtrusted側のworkflowを1ファイルに統合 | 見送り | 実行job数は減らず、保護ファイル照合と回帰検査の再編を要する。修復済みの2経路を維持する。 |
| `verify`の`codex/**` pushを除き、PRとmain pushを維持 | 採用 | PR作成後の重複起動を避ける。PR未作成branchのpush検査は行わないという範囲変更を明示する。 |
| 統合に付随するchecker・配布検査・ADRの変更 | 見送り | workflow統合を採用しないため不要。既存の保護境界と2経路の検査を維持する。 |

原案の本文・diff・commitはPR履歴とarchiveタグで保全し、代替PRの検査・統合後に原案PRをsupersededとして閉じる。原案の旧operator入口・古い固定先・取得不能なwheelへ戻す変更は採用しない。検査内容、Python 3.13、必須preflightの定義は変えない。

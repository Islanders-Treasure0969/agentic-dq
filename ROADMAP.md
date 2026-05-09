# Roadmap

> 6 ヶ月で「動く MVP」 + EDAD ベンチマーク公開を目指す。

## M1 (2026-05 〜 2026-06): Foundation

- [ ] 評価ハーネス v0.1（accuracy / cost / latency 計測）
- [ ] Synthetic データセット（50 ケース: 異常パターン × dbt project）
- [ ] CI で評価が自動実行される（GitHub Actions）

**完了条件**: PR ごとに `eval-report.json` が出力される

## M2 (2026-07): Detection Layer

- [ ] dbt artifact (`manifest.json`, `run_results.json`) を入力にする検知エンジン
- [ ] 統計的異常検知 + LLM-driven 異常検知の比較ベンチ
- [ ] 既存ツール (Great Expectations / Elementary) との precision / recall 比較

**完了条件**: 50 ケース中 70%+ の異常を検知

## M3 (2026-08): Diagnose (RCA) Layer

- [ ] OpenLineage を文脈として渡す RCA agent
- [ ] schema diff + recent commits を統合した因果推論
- [ ] human evaluation: RCA 出力の妥当性レビュー

**完了条件**: RCA agent が "正しい根本原因" を 60%+ で当てる

## M4 (2026-09): Fix Layer

- [ ] dbt model に対する PR 自動生成
- [ ] Tests-first: 修正案 → 既存テストへの影響 → 新テスト提案
- [ ] dry-run mode（PR を作らずに patch を出力）

**完了条件**: 自動 PR の 30%+ がレビュー承認される（human eval）

## M5 (2026-10): Public Benchmark

- [ ] 公開ベンチマークセット（dbt-jaffle-shop ベース + 注入された異常）
- [ ] リーダーボード（自分たちの agent + baseline + 他社 tool 比較）
- [ ] ブログ記事: "Evaluation-Driven Agent Development for Data Quality"

**完了条件**: GitHub Star 100+ / 外部コントリビューター 3+

## Stretch goals

- Snowflake / BigQuery ネイティブ統合
- LangGraph / Claude Agent SDK / OpenAI Agents SDK の 3 実装で精度比較
- MCP server として配布

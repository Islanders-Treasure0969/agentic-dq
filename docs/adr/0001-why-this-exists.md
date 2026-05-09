# ADR-0001: Why this project exists

- **Status**: Accepted
- **Date**: 2026-05-10
- **Deciders**: @Islanders-Treasure0969

## Context

データ品質ツールの現状（2026 年時点）:

1. **検知ツールは飽和状態**: Great Expectations, Soda, Elementary, Monte Carlo, ...
2. **しかし RCA と修正は手作業**: Slack に通知が飛んで、オンコールが lineage を辿り、Git で blame して、SQL を直す
3. **LLM エージェントは "RCA まで" 進出し始めた**（Monte Carlo "Insights" 等）が、修正 PR まで踏み込んだ OSS は存在しない
4. **評価が極端に弱い**: agent の精度を継続計測する仕組みがほぼ無い → "デモは動くが本番では使えない" 問題

## Decision

3 層フルスタックの「自己修復 DQ フレームワーク」を作る:

```
Detection -> Diagnosis (RCA) -> Fix (PR generation)
              ^                       |
              +-----  Evaluation  ----+
```

**最重要の設計判断**: **評価ハーネスをコア機能として最初に作る**。
agent コードより評価コードを先に書く。これを Evaluation-Driven Agent Development (EDAD) と呼ぶ。

## Why now

- LLM のコンテキスト長 (1M tokens) が lineage 全体を渡せる規模に到達
- dbt artifacts / OpenLineage が普及し、agent が読める構造化メタデータが揃った
- MCP がエコシステム標準として定着し、Snowflake / dbt 等への接続コストが下がった

## Consequences

### Positive

- データチームのオンコール負荷を構造的に削減できる可能性
- EDAD という方法論を業界に提案できる（差別化ポイント）
- 評価ハーネス自体が独立した OSS 価値を持つ

### Negative / Risks

- 修正 PR の精度が低いと「ノイズ生成器」になる → human-in-the-loop 必須
- LLM コストの問題 → 評価ハーネスでコスト計測も必須
- Monte Carlo 等の商用ベンダーと正面衝突する領域

### Mitigation

- M1 で評価ハーネスを完成させ、各層の精度を**数字で**示せる状態を作る
- すべての agent 出力に confidence score を付与し、低信頼度は human へエスカレーション

## Alternatives considered

- **A: 検知だけの OSS** → 既存ツールが多すぎて差別化できない → 棄却
- **B: dbt プラグインとして実装** → 拡張性が dbt に縛られる → 棄却（将来統合は別途）
- **C: 商用 SaaS として開発** → OSS としてのキャリア構築目的に合わない → 棄却

## References

- [Monte Carlo Insights blog](https://www.montecarlodata.com/blog/)
- [OpenLineage spec](https://openlineage.io/)
- [dbt-labs Evaluator](https://github.com/dbt-labs/dbt-project-evaluator)

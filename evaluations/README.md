# Evaluations

Evaluation-Driven Agent Development (EDAD) の心臓部。
agent の振る舞いを継続的に計測するベンチマークセット。

## Structure

```
evaluations/
├── README.md            # このファイル
├── harness.py           # 評価エントリポイント (M1 で実装)
├── datasets/            # 入力データセット
│   ├── synthetic/       # 合成データ（M1 で 50 ケース作成）
│   └── real-world/      # 公開データセット由来 (M5)
├── scenarios/           # 評価シナリオ定義 (YAML)
│   ├── detection/
│   ├── diagnosis/
│   └── fix/
└── reports/             # 過去の評価結果（git-tracked）
```

## Metrics

各 agent 層に対して以下を計測:

| Layer          | Metrics                                              |
| -------------- | ---------------------------------------------------- |
| Detection      | precision, recall, F1, mean detection latency        |
| Diagnosis      | RCA accuracy (human eval), evidence quality score    |
| Fix            | PR acceptance rate, test pass rate, side-effect rate |
| Cross-cutting  | $ cost / case, latency p50/p95, hallucination rate   |

## Running evals

```bash
# 全シナリオ実行
python -m evaluations.harness run --all

# 特定の layer のみ
python -m evaluations.harness run --layer detection

# CI mode（前回比較レポート出力）
python -m evaluations.harness run --ci --baseline main
```

## CI integration

PR ごとに GitHub Actions で評価が走り、`baseline (main)` との差分が PR コメントに投稿される。
精度が下がる変更は merge 前に検知される。

詳細実装: M1 で完成予定。

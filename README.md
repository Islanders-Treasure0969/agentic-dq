# agentic-dq

> Self-healing data quality through AI agents: detect anomalies, analyze root causes, propose fixes as PRs.

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-alpha-orange.svg)](#status)

## Why this exists

データパイプラインが壊れたとき、私たちは大抵「検知」「Slack 通知」までしか自動化していない。
RCA（根本原因分析）と修正は人間の仕事として残り、これがオンコール疲弊の主犯になっている。

`agentic-dq` は、このループを閉じるための実験的フレームワーク。

```
[Anomaly Detection] -> [Root Cause Analysis] -> [Fix PR Generation] -> [Evaluation]
        ^                                                                  |
        +----------------------  feedback loop  --------------------------+
```

LLM エージェントが lineage / schema / metric history を文脈として、
「どこが壊れたか」だけでなく「なぜ壊れたか」「どう直すか」まで自動で踏み込む。

## What makes this different

| 既存ツール                | カバー範囲       | agentic-dq                 |
| ------------------------- | ---------------- | -------------------------- |
| Great Expectations / Soda | 検知のみ         | 検知 + RCA + 修正 PR       |
| Elementary                | dbt 統合の検知   | + agent ベースの RCA       |
| Monte Carlo               | 商用 ML 検知     | オープンソース・改造可能   |

**核となる設計原則: Evaluation-Driven Agent Development (EDAD)**

エージェントの精度を継続的に計測する評価ハーネスをコア機能として最初から組み込む。
PR ごとに `accuracy` / `false positive rate` / `fix-acceptance rate` を自動計測する。

## Quick start

> **alpha**: API は破壊的に変わる可能性があります。

```bash
pip install agentic-dq  # 未公開（Roadmap M1 で公開予定）
```

詳細: `docs/quickstart.md`（M1 で追加）

## Architecture

3 層構成:

- `detect/`: 異常検知レイヤー（statistical + ML + agent-driven）
- `diagnose/`: RCA レイヤー（lineage-aware agent）
- `fix/`: 修正 PR 生成レイヤー（dbt model patch agent）
- `evaluations/`: EDAD ハーネス（精度・コスト・レイテンシ計測）

詳細設計: [docs/adr/0001-why-this-exists.md](docs/adr/0001-why-this-exists.md)

## Status

**alpha** — まだ何も動かない。設計と評価ハーネスから着手中。
進捗: [ROADMAP.md](ROADMAP.md)

## Contributing

設計議論は GitHub Discussions で歓迎。
Issue / PR はまだ受け付けていません（MVP 公開後）。

## License

[Apache-2.0](LICENSE)

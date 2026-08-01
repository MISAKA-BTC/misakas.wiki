# misakas Wiki

**misakas** は post-quantum（ML-DSA-87, PQ-only）な Kaspa フォークです。本 Wiki は **運用者・テスター向けの How-to / FAQ / 運用メモ**です。気軽に編集してください。

> 設計・仕様の「正典」はリポジトリ内の [`docs/`](https://github.com/MISAKA-BTC/misakas/tree/main/docs)（ADR・spec・runbook）と [README](https://github.com/MISAKA-BTC/misakas/blob/main/README.md) です。Wiki はそこを補う実地メモという位置づけで、矛盾したら README / docs / `--help` を正としてください。

## はじめての方へ

1. **[Quick Start](Quick-Start)** — ノード / マイナー / ウォレット / バリデーターの起動手順
2. **[FAQ / トラブルシューティング](FAQ-Troubleshooting)** — よくあるエラーと対処
3. **[運用メモ](Operations-Notes)** — メモリ調整・初回同期の時短・軽量 pruned node・UTXO統合・推奨設定・ポート一覧
4. **[EVM Pruned Node](EVM-Pruned-Node)** — 自動backfill、legacy 206回収、容量・メモリ実測、systemd設定
5. **[Beacon と Attestation](Beacon-and-Attestation)** — **stake を bond する人は必読**。attest しない bond は PALW レーンをネットワークごと止めます

## 重要リンク

- リポジトリ: https://github.com/MISAKA-BTC/misakas
- リリース（ビルド済みバイナリ）: https://github.com/MISAKA-BTC/misakas/releases
- エクスプローラ: https://misakascan.com
- Validator runbook: [docs/validator-runbook.md](https://github.com/MISAKA-BTC/misakas/blob/main/docs/validator-runbook.md)

## 現在のネットワーク

- 稼働中: **testnet-10**（実験的）。faucet は無し → 自分で `kaspa-pq-miner` で採掘して使います。
- mainnet パラメータは定義済みですが**未launch・本番非推奨**（`--mainnet` を本番期待で動かさないこと）。

## 30秒サマリ（testnet-10）

| 項目 | 値 |
|---|---|
| ノードgRPC | `127.0.0.1:26210`（デフォルトON・loopback／マイナー用） |
| ウォレット/バリデーター用 wRPC Borsh | `127.0.0.1:27210`（`--rpclisten-borsh` で**明示有効化が必要**） |
| wRPC JSON | `127.0.0.1:28210`（`--rpclisten-json` で有効化） |
| P2P | `26211` |
| 最低 bond（testnet-10） | **10 TMSK** = `1,000,000,000` sompi |
| 1 TMSK | `100,000,000` sompi |
| ブロックレート | 10 BPS |

> **必ず最新ビルドを使ってください。** 同期クラッシュ・無限ループ・coinbase 不整合など、過去に報告された不具合の多くは既に修正済みで、古いバイナリのままだと再発します。`git pull && cargo build --release --features evm` で更新できます（EVM を使うなら `--features evm` 必須）。

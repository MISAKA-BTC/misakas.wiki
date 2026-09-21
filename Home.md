# misakas Wiki

この Wiki は **current `main` / Testnet-11 Relaunch 5f** の利用者向けガイドです。2026-09-13 に、CLI の `--help`、Testnet-11 パラメータ、現行 runbook と照合しました。

仕様の正本は [MISAKA-BTC/misakas](https://github.com/MISAKA-BTC/misakas) のコード、[docs](https://github.com/MISAKA-BTC/misakas/tree/main/docs)、各バイナリの `--help` です。

## まず読むページ

1. [Quick Start](Quick-Start) — ビルド、ノード、Bond、Floor producer
2. [Testnet-11 Operator UI](Testnet-11-Operator-UI-JA) — セットアップウィザードと dashboard
3. [FAQ / Troubleshooting](FAQ-Troubleshooting) — よくある停止理由
4. [Operations Notes](Operations-Notes) — ポート、サービス化、更新
5. [PALW Participation](PALW-Participation-JA) — node / Producer / miner / Panel verifier
6. [検証参加ガイド](Testnet-11-Verification-Participation-JA) — PALW verifier / panel のセットアップ、S1/S2/S3 の起動、監視、停止
7. [Adding a Model](Adding-a-Model-JA) — A16 等のモデルクラス
8. [PALW の役割とネットワーク範囲](PALW-Roles-and-Network-Scope-JA) — 公開ロールと DNS の範囲
9. [Privacy: What PALW Sees](Privacy-What-PALW-Sees) — prompt と receipt
10. [EVM Pruned Node](EVM-Pruned-Node) — EVM state retention

## 現行ネットワーク

| 項目 | 値 |
|---|---|
| network | `testnet-11` |
| relaunch | 5f |
| consensus fingerprint | `ae1d61628da50c7becea62f0a8f08c8654d190c60b2e104df0010b121ba4d3d8` |
| P2P | `26311` |
| node gRPC | `26210` |
| wRPC Borsh | `27210` |
| wRPC JSON | `28210` |
| dashboard | `127.0.0.1:8791` |
| PALW cadence | 120 seconds per block |

`--testnet` は現行の `testnet-11` を選びます。明示する場合は `--netsuffix=11` または
`--network testnet-11` を使用します。

## 重要な区別

- PALW producer Bond と Panel verifier の Bond は別の用途です。
- Bond の UTXO が locked でも、registry に正式登録済みとは限りません。
- `REGISTERED` と、選択クラスを継続生産できる十分な collateral は別です。
- BASE-0/Floor はモデルファイル不要です。A16/QWEN36 は対応 artifact が必要です。
- PALW verifier は panel seat で、現状は無報酬です。
- S1 / S2 / S3 は別プロセスではない。同じ `verifier start` が DAA 7,200 / 8,600 / 8,700 で検証の仕方を切り替える。手順は [検証参加ガイド](Testnet-11-Verification-Participation-JA)。

## 公式リンク

- [Source](https://github.com/MISAKA-BTC/misakas)
- [Testnet-11 mining runbook](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet11-join-mining.md)
- [Node operator guide](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet11-node-operator.md)
- [Explorer](https://misakascan.com/)
- [Releases](https://github.com/MISAKA-BTC/misakas/releases)

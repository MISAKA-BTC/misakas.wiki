# misakas Wiki

**misakas** は post-quantum（ML-DSA-87, PQ-only）な Kaspa フォークです。本 Wiki は **運用者・テスター向けの How-to / FAQ / 運用メモ**です。気軽に編集してください。

> 設計・仕様の「正典」はリポジトリ内の [`docs/`](https://github.com/MISAKA-BTC/misakas/tree/main/docs)（ADR・spec・runbook）と [README](https://github.com/MISAKA-BTC/misakas/blob/main/README.md) です。Wiki はそこを補う実地メモという位置づけで、矛盾したら README / docs / `--help` を正としてください。

## はじめての方へ

1. **[Quick Start](Quick-Start)** — ノード / マイナー / ウォレット / バリデーターの起動手順
2. **[FAQ / トラブルシューティング](FAQ-Troubleshooting)** — よくあるエラーと対処
3. **[運用メモ](Operations-Notes)** — メモリ調整・初回同期の時短・軽量 pruned node・UTXO統合・推奨設定・ポート一覧
4. **[EVM Pruned Node](EVM-Pruned-Node)** — 自動backfill、legacy 206回収、容量・メモリ実測、systemd設定
5. **[Beacon と Attestation](Beacon-and-Attestation)** — **stake を bond する人は必読**。attest しない bond は PALW レーンをネットワークごと止めます
6. **[PALW はあなたの入力と出力をどこまで見るか](Privacy-What-PALW-Sees)** — **PALW に推論を通す人は必読**。チェーンには載りませんが、検証モードではレプリカ提供者に渡ります
7. **[PALW 参加手順（日本語）](PALW-Participation-JA)** — LLM 側の参加手順。今できることと、まだできないこと
8. **[モデルを追加する（日本語）](Adding-a-Model-JA)** — **自分のモデルを PALW クラスにしたい人向け**。整数ランタイム化 → クラス化（PR）→ HF 配布 → オンチェーン登録 → share の育て方
9. **[Testnet-11 Operator UI（日本語）](Testnet-11-Operator-UI-JA)** — ADR-0122 のセットアップウィザード、Bond確認、Floor採掘、`127.0.0.1:8791` の画面

## 重要リンク

- リポジトリ: https://github.com/MISAKA-BTC/misakas
- リリース（ビルド済みバイナリ）: https://github.com/MISAKA-BTC/misakas/releases
- エクスプローラ: https://misakascan.com
- Validator runbook: [docs/validator-runbook.md](https://github.com/MISAKA-BTC/misakas/blob/main/docs/validator-runbook.md)

## 現在のPALWテストネット

- **Testnet-11 Relaunch 5f** の採掘・Bond・Operator UI は [専用ページ](Testnet-11-Operator-UI-JA) を参照してください。
- このWikiの旧 `testnet-21` ページは履歴資料です。current `main` の PALW 運用コマンドへ混ぜないでください。

## 旧ネットワーク資料（testnet-21）

- 稼働中: **testnet-21**（`pcpb-palw`）。faucet は無し → 自分で `kaspa-pq-miner` / `misaminer` で採掘して使います。
- **testnet-20 / testnet-200 / testnet-10 は廃止**です。seeder は testnet-21 のみを返します。旧網の datadir は再利用できません（別 genesis）。
- mainnet パラメータは定義済みですが**未launch・本番非推奨**（`--mainnet` を本番期待で動かさないこと）。

### 起動

```bash
./target/release/kaspad --testnet --netsuffix=21 --utxoindex
```

起動ログの `consensus params identity` が下表の値と一致すれば、ビルドは正しいネットワーク用です。**一致しなければ古いビルドです** — `git pull && cargo build --release` してください。

## 30秒サマリ（testnet-21）

| 項目 | 値 |
|---|---|
| ノードgRPC | `127.0.0.1:26210`（デフォルトON・loopback／マイナー用） |
| ウォレット/バリデーター用 wRPC Borsh | `127.0.0.1:27210`（`--rpclisten-borsh` で**明示有効化が必要**） |
| wRPC JSON | `127.0.0.1:28210`（`--rpclisten-json` で有効化） |
| P2P | **`26531`**（testnet-20 の 26521 から変更。suffix ごとに別ポートで、取り違えたノードは即座に握手失敗します） |
| 最低 bond（testnet-21） | **10 MSK** = `1,000,000,000` sompi |
| 1 MSK | `100,000,000` sompi |
| ブロックレート | 10 BPS |
| consensus params identity | `1c48963f…303ff` |
| genesis hash | `bc068fa4…e63dc` |

> RPC ポート（26210 / 27210 / 28210）は **testnet の suffix によらず共通**です。suffix ごとに変わるのは **P2P ポートだけ**で、これは別ネットのノード同士が延々と握手失敗するのを防ぐための意図的な設計です。

> **stake を bond する方へ:** bond しただけで attestation を動かさないと、**ネットワーク全体の PALW（algo-4）レーンが止まります**。必ず [Beacon と Attestation](Beacon-and-Attestation) を読んでください。

> **必ず最新ビルドを使ってください。** 同期クラッシュ・無限ループ・coinbase 不整合など、過去に報告された不具合の多くは既に修正済みで、古いバイナリのままだと再発します。`git pull && cargo build --release --features evm` で更新できます（EVM を使うなら `--features evm` 必須）。

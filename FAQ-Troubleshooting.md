# FAQ / トラブルシューティング

テスターから報告された事象と対処をまとめています。**まず最初に確認**: 古いバイナリは既知バグを踏みます。`git pull && cargo build --release --features evm` で最新化してから試してください。

---

## 手数料 / bond 関連

### `... is not standard: transaction has 30000 fees which is under the required amount of NNNNNN`
ML-DSA-87 署名（約4.6KB）でトランザクションが大きく、必要最低手数料が高い（入力数により ~218,000〜290,000 sompi 以上）。
- **対処**: `--fee` を**省略**して mass ベース自動計算に任せる。固定するなら `250000` 以上。
- 旧 `--fee 20000` / `30000` は必ず弾かれます。

### `run` コマンドに `--fee` が無い / `unexpected argument '--fee'`
旧バージョンの実装漏れ。**最新版で attest 手数料は自動計算（mass ベース、約29万 sompi）**されます。最新化すれば `--fee` 指定不要で通ります。

### `no single MATURE funding UTXO >= ... sompi` / immature UTXO で bond できない
2つの原因が考えられます。
1. **古いバイナリ** … 旧仕様は「単一の成熟 UTXO」を要求。最新版は**最大20 UTXO自動集約**（`build_funded_stake_bond_tx_multi`）なので更新すれば解消。
2. **マイナーを動かしたまま** … 掘りたての未成熟 coinbase を掴む。マイナーを止めて成熟（maturity）を待つ、または**ウォレットから funding へ直接送金**してから bond（送金 UTXO は成熟待ち不要）。
- 根本対策: マイナーの `--pay-address` を validator funding と**別アドレス**にする。

### 最低 bond はいくら？
- **testnet-21: 10 MSK**（`1,000,000,000` sompi）。
- mainnet: 20,000,000 MSK。
- （README quickstart の「20M」は testnet では古い記述。コード上の testnet 値は 10 TMSK）

---

## ウォレット接続

### `WebSocket protocol error: httparse err` / `WebSocket is not connected` / `Connection refused`
ポート間違い、または wRPC 未起動。
- ウォレットは **wRPC Borsh `27210`** に繋ぐ（gRPC `26210` ではない）。
- ノード側を `--rpclisten-borsh=default`（または `=127.0.0.1:27210`）付きで起動しておく。デフォルトでは wRPC は無効。
- マイナーは gRPC（26210）だけで動くので、「採掘できてるのにウォレットだけ繋がらない」状況が起きがち。原因はほぼこのポート/有効化漏れ。

### `No wallet named 'kaspa.wallet.wallet' found`
`open` 時に `.wallet` 拡張子が二重付加される旧不具合。最新版で正規化済み。`wallet open` には拡張子を付けない（`kaspa` など名前だけ）。

### ワンライナーで残高を取りたい / 対話モードが面倒
`misaka` 統合 CLI を使う:
```bash
./misaka wallet utxo list --address <addr> --rpc 127.0.0.1:27210
./misaka node doctor --rpc 127.0.0.1:27210
```
旧 `kaspa-wallet` は対話モード前提です。

---

## ビルド / EVM

### `the EVM lane is active ... built without the evm feature` で panic
EVM feature 無しでビルドしている。
```bash
cargo build --release --features evm
```
で再ビルド。EVM を使うネットワークでは必須。

---

## 同期（IBD）

### `KeyNotFound(AcceptanceData/<hash>)` で起動時 panic（pruned IBD）
pruning point の UTXO-set import 経路で DNS overlay の再計算が acceptance data を読もうとして発生していた**構造的バグ**。
- **最新版で修正済み**（import 時は再計算をスキップ、import 後の最初の通常ブロックで再構築。consensus 的に安全）。最新ソースで再ビルドすれば通常の pruned IBD で起動します。
- （未修正バイナリでの暫定回避は `--archival` でのフル同期でしたが、今は不要）

### `Consensus detected UTXO-invalid blocks ... N disqualified vs. 0 valid chain blocks` が無限ループ
header 100% 後に valid chain block が一切乗らずループする事象。**最新版で修正済み**。
- 対処: 最新 main をビルド → **datadir を削除**（`rm -rf ~/.kaspa-pq-testnet` 等）してゼロから同期。
- なお `... disqualified from the virtual selected chain (possibly due to inheritance)` の WARN 自体は**通常運用メッセージ**（consensus の判定アナウンス）で、少数なら異常ではありません。

### `overlay commitment is invalid / header indicates 000...000 but calculated value is ...`
overlay 非対応の古いノードが混在していると出る version skew。**全ノードを overlay-active な最新版に統一**すれば解消（最新版で対処済み）。

### header 100% 到達後に `searching for missing block bodies` → `IBD: Processed 891 blocks (1%)` と再同期が始まる
- header→body のフェーズ移行で進捗カウンタがリセットされるのは**正常挙動**（データ損失ではない）。
- ただし **何度もループから抜けない**場合は、ほぼ **WSL のメモリ不足（swap 100%）** が原因。対処は [運用メモ](Operations-Notes)：
  - `.wslconfig` で WSL メモリ/ swap を増量
  - `kaspad` に `--ram-scale=0.5`（≤16GB なら `0.3`）

### `coinbase transaction is not built as expected` でブロックが disqualified
coinbase テンプレートの retarget 不整合。**最新版で修正済み**。バイナリ更新で解消。

---

## バリデーター稼働

### `dns_anchor` が進まない / `stake_depth` が 0 のまま
- 過去バージョンのバグは修正済み。まず最新化。
- 仕様として単一バリデーターでは **work-depth + stake-depth の二次元確認**のため、`dnsConfirmed: true` まで ~10 attested エポックかかります。`submitted attestation shard for epoch N` が流れていれば attest 自体は正常。
- 確認: `kaspa-pq-validator status` とエクスプローラの DNS Finality ページ。

### `funding-chain head unmined for N epochs` の WARN
funding アドレスのチェーン先端が未採掘な状態。マイナーが回っていれば自然解消。`large response` 警告を併発する場合は funding の UTXO 肥大が背景（[運用メモ](Operations-Notes) の UTXO 統合を参照）。

---

## EVM lane

### EVM prune後もdatadirが10GB未満にならない

`--evm-prune-legacy-206` が削除するのは、各ブロックで重複保存されていたlegacy `206` EVM state snapshotです。Kaspa consensusのheaders / DAG / pruning window、SST、`--utxoindex`、通常ログは対象外です。

2026-07-23の実測では、consensus DBは約143GBから24GBへ減りましたが、残りの23.318GiBは主にnon-EVM consensus SSTでした。次のログが出ていればlegacy `206`の回収自体は成功しています。

```text
[C-01 S9b-prune] legacy 206 snapshot store reclaimed; space returned to the OS after compaction.
```

再起動後は次を確認できます。

```text
[C-01 S9b-prune] no legacy 206 snapshot rows present; nothing to reclaim.
```

node全体の残量を無理に10GBへ合わせるため、consensus SSTを手作業で削除しないでください。詳細は [EVM Pruned Node](EVM-Pruned-Node) を参照してください。

### deposit-claim が通らない / `deposit lock ... is absent/spent in the claim view`
過去の retry / TOCTOU バグは claimfix で改善済み。最新版を使用。

### EVM tx を burst すると詰まる（`last_skip_class = 5`）
`gas_limit` を宣言だけ大きく（例 50,000）すると 1 chain block の gas 予算（30M）を食い、後半が class-5 で skip されます（最終的には後続ブロックで順次 mine され、永久 stuck ではない）。
- **対処**: `gas_limit` を intrinsic ぴったり（transfer なら **21,000**）に揃えると burst がほぼ詰まらなくなります。

### `eth_sendRawTransaction` / `eth_getTransactionReceipt` が未実装
一部の eth JSON-RPC メソッドは未実装。EVM tx の submit は wRPC（28210）の `submitEvmTransaction` 等を使用。実装状況は更新されるので最新 README / リリースノートを確認。

---

## P2P / ネットワーク

### `0/8 outgoing P2P connections` のまま繋がらない
- ポート/ネットワーク不一致が多い。testnet-21 の P2P は **`26531`**（t20 は 26521、t10 は 26211、devnet は 26611）。`--netsuffix=21` の付け忘れが最頻。
- 古い appdir を削除し、最新（SHA3）ビルドで再起動。
- DNS seeder で繋がらないときは現行ピアを `--addpeer=<ip>:26531` で明示指定（現行 IP は Discord 告知を参照）。

### `kaspad` が OOM / WSL ごと落ちる / メモリ膨張
→ [運用メモ](Operations-Notes) の「メモリ調整」へ。`--ram-scale` と WSL メモリ増量で解決します。
# 現行環境に関する注意

このページの旧 testnet-21 / testnet-10 の数値・ポート・コマンドは履歴資料です。現行 Testnet-11 Relaunch 5f は [Testnet-11 Operator UI](Testnet-11-Operator-UI-JA) と [現行 runbook](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet11-join-mining.md) を使用してください。

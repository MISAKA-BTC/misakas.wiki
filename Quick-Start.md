# Quick Start（testnet-21）

> **履歴資料:** current `main` の PALW Testnet-11 Relaunch 5f へ参加する場合は
> [Testnet-11 Operator UI（ADR-0122）](Testnet-11-Operator-UI-JA) を使用してください。
> このページのtestnet-21ポート・マイナー・Bond手順をtestnet-11へ流用しないでください。

ノード → マイナー → ウォレット → バリデーターの順に起動する手順です。コマンド例の `<...>` は自分の値に置き換えてください。

> 前提: 最新ソースをビルド済み。EVM を使うなら `--features evm` 付きでビルド。
> ```bash
> git pull
> cargo build --release --features evm
> ```

---

## 0. ポート早見表（testnet-21）

| 用途 | ポート | 備考 |
|---|---|---|
| gRPC | `26210` | デフォルトON（loopback）。**マイナー**が接続 |
| wRPC Borsh | `27210` | **ウォレット・バリデーター**が接続。`--rpclisten-borsh` で有効化必須 |
| wRPC JSON | `28210` | ブラウザ/JS クライアント用。`--rpclisten-json` で有効化 |
| P2P | `26531` | ノード間通信。RPC とは別物。**testnet の suffix ごとに変わります**（t20 は 26521、t10 は 26211） |

> mainnet は `26110/27110/28110`、devnet は `26610/27610/28610`。
> **過去によくあった混乱**: 古い手順の `27610` は devnet のポートです。testnet では **27210** を使います。
> RPC ポート（26210/27210/28210）は testnet の suffix によらず共通で、suffix ごとに変わるのは **P2P だけ**です。

---

## 1. ノード（kaspad）

```bash
./target/release/kaspad --testnet --netsuffix=21 --utxoindex \
  --rpclisten-borsh=default \
  --ram-scale=0.5
```

- `--netsuffix=21` … **必須**。付け忘れると別ネット（testnet-10）を起動してしまい、seeder のピアと握手できません。
- `--utxoindex` … ウォレット/バリデーターの UTXO 検索に**必須**。
- `--rpclisten-borsh=default` … ウォレット/バリデーターが繋ぐ wRPC を有効化（`127.0.0.1:27210`）。これが無いと wallet が `Connection refused` / `httparse err` になります。
- `--ram-scale` … メモリ調整。host RAM ≤32GB なら `0.5`、≤16GB なら `0.3` 推奨（[運用メモ](Operations-Notes) 参照）。
- ブラウザ系クライアントも使うなら `--rpclisten-json=default` を追加。

**P2P が `0/8` のまま繋がらない場合**は明示ピア接続:

```bash
  --addpeer=<peer-ip>:26531
```

> ピア IP は Discord で告知される現行ノードを使ってください（過去の IP は wedge / 入替で stale になります）。DNS seeder 経由（`--testnet` のみ）でも繋がりますが、seeder が遅延していると live block が来ないことがあります。

---

## 2. マイナー（kaspa-pq-miner）

```bash
./target/release/kaspa-pq-miner --rpc 127.0.0.1:26210 \
  --network-id testnet-21 \
  --blocks 0 \
  --min-block-interval-ms 1000 \
  --pay-address <misakatest:...>
```

- マイナーは **gRPC（26210）** に繋ぎます（wRPC ではない）。
- `--blocks 0` … 無制限に採掘。
- **`--pay-address` はバリデーターの funding アドレスとは別にする**のを強く推奨。同じにすると coinbase が大量の細切れ UTXO として funding に溜まり、`large response` 警告や bond の支障になります（[運用メモ](Operations-Notes)）。
- `--min-block-interval-ms` … README 例は 250 ですが、**CPU が速いマシンでは 500〜1000 を推奨**（小さいメッシュで低くすると GHOSTDAG reorg / orphan が増えます）。CPU 制限環境では実質 no-op。

**CPU 100% でノードがフリーズ/重い場合**は `taskset` でコア制限:

```bash
nohup taskset -c 0,1 ./target/release/kaspa-pq-miner --rpc 127.0.0.1:26210 \
  --network-id testnet-21 --min-block-interval-ms 1000 \
  --pay-address <misakatest:...> > miner.log 2>&1 &
```

---

## 3. ウォレット

### misaka 統合 CLI（推奨・ワンライナー可）

```bash
# ノード健全性チェック
./misaka node doctor --rpc 127.0.0.1:27210

# 残高 / UTXO 一覧（大量 UTXO でもページングで安全）
./misaka wallet utxo list --address <misakatest:...> --rpc 127.0.0.1:27210

# 送金（--yes を付けるまで dry-run）
./misaka wallet send --key-file <seed> --to <misakatest:...> --amount 1 \
  --rpc 127.0.0.1:27210 --yes

# 鍵ファイルからアドレス導出
./misaka key address --key-file <seed>
```

### 旧 kaspa-wallet CLI（対話モード）

```text
kaspa-wallet
> wallet open            # パスワード入力
> server 127.0.0.1:27210 # ← wRPC Borsh ポート（26210 はNG）
> connect
> list                   # 残高表示
```

> ウォレットは **27210（wRPC Borsh）** に繋ぎます。`26210`（gRPC）を指定すると `WebSocket protocol error: httparse err` で失敗します。

---

## 4. バリデーター（kaspa-pq-validator）

最低 bond は **testnet-21 = 10 MSK**（`1,000,000,000` sompi）。手順:

```bash
# 1) 鍵生成（funding アドレスが表示される）。keygen だけ短い network 名
kaspa-pq-validator keygen --out val.seed --network testnet

# 2) funding アドレスへ送金（ウォレットから直接送るのが確実。
#    マイニング報酬で貯める場合は coinbase の成熟待ちが要る）

# 3) bond（資金ロック）。--fee は省略して mass ベース自動計算が確実
kaspa-pq-validator bond --node-rpc 127.0.0.1:27210 --validator-key val.seed \
  --amount 1000000000 --network testnet-21
#   → 成功すると run 用の <txid>:0 が表示される

# 4) 常駐起動（bond が active な間、毎エポック attest）
kaspa-pq-validator run --node-rpc 127.0.0.1:27210 --validator-key val.seed \
  --stake-bond <txid>:0 --signed-epoch-db val.state \
  --network testnet-21 --attest-poll-secs 1
```

ポイント:

- **`--fee` は省略**して自動計算に任せるのが安全。ML-DSA-87 署名が大きいため、手数料を低く固定（20000 / 30000 等）すると `under the required amount of ...` で必ず弾かれます（[FAQ](FAQ-Troubleshooting) 参照）。
- **bond は最大 20 個の成熟 UTXO を自動集約**します。"single funding UTXO" 必須という古い記述は無効。細切れ報酬しかなくても、よほど極小でない限り事前統合は不要。最も確実なのは **ウォレットから funding に 11 TMSK 程度を1回送金 → すぐ bond**（coinbase 成熟待ち不要）。
- `--signed-epoch-db`（state ファイル）は **equivocation 防止 DB**。
  - **バックアップ必須**
  - **同じ seed を複数ホストで同時起動しない**（二重署名でスラッシュ対象）
  - **ネットワークごとに新規ファイル**を使う（使い回すと epoch 番号衝突でガードに引っかかる）
- `--node-rpc` は **wRPC Borsh（27210）** を指す。
- `run` が `submitted attestation shard for epoch N` を流し始めれば正常稼働。
- 確認: `kaspa-pq-validator status` / エクスプローラの DNS Finality ページ。単一バリデーターでも work-depth + stake-depth の二次元確認のため `dnsConfirmed: true` まで ~10 エポックほどかかります。

> ⚠️ README の validator quickstart に「20,000,000 MSK」とある場合、それは mainnet 想定の値です。**testnet-21 のコード上の最低 bond は 10 MSK** です（`consensus/core/src/config/params.rs` の `COMPUTE_REGISTRY_DNS_PARAMS`）。
>
> ⚠️ **bond したら attestation も必ず動かしてください。** 動かさない stake はネットワーク全体の PALW レーンを止めます → [Beacon と Attestation](Beacon-and-Attestation)

# Testnet-11 Operator UI（ADR-0122）

Testnet-11 Relaunch 5f の mining / bond / claim / reward / verifier 状態を、同じ CLI と
`http://127.0.0.1:8791` の読み取り専用画面から確認する手順です。

> 対象は **current `main` / Testnet-11 Relaunch 5f** です。古い `misaka` に
> `mining`、`bond status`、`dashboard` が無い場合は、先に更新・再ビルドしてください。

## 1. 更新とビルド

```bash
git switch main
git pull --ff-only
cargo build --release -p kaspad -p misaka-cli

./target/release/misaka mining --help
./target/release/misaka dashboard --help
```

以下では `misaka` と `kaspad` が PATH にあるものとして書きます。無い場合は
`./target/release/misaka`、`./target/release/kaspad` に読み替えてください。

## 2. Bondをoutpointだけで確認する

```bash
misaka --network testnet-11 --rpc 127.0.0.1:26313 bond status \
  --bond <txid>:<index>
```

- `registry: REGISTERED`: 正式な PALW Bond。もう `--palw-register-bond` は実行しません。
- `registry: NOT REGISTERED`: UTXO またはnodeローカルのreserved fundingであり、Bondではありません。
- `--class-id` は不要です。CLIがこのネットワークのBASE-0/Floor IDを内部照会に使います。
- 自分のkeyも照合する場合だけ `--key-file <既存seed>` を追加します。

「locked UTXOがある」ことと「Bond registryに登録済み」は別の事実です。必ずこの表示で判断します。

## 3. 既存BondでBASE-0（Floor）を設定する

推奨はセットアップウィザードです。完了済みの手順はチェーンとディスクから再検出するため、途中で
止めても同じコマンドで再開できます。

```bash
misaka --network testnet-11 mining setup \
  --model floor \
  --key-file ~/.misaka/miner.seed \
  --bond <registered-bond-txid>:<index> \
  --peer 169.58.39.220:26311
```

ウィザードは次を行います。

- Bondが存在し、このkeyに登録され、retiring中でないことを確認
- Floorの担保目安と既存Bondの担保を比較
- fee用の成熟・非coinbase・非Bond UTXOを選択（担保outpointは選ばない）
- Floorではartifactを要求しない
- `~/.misaka/mining.toml` を書く

生成される正確な `kaspad` コマンドは、起動前に確認できます。

```bash
misaka --network testnet-11 mining start --print-command
misaka --network testnet-11 mining start
```

手動起動する場合の形は次です。

```bash
kaspad --testnet --netsuffix=11 --appdir=~/.t11 \
  --listen=0.0.0.0:26311 --rpclisten-borsh=default --utxoindex \
  --addpeer=169.58.39.220:26311 \
  --palw-produce --palw-panel \
  --palw-producer-key=~/.misaka/miner.seed \
  --palw-producer-bond=<registered-bond-txid>:<index> \
  --palw-fee-outpoint=<mature-non-bond-txid>:<index>
```

Floorでは、意図的に次を付けません。

- `--palw-producer-class`（省略時がBASE-0/Floor）
- `--palw-class-artifact`（Floorは決定論的に導出されるため不要）
- `--palw-register-bond`（既存Bondを使う通常起動では不要）

## 4. 「登録済み」と「継続採掘できる担保」は別

Relaunch 5f のFloorを全claim期間にわたり継続する担保目安は
**1,110,106,160 sompi（11.10106160 MSK）**です。

たとえば 8,333,751 sompi のBondは正式登録済みでも、この目安より
1,101,772,409 sompi不足しています。残りexposureがある間は開始できる場合がありますが、古いclaimが
Finalになる前に上限へ達すると `HOLD` します。

- 同じBondへcollateralを後から追加する仕組みはありません。
- 同じproducer keyは2本目のBondを登録できません（`DuplicateBondKey`）。
- 現在のBondを短時間使うだけなら、keyもBondも変更不要です。
- 継続運用に直すなら、**新しいkey + 新しい適正額Bond**が必要です。

ウィザードは不足を成功表示で隠さず、現在額・必要額・不足額とこの制約を表示します。

## 5. 状態確認

```bash
misaka --network testnet-11 mining status
misaka --network testnet-11 mining status --watch 5
misaka --network testnet-11 doctor
misaka --network testnet-11 work list
misaka --network testnet-11 rewards
```

`HOLD` はクラッシュではありません。`mining status` のReason / Current / Required / Fixを読みます。
担保なら exposure、クラス予算なら epoch / produced / budget が同じ画面に出ます。

停止時は未解決claimを守る必要があります。

```bash
misaka --network testnet-11 mining stop --drain
```

`--force` は未解決claimを残しても直ちに止めるため、通常運用では使いません。

## 6. ブラウザ画面（127.0.0.1:8791）

ノードと同じホストで次を起動します。

```bash
misaka --network testnet-11 dashboard \
  --config ~/.misaka/mining.toml \
  --listen 127.0.0.1:8791
```

そのホストのブラウザで [http://127.0.0.1:8791](http://127.0.0.1:8791) を開きます。画面は読み取り専用で、
miner状態、Bond、work/claim、reward、ログ、doctorを同じ情報源から表示します。`Ctrl-C` で画面だけを
停止し、`kaspad` は停止しません。

### リモートサーバーを見る

dashboardはリモートでも `127.0.0.1` のままにし、手元PCへSSH転送します。

```bash
ssh -L 8791:127.0.0.1:8791 user@server
```

SSHを開いたまま、手元PCで [http://127.0.0.1:8791](http://127.0.0.1:8791) を開きます。
通常は `--public` を使わないでください。インターネットへ直接公開する必要がある場合だけ
`--public` を使い、起動時に表示されるtokenを全リクエストへ付けます。

## 7. Verifier / Validator / Model

ADR-0122では役割ごとに同じ形の入口があります。

```bash
misaka verifier setup
misaka verifier status
misaka validator setup
misaka validator status
misaka model list
misaka model status <model>
misaka position list
```

PALW verifier（panel seat）とDNS-finality validatorは別の役割・Bondです。片方のBondをもう片方だと
推測せず、それぞれの `setup` / `status` で確認してください。

## 正本

- [Testnet-11 mining runbook](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet11-join-mining.md)
- [ADR-0122](https://github.com/MISAKA-BTC/misakas/blob/main/docs/adr/0122-mining-is-a-purpose-an-operator-runs-one-command-and-reads-one-work-id.md)
- [ADR-0123](https://github.com/MISAKA-BTC/misakas/blob/main/docs/adr/0123-the-epoch-progressively-releases-unused-class-budget.md)

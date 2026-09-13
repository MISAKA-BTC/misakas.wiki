# Quick Start — Testnet-11 Relaunch 5f

## 1. Build

```bash
git clone https://github.com/MISAKA-BTC/misakas.git
cd misakas
git switch main
git pull --ff-only
cargo build --release -p kaspad -p misaka-cli
```

以下では `target/release` を PATH に加えた前提です。加えない場合は `./target/release/kaspad` と `./target/release/misaka` を使います。

## 2. Node

```bash
kaspad --testnet --netsuffix=11 --utxoindex \
  --rpclisten-borsh=default \
  --addpeer=169.58.39.220:26311
```

起動ログの fingerprint が次と一致することを確認します。

```text
ae1d61628da50c7becea62f0a8f08c8654d190c60b2e104df0010b121ba4d3d8
```

## 3. Existing Bond

```bash
misaka --network testnet-11 bond status --bond <txid>:<index>
```

`--bond` / `--outpoint` / `--carrier` は同じ意味です。この照会は key 不要で、`--class-id` を省略すると BASE-0/Floor を使います。

- `registry: REGISTERED`: 正式登録済み。再登録しません。
- `registry: NOT REGISTERED`: UTXO または予約出力であり、Bond registry にはありません。
- `UNDERSIZED`: 登録済みでも、選択クラスの継続生産には collateral が不足しています。

## 4. Floor producer

対話式セットアップ:

```bash
misaka --network testnet-11 mining setup
```

既存 key と Bond を指定する場合:

```bash
misaka --network testnet-11 mining setup \
  --model floor \
  --key-file ~/.misaka/miner.seed \
  --bond <registered-bond-txid>:<index> \
  --peer 169.58.39.220:26311
```

生成コマンドを確認してから起動します。

```bash
misaka --network testnet-11 mining start --print-command
misaka --network testnet-11 mining start
```

## 5. Observe and stop

```bash
misaka --network testnet-11 mining status --watch 5
misaka --network testnet-11 doctor
misaka --network testnet-11 work list
misaka --network testnet-11 rewards
misaka --network testnet-11 mining stop --drain
```

ブラウザ画面:

```bash
misaka --network testnet-11 dashboard --listen 127.0.0.1:8791
```

[http://127.0.0.1:8791](http://127.0.0.1:8791) を開きます。

## やってはいけないこと

- `kaspa-pq-miner` / `misaminer` を Testnet-11 の PALW producer として使わない。
- 既存登録済み key で `--palw-register-bond` を再実行しない。
- Bond collateral と fee outpoint に同じ outpoint を使わない。
- Floor に A16 artifact や `--palw-producer-class` を付けない。
- testnet-21 のポートや datadir を流用しない。

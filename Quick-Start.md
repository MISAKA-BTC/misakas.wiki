# Quick Start（現行 Testnet-11 Relaunch 5f）

現行 `main` の運用手順は [Testnet-11 Operator UI（ADR-0122）](Testnet-11-Operator-UI-JA) に統一しています。過去の testnet-21 / testnet-10 / testnet-200 のコマンドは使用しないでください。

```bash
git clone https://github.com/MISAKA-BTC/misakas.git
cd misakas
git switch main
cargo build --release -p kaspad -p misaka-cli
```

既存 Bond の登録状態を確認します。`--class-id` は不要です。

```bash
misaka --network testnet-11 bond status --bond <txid>:<index>
```

Floor producer はセットアップウィザードを使います。

```bash
misaka --network testnet-11 mining setup \
  --model floor --key-file ~/.misaka/miner.seed \
  --bond <registered-bond-txid>:<index> --peer <peer-ip>:26311
misaka --network testnet-11 mining start --print-command
misaka --network testnet-11 mining start
```

確認:

```bash
misaka --network testnet-11 mining status --watch 5
misaka --network testnet-11 doctor
misaka --network testnet-11 work list
misaka --network testnet-11 rewards
```

Bond は「登録済み」と「長時間の生産に十分な担保」が別です。`UNDERSIZED` と表示された Bond に `--palw-register-bond` を再実行してはいけません。同じ producer key の二重登録は拒否されます。持続運用には新しい key と必要額の新しい Bond が必要です。

ブラウザ画面:

```bash
misaka --network testnet-11 dashboard --listen 127.0.0.1:8791
```

詳細、手動 `kaspad` 起動、A16、停止、SSH ポート転送は [Testnet-11 Operator UI](Testnet-11-Operator-UI-JA) と [Testnet-11 runbook](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet11-join-mining.md) を参照してください。

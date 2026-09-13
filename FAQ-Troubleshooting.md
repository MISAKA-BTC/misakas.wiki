# FAQ / Troubleshooting — Testnet-11

## Bond carrier は正式登録済みか

```bash
misaka --network testnet-11 bond status --bond <txid>:<index>
```

`registry: REGISTERED` なら正式な PALW Bond です。locked UTXO が見えるだけでは登録済みとは判定できません。

## REGISTERED なのに UNDERSIZED

登録状態と生産容量は別です。Bond は class の claim exposure を担保し、必要額は class の PWU と claim lifetime から導出されます。登録後の top-up はありません。

- exposure に空きがあれば一時的に開始できる場合があります。
- ceiling に達すると `HOLD` します。
- 継続運用には、新しい producer key と必要額の新しい Bond を作ります。
- 同じ key の再登録は `DuplicateBondKey` で拒否されます。

## Floor で artifact を要求された

Floor は artifact 不要です。`misaka mining setup --model floor` を使い、手動起動では `--palw-producer-class` と `--palw-class-artifact` を外します。

## Connection refused / WebSocket error

用途ごとにポートが違います。

| 接続 | 既定 |
|---|---|
| P2P | `26311` |
| gRPC | `26210` |
| wRPC Borsh | `27210` |
| wRPC JSON | `28210` |
| EVM JSON-RPC | `8545` |

`misaka`、wallet、validator は wRPC Borsh を使います。node を `--rpclisten-borsh=default` 付きで起動してください。カスタム bind を使った場合は `--rpc host:port` を明示します。

## peers が増えない

まず network と fingerprint を確認します。

```bash
misaka --network testnet-11 doctor
```

`--testnet` だけでは testnet-10 です。Testnet-11 は `--netsuffix=11` が必要です。DNS discovery が不安定なら `--addpeer=169.58.39.220:26311` を追加します。

## hash miner が block を作らない

Testnet-11 の producer は `kaspad --palw-produce` です。`kaspa-pq-miner` と `misaminer` は PALW attempt を生成できません。ADR-0122 の `misaka mining setup/start` を使います。

## fee outpoint のエラー

Bond collateral と fee outpoint は別 UTXO です。fee outpoint は成熟済み、非 coinbase、未使用である必要があります。wizard を再実行すると候補を再検査します。

## mining stop が拒否される

未完了 claim の防御責務があります。

```bash
misaka --network testnet-11 mining stop --drain
```

`--force` は claim を失う可能性がある緊急停止です。

## dashboard が開かない

```bash
misaka --network testnet-11 dashboard --listen 127.0.0.1:8791
```

リモートホストなら SSH tunnel を使います。`8790` は gateway、`8791` は dashboard です。

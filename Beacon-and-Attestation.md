# Beacon と Attestation — Testnet-11

このページは **DNS-finality validator** の手順です。PALW producer Bond とは別です。

## 二つの Bond

| | PALW producer Bond | DNS-finality stake Bond |
|---|---|---|
| 目的 | block claim と panel/court exposure | finality attestation |
| 主な入口 | `misaka mining setup` | `misaka validator setup` |
| 状態確認 | `misaka bond status` | `misaka validator status/bonds` |
| Testnet-11 の金額 | class ごとに導出 | minimum 10 MSK |

片方の outpoint をもう片方として使うことはできません。

## Setup

```bash
misaka --network testnet-11 validator setup
```

wizard は key、node、funding、stake Bond、validator 設定を確認します。sidecar を直接使う場合の詳細は current main の [validator runbook](https://github.com/MISAKA-BTC/misakas/blob/main/docs/validator-runbook.md) を参照してください。

## Status

```bash
misaka --network testnet-11 validator status
misaka --network testnet-11 validator bonds --all
```

確認する項目:

- stake Bond が active か
- node が同期済みか
- sidecar が current epoch を attest しているか
- `signed-epoch-db` が書き込み可能か
- DNS-confirmed anchor が更新しているか

validator が止まると DNS confirmation と、それに依存する settlement/EVM bridge の進行に影響します。旧 testnet-21 文書の「PALW lane 全体が直ちに停止する」という説明は現行設計には使用しません。

## signed-epoch-db

`signed-epoch-db` は二重署名防止状態です。

- seed と一緒にバックアップする。
- network ごとに別ファイルを使う。
- 同じ seed を複数ホストで同時に稼働させない。
- 失った状態を空ファイルで置き換えて即再起動しない。

## Poll interval

現行 sidecar の既定 poll は 3 秒です。Testnet-11 の PALW block cadence は 120 秒、DNS attestation epoch はコード上 2 blue-score です。旧 testnet-21 の 30 秒 heartbeat 調整手順は使いません。

## Stop and unbond

validator process を止めることと unbond は別操作です。unbonding 中も規則上の待機・証拠期間があります。実行前に current `kaspa-pq-validator --help` と validator runbook を確認してください。

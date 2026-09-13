# Beacon と Attestation — bond を立てたら必ず attest してください

PALW（algo-4、AI 計算レーン）は **beacon** が健全なときにだけ開きます。そして beacon の健全性は、**stake を bond した人が実際に attestation を出しているか**に直接かかっています。

この記事の要点はひとつです:

> **bond と attestation はセットです。** bond だけ立てて attestation を動かさない stake は、自分が損をするだけでなく、**ネットワーク全体の PALW レーンを止めます。**

2026-08-02 に testnet-21 で実際にこれを踏んで 44 epoch ぶんレーンを止めたので、症状・原因・復旧手順をそのまま残します。

---

## なぜ止まるのか

DNS finality は epoch ごとに「その epoch の stake のうち、どれだけが実際に attest したか」を見ています。

| 記号 | 中身 |
|---|---|
| `expected_stake` | その epoch のアンカー時点で **Active な全 stake bond の合計** |
| `included` | そのうち **実際に attestation が取り込まれた** bond の合計 |

この比が **6000 bps（60%）** を下回ると `DnsHealth` が `Active` を外れます。すると:

```
DnsHealth が Active を外れる
  → beacon epoch が Healthy にならない
  → シードが前進しない（前の値を持ち回る）
  → grace（既定 1 epoch）を超えると Halted
  → PALW の activation ゲートが閉じ、algo-4 ブロックは無効
```

**分母は「bond した全 stake」で、分子は「attest した stake」だけ**です。つまり attest しない bond は分母だけを押し上げます。自分の bond が大きいほど、その影響も大きくなります。

### 実際に起きたこと

150 MSK を bond したのに attestation を動かさなかった結果:

```
included / expected = 36 MSK / 256 MSK = 14%   ← 60% を大きく下回る
activation.derived_mode: halted
activation.derived_degraded_epochs: 44
newest_sample と previous_sample のシードが同一（＝前進していない）
activation.open: false
```

attestation を動かした直後に `mode=healthy` / `degraded=0` へ復帰し、数 epoch 後に `activation.open: true` に戻りました。

---

## 自分の状態を確認する

### 1. bond が Active か

```bash
kaspa-pq-validator status --node-rpc 127.0.0.1:47631 --stake-bond <txid>:0
```

`bond_status: active` を確認します。

### 2. attestation が出ているか

kaspad 内蔵 validator を使っている場合:

```bash
journalctl -u kaspad-t21 --since "-5 min" | grep "attestation shard"
```

サイドカーの場合:

```bash
journalctl -u <サイドカーのunit名> --since "-5 min" | grep "attestation shard"
```

epoch ごとに `submitted attestation shard ... for epoch N` が出ていれば正常です。**何も出ていなければ、あなたの stake は分母を押し上げているだけ**です。

### 3. ネットワーク全体の beacon 状態

```bash
kaspa-pq-validator palw-status --node-wrpc-borsh 127.0.0.1:47631 --network testnet-21
```

見るべき行:

| 行 | 正常 | 異常時の意味 |
|---|---|---|
| `activation.derived_mode` | `healthy` | `degraded` / `halted` = レーンが閉じかけ／閉じた |
| `activation.derived_degraded_epochs` | `0` | 増え続けている＝回復していない |
| `activation.open` | `true` | `false` = algo-4 は採掘できない |
| `newest_sample` / `previous_sample` | **シードが異なる** | 同一＝シードが前進していない |

`newest_sample` と `previous_sample` のシードが同じ値なら、それが「beacon が止まっている」直接の証拠です。

---

## attestation を動かす

### 方法A: kaspad 内蔵（beacon も担当できる)

```bash
kaspad --testnet --netsuffix=21 --utxoindex \
  --enable-validator \
  --validator-mode=active \
  --validator-key=/path/to/validator.seed \
  --stake-bond=<txid>:0 \
  --enable-beacon
```

`--enable-beacon` を付けると beacon の commit/reveal も担当します。**1つの kaspad が扱える validator 鍵は1つ**です。

### 方法B: サイドカー（attestation のみ）

2つ目以降の bond を attest させたいときはこちらです。beacon の commit/reveal は行わず、**attestation だけ**を出します（品質比が数えているのはこれなので、これで十分です）。

```bash
kaspa-pq-validator run \
  --node-wrpc-borsh 127.0.0.1:47631 \
  --network testnet-21 \
  --validator-key /path/to/validator.seed \
  --stake-bond <txid>:0 \
  --signed-epoch-db /path/to/validator.state
```

systemd unit の例:

```ini
[Unit]
Description=MISAKA testnet-21 validator sidecar (attestation)
After=kaspad-t21.service
Wants=kaspad-t21.service

[Service]
Type=simple
User=ubuntu
ExecStart=/path/to/kaspa-pq-validator run \
  --node-wrpc-borsh 127.0.0.1:47631 \
  --network testnet-21 \
  --validator-key /path/to/validator.seed \
  --stake-bond <txid>:0 \
  --signed-epoch-db /path/to/validator.state
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### `--signed-epoch-db` は必ずバックアップしてください

これは **二重署名（equivocation）防止の記録**です。同じ鍵を2台のホストで同時に走らせない、というルールとセットで守ってください。失うと、再起動後に同じ epoch へ二重に署名する危険があります。

---

## epoch が短いネットでは heartbeat を縮める

validator の既定 heartbeat は **30秒**です。testnet-21 のように **1 epoch が約28秒**だと、既定のままでは構造的に epoch を取りこぼします。

```ini
[Service]
Environment=KASPA_VALIDATOR_HEARTBEAT_SECS=3
```

短くすると epoch ごとに確実に追随します（実測で連番の epoch を処理するようになりました）。これはノード内部の挙動だけを変える設定で、consensus には影響しません。

---

## よくある勘違い

**「beacon の quorum は全 bond の 2/3 だから、attest しない人がいると quorum を割る」** — これは誤りです。beacon の quorum は `revealed_stake / committed_stake ≥ 2/3`、つまり **commit した stake のうちどれだけが reveal したか**です。参加しない bond はそもそも commit しないので分母に入りません。

止まる経路は **attestation の品質比**（`included / expected`）のほうです。混同すると復旧手順を間違えるので注意してください。

**「bond すれば報酬が入るから、動かさなくても損はない」** — attestation を出していない bond は §E の参加報酬を得られません。加えて、上記のとおり他の参加者の algo-4 採掘まで巻き込んで止めます。

---

## 関連

- [Quick Start](Quick-Start) — ノード / validator の起動
- [運用メモ](Operations-Notes) — メモリ調整・UTXO統合
- [validator runbook](https://github.com/MISAKA-BTC/misakas/blob/main/docs/validator-runbook.md) — keygen → bond → run の正典
# 現行環境に関する注意

このページは旧ネットワークの attestation 記録です。現在の Testnet-11 の PALW producer 操作は [Testnet-11 Operator UI](Testnet-11-Operator-UI-JA) とリポジトリの docs を正本としてください。

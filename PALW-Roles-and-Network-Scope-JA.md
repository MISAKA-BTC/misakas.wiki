# PALW の役割とネットワーク範囲

## 現行ネットワーク

この Wiki で案内する現行の公開テストネットは **`testnet-11`** です。

## PALW の参加者ロールは2つ

| 役割 | 責務 | 採掘 | 検証 |
|---|---|---:|---:|
| **Producer / miner** | PALW の仕事を実行し、受理可能な block / claim を生成して送る | する | 自分の生成物を確認する |
| **Panel verifier** | 割り当てられた PALW の仕事を再実行し、結果を検証して verdict を返す | しない | する |

Producer / miner と Panel verifier は別の役割です。Panel verifier は採掘を行わず、
Producer / miner が提出した仕事の検証を担当します。

## DNS の位置づけ

DNS seeder は peer discovery のためのネットワーク基盤です。PALW の仕事を生成せず、
採掘せず、Panel verifier として verdict を返しません。DNS の運用と PALW の参加手順は
混同しないでください。

## 参加コマンド

Producer / miner:

```bash
misaka --network testnet-11 mining setup
misaka --network testnet-11 mining start
```

Panel verifier:

```bash
misaka --network testnet-11 verifier setup
misaka --network testnet-11 verifier start
misaka --network testnet-11 verifier status
```

ノードだけを運用する場合は、PALW の Bond やモデル artifact は不要です。DNS は peer
発見に利用されます。

## 関連ページ

- [PALW Participation](PALW-Participation-JA)
- [Testnet-11 検証参加ガイド](Testnet-11-Verification-Participation-JA)
- [Operations Notes](Operations-Notes)

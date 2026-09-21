# PALW 参加手順（Testnet-11）

PALW への参加者ロールは2つです。

| 役割 | モデル | Bond | 主なコマンド |
|---|---|---|---|
| Producer / miner | Floor は不要、他 class は必要 | PALW Bond | `misaka mining setup` |
| Panel verifier | 対象 class は必要 | capability を持つ PALW Bond | `misaka verifier setup` |

## Producer

```bash
misaka --network testnet-11 mining setup
misaka --network testnet-11 mining start --print-command
misaka --network testnet-11 mining start
```

Testnet-11 の block producer は `kaspad --palw-produce` です。外部 hash miner は PALW attempt envelope を生成できません。

S1（DAA 7,200）以降、producer は capture から決定論的 checkpoint `SC01` を公開します。checkpoint 用の別コマンドはありません。panel の partial 席はこの opening から自分の区間だけ resume するため、**producer も検証席と同じ世代のバイナリ** で起動し、receipt 期限まで capture を保持してください。

## Floor

BASE-0/Floor は組み込みの決定論的整数クラスです。GPU と artifact download は不要です。class flag を省略した手動起動が Floor になります。

## Model class

A16 や QWEN36 は chain が登録した class と完全一致する artifact が必要です。`misaka model list` と `misaka model status` で現在の class ID、status、share、budget、artifact を確認します。Wiki に書かれた古い class ID をコピーしないでください。

## Bond and exposure

PALW Bond は単なる最低額ではなく、open claim の exposure ceiling を持ちます。CLI が class と現在の規則から必要 collateral を導出します。

```bash
misaka --network testnet-11 bond status --bond <txid>:<index>
```

登録後の top-up はなく、同じ key は二つ目を登録できません。別 class を継続生産するために不足する場合は、新しい key と新しい Bond を使います。

## Panel verifier

```bash
misaka --network testnet-11 verifier setup
misaka --network testnet-11 verifier start
misaka --network testnet-11 verifier status
```

Panel verifier は panel に選ばれた claim を再実行・判定します。対象 class の artifact と capability が必要です。現状は無報酬です。

S1 / S2 / S3 は別プロセスではありません。上の3コマンドのまま起動し、チェーンの DAA が検証の仕方を切り替えます。`--s1` のようなフラグはありません。

| 段階 | DAA | 起動 |
|---|---:|---|
| S1 区間 replay | 7,200 | 同じ `verifier start`。5席のうち1席が全区間、4席は重複しない1区間 |
| S3 層サンプル | 8,600 | 同じ `verifier start` |
| S2 optimistic | 8,700 | 同じ `verifier start` |

起動・監視・停止の手順、ログの見方、よくある失敗は [検証参加ガイド](Testnet-11-Verification-Participation-JA) です。起動ログまたは `misaka doctor` の fence schedule に **7200, 8600, 8700** が含まれるビルドを使ってください。

## Free-prompt lane

free-prompt はユーザーが必要とした inference の receipt を work にする別レーンです。gateway、worker、rail と producer/panel を組み合わせます。通常の Floor producer 初期設定には不要です。

## Epoch budget release

ADR-0123 の未使用 class budget 解放ロジックは実装されていますが、`palw_epoch_budget_release` は shipped preset では `None` です。Testnet-11 で有効になったと説明してはいけません。activation は別の明示的なネットワーク判断です。

## 正本

- [検証参加ガイド](Testnet-11-Verification-Participation-JA)
- [Mining runbook](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet11-join-mining.md)
- [Public class runbook](https://github.com/MISAKA-BTC/misakas/blob/main/docs/palw-public-testnet-classes-runbook.md)
- [ADR index](https://github.com/MISAKA-BTC/misakas/tree/main/docs/adr)

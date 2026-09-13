# モデルを追加する（current main）

「既存 class を使う」と「新しい class を protocol に追加する」は別作業です。

## Existing class

```bash
misaka --network testnet-11 model list
misaka --network testnet-11 model status --help
misaka --network testnet-11 mining setup
```

現在の chain が返す class ID、status、share、budget、artifact root を正とします。過去 relaunch の ID や fingerprint をコピーしません。

- Floor: artifact 不要
- A16: 対応する `.palwart` と tokenizer binding が必要
- QWEN36: 対応する `.palwq36` と大容量 runtime が必要

## Catalog model

current build の catalog にある model は `misaka model add` が入口です。

```bash
misaka --network testnet-11 model add
misaka --network testnet-11 model add <catalog-model> --artifact /absolute/path/to/artifact
misaka --network testnet-11 model add --help
```

引数なしでは catalog を表示します。モデル名を指定した二つ目のコマンドが、登録、family drill、lane certification、market seed を chain の現在状態から再開可能な手順として実行します。

## New model family

catalog にない model は、ファイルを置くだけでは class になりません。次が必要です。

1. 決定論的な整数 artifact 形式
2. canonical graph/profile と class ID 導出
3. reachable kernel 全体の adjudication coverage
4. artifact root、tokenizer、runtime の binding
5. conformance test と独立実装との差分試験
6. code review / PR
7. chain 上の class registration と lane certification

手動の古い `--palw-register-class` 例より、current `misaka model add --help` と [model onboarding SDK](https://github.com/MISAKA-BTC/misakas/blob/main/docs/palw-model-onboarding-sdk.md) を優先します。

## Production and verification

```bash
misaka --network testnet-11 mining setup --model <catalog-name>
misaka --network testnet-11 verifier setup
```

producer と verifier は同じ artifact bytes を検証できる必要があります。artifact root または tokenizer binding が違う場合は開始しません。

## Collateral

必要 collateral は class の PWU と claim lifetime から current CLI が導出します。Wiki に固定額を書き写さず、setup と bond status の表示を使います。登録済み Bond は top-up できず、同じ key で再登録できません。

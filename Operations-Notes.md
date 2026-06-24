# 運用メモ

長時間・本番寄りで動かすときの実地ノウハウ。テスター各位の検証データを集約しています。

---

## 推奨スペック

- 目安: Contabo 基準で **VPS 20 → 30 相当**へ引き上げ（RAM が効く）。
- RAM 12GB 前後だと `--ram-scale` 必須。32GB あると余裕。
- ディスク: testnet-10 の datadir は 20GB+ に育ちます（SSD 推奨）。

---

## メモリ調整（最重要）

`kaspad` は `--utxoindex` 込みでメモリが膨らみます。デフォルト（`--ram-scale=1.0`）放置だと OOM / WSL ごと停止 / 同期ループの原因になります。

### kaspad 起動オプション

| host RAM | 推奨 |
|---|---|
| ≤ 16GB | `--ram-scale=0.3` |
| ≤ 32GB | `--ram-scale=0.5` |

追加で効くオプション:
```bash
--ram-scale=0.5 \
--rocksdb-cache-size=128 \
--outpeers=4 \
--maxinpeers=16
```

### 実測（テスター報告・WSL2 32GB、kaspad+miner+validator）

| 設定 | RSS plateau | VmPeak(worst) | OOM |
|---|---|---|---|
| default | ~22 GB | ~58 GB | 2回 |
| `--ram-scale=0.5` | 14–15 GB | ~33 GB | なし |
| `+ UTXO統合` | ~9.9 GB | ~33 GB | なし |

### WSL2 を使う場合

`searching for missing block bodies` → IBD 再開ループ、サイト名前解決が不安定、突然 WSL が落ちる、等は **swap 100% のメモリ枯渇**が原因のことが多いです。

`%UserProfile%\.wslconfig`:
```ini
[wsl2]
memory=24GB
swap=8GB
```
＋ kaspad に `--ram-scale=0.5`。これで IBD ループ・OOM がほぼ解消します。

> Windows 側の DNS が不安定になる事象には、WSL の `/etc/resolv.conf` を `1.1.1.1` / `8.8.8.8` 固定が効いたとの報告あり。

---

## UTXO 肥大化（`large response` 警告）対策

### 症状
バリデーター稼働中に毎分:
```
get_utxos_by_addresses: large response — 6xx,xxx UTXOs ~125 MiB
```
原因: マイナーの `--pay-address` を validator funding と同じにしていると、coinbase 報酬が細切れ UTXO として funding に蓄積（数十万〜70万 UTXO）。バリデーターの attest ループが毎エポック全 UTXO を取得するため、巨大レスポンスになります。

### 根本対策（推奨）
- **マイナーの `--pay-address` を validator funding とは別アドレスにする。** これで funding に coinbase が溜まらず、定期統合も不要。
- 最新版（UTXO ページング対応ビルド）では `large response` 警告自体が出なくなります。まず最新化。

### 既に溜まってしまった場合: UTXO 統合
```bash
./misaka wallet consolidate --key-file <seed> --max-inputs 15 --yes
```
- `--max-inputs` は **15 推奨**。20（デフォルト）だと block mass cap で reject されることがあります。
- mempool 1GB cap のため 1 round で約 4,700 tx まで。drain を待って再実行（round ループ）。
- 実績: 675,267 UTXO → 60 UTXO（約4時間 / 9 round、累計 fee は残高の ~0.034%）。完了後にバリデーター再起動で警告ゼロ。

---

## マイニングの安定運用

- **`--min-block-interval-ms`**: CPU が速いマシンは **500〜1000** 推奨。低すぎると自ノードのブロック生成が伝播を上回り GHOSTDAG split-brain（mergeset 増・自ブロック red 化・orphan 増・最悪 reorg）。CPU 制限環境では実質 no-op。
- **CPU 100% でフリーズする**: `taskset -c 0,1`（使用コアを 0,1 に制限）。1コアなら `taskset -c 0`。VPS は全コア 100% で凍結リスクのある契約もあるので注意。
- **pay-address はバリデーター funding と分ける**（上記の UTXO 対策）。

---

## バリデーターの state ファイル（`--signed-epoch-db`）

equivocation（二重署名）防止 DB。スラッシュ事故を避けるための鉄則:

- **バックアップ必須**（壊れる/消えると再 attest に支障）。
- **同一 seed を2ホストで同時に走らせない**（= 二重署名 = スラッシュ対象）。
- **ネットワークごとに新規ファイル**（使い回すと epoch 番号の重なりで anti-equivocation ガードに弾かれる）。

---

## ポート一覧（再掲）

| ネット | gRPC | wRPC Borsh | wRPC JSON | P2P |
|---|---|---|---|---|
| testnet-10 | 26210 | 27210 | 28210 | 26211 |
| mainnet | 26110 | 27110 | 28110 | 26111 |
| devnet | 26610 | 27610 | 28610 | 26611 |

- gRPC はデフォルトON（loopback）。wRPC は `--rpclisten-borsh` / `--rpclisten-json` で**明示有効化が必要**。
- ウォレット・バリデーター = wRPC Borsh、マイナー = gRPC。

---

## ピア接続

- 通常は `--testnet` だけで DNS seeder（seeder1/seeder2.misakascan.com）経由で繋がります。
- seeder 遅延時や `0/8` の時は現行ピアを `--addpeer=<ip>:26211` で明示。**現行 IP は Discord 告知を参照**（過去 IP は wedge/入替で stale になります）。
- ネットワーク移行直後は古い appdir を削除し、最新ビルドで再起動。

---

## トラブル時に集める情報（報告テンプレ）

不具合報告がスムーズに進むよう、以下を添えると再現しやすいです:

- バイナリの commit / リリースタグ、`--features evm` の有無
- ネットワーク（testnet-10 等）、起動オプション全文
- 症状の前後ログ（panic/WARN/ERROR 抜粋）
- `kaspad` の RSS、datadir サイズ、host RAM、WSL か否か
- ウォレット/バリデーターなら接続ポートと残高/UTXO 数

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

## 初回同期を少しでも早く・安定させる

testnet-10 の初回同期（IBD）は、環境によって **7〜8時間級**かかることがあります。現状は「一発でスキップする高速同期コマンド」ではなく、メモリ不足・低速ディスク・弱いピア接続を避けて、止まらず同期させるのが最短ルートです。

### まず使う起動例（SSD/NVMe・通常の VPS）

```bash
./target/release/kaspad --testnet --utxoindex \
  --rpclisten-borsh=default \
  --ram-scale=0.5 \
  --addpeer=<current-peer-ip>:26211
```

- `<current-peer-ip>` は Discord 告知の現行ピア、または DNS seeder で見えるピアを使います。古い IP は入替で stale になるため固定メモとして残さないこと。
- `--addpeer` は DNS seeder に加えて明示ピアを足します。`--connect` はそのピアだけに限定して DNS seeding / peer discovery を切るので、切り分け時以外は `--addpeer` 推奨。
- 32GB 以下の環境では `--ram-scale=0.5`、16GB 以下では `--ram-scale=0.3` 目安。64GB 以上で余裕がある同期専用機なら `--ram-scale=1.0` 以上を試せます。
- 同期が終わるまでは、できれば miner / validator / 重い RPC クライアントを止め、`kaspad` 単体に CPU と I/O を使わせます。

### HDD / 遅いボリュームの場合

```bash
./target/release/kaspad --testnet --utxoindex \
  --rpclisten-borsh=default \
  --ram-scale=0.5 \
  --rocksdb-preset=hdd \
  --rocksdb-wal-dir=/mnt/fast-ssd/misaka-wal \
  --rocksdb-cache-size=512 \
  --addpeer=<current-peer-ip>:26211
```

- `--rocksdb-preset=hdd` は HDD 向け。SSD/NVMe では通常 preset のままでよいです。
- `--rocksdb-wal-dir` は WAL だけ速い SSD/NVMe に逃がせる場合に有効です。ディレクトリは事前に作成し、十分な空き容量を確保してください。
- `--rocksdb-cache-size` は HDD preset のキャッシュ指定です。メモリが厳しい場合は 128〜256、余裕があれば 512〜2048MB で調整します。

### 軽量 pruned node（sync-only / bootstrap 用）

軽量 pruned node は **SPV / light client ではありません**。フル consensus 検証は行い、古い履歴を pruning し、archive / UTXO index / validator / 公開 RPC などの重い役割を切った **P2P 同期ソース用ノード**です。

`misakas/main` の `bd2157f` 以降では、8GB VPS 向けの起動 profile が復帰しています。これは consensus 変更ではなく、起動構成の guard です。sync-only profile は未指定の resource knobs だけを低メモリ向けに落とし、重い役割を誤って同時に有効化した場合は起動時に拒否します。

| flag | 役割 |
|---|---|
| `--node-profile=bootstrap-pruned` | 常設 bootstrap 用。pruned consensus + P2P の同期ソース。 |
| `--node-profile=recovery-sync` | 新規 VPS を単一 seed から追いつかせる一時 profile。`--connect` 必須。 |
| `--vps-8gb` | 未指定の resource knobs を 8GB VPS 向け既定に落とす。 |
| `--min-disk-free-percent=N` | DB open 前に data mount の空き容量を検査し、N% 未満なら起動拒否。 |

8GB profile の既定値: `ram-scale=0.3`, `async-threads=2`, `outpeers=4`, `maxinpeers=32`, `rpcmaxclients=8`, `nogrpc`, disk free 15%。

#### 常設 bootstrap-pruned

```bash
./target/release/kaspad --testnet \
  --node-profile=bootstrap-pruned \
  --vps-8gb \
  --appdir=/data/misaka-bootstrap-1 \
  --listen=0.0.0.0:26211 \
  --disable-upnp \
  --addpeer=<bootstrap-peer-ip>:26211 \
  --perf-metrics --perf-metrics-interval-sec=60
```

固定 bootstrap mesh だけで運用するなら `--nodnsseed` を追加します。DNS seeder による自動発見も併用したい場合は `--nodnsseed` を付けません。

#### 一時 recovery-sync

新規 VPS を単一 seed から追いつかせる recovery-sync 用は `--connect` を使います。`--connect` 中はその peer だけに接続し、DNS seeding / peer discovery / inbound-outbound peer target が無効化されるため、同期クライアントであって同期ソースではありません。

```bash
./target/release/kaspad --testnet \
  --node-profile=recovery-sync \
  --vps-8gb \
  --appdir=/data/misaka-recovery-sync-1 \
  --connect=<seed-ip>:26211 \
  --disable-upnp \
  --nodnsseed \
  --perf-metrics --perf-metrics-interval-sec=60
```

`isSynced=true` まで追いついたら、recovery-sync を止め、`--connect` を外して bootstrap-pruned の `--addpeer` mesh に切り替えます。

#### misaka CLI から起動する場合

```bash
# node start: kaspad に network/profile を注入して起動
./target/release/misaka --network-id testnet-10 node start \
  --node-profile recovery-sync \
  --vps-8gb \
  -- \
  --appdir=/data/misaka-recovery-sync-1 \
  --connect=<seed-ip>:26211

# join: DNS seed の案内を出してから node start 相当で起動
./target/release/misaka --network-id testnet-10 join \
  --node-profile bootstrap-pruned \
  --vps-8gb \
  -- \
  --appdir=/data/misaka-bootstrap-1 \
  --listen=0.0.0.0:26211 \
  --addpeer=<bootstrap-peer-ip>:26211
```

sync-only profile では **`--archival`、`--utxoindex`、`--enable-validator`、`--evm-rpc-listen`、`--unsaferpc` は起動時に拒否**されます。validator / wallet / explorer / public RPC 用のノードは、この profile ではなく通常 profile で `--utxoindex` や RPC listener を有効化してください。

### EVM DB サイズ削減オプション（206 snapshot / flat backend）

`--node-profile` は起動構成 guard であり、既存 EVM DB の削減そのものは行いません。EVM state snapshot の増加抑制・掃除は、`--features evm` で build した `kaspad` で `--evm-retire-206` / `--evm-prune-legacy-206` 系を使います。

#### commit / 系統ごとの有無

| 機能 | 目的 | main / v45 系 | `9c851e6` | `9c93213` |
|---|---|---:|---:|---:|
| pruning-point EVM snapshot IBD | pruned IBD 時に pruning point の EVM state を取り込む | あり | あり | あり |
| overlay snapshot IBD | DNS / PoS overlay state を pruning point で取り込む | あり | あり | あり |
| `--evm-history-mode` | EVM history retention の制御 | あり | あり | 見当たらない |
| `--evm-shadow-state-backend` | flat backend へ shadow dual-write | あり | あり | 見当たらない |
| `--evm-flat-authoritative` | 206 snapshot ではなく flat/reconstruct を seed に使う | あり | あり | 見当たらない |
| `--evm-retire-206` | per-block 206 EVM state snapshot の保存を止める | あり | あり | 見当たらない |
| `--evm-prune-legacy-206` | 既存 206 snapshot store を一括削除・compaction | あり | あり | 見当たらない |

`9c93213` のように flag が無い binary では、DB サイズ削減の本命である 206 snapshot retirement / prune は使えません。main / v45 系、または少なくとも `9c851e6` 以降の該当 flag が入った build に揃えてください。

#### まず binary に flag が入っているか確認

```bash
./target/release/kaspad --help | grep -E \
  'evm-history-mode|evm-shadow-state-backend|evm-flat-authoritative|evm-retire-206|evm-prune-legacy-206'
```

何も出なければ、その binary には EVM DB 削減系 flag が入っていません。source から確認する場合:

```bash
grep -R "evm-retire-206" -n kaspad/src/args.rs consensus/src consensus/core
grep -R "evm-prune-legacy-206" -n kaspad/src/args.rs consensus/src consensus/core
grep -R "evm_shadow_state_backend" -n kaspad/src/args.rs consensus/src consensus/core
```

#### build 前提

EVM-active な network で EVM state の import / verification / flat backend を使うには、`kaspad` を EVM feature 付きで build します。

```bash
# kaspad だけ確認する場合
cargo build --release -p kaspad --features evm

# node + 周辺ツールもまとめて build する場合
cargo build --release \
  -p kaspad \
  -p kaspa-pq-miner \
  -p kaspa-pq-validator \
  -p kaspa-pq-signer \
  -p misaka-cli \
  --features kaspad/evm
```

#### 新規 DB で今後の 206 snapshot 増加を抑える

```bash
./target/release/kaspad \
  --testnet \
  --netsuffix=10 \
  --utxoindex \
  --rpclisten-borsh=default \
  --evm-history-mode=recent \
  --evm-shadow-state-backend \
  --evm-flat-authoritative \
  --evm-retire-206
```

- `--evm-retire-206` は default off です。`--help` に出るだけでは有効になりません。
- `--evm-retire-206` は `--evm-flat-authoritative` と `--evm-shadow-state-backend` が揃っていないと有効化されません。
- `--evm-history-mode=head` は pruning-point export / historical state RPC に必要な履歴を持たないため、通常は `recent` 推奨です。

#### 既存 DB の legacy 206 snapshot を消す安全な 2段階手順

`--evm-prune-legacy-206` は不可逆の bulk delete です。既存 DB で試す場合は、先に appdir を分けるかバックアップを取ってください。いきなり prune せず、まず flat backend を温めて head と一致させます。

1回目: flat backend を shadow / authoritative / retire で温める。

```bash
./target/release/kaspad \
  --testnet \
  --netsuffix=10 \
  --utxoindex \
  --rpclisten-borsh=default \
  --evm-history-mode=recent \
  --evm-shadow-state-backend \
  --evm-flat-authoritative \
  --evm-retire-206
```

ログに divergence / halt が出ず、node が head まで追いついたことを確認します。その後、次回起動で legacy 206 を一括削除します。

```bash
./target/release/kaspad \
  --testnet \
  --netsuffix=10 \
  --utxoindex \
  --rpclisten-borsh=default \
  --evm-history-mode=recent \
  --evm-shadow-state-backend \
  --evm-flat-authoritative \
  --evm-retire-206 \
  --evm-prune-legacy-206
```

#### 同期時間との関係

pruning-point EVM snapshot IBD は「pruning point の EVM state を peer から受け取り、genesis から EVM state を再構築しない」ための仕組みです。P2P、UTXO set、headers / bodies、RocksDB I/O のコストをゼロにするものではないため、DB を消してからの同期が常に劇的に短くなるわけではありません。

また、peer が pruning-point EVM state / overlay snapshot を serve できない場合、EVM-active network の pruned IBD は失敗します。同期が 7〜8時間級になる場合は、DB 削除を繰り返すより、まず binary の commit、`--features evm` の有無、peer、disk I/O、appdir 分離を確認してください。

### やらない方がよいこと

- 通常同期で `--archival` を付けない。古いブロックデータを消さず、ディスク使用量と I/O が重くなります。
- wallet / validator を使う予定があるなら `--utxoindex` を外さない。外すと UTXO 検索ができず、後段で詰まります。
- 同じ network の datadir をむやみに削除しない。ネットワーク移行や DB 破損の切り分け以外では、同期を最初からやり直すだけです。
- `--enable-unsynced-mining` は公開 testnet 同期の時短用ではありません。未同期で採掘すると fork 側に掘る危険があります。

### 進捗確認

```bash
./target/release/kaspad --testnet --utxoindex \
  --rpclisten-borsh=default \
  --ram-scale=0.5 \
  --perf-metrics --perf-metrics-interval-sec=30
```

`--perf-metrics` は速度改善そのものではなく、CPU / メモリ / disk I/O の詰まりを見るための診断用です。`searching for missing block bodies` が長く続く、peer が `0/8` 近い、swap が増え続ける場合は、明示ピア追加・RAM scale 調整・ディスク見直しを優先してください。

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

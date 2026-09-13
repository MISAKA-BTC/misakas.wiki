# EVM Pruned Node

EVM pruned node は、EVM lane の状態履歴をノード役割に応じて継続的に回収し、consensus DB を小さく保つ構成です。三つの世代があります。

1. **legacy `206` の回収**（第1世代 / P0）— 各ブロックで保存していた `206` EVM state snapshot を、検証可能な flat state backend へ移行して一括回収する。これが 143GB→24GB の主因（下記実測）。
2. **継続的な per-prefix retention**（第2世代 / R1–R9）— `206` 以外の「小さいが永久に増える」index/履歴 prefix（`210`/`213`/`205`/`217`/`204`/`219`/`203`/`222`/`234`/`221`）を、L1 pruning とは独立した EVM segment pruner で継続的に回収し、必要なら圧縮 cold segment へ退避する。`206` を消しても止まらない緩やかな再肥大を止めるのがこの層です。
3. **content-addressed payload dedup**（第3世代）— `211` payload は tx-hash 参照列だけを保存し、raw tx bytes は `217` に**1回だけ**格納。同一 tx が多数の payload に再収載されても格納は1コピー。storage-only・HF不要で `evm_payload_hash` commitment は不変（下記(4)）。

いずれも Kaspa consensus の headers / DAG / UTXO index まで消す light client ではありません。ノード全体が必ず10GB未満になる機能でもありません。

これらは `--evm-storage-profile`（現在 state の表現）と `--evm-node-role`（履歴 retention）の2軸で選びます。EVM-active network（testnet-10 など）では `--features evm` ビルドが必須です。

## 先に理解しておくこと

- `--evm-storage-profile=compact` は、以下の個別 knob をまとめて有効化する単一フラグです。個別指定と等価で、依存鎖の部分設定による事故を防ぎます。
  - `--evm-retire-206`：今後の per-block `206` snapshot 保存を停止。
  - `--evm-prune-legacy-206`：過去に蓄積した `206` を1回だけ回収する**不可逆**操作。
  - `--evm-flat-authoritative` / `--evm-shadow-state-backend`：検証可能な flat state backend を state の正本にする。
  - `--evm-history-mode=recent`：pruning-point export / reconstruct 用の限定履歴を残す（通常は `head` ではなく `recent`）。
- `--evm-node-role` は履歴の retention 方針（直交軸）：
  - `compact-validator` — 検証のみ（log index / trace なし、RPC 窓が短い）＝最小。
  - `rpc-recent`（**既定**）— RPC 用に recent 履歴を有界に保持。
  - `archive-indexer` — 全て無期限保持（**無制限に増える**姿勢なので、継承ではなく明示選択が必要）。
- retention は独自スケジュールで動き、**L1 pruning を待ちません**。L1 pruning は IBD の全期間 stand-down するため、最も溜まる IBD 中に効くのがこの設計の要点です（`206` 暴走事故の直接の再発防止）。
- `206` 削除前に、現 EVM head の snapshot と committed state root、backfill した bytecode、flat state root を検証します。どれか1つでも失敗すれば `206` は削除されません（fail-closed）。
- **compact ノードは pruned EVM IBD を提供できます。** pruning-point の EVM state を（206 直読が無くても）flat head からの逆歩行で導出し、committed root で検証して提供・キャッシュします。retire-206 ノードが serve できなかった旧挙動は修正済みです。
- EVM pruning 後も、non-EVM consensus SST、headers / DAG、`--utxoindex` は残ります。

## 対応バイナリを作る

```bash
git pull origin main
cargo build --release --bin kaspad --features evm

# 単一プロファイルフラグと2軸を確認
./target/release/kaspad --help | grep -E 'evm-storage-profile|evm-node-role|db-stats'
# 個別 knob（プロファイルが展開するもの）
./target/release/kaspad --help | grep -E \
  'evm-history-mode|evm-shadow-state-backend|evm-flat-authoritative|evm-retire-206|evm-prune-legacy-206'
```

## 既存DBをバックアップする

`kaspad` を停止し、少なくとも稼働バイナリ、service定義、datadirのsnapshotを保持してください。

```bash
sudo systemctl stop kaspad
cp -a ./kaspad ./kaspad.before-evm-prune
sudo cp -a /etc/systemd/system/kaspad.service \
  /etc/systemd/system/kaspad.service.before-evm-prune

# LVM / ZFS / cloud volume snapshot を推奨。
# 単純 copy を使う場合も、必ず kaspad 停止中に行う。
cp -a /data/misaka-testnet-10 /backup/misaka-testnet-10.before-evm-prune
```

`206` 削除後は、flat backend を理解しない古いバイナリへ単純に downgrade できません。downgrade する場合は、バイナリと一緒に prune 前 DB も復元します。

## compact プロファイルで起動する

新規DBと既存DBで同じ設定を使えます。単一フラグを推奨します。

```bash
./target/release/kaspad \
  --testnet \
  --utxoindex \
  --rpclisten-borsh=default \
  --evm-storage-profile=compact \
  --evm-node-role=rpc-recent
```

これは以下の個別指定と等価です（旧来の書き方）。

```bash
--evm-history-mode=recent \
--evm-shadow-state-backend \
--evm-flat-authoritative \
--evm-retire-206 \
--evm-prune-legacy-206
```

依存関係は次のとおりです（部分設定は起動エラーになります）。

```text
evm-shadow-state-backend
  -> evm-flat-authoritative
    -> evm-retire-206
      -> evm-prune-legacy-206
```

既存DBでは起動時に次を自動実行します。

1. canonical EVM head の `206` snapshot を読み、committed state root と照合。
2. legacy `206` をメモリへ全件ロードせずストリーミング走査。
3. inline bytecode を hash 検証・重複排除し、prefix `222` へ batch backfill。
4. 現 head を flat state prefix `234`（役割により `230`/`233`）へ seed し、pointer を更新。
5. flat state root を再計算して committed root と再照合。
6. 検証成功時だけ prefix `206` を `delete_range` し、対象 range を compact。

走査と compaction 中は起動完了を待つため、systemd を使う場合は停止猶予も長めにします。

```ini
[Service]
TimeoutStopSec=300
```

## 継続的な EVM retention（R1–R9）

`206` の一括回収に加えて、`--evm-node-role` に応じた **EVM segment pruner** が独立スケジュールで動き、以下の「小さいが永久に増える」prefix を継続回収します。これが無ければ compact 化しても `210`/`213` などで DB は緩やかに再肥大します。

- `221` checkpoint → `223`（deflate 実圧縮、account は `code_hash` のみ、canonical path のみ書込）。
- `210`/`213`/`232`（block-hash map / number index / state-root）に削除経路を配線（従来は削除経路ゼロ＝永久増加。下記実測参照）。
- `205` log index / `217` raw tx（owner refcount）/ `204` tx lookup を reference-safe に GC。
- `219` trace / `203` receipts を役割別 retention。
- `222` bytecode を mark-and-sweep（quarantine 経由で誤削除防止）。
- 確定履歴を圧縮 **cold segment**（`229` manifest）へ退避（write→fsync→rename→read-back 検証の後でのみ元 row を削除）。
- **payload の content-addressed dedup**（第3世代、下記(4)）：`211` は tx-hash 参照列、raw は `217` に1回。`227` owner refcount が GC。

retention は disk 圧迫時に**より頻繁に**走るだけで、削除対象を緩めることはありません（index は再構築可能だが state diff は不可、という非対称を守る）。

## ログで進捗を確認する

```bash
journalctl -u kaspad -f | grep -E \
  'evm-backfill|S9b-prune|evm-retention|panic|ERROR|mismatch|diverg'
```

正常時の主要ログ:

```text
[evm-backfill] progress: scanned ... legacy snapshots
[evm-backfill] flat/code backend seeded and root-verified at EVM head ...
[C-01 S9b-prune] legacy 206 snapshot store reclaimed; space returned to the OS after compaction.
[evm-retention] reclaimed N rows across M segment(s) (... total since start)
```

IBD 中（EVM head 確定前）は retention が正しく idle を報告します。

```text
[evm-retention] no EVM head yet (normal during header sync); retention will start once the lane has a head
```

次回起動では次のように表示され、再走査・再削除は行われません。

```text
[C-01 S9b-prune] no legacy 206 snapshot rows present; nothing to reclaim.
```

`keeping 206`、`flat root ... != committed`、`bulk reclamation ... FAILED` が出た場合は、安全機構により削除が拒否されています。DB を手作業で削除せず、ログを保存して原因を調査してください。

## 容量・メモリの確認

prefix 別の実測は同梱の read-only 診断で取れます（稼働中ノードでも LOCK を取らずに実行可、約1秒）。

```bash
# prefix 別の approx サイズ / 行数
./kaspad --db-stats=count-rows --appdir=/data/misaka --testnet

du -sh /data/misaka-testnet-10/datadir/consensus
du -sh /data/misaka-testnet-10/datadir/utxoindex

PID=$(systemctl show kaspad -p MainPID --value)
grep -E '^(VmRSS|RssAnon|RssFile|VmSwap):' /proc/$PID/status
```

## 実測：どこまで削減できたか

### (1) legacy `206` の一括回収（in-place 移行、2026-07-23、testnet-10）

| 項目 | 実測 |
|---|---:|
| legacy `206` snapshots | 4,043,498 件 |
| snapshot 内 account copies | 54,871,154 件 |
| 救出した unique bytecode | 5 件 |
| **consensus DB** | **約143GB → 24GB** |
| **回収量** | **約119GB（≈83%）** |
| consensus SST 残量 | 23.318 GiB |
| UTXO index | 1.4GB |
| node appdir 全体 | 約26GB |
| prune 後再起動時 RSS | 約571MB |
| 一回限りの backfill/compaction peak | 約15GB |
| 全走査 / compaction 所要 | 約19分 / 約9分 |

`143GB` は pruning が transitional IBD 中に延期される間に `206` が暴走した事故のピークです。この移行で consensus DB の約83%を回収しました。

### (2) 28GB の分解 — 容量の正体は「state」ではない（2026-07-24、`--db-stats`）

稼働中ノード（consensus DB 総 SST **27.86 GiB**）を全 prefix・降順で分解した実測です。重要なのは、**この容量のほとんどは "現在の state" ではない**という点です。

- **真の state ≈ 3 GiB**：`27` VirtualUtxoset 1.58 GiB + `11` PruningUtxoset 1.45 GiB。EVM の state（`234` flat account、`222` code）は現状 **合計 300 KiB 未満**＝実質無視できます。
- **残り ≈ 25 GiB は「窓 × per-block バイト + 負債」**。DB サイズは概ね次の式で決まります：

```text
total ≈ state + N_window × (L1_bytes/blk + payload_bytes/blk + index_bytes/blk) + debt
```

`N_window = BPS × pruning 期間` は L1 consensus で固定（10 BPS は 1 BPS の10倍のブロックを同期間保持）。動かせるのは **per-block バイトと負債**であって窓ではありません。

### (3) prefix 別内訳（同 27.86 GiB ノード、降順）

| prefix | store | size | 分類・削除経路 |
|---:|---|---:|---|
| **211** | **EvmPayload** | **6.67 GiB** | **異常値＝spam 再収載**（下記(4)で解明・dedup 済） |
| 2 | BlockTransactions | 5.76 GiB | L1 tx。窓 × per-block |
| 26 | UtxoMultisets | 3.64 GiB | L1。窓 × per-block（Hash64 二倍） |
| 32 | CompressedHeaders | 1.99 GiB | L1 header（Hash64 level parents で二倍） |
| 27 | VirtualUtxoset | 1.58 GiB | **state**（UTXO 集合） |
| 11 | PruningUtxoset | 1.45 GiB | **state**（pruning point UTXO） |
| 210 | EvmBlockHashMap | 1.01 GiB | **R5 で削除経路配線**（従来ゼロ） |
| 5 | Ghostdag | 848 MiB | L1 GHOSTDAG |
| 213 | EvmNumberIndex | 813 MiB | **R5 で配線**（従来ゼロ） |
| 201 | EvmHeader | 647 MiB | EVM header |
| 17 | ReachabilityRelations | 618 MiB | L1 |
| … | （4/18/19/1/25 …） | ~1.3 GiB | L1 reachability/relations/acceptance |
| **206** | **EvmStateDiff** | **0 行** | **retire 実証** |

要点：`210`+`213` だけで **1.8 GiB / 2,540万行**、しかも従来は削除経路ゼロ＝永久増加でした（R5 で解消）。だが最大の異常は **`211` の 6.67 GiB** で、これは通常の EVM トラフィックではありませんでした（下記）。

### (4) `211` 6.67 GiB の真因と content-addressed dedup

`--db-stats=payloads|skips|class2` の診断で `211` を分解した結果、**attestation でも state でもなく「受理されない tx の再収載 spam」**でした：

- 1 payload あたり **~256 tx / ~30 KiB**。だが **distinct はごく少数**で、各 tx が **~1,223回 再収載**（同一 raw が毎ブロックに再掲）。
- 未受理 tx の **100% が class-2（nonce）**。しかも source は **単一の funded アドレス**で、nonce に**ミリ秒タイムスタンプ（`Date.now()`）を入れる壊れた client**（口座 nonce は 62、送った nonce は ~1.78e12）。恒久的に受理されず、mempool TTL（1時間 = 10 BPS で ~36,000 ブロック）の間 再収載され続けていました。
- 受理率自体は 0% ではなく **21%**（KPI の 0.00% は安い 21k-gas tx が丸まるアーティファクト）。

**対策 = content-addressed dedup（storage-only・HF不要）**。`211` は payload envelope + tx-hash 参照列を保存し、raw bytes は `217` に**1回だけ**格納（`227` refcount が所有権 GC）。full payload は読み取り時に `217` から **byte-exact 再構成**するので `evm_payload_hash` commitment は不変です。**同一 raw の再収載コストが「full bytes × 回数」から「32byte 参照 × 回数 + unique raw 1本」に落ち**、`217` の raw は unique 分だけ（実測 unique ~5,600 本 = 1.14 MiB）。

### (5) pruned + dedup ノードの実測（2026-07-24、live verify）

`--evm-storage-profile=compact`（retire-206 + R1–R9 + dedup）の**まっさら appdir** から pruned IBD を実行し、error/disqualif/**commitment mismatch ゼロ**で pruning-point proof → header → UTXO set → EVM pp-state 段 → body sync を完走（147k+ chain blocks 検証時点）。**再構成が全ブロックの EVM commitment 検証を通過** = byte-exact 再構成が実チェーンで機能。

このノードの consensus DB（IBD 途中）と内訳：

| 項目 | 実測 |
|---|---:|
| consensus DB（total SST） | **9.29 GiB** |
| 上位＝**すべて L1**（CompressedHeaders 1.77 / VirtualUtxoset 1.47 / PruningUtxoset 1.45 / Ghostdag 0.78 / BlockTransactions 0.61 / UtxoMultisets 0.58 GiB …） | ~18G→窓で有界 |
| EVM state 系（`220`/`201`/`210`/`213`/`232`） | 各 ~10–20 MiB |
| **`211`/`235`/`217`（payload/slim/rawtx）** | **0 行** |

**重要な観察**：pruned ノードの保持 window には現在 **EVM tx が1件も無い**（0% gas、payload 全空）。あの 6.67 GiB は **pruning 未配線の旧ノードに1ヶ月前の spam が溜まった値**で、spam は pruning point より古い＝**枝刈り済み**です。つまり：

- **6.67 GiB → 実質ゼロ の削減は主に pruning（R2/R5、既に main）** が担う。
- **dedup は "window 内で spam が再発したときの再収載を 32byte 参照に抑える" 前向きの上限**（今の無風 window では差が出ないが、将来の適応 spam の反復軸にも恒久に効く）。

> 注：EVM legacy `206` は0件・EVM state も微小ですが、**node 全体は 10GB 未満にはなりません**。残りの主成分は non-EVM consensus SST（headers / UTXO 集合 / GHOSTDAG / reachability）で、これは `N_window × per-block` の構造コストです。10GB を hard limit として扱わないでください。実トラフィック下では ML-DSA 署名（~7.3 KiB/input）が窓バイトを直接押し上げるため、床は payload mass 課金で管理する領域になります。大規模DBの初回移行は、十分な空き容量・RAM・SSD IOPS を確保し、メンテナンス時間内に実行してください。

## 移行後の設定

移行成功後は `--evm-prune-legacy-206`（＝プロファイルの一括回収部分）は無くても構いません。`--evm-storage-profile=compact` を残せば、`206` が0件なら起動時 probe だけの no-op になり、継続 retention は動き続けます。

## RocksDB診断ログ

RocksDB 診断ログは1ファイル32MiB、4世代に制限されます。これは SST/WAL とは別の `LOG` / `LOG.old.*` が数GBへ膨らむことを防ぐための上限です。

```bash
find /data/misaka-testnet-10/datadir/consensus/consensus-001 \
  -maxdepth 1 -type f -name 'LOG*' -ls
```

## disk guard

runtime disk guard は 60 秒ごとに空き容量を監視し、warn / critical / emergency の3段で報告、emergency で graceful shutdown します（削除は一切しません）。既定で有効。無効化する場合のみ `--min-disk-free-percent=0`。

```bash
--min-disk-free-percent=10   # 例：残り10%で warn 帯へ
```

## systemd例

```ini
[Unit]
Description=MISAKA testnet node with EVM pruned state
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
ExecStart=/opt/misaka/kaspad --testnet --utxoindex --appdir=/data/misaka --evm-storage-profile=compact --evm-node-role=rpc-recent
Restart=on-failure
RestartSec=5
TimeoutStopSec=300
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
```

実際の systemd unit では `ExecStart` を1行で記述してください。初回の legacy `206` 回収が済んだ後も、`--evm-storage-profile=compact` を維持することで継続 retention が有効なままになります。
# 現行環境に関する注意

これは旧 EVM / testnet-10 運用記録です。Testnet-11 Relaunch 5f の通常ノードや PALW producer には適用しません。

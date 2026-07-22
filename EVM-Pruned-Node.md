# EVM Pruned Node

EVM pruned node は、各ブロックで保存していた legacy `206` EVM state snapshot を、検証可能な flat state backend へ移行して回収する構成です。Kaspa consensus の headers / DAG / UTXO index まで消す light client ではありません。

`misakas/main` の `09ceeb3` 以降では、既存 DB の bytecode backfill、flat state seed、state root 検証、legacy `206` 削除・compaction を起動時に自動実行できます。

## 先に理解しておくこと

- `--evm-retire-206` は、今後の per-block `206` snapshot 保存を停止します。
- `--evm-prune-legacy-206` は、過去に蓄積した `206` を1回だけ回収する不可逆操作です。
- 削除前に、現 EVM head の snapshot と committed state root、backfillした bytecode、flat state rootを検証します。どれか1つでも失敗すれば `206` は削除されません。
- `--evm-history-mode=recent` は pruning-point export / reconstruct 用の限定履歴を残します。通常は `head` ではなく `recent` を使います。
- EVM pruning後も、non-EVM consensus SST、headers / DAG、`--utxoindex` は残ります。ノード全体が必ず10GB未満になる機能ではありません。

## 対応バイナリを作る

```bash
git pull origin main
cargo build --release -p kaspad --features evm

./target/release/kaspad --help | grep -E \
  'evm-history-mode|evm-shadow-state-backend|evm-flat-authoritative|evm-retire-206|evm-prune-legacy-206'
```

5つのflagがすべて表示されることを確認します。EVM-active networkでは `--features evm` が必須です。

## 既存DBをバックアップする

`kaspad` を停止し、少なくとも稼働バイナリ、service定義、datadirのsnapshotを保持してください。

```bash
sudo systemctl stop kaspad
cp -a ./kaspad ./kaspad.before-evm-prune
sudo cp -a /etc/systemd/system/kaspad.service \
  /etc/systemd/system/kaspad.service.before-evm-prune

# LVM / ZFS / cloud volume snapshotを推奨。
# 単純copyを使う場合も、必ずkaspad停止中に行う。
cp -a /data/misaka-testnet-10 /backup/misaka-testnet-10.before-evm-prune
```

`206` 削除後は、flat backendを理解しない古いバイナリへ単純にdowngradeできません。downgradeする場合は、バイナリと一緒にprune前DBも復元します。

## 自動backfill + pruneで起動する

新規DBと既存DBで同じ設定を使用できます。

```bash
./target/release/kaspad \
  --testnet \
  --utxoindex \
  --rpclisten-borsh=default \
  --evm-history-mode=recent \
  --evm-shadow-state-backend \
  --evm-flat-authoritative \
  --evm-retire-206 \
  --evm-prune-legacy-206
```

依存関係は次のとおりです。

```text
evm-shadow-state-backend
  -> evm-flat-authoritative
    -> evm-retire-206
      -> evm-prune-legacy-206
```

既存DBでは起動時に次を自動実行します。

1. canonical EVM head の `206` snapshotを読み、committed state rootと照合。
2. legacy `206` をメモリへ全件ロードせずストリーミング走査。
3. inline bytecodeをhash検証・重複排除し、prefix `222` へbatch backfill。
4. 現headをflat state prefix `234` へseedし、pointerを更新。
5. flat state rootを再計算してcommitted rootと再照合。
6. 検証成功時だけprefix `206`を `delete_range` し、対象rangeをcompact。

走査とcompaction中は起動完了を待つため、systemdを使う場合は停止猶予も長めにします。

```ini
[Service]
TimeoutStopSec=300
```

## ログで進捗を確認する

```bash
journalctl -u kaspad -f | grep -E \
  'evm-backfill|S9b-prune|panic|ERROR|mismatch|diverg'
```

正常時の主要ログ:

```text
[evm-backfill] progress: scanned ... legacy snapshots
[evm-backfill] flat/code backend seeded and root-verified at EVM head ...
[C-01 S9b-prune] legacy 206 snapshot store reclaimed; space returned to the OS after compaction.
```

次回起動では次のように表示され、再走査・再削除は行われません。

```text
[C-01 S9b-prune] no legacy 206 snapshot rows present; nothing to reclaim.
```

`keeping 206`、`flat root ... != committed`、`bulk reclamation ... FAILED` が出た場合は、安全機構により削除が拒否されています。DBを手作業で削除せず、ログを保存して原因を調査してください。

## 移行後の設定

移行成功後は `--evm-prune-legacy-206` を外して構いません。残り4つは維持します。

```bash
--evm-history-mode=recent \
--evm-shadow-state-backend \
--evm-flat-authoritative \
--evm-retire-206
```

`--evm-prune-legacy-206` を残しても、legacy `206` が0件なら起動時のprobeだけでno-opになります。

## 容量・メモリの確認

```bash
du -sh /data/misaka-testnet-10/datadir/consensus/consensus-001
du -sh /data/misaka-testnet-10/datadir/utxoindex
du -sh /data/misaka-testnet-10/logs

PID=$(systemctl show kaspad -p MainPID --value)
ps -o pid,rss,vsz,%cpu,%mem,etime -p "$PID"
grep -E '^(VmRSS|RssAnon|RssFile|VmSwap):' /proc/$PID/status
```

2026-07-23のtestnet-10実測例:

| 項目 | 実測 |
|---|---:|
| legacy `206` snapshots | 4,043,498件 |
| snapshot内 account copies | 54,871,154件 |
| 救出したunique bytecode | 5件 |
| consensus DB | 約143GB → 24GB |
| 回収量 | 約119GB |
| consensus SST残量 | 23.318GiB |
| UTXO index | 1.4GB |
| node appdir全体 | 約26GB |
| prune後再起動時 RSS | 約571MB |
| 一回限りのbackfill/compaction peak | 約15GB |

この例ではEVM legacy `206` は0件になりましたが、node全体は10GB未満にはなりませんでした。残りの主成分はnon-EVM consensus SSTです。10GBをnode全体のhard limitとして扱わないでください。

大規模DBの初回移行は、十分な空き容量・RAM・SSD IOPSを確保し、メンテナンス時間内に実行してください。上記実測では全走査に約19分、compactionに約9分かかりましたが、環境により大きく変わります。

## RocksDB診断ログ

`09ceeb3` 以降では、RocksDB診断ログを1ファイル32MiB、4世代に制限します。これはSST/WALとは別の `LOG` / `LOG.old.*` が数GBへ膨らむことを防ぐための上限です。

```bash
find /data/misaka-testnet-10/datadir/consensus/consensus-001 \
  -maxdepth 1 -type f -name 'LOG*' -ls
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
ExecStart=/opt/misaka/kaspad --testnet --utxoindex --appdir=/data/misaka \
  --evm-history-mode=recent --evm-shadow-state-backend \
  --evm-flat-authoritative --evm-retire-206 --evm-prune-legacy-206
Restart=always
RestartSec=5
TimeoutStopSec=300
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
```

実際のsystemd unitでは `ExecStart` を1行で記述してください。移行成功後は `--evm-prune-legacy-206` を外して運用できます。

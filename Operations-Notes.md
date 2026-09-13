# Operations Notes — Testnet-11

## Network and ports

| 用途 | 値 |
|---|---|
| network | `testnet-11` |
| node flag | `--testnet --netsuffix=11` |
| P2P | `26311` |
| gRPC | `127.0.0.1:26210` |
| wRPC Borsh | `127.0.0.1:27210` |
| wRPC JSON | `127.0.0.1:28210` |
| dashboard | `127.0.0.1:8791` |

RPC は原則 loopback のままにし、遠隔操作は SSH tunnel で行います。

## Minimal node

```bash
kaspad --testnet --netsuffix=11 --utxoindex \
  --rpclisten-borsh=default \
  --addpeer=169.58.39.220:26311
```

同期・監視だけの node は model artifact、producer key、Bond を必要としません。

## Updating

1. `git pull --ff-only` と release build を行う。
2. 新旧 binary の SHA-256 を記録する。
3. node を停止して旧 binary を明示名でバックアップする。
4. binary を交換し、同じ appdir で再起動する。
5. fingerprint、fence schedule、peer、sync、service status を確認する。

現行 fingerprint:

```text
ae1d61628da50c7becea62f0a8f08c8654d190c60b2e104df0010b121ba4d3d8
```

過去 relaunch の datadir は genesis が異なるため流用できません。単なる binary 更新では current 5f appdir を保持します。

## Service health

```bash
systemctl is-active <service>
systemctl --failed
journalctl -u <service> -n 100 --no-pager
misaka --network testnet-11 doctor
misaka --network testnet-11 mining status
```

ログでは panic だけでなく、fingerprint mismatch、fork-id mismatch、Bond exposure full、fee UTXO、artifact mismatch を確認します。

## Resource profiles

`kaspad --help` の `--node-profile` が現行の入口です。

- `full`
- `bootstrap-pruned`
- `recovery-sync`
- `validator`
- `archive`
- `public-rpc`

profile の拒否条件を手動フラグで回避しないでください。モデルクラス producer は artifact 自体の RAM・disk・実行時間も必要です。Floor はモデル download 不要です。

## Keys and state

- producer seed、validator seed、`signed-epoch-db` をバックアップする。
- secret seed を CLI 引数やログに貼らない。
- 同じ validator seed を二重起動しない。
- `~/.misaka/mining.toml` と appdir の役割を混同しない。
- Bond outpoint、fee outpoint、class artifact hash を記録する。

## Graceful maintenance

producer を止める前に:

```bash
misaka --network testnet-11 mining stop --drain
```

panel または court の責務がある場合、drain 完了まで待ってから service を停止します。

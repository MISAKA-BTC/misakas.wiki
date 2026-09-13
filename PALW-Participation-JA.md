# PALW 参加手順（日本語）

PALW（audited-compute lane / algo-4）は、**固定された LLM の計算が実際に走ったこと**を証明つきで
チェーンに持ち込むための仕組みです。このページはその参加手順を、今できること・**まだできないこと**を
分けて日本語でまとめたものです。

英語の正本は [docs/palw-llm-receipts.md](https://github.com/MISAKA-BTC/misakas/blob/main/docs/palw-llm-receipts.md)
と [docs/testnet-participation.md §7](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet-participation.md#7-the-llm-side-palw-audited-compute) です。

---

## 0. 最初に読んでください

> **すべてテストネットです。メインネットはありません。**
> これらのネットワーク上の MSK は**価値のないテスト通貨**です。Testnet Points（MTP）は参加記録で
> あって、トークンでも残高でも取引可能なものでもありません。将来の TGE に向けた *claim 機構* が
> 定義されてはいますが、**機構があることは支払いの約束ではありません**。
> **MISAKA のコインやポイントの売買を持ちかけてくる人がいたら、それは詐欺です。**

そしてもう一つ、最初に正直に書いておきます。

> **Receipt は「固定された計算が走った」という自己申告**であり、第三者が固定物（llama.cpp の
> commit、GGUF のダイジェスト、tokenizer）に対して検証できる形をしています。
> **TEE 証明でも、ゼロ知識証明でも、GPU で物理的に実行されたことの無信頼な証明でもありません。**
> モデルの出力の安全性・品質については何も主張しません。

---

## 1. 参加の3つの道

| 道 | 何をするか | 今すぐできる？ | ポイントは付く？ |
|---|---|---|---|
| **ノード運用** | `kaspad` を動かしてネットワークを支える | ✅ できる | ✅ C1 node |
| **バリデータ** | DNS finality に attest する | ✅ できる | ✅ C1 validator |
| **PALW プロバイダ（LLM）** | モデルを回して Receipt を出す | ⚠️ ローカルまで | ❌ まだ |

ノードとバリデータの手順は
[docs/testnet-participation.md](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet-participation.md)
の §4〜§6 にあります。このページは3つめの **PALW プロバイダ（LLM 側）** を扱います。

---

## 2. 用意するもの

ランタイムは**このリポジトリではなく、別リポジトリ**にあります。

| | 場所 |
|---|---|
| **ランタイム本体**（Receipt の発行・検証） | **[LLM-Validation](https://github.com/MISAKA-BTC/LLM-Validation)** ← ここから始めます |
| ミラー（重み同梱） | [Misakachain/Qwen3.6-35B-A3B-PALW-runtime](https://huggingface.co/Misakachain/Qwen3.6-35B-A3B-PALW-runtime) |
| チェーン側 | [misakas](https://github.com/MISAKA-BTC/misakas) |

ハードウェアの目安（Apple Silicon / Metal の場合）:

- **ユニファイドメモリ 24GB 以上**
- **空きディスク 30GB 以上**（GGUF が 23,938,321,728 バイト = 約 24GB）
- Rust **1.85 以上**（後述。ここを間違えるとビルドが始まりません）

---

## 3. モデルについて

このプロジェクトは**モデルを再配布しません**。固定されたダイジェストで取得します。

| 項目 | 値 |
|---|---|
| モデル | Qwen3.6-35B-A3B（MoE）、`Q4_K_M` GGUF |
| 取得元 | Ollama registry `huihui_ai/Qwen3.6-abliterated` タグ `35b-Claude-4.7` |
| GGUF sha256 | `1dc494614bee8a3b…a671b`（23,938,321,728 バイト） |
| 上流モデル | [huihui-ai/Huihui-Qwen3.6-35B-A3B-Claude-4.7-Opus-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.6-35B-A3B-Claude-4.7-Opus-abliterated) |
| llama.cpp | commit `12127defda4f41b7679cb2477a4b0d65ee6a0c8f` + `palw-observer` パッチ |

**これは新しいモデルではありません。** 上流の Qwen3.6-35B-A3B をそのまま動かすラッパーであって、
学習も fine-tune もしていません。上流モデルは **abliterated**（拒否挙動が上流で低減されている）です。
ランタイムは「固定された計算が走った」ことを証明するだけで、モデルが何を言うかについては
一切主張しません。

---

## 4. 手順

### 4-1. 取得とビルド

```sh
git clone https://github.com/MISAKA-BTC/LLM-Validation
cd LLM-Validation

# 固定 llama.cpp と 24GB の GGUF を取得（どちらもダイジェスト検証あり）
./scripts/install.sh && ./scripts/verify-install.sh

# バイナリを2つビルド（--locked は再現性のため必須）
cargo build --release --locked --manifest-path runtime-palw/Cargo.toml \
  --bin palw-metal-receipt --bin palw-verify-bundle
```

> ⚠️ **`+1.81.0` を付けないでください。** 以前のドキュメントはそう書いていましたが、crate は
> `rust-version = "1.85"` を宣言しており、Cargo が拒否してビルドが**始まりません**。
> ML-DSA-87 のスタックが edition-2024 の manifest を配布していて、Cargo 1.85 未満はそれを
> parse すらできないためです。デフォルトの toolchain か、1.85.0 を使ってください。

### 4-2. audit key を1回だけ作る

```sh
AUDIT_KEY="$HOME/.config/misaka-palw/audit-keys/local-audit.key"
install -d -m 700 "$(dirname "$AUDIT_KEY")"
test ! -e "$AUDIT_KEY"                      # 上書き事故を防ぐ
(umask 077 && openssl rand 32 > "$AUDIT_KEY")
```

出力ディレクトリの**外**に、`0600` で置きます。ゼロ鍵・全ゼロ・権限が違う鍵は、推論が始まる**前**に
拒否されます。

### 4-3. Receipt を発行する

```sh
OUT="receipts/manual-$(date +%Y%m%d-%H%M%S)"
printf '%s' 'The capital of France is' | \
runtime-palw/target/release/palw-metal-receipt \
  --prompt-stdin --audit-key-file "$AUDIT_KEY" \
  --output-dir "$OUT" --n-predict 2
```

プロンプトは**標準入力からしか渡せません**（コマンドライン引数に載せる方法は意図的にありません）。
成功すると、Receipt ID を basename にした5つのファイルが出ます。

| ファイル | 権限 | 中身 |
|---|---|---|
| `<id>.palw` | 0644 | 署名済みの公開エンベロープ |
| `<id>.json` | 0644 | `misaka.palw.public-receipt.v2` メタデータ |
| `<id>.palw.bundle` | 0600 | 検証用の非公開素材（audit key で暗号化） |
| `palw-state.sqlite3` | 0600 | schema-v4 の永続状態 |
| `<id>.complete` | 0644 | 完了マーカー |

> `.complete` は**認証ではありません**。中断で半端な集合が残らないようにするためのもので、
> ディレクトリに書ける人なら誰でも再計算できます。真正性の証拠として扱わないでください。

Receipt ID・nonce・鍵は毎回 OS の CSPRNG から生成されるので、**公開されている例と一致しません**。
それが正常です。

### 4-4. 検証する（別プロセスで）

```sh
ID=$(basename "$OUT"/*.palw .palw)
runtime-palw/target/release/palw-verify-bundle \
  --receipt "$OUT/$ID.palw" --bundle "$OUT/$ID.palw.bundle" \
  --public-json "$OUT/$ID.json" --audit-key-file "$AUDIT_KEY" \
  --state-db "$OUT/palw-state.sqlite3"
```

成功すると `status=local_restored` / `trust_scope=embedded_local_snapshot` と出ます。

> この trust scope は**文字どおりに**読んでください。ローカルモードが証明するのは、発行時に
> 暗号化されたレジストリ・スナップショットとの連続性だけです。ネットワーク上の権威を取りに
> いくわけではなく、**後から起きた失効は見えません**。

### 4-5. チェーンに繋ぐ（spool まで）

ランタイムとチェーンの間には実際に橋がかかっていて、**ノードの spool までは通ります**。

```sh
# ランタイム側：node-context 形式でエクスポート
palw-lifecycle export --node-context ...

# チェーン側：検証して Object-v2 の正規バイト列を spool に入れる
misaka palw da enqueue --artifact <export.json> --spool-dir <絶対パス>
```

### 4-6. provider bond を登録する

ここで **よくある取り違え**があります。**PALW provider bond と DNS-finality の stake bond は別物**で、
必要額が6桁違います。

| | PALW provider bond | DNS-finality stake bond |
|---|---|---|
| 最低額 | **10 MSK** | testnet-10: 10 MSK / **testnet-200: 20,000,000 MSK** |
| 解除の遅延 | 6 epoch | 14日 + reorg horizon |
| 登録コマンド | `palw-payload provider-bond` → `palw-submit` | `kaspa-pq-validator bond` |

```sh
kaspa-pq-validator palw-payload provider-bond \
  --network testnet-200 --validator-key /abs/provider.seed \
  --operator-group-id <hash64> --runtime-class <hash64> \
  --capacity "<shape-id>=1" --reward-key-root <hash64> \
  --amount 10MSK --unbond-delay-epochs 6 --out /abs/provider-bond.borsh

kaspa-pq-validator palw-submit --network testnet-200 \
  --node-wrpc-borsh 127.0.0.1:27220 --validator-key /abs/provider.seed \
  --kind provider-bond --payload-file /abs/provider-bond.borsh
```

`--network` に指定できるのは `testnet-110` / `devnet-111` / `testnet-200` の3つだけです
（PALW が genesis-active なプリセット）。**`testnet-10` に provider の役割はありません。**

`testnet-200` には **DNS seeder がありません**。参加には `--addpeer` が必要です:

```sh
kaspad --testnet --netsuffix=200 --addpeer=95.111.236.186:26511 --utxoindex
```

---

## 5. なぜ今は報酬が出ないのか

ここが一番誤解されるところなので、はっきり書きます。

PALW には**独立した3つのレバー**があり、開いているのは1つめだけです。

| レバー | 何を決めるか | 出荷時の状態 |
|---|---|---|
| land（載せる） | コードが存在するか | ✅ 解放済み |
| **accept（受理する）** | `palw_algo4_accept` | ❌ **全6プリセットで `false`** |
| weight（重みを持つ） | `palw_compute_work_scale > 0` | ❌ `0` |

`palw_algo4_accept` が `false` の間、algo-4 ヘッダは `check_pow_algo_id` で拒否されます。
**GHOSTDAG より前、reachability より前、ヘッダ段のストア書き込みより前**です。algo-4 ヘッダは
Layer-0 のハッシュ床が免除されているため、このレバーが無いとヘッダ段のスパムに work ベースの
歯止めが無くなるからです。

そして、よくある誤解:

> ❌ 「バリデータが3人揃えば lane が開く」
> ✅ **3人目を bond しても開きません。** DNS-finality の floor（`min_active_validators = 3`、
> 各 20,000,000 MSK）は確かに存在する第二のゲートですが、**受理レバーはその上流**にあり、
> 意図的に閉じられています。解放条件は ADR-0040 §7.1.1 で「ゲートクラスの意味論」として
> 一度だけ定義されていて、ネットワークごとに切り替えるものではありません。

つまり、**今日発行した Receipt は再現可能なローカル成果物**です。チェーンはまだ1つも受理して
いませんし、プロバイダへの支払いも発生していません。

---

## 6. 自分で確かめる

信じる必要はありません。受理レバーは `params.rs` のコンパイル時定数なので読めばわかりますし、
第二のゲートとその効果はチェーンから読めます。

```sh
# bond されているバリデータ
misaka mtp validators   --network testnet-200 --rpc 127.0.0.1:27220
# 1 bond(s) on testnet-200 at daa 202879, 0 slashed

# そのバリデータが実際に何をしているか（ブロックから attestation を索引）
misaka mtp attestations --network testnet-200 --rpc 127.0.0.1:27220 --max-blocks 20000
# 0 row(s) = 0 distinct (validator, epoch) from 0 validator(s) ... over 20080 block(s)
```

同じ2つを `testnet-10` に対して実行すると対照的です — bond 28件（実効 active 27 / unbonding 1、
slash 0）に対し、2,562 行が 1,194 の distinct な `(validator, epoch)` に潰れ、**実際に attest して
いるのは6人**。**bond 済みと attest 中は別物**だ、というのがどちらのネットワークでも言えます。

2つの注意点（コマンド自身も出力します）:

- **「無い」は「無かった」の証明ではありません。** pruned ノードは pruning point より下を持たない
  ので、範囲内が空でも「ここに保持されていない」という意味にすぎません。
- **行数は参加回数ではありません。** DAG は同じ shard tx を複数ブロックに載せるため、
  `(validator_id, att_epoch)` で重複排除してから割合を計算してください。

---

## 7. 今すぐポイントが付くのは MTP です

PALW の報酬はまだですが、**Testnet Points（MTP）は今動いています**。対象は **`testnet-10` のみ**。

| | カテゴリ | 何で付くか |
|---|---|---|
| C1 | node | ウィンドウ内のノード稼働時間（地理分散 ×1.5 / バージョン新しさ ×1.2） |
| C1 | validator | ウィンドウ内の attestation 参加率（slash された週はその週を失う） |
| C2/C3/C4 | bug / verify / infra | レビュー後に手動で付与 |

C1 の両方とも、実際の `testnet-10` に対して end-to-end で計測済みです（node が 100 点、
attest しているバリデータが 30 epoch で 200 点）。どちらの台帳も `verify-epoch --facts` を通って
います — 採点を再実行してバイト比較する検証なので、**コードについての主張ではなく再現結果**です。

```sh
curl -s https://misakascan.com/mtp/v1/points/gh:<あなたのハンドル>
```

登録手順（鍵生成 → invitation 依頼 → オフライン署名 → 提出）は
[§8 of the participation guide](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet-participation.md#8-testnet-points-mtp)
にあります。

---

## 8. リンク集

| | |
|---|---|
| チェーン本体 | https://github.com/MISAKA-BTC/misakas |
| **PALW ランタイム（ここから始める）** | https://github.com/MISAKA-BTC/LLM-Validation |
| ランタイムのミラー（重み同梱） | https://huggingface.co/Misakachain/Qwen3.6-35B-A3B-PALW-runtime |
| 上流モデル Qwen3.6-35B-A3B | https://huggingface.co/huihui-ai/Huihui-Qwen3.6-35B-A3B-Claude-4.7-Opus-abliterated |
| エクスプローラ（現在 testnet-200） | https://misakascan.com |
| MTP ポイント API | https://misakascan.com/mtp/v1/points |
| 参加ガイド（英語・正本） | [docs/testnet-participation.md](https://github.com/MISAKA-BTC/misakas/blob/main/docs/testnet-participation.md) |
| PALW Receipt（英語・正本） | [docs/palw-llm-receipts.md](https://github.com/MISAKA-BTC/misakas/blob/main/docs/palw-llm-receipts.md) |
| バリデータ運用手順 | [docs/validator-runbook.md](https://github.com/MISAKA-BTC/misakas/blob/main/docs/validator-runbook.md) |
# 現行環境に関する注意

このページには旧ネットワーク・旧 provider CLI の手順が含まれます。現在の Testnet-11 Relaunch 5f では、まず [Testnet-11 Operator UI](Testnet-11-Operator-UI-JA) の Bond status と mining setup を使用してください。矛盾する場合は current `main` の `--help` と `docs/` が正です。

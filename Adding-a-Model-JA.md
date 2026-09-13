# モデルを追加する（整数ランタイム化 → クラス登録 → 配布）

**チェーンに登録できるのは整数アーティファクト（`.palwart` / `.palwq36`）だけです。** GGUF や
safetensors をそのまま登録する経路はありません。モデル追加者がやることは、順に **① 整数ランタイム
化 → ② クラス化（PR）→ ③ 配布（HF）→ ④ オンチェーン登録** の4つです。

英語の正本は
[docs/palw-model-onboarding-sdk.md](https://github.com/MISAKA-BTC/misakas/blob/main/docs/palw-model-onboarding-sdk.md)。
矛盾したらそちらと `--help` を正としてください。

---

## 0. 最初に理解しておくこと

### チェーンは「何であるか」だけを固定し、「どこにあるか」は持たない

オンチェーンの `ClassRegistered` が運ぶのは `class_id`（グラフの同一性）と `artifact_root`
（重みのダイジェスト）だけで、**URL は1バイトも載りません**。だから配布は完全にオフチェーンで、
Hugging Face でも自前サーバでも torrent でも構いません。ダイジェストが一致しさえすれば、
**誰からダウンロードしても安全**です。逆に言えば、置き場所を用意するのは追加者の仕事です。

### クラスはビルドに焼き込まれる（＝ PR が必要）

`class_id` はグラフ（`PalwShapeProfileV3`）から導出され、そのグラフはノードのバイナリの中の表
（`canonical_classes_v1`）にあります。登録・生産・裁定のすべてがその表を引くので、**表に無い
クラスは、登録もできなければ他人が裁定することもできません**。

これは制約ではなく、法廷が成立する条件そのものです。裁定とは「同じグラフを自分で実行して比べる」
ことなので、裁定者のビルドがそのグラフを知らなければ、誰もそのクラスの不正を証明できません。

したがってモデル追加は **misakas への PR → リリース → 各ノードが更新** を必ず経ます。
オンチェーン登録が permissionless（ADR-0054）なのは、その先の話です。

### 変換は bit 再現可能でなければならない

`convert.rs` が明言しています — *this function must be bit-reproducible*。2人が同じ
チェックポイントを変換したら、同じ `artifact_root` に着地しなければなりません。そのために

* RMS は `i64` で計算します（float の RMS には無い順序独立性を得るため）
* スケールは max ベースです（順序独立で、どの機械でも同一）

**これが「他人の `.palwart` をダウンロードして安全な唯一の理由」です。** 自分で変換し直して同じ
root に着地しなければ、それは同じモデルではありません。

---

## 1. 整数ランタイム化（変換）

入力は家系ごとに違います。**GGUF からとは限りません。**

| 変換器 | 入力 | 出力 |
|---|---|---|
| `qwen25-convert <dir>` | **safetensors** — `model.safetensors` + `config.json` + `tokenizer.json`（HF の生チェックポイント） | `.palwart` |
| `qwen36-convert --gguf FILE` | **GGUF**（`--url` でストリーミング取得も可） | `.palwq36` |

```bash
cargo build --release -p misaka-palw-base0 --bin qwen25-convert

./target/release/qwen25-convert /path/to/Qwen2.5-1.5B-Instruct \
  --a16 --out qwen25-1.5b-a16.palwart
```

変換器は class id・アーティファクトのサイズ・bias coverage・順伝播の深さ健全性を印字します。
**この class id を控えてください。** 以降すべての工程がこの値で回ります。

> **トークナイザはアーティファクトに入りません。** `.palwart` が持つのは
> `tokenizer_commitment`（トークン ID が何を意味するかのコミットメント）だけで、ファイル本体は
> 運用者が別に用意します。コンセンサスはトークナイザを走らせないので、必要なのは「全員が同じものを
> 使った」という事実だけだからです。

---

## 2. クラス化（misakas への PR）

**既知系列の新しいチェックポイントなら、SDK のコード変更は不要です。クラスはデータです。**

1. **geometry を定数として凍結** — 家系の profile モジュール
   （`palw_qwen25_profile` / `palw_qwen36_profile` …）の隣に置きます。
   後から動かすと、**チェーンが既に登録したクラスの名前が黙って変わります**。だから名前付き定数です。

2. **表に行を追加** — `misaka_palw_base0::classes` の `canonical_classes_v1`（dense コンテナ）
   または `qwen36_canonical_classes_v1`（mmap 階層）。兄弟を分ける軸の**次の未使用の段**を取ります。
   A16 family は `n_ctx` が軸で、**`n_ctx = 17` は焼失済み**です（表自身のコメントに理由があります）。

3. **`cargo test -p misaka-palw-sdk`** — conformance battery が新しい行を自動で覆います。
   profile の検証、参照が後ろ向きであること、両方の coverage gate、canonical job の計数と最悪
   ケース適合、court cost の導出、台帳全体での class id 一意性。
   **ここが赤いなら、それは法廷が裁定できないクラスです。チェーンに触れる前に直してください。**

4. **PR を出す** — マージされてリリースに乗り、各ノードが更新して初めて、そのクラスは
   ネットワークにとって存在します。

新しいアーキテクチャ（新家系）の場合だけ、profile builder・engine・コンテナ・変換器の実装が
要ります。ただし**統合は `PalwModelLineageV1` の impl 1つ**に閉じており、
`misaka-palw-sdk/src/lineages/dense.rs` と `qwen36.rs` が実例です。

---

## 3. チェーンに触れる前のドライラン

**ノードも鍵もコインも不要です。**

```bash
palw-class inspect   --network testnet-11 /path/to/artifact
palw-class preflight --network testnet-11 /path/to/artifact --model-id <model-id>
```

* `inspect` — このファイルがどのクラスと、どの root で対応するか。**なぜ他のクラスではないか**も出ます
* `preflight` — 実際の受理ゲート（`verify_class_admission_v2`）をそのネットワークの bundle に対して
  走らせます。genesis 時点の静的な視界なので稼働中チェーンはもっとクラスを持ちますが、
  **ここで拒否されるならチェーンも拒否します**。手数料を1円も払う前に分かります

---

## 4. 配布（Hugging Face）

チェーンは URL を持たないので、置き場所は追加者が用意します。HF が既定の導線です。

### 4-1. リポジトリを作って上げる

```bash
huggingface-cli repo create <you>/<Model>-PALW-A16-runtime --type model
huggingface-cli upload <you>/<Model>-PALW-A16-runtime \
  qwen25-1.5b-a16.palwart palw-runtime/qwen25-1.5b-a16.palwart
```

**サブディレクトリに置く場合、リポジトリ内パスとファイル名は別の文字列です。** 混同すると 404 を
ダウンロードすることになります。

### 4-2. モデルカードに「検証できる4点」を必ず書く

ダウンロードした人が**あなたを信用せずに**確かめられる形にします。

```markdown
| | |
|---|---|
| class id        | `99bf87af…`（128 hex 全桁） |
| artifact_root   | `c00faa48…`（128 hex 全桁） |
| ファイルの sha256 | `a8c4e53e…` |
| サイズ           | `1795427276` bytes ちょうど |
| 元チェックポイント | `Qwen/Qwen2.5-1.5B-Instruct` @ `<commit>` |
| 再現コマンド      | `qwen25-convert <dir> --a16 --out <file>` |
| 対象ネットワーク   | testnet-11（fingerprint `5ccdd684…`） |
```

**sha256 は「落としたものが壊れていないか」、`artifact_root` は「それがチェーンの言うクラスか」**
を答えます。別の問いなので両方載せてください。HF の LFS オブジェクト ID はファイルの sha256 その
ものなので、追加の計算は要りません。

---

## 5. オンチェーン登録

**アーティファクトを持つノードから**、bond 済みの鍵で:

```bash
kaspad --testnet --netsuffix=11 \
  --palw-class-artifact /path/to/artifact \
  --palw-register-class "<model-id>" \
  --palw-producer-key <bond key> \
  --palw-producer-bond <txid:index> \
  --palw-fee-outpoint <txid:index>
```

ノードの登録ループは SDK の同じ経路を通り、**LIVE の terms を読み**、known-weights 規則と兄弟
フィルタを適用し、署名も資金投入もする前にもう一度 admission preflight を走らせます。

### 登録で必ず踏む落とし穴

* **`--palw-fee-outpoint` に資金が要ります。** coinbase は成熟に 600 DAA かかるので、
  `misaka wallet utxo list` が `first matures at daa N` と言う N まで待ちます
* **`initial_target` は登録者が選べません** — 参入クラスは床クラスの**その瞬間の**ターゲットで
  始まります。ノードは提出の瞬間にオブジェクトを組み直すので、受け claim の掃引で提出が数十分
  遅れてもレースになりません（古いビルドではここで**黙って落ちます**）
* **share は最小許可値（1‰）から**です。ADR-0049 Decision H。育て方は §6
* **mempool の受理は チェーンの受理ではありません。** 登録が実際に載ったかは、ノードを
  `--palw-dump-classes` 付きで起動して自分のクラス id が出るか確認してください

---

## 5.5 パネルは「そのクラスを宣言した bond」からしか引かれません

**「登録したのに claim が certify しない」ときは、ほぼここです。**

claim ごとにパネルが**5席**引かれ、**quorum は 3** です。ただし抽選はクラス盲目では**ありません**:

```rust
if candidate.bond_status != BondStatus::Active
    || candidate.class_frozen
    || candidate.runtime_class_id != *execution_class_id   // ← ここ
    || candidate.validator_id == *executor_id              // 執行者は自分の claim を裁けない
{
    continue;   // 適格から外れる
}
```

**席になれるのは、そのクラスを実行すると capability 宣言した bond だけ**です（ADR-0034、専用
サブネットワークの宣言トランザクション）。宣言は anchor 時点で live で、宣言ブロックが anchor の
祖先である必要があります。

### だから要件はこうなります

* **ネットワーク全体に配布する必要はありません。** 無関係なノードは抽選対象にすら入りません
* 必要なのは **そのクラスを宣言した bond が、執行者を除いて5つ以上**あること
* 同一 bond・同一 operator は重複排除されるので、**5つは実質的に5者**です
* 宣言者が足りなければパネルが組めず、claim は `ReceiptTimeout` で消えます

つまり**巨大モデルでも「不可能」ではなく、「そのモデルを実際に載せて宣言した席を5つ用意する」
という具体的な調達問題**です。1TB 級のモデルなら自分で5台立てるか、協力者を5者集める話になります。

### `Incapable` はどこで効くか

宣言したのに実際には実行できない席（アーティファクトを消した、ビルドが古い）は `Incapable` を
出します。そして

> `Incapable` は quorum の**どちら側にも数えられません**。

5席中3席が `Incapable` なら両方の quorum が到達不能になり、claim は消えます。**宣言は
「持っている」という主張であって、持っていることの証明ではありません** — 宣言したまま実体を
失った席は、あなたの claim を殺します。

> 床（BASE-0）だけは `Incapable` を主張できません。純 Rust で全ノードが実行できるので、
> 「床を実行できない」は正直なノードが言えない事実だからです。床を人質にした停止攻撃を構造的に
> 封じる例外です。

もう一つ、正直に書いておきます。**現状パネル席には報酬がありません**（`palw_credit` は全 preset で
`None`、ブロックの carve は worker に出ます）。答えると下振れだけがあり上振れが無いので、自分の
損得だけを最大化する席は何も出しません。あなたのクラスを裁定してくれる席は、**善意で動いている**
ノードです。5者を集めるときは、この事実を伝えたうえで頼んでください。

---

## 6. miner に広げる（share を育てる）

登録しただけでは 1‰ です。**share を動かすのは生産量であって、宣伝でも検証者の数でもありません。**

```
成長:  produced >= budget  → share += max(1‰, share × 250‰/1000)
減衰:  produced == 0       → share -= max(1‰, share × 250‰/1000)
```

* **伸びる条件は「そのクラスの share が許すブロックを全部作った」こと。** 予算を埋め切った＝
  share が制約になっていた、という申告です
* マイナーが集まる → 予算上限まで生産 → **毎 epoch 25% ずつ** share が伸びます
* 誰も掘らなくなると同じ歩幅で床へ返ります。**成長と減衰は対称**です
* 床は必ず 500‰ を保持します（liveness 保証役なので枯渇させない）。したがって
  **参入クラス群が取り合えるのは最大 500‰** です

誰も提出しない・誰も署名しない導出規則なので、**偽造する対象も、買収する相手も、失うと表が凍る鍵も
ありません**（ADR-0054）。

### 実際に miner に届けるために追加者がやること

チェーンは配布を手伝ってくれません。**導線は追加者が敷きます。**

1. **HF の URL とダイジェストを公開する**（§4-2 の表）
2. **この Wiki のクラス一覧に行を足す**（この下）。ノード運用者が最初に見る場所です
3. **リリースノートに載せる** — クラスはビルドに焼き込まれるので、そもそも
   「どのリリースから使えるか」が運用者の第一の問いです
4. **MISAKA Studio のカタログに行を追加する PR** — Studio はカタログからダウンロードと
   ダイジェスト検証まで面倒を見るので、**GUI 利用者にとっては事実上ここが唯一の導線**です

---

## 7. 現在登録されているクラス（testnet-11 / Relaunch 4）

| クラス | 種別 | 入手 |
|---|---|---|
| **PALW-BASE-0** | 床（liveness） | **ダウンロード不要** — 全ノードが seed から導出します |
| **PALW-QWEN36** | Qwen3.6-abliterated-35B-A3B | GGUF から `qwen36-convert`、または公開 `.palwq36` |
| **Qwen3.5-2B** | dense（qwen36 系列） | 同上 |

* 床は GPU もダウンロードも要りません。**何も持っていない機械でもブロックを作れる**のが床の役割です
* `Qwen/Qwen2.5-1.5B/graph-v2` は表にありますが、**チェーンへの登録は別の行為**です。
  表にあること＝登録済み、ではありません

---

## 8. よくある誤解

**「GGUF を上げれば追加できる」** — できません。登録できるのは整数アーティファクトだけです。

**「HF に上げればマイナーが使い始める」** — 使えません。クラスがビルドに無ければ、ノードは
登録も生産も裁定もできません。**PR が先、配布は後**です。

**「同じモデルなら同じクラス」** — 違います。**クラスはそのグラフです。** `n_ctx` を変えても、
量子化の narrowing を1つ宣言し直しても、それは別の class id です。実例として
`Qwen/Qwen2.5-1.5B` と `Qwen/Qwen2.5-1.5B/graph-v2` は同じ重み・同じ `artifact_root` を持ちながら
**別のクラス**です（v1 のグラフが engine の行う requant を宣言しておらず、step leg を commit
できなかったため）。

**「既知の重みを別名で登録できる」** — できません。known-weights 規則が拒否します。既知の重みは
自分のクラスに仕えるべきで、新しい id を探しているのは未知の重みだけです。

---

## 9. 用語

| 語 | 意味 |
|---|---|
| `class_id` | グラフ（`PalwShapeProfileV3`）の id。**クラスの同一性そのもの** |
| `artifact_root` | 重みのダイジェスト。チェーンが pin する |
| `.palwart` / `.palwq36` | 整数アーティファクト（dense / mmap 階層） |
| canonical job | そのクラスが対価を計算される基準ジョブ `(prefill, decode)` |
| share (‰) | そのクラスに割り当てられたブロック cadence の取り分 |
| 床 (BASE-0) | モデル不要の liveness クラス。share の貯水池でもある |
# 現行環境に関する注意

クラス登録・producer の現行手順は current `main` の [Testnet-11 Operator UI](Testnet-11-Operator-UI-JA) とリポジトリの docs を正本としてください。本文中の過去 Relaunch 名、fingerprint、CLI オプションは現行値として再利用しないでください。

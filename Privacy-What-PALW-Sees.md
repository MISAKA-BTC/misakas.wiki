# PALW はあなたの入力と出力をどこまで見るか

PALW（algo-4、AI 計算レーン）に推論を通したとき、**あなたのプロンプトと生成結果を誰が読めるのか**をコードに沿って書きます。

要点を先に3行で:

> 1. **チェーンにも DA にも公開 receipt にも、入出力の中身は一切載りません。** 載るのは commitment（ハッシュ）だけです。
> 2. **ただし「検証あり」モードを選ぶと、割り当てられたレプリカ提供者に、復元可能な形でプロンプトが渡ります。** k=2 二重実行は「同じ入力を別の人がもう一度回す」ことなので、これは仕組み上避けられません。
> 3. **自動削除はありません。** 保持と削除は各自の運用責任です。プロトコルには保持期限も削除命令もありません。

「検証者だけが見て、あとは消える」と説明されることがありますが、**後半は事実ではありません**。消す仕組みは存在しないので、そのつもりで運用してください。

---

## 1. 3つのモードと、誰が見るか

送信するメッセージごとに privacy/mint モードを選びます。**モードは送信前に確定します**（生成結果を見てから選べると、都合のいいものだけ mint する grinding ができてしまうため）。

| モード | 端末の外に出るか | プロンプト/出力を読めるのは | 報酬 |
|---|---|---|---|
| `local_only` | **出ない** | あなただけ | 無し |
| `verified_no_mint` | 出る | あなた + **割り当てられたレプリカ提供者** | 無し |
| `palw_mint` | 出る | あなた + **割り当てられたレプリカ提供者** | 有り |

`local_only` が外に出ないことは、書き忘れではなく**構造で担保**されています。`local_only` の turn はレプリカパイプラインに遷移しようとした時点で拒否され（`store.rs`: `turn ... is local_only — it can never enter the replica pipeline`）、`local_only_turns_never_leave_the_device` というテストがそれを固定しています。

**秘密にしたい内容は `local_only` を選んでください。** 検証も報酬も付きませんが、それが「誰にも渡さない」の対価です。

---

## 2. レプリカ提供者には何が渡るか（ここが本題）

`verified_no_mint` / `palw_mint` を選ぶと、あなたの turn は k=2 の二重実行に入ります。B 側の提供者は**同じ入力でもう一度推論を回して、結果が一致するか**を見ます。そのために B 側へ送られる割り当ては、こういう形です（ランタイム側 `palw-gateway/src/coordinator.rs`）:

```rust
pub struct ReplicaAssignment {
    pub job_id: String,
    pub prompt_ids: Vec<u32>,   // ← あなたのプロンプトのトークンID列
    pub max_new: u32,
    pub deadline_unix_ms: i64,
}
```

`prompt_ids` は**プロンプトのトークンID列**です。トークナイザは pin されて公開されているので、**トークンIDは元の文章に戻せます**。ハッシュでも暗号文でもありません。

そして B 側は同じ入力から**同じ出力を自分で生成します**。つまり:

> `verified_no_mint` / `palw_mint` を選んだ時点で、**割り当てられたレプリカ提供者はあなたのプロンプトと生成結果の両方を平文で持ちます。**

この相手は、あなたが選んだ人でも、審査された監査人でもありません。**bond を積んだネットワーク参加者の誰か**です。「検証者だけ」という言い方が誤解を招くのはここで、実態は「**もう一人の一般参加者**」です。

比較として B 側から返ってくるのは `output_root`（ハッシュ）だけですが、それは B が中身を知らないという意味ではありません。B は中身から root を計算しているので、当然中身を持っています。

---

## 3. チェーンと DA には何が載るか

ここは逆に、**設計としてはっきり中身を排除しています。**

公開リーフ（`consensus/core/src/palw.rs` の `PalwPublicLeafV1`）のコメントがそのまま答えです:

> *One public leaf descriptor — everything a validator needs to state-lookup a ticket, **with NO prompt/output/receipt body**.*

リーフが持つのは `output_commitment` / `canonical_gemm_trace_root` / `operation_schedule_commitment` といった **64バイトの commitment** だけです。

DA オブジェクト（`consensus/core/src/palw/da.rs` の `PalwReceiptDaObjectV1`）も同じで、中身は2つの実行 receipt・突合レコード・セッション認可（署名）です。receipt 自体（`ReplicaExecutionReceiptV1`）のフィールドも全部 commitment と署名で、プロンプトや出力の本文フィールドは存在しません。

つまり **P2P で DA を取得できる第三者や、チェーンを読むだけの人が、あなたの入出力を見ることはありません。** ブロックエクスプローラからも出てきません。

---

## 4. ローカルに残る receipt ファイル

receipt を発行すると、手元に5つのファイルが出ます。プライバシー上の区別はこうです（ランタイム側 `docs/security-model.md` の Privacy rules）:

| ファイル | 権限 | 入出力の中身 |
|---|---|---|
| `<id>.palw`（公開エンベロープ） | 0644 | **含まない** |
| `<id>.json`（公開メタデータ） | 0644 | **含まない** |
| `<id>.palw.bundle` | 0600 | **暗号化して含む**（XChaCha20-Poly1305） |
| `palw-state.sqlite3` | 0600 | ローカル状態 |

公開側から明示的に除外されているのは、プロンプト、生の出力、プロンプト/生成トークンID、owner public key、output nonce、owner salt、秘密鍵、accumulator 全体です。CLI は書き出す前に prompt/token/key/nonce/salt のスキャンを通します。

プロンプト/生成トークンID・stop reason・owner salt・署名者レコードは **暗号化された private セクションだけ**に入ります。復号できるのは **audit key を持っている人だけ**で、この鍵はあなたが自分の手元で作るもの（`openssl rand 32`、0600）です。**第三者に配られる鍵ではありません。**

なお CLI は `--prompt-stdin` 必須で、`--prompt TEXT` は廃止されています。プロンプトが argv・シェル履歴・ps 出力・エラーメッセージに漏れないようにするためです。

---

## 5. 削除について（自動削除はありません）

はっきり書きます。**PALW には自動削除の仕組みがありません。**

ランタイムのセキュリティモデルにそのまま書いてあります:

> *audit key の rotation/backup、bundle/opening の retention/deletion は caller の運用責任で、この crate に自動 retention policy はない。*

具体的には:

- **手元の bundle / opening** — 消えません。あなたが消すまで残ります。
- **レプリカ提供者が受け取ったプロンプト** — プロトコルに削除を強制する手段はありません。相手が何を保存するかは相手次第です。
- **チェーン上の DA オブジェクト** — GC はありますが（`PalwDaObjectGcStatsV1`）、これが消しているのは commitment と receipt のオブジェクトで、**あなたの入出力ではありません**（そもそも入っていません）。

したがって「一定期間後に消えるから安心」という運用設計はできません。**渡した先に残り続ける前提**で、モードを選んでください。

---

## 6. 正直な限界

- **同一ユーザー権限のデバッガ・プロセスメモリ読み取り・悪意あるホストカーネル**からは、ローカルの opening を守れません。ローカルパイプとプロセスメモリは *trusted privacy boundary* として扱っています（信頼している、という意味であって、防御できるという意味ではありません）。
- デバッグ QA で `--emit-output-bytes` を有効にしたストリームを**公開ログに流してはいけません**。通常の receipt 実行では復号済み出力バイトは IPC 結果にも入りませんが、この明示フラグは例外です。
- receipt は TEE でも ZK 証明でもありません。プライバシーの保証は暗号化とモード選択によるもので、「物理的に読めない」という種類のものではありません。証明の限界そのものについては [`docs/palw-llm-receipts.md`](https://github.com/MISAKA-BTC/misakas/blob/main/docs/palw-llm-receipts.md) を参照してください。

---

## まとめ

| 知りたいこと | 答え |
|---|---|
| チェーンに私の会話が載る？ | **載りません**（commitment のみ） |
| DA を取れる第三者に見える？ | **見えません** |
| エクスプローラに出る？ | **出ません** |
| レプリカ提供者に見える？ | **`verified_no_mint` / `palw_mint` なら見えます**（平文相当） |
| 誰にも見せない方法は？ | **`local_only`**（検証・報酬なし） |
| 一定期間で消える？ | **消えません**（自動 retention policy なし） |

---

### 関連

- [Beacon と Attestation](Beacon-and-Attestation) — PALW レーンが開く条件
- [`docs/palw-llm-receipts.md`](https://github.com/MISAKA-BTC/misakas/blob/main/docs/palw-llm-receipts.md) — receipt が何を証明し、何を証明しないか
- [`docs/palw-da-object-v2-operations.md`](https://github.com/MISAKA-BTC/misakas/blob/main/docs/palw-da-object-v2-operations.md) — DA の取り込み境界

> この記事の根拠は、チェーン側が本リポジトリの `consensus/core/src/palw.rs` / `consensus/core/src/palw/da.rs`、ランタイム側が PALW runtime リポジトリの `palw-gateway/src/{coordinator,events,store,worker}.rs` と `docs/security-model.md` です。矛盾を見つけたらコードを正としてこの記事を直してください。

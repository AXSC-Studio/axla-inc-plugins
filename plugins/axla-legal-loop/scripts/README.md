# legal（redline-contract）：相手の雛形に、変更履歴とコメントで修正案を入れる道具

契約のループ（[specs/legal-001-run-contract-loop.md](../specs/legal-001-run-contract-loop.md)）の中間ループで、相手から届いた .docx に Axla の修正を **変更履歴（w:ins／w:del）** として入れ、修正ごとの理由を **Word のコメント** として付けるための道具です。

- 道具（このフォルダ）は汎用。**契約ごとのデータ（changes JSON・本文・相手の名前）は git に入れない**。利用側のリポジトリの `loop/legal/contracts/<契約 ID>/Redline Data.json` に置く。
- 作った .docx を Google ドキュメントに取り込むと、変更履歴は「提案」、コメントは「コメント」になる。

## 中身

| ファイル | 役割 |
|---|---|
| `redline.py` | changes JSON の `changes` を、変更履歴として `word/document.xml` に入れる。Google ドキュメントから書き出した雛形の空の包み（`goog_rdk`）は先に外す（文字は変えない）。新しい ID がもとの ID とぶつかるときは、書く前に止まる |
| `add_comments.py` | changes JSON の `comments` を、Word のコメントとして入れる（標準ライブラリだけ。外の部品を使わない） |
| `validate_docx.py` | 展開済みか .docx の形式を確かめる（XML・関係づけ・コメントの対応・変更履歴の ID） |
| `check_draft.py` | Gmail の下書き（送った後は送信済みのメール）を調べる。HTML の `<img>`、画像のパーツ、添付の数、修正点が make_reply.py の出力どおりかを見て、違えば止まる |
| `intake_ppap.py` | パスワード付き zip（PPAP）で届いた契約書を展開する。パスワードは標準入力か入力欄で受け、表示も保存もしない（引数にしない）。中身が .docx 1つでなければ止まる |
| `make_clean.py` | 相手に送る**清書**の .docx を作る。変更をすべて反映し、コメント・作成者などの情報・付随の情報（customXml・サムネイル・テンプレートのパス・文書の変数・rsid）を消す。本文・ヘッダー・フッター・脚注まで、清書になっているかを自分で確かめてから圧縮する。通らなければ清書を作らない。**相手に送るのは清書、社内の gdoc は履歴付き** |
| `accept.py` | 変更履歴をすべて承諾した版にする（本文・ヘッダー・フッター・脚注。移動と書式の変更履歴も）。全部を作り直せてから書く |
| `view.py` | 本文を段落ごとに表示する（`redline`／`changed`／`accept`） |
| `make_reply.py` | 相手への返信メールの本文（プレーンテキストと HTML）を、changes JSON から作る。修正点の理由は、契約書の相手向けコメントの文をそのまま使う。**メール本文の修正点は、この道具で作る。手で書かない** |
| `resolve_comments.py` | gdoc の開いているコメントを「解決済み」にする（消さない）。標準の流れでは使わない（gdoc は最後に1回だけ作るため）。前からある gdoc を直すときだけ |
| `make_loop_log.py` | Loop Log を gdoc にしていたときの道具（JSON から HTML を作る）。いまの Loop Log は `loop/legal/contracts/<契約 ID>/loop-log.md` に直接書くので、付録（境目の版と最新の直しの違う段落）を作りたいときだけ使う |
| `gate.py` | 契約ごとのゲートの記録（`$C/gate.json`）を読み書きする。入口で相手の宛先・スレッド・メッセージを登録する（`watch`）。Hook（`hooks/guard.py`）はこの記録で、送信・下書き・LEGAL.md の書き換えなどを止める（[docs/guardrails.md](../docs/guardrails.md)） |
| `budget.py` | 予算（回数・日数・トークン・時間の上限）。上限は利用側の `loop/legal/budget.json`（無ければ「上限なし」）。`cycle` で内側のループの周回を数え、`check` が予算切れなら終了コード 3 で止まる |
| `check_refs.py` | 承諾後の本文で、条・項の参照（第N条・第N条第M項・前条・前項）の指す先があるかを機械で確かめる。誤りは【致命的】として、検証役と同じ形で出す |
| `count_findings.py` | 検証役の出力から【致命的】【重要】【軽微】の数を数え直し、合否を出す（致命的があれば終了コード 1、件数が合わなければ 2） |
| `outer_loop.py` | 外側のループ：Loop Log の「学び」を集める（`collect`）、LEGAL.md の世代を上げる（`bump`。`legal-outer/` のブランチだけ） |
| `tests/` | 作り話の契約書で、道具と柵が止める例と通る例を確かめるテスト |
| `loop.py` | 入口の道具。契約の記録（gate.json・Redline Data.json）から、いまどの段階かを読み、次の1歩（どの部品か、人を待つか）を決める。`next <記録フォルダ>`・`list` |
| `apps-script/notify_reply.gs` | 入口の自動検知（試運転）。Gmail のラベル「Legal/返信あり」のスレッドを1分ごとに見つけ、クラウドの見張りタスクを起こす（本文はスレッド ID だけ）。くわしくは specs/legal-001 の「入口の自動検知（試運転）」 |

## 準備

ふだんは `/axla-legal-loop:loop` を使う。入口の道具（`loop.py`）が次の1歩を決め、部品のスキルがこの手順の該当の所だけを使う。この節から下は、その中身と、手で動かすときのための説明。

**道具のフォルダ `T`**：`${CLAUDE_PLUGIN_ROOT}` は、スキルの中では置き換わるが、Claude が Bash で動かすコマンドの中では**置き換わらない**（Issue #26）。スキル（SKILL.md）に表示された道具のフォルダの絶対パスを `T` に入れる。人が手で動かすときは、`/plugin` の画面でプラグインの場所を見る。

```bash
T=<道具のフォルダの絶対パス>        # 例：SKILL.md に出ている …/axla-legal-loop/<版>/scripts
```

- 道具は **Python 3.13 の標準ライブラリだけ**で動く（Issue #8・#9）。venv も、ほかのスキルの部品も要らない。

- 契約ごとの記録（changes JSON の `Redline Data.json`、`loop-log.md`）は、利用側のリポジトリの `loop/legal/contracts/<契約 ID>/` に置く（git に入れない。使う側のリポジトリの .gitignore に `loop/legal/contracts/` の1行が要る。無ければ gate.py を使う道具が書く前に止まる）。下の `C` がこのフォルダ。
- .docx を展開したり作ったりする作業フォルダ `W` は、scratchpad など使い捨ての場所でよい。最後に残すもの（JSON・Loop Log）は `C` に置き、scratchpad だけに残さない。
- 外から来た .docx は信用しないデータとして扱う。展開は `zipfile` で行い（`unzip` は使わない）、スクリプトはパスを引数で渡して `python -I` で動かす。

### コメントと形式の検査（外の部品を使わない）

- コメントは `add_comments.py` が、Word の決まり（OOXML）どおりに `word/comments.xml`・関係づけ・Content_Types の登録・本文の印を書く。以前は docx スキルの `comment.py` を呼んでいたが、出どころとライセンスがはっきりせず、版も固定できないので、自前で書き直した（Issue #8）。Google ドキュメントに取り込んでも、コメントと作成者名が残ることを確かめてある（2026-11-23）。
- 形式の検査は `validate_docx.py`（XML として読めるか、関係づけの指す先、コメントの印と本体の対応、変更履歴の ID の重なり）。

## 実行の順番

標準の流れ（specs/legal-001 の「標準の流れ」）：内側のループは手元の .docx で回し、通ったら社内用の gdoc を1回だけ作って、代表の「最終 OK」を待つ。清書（手順 9 の make_clean.py）・PDF の目視（最終 OK のあとに1回だけ）・返信の下書き（手順 10〜11）は、最終 OK のあとで行う。

```bash
T=<道具のフォルダの絶対パス>       # 上の「準備」。作業は利用側のリポジトリで行う
W=<作業フォルダ>                 # 使い捨て（展開・作った .docx）
C=loop/legal/contracts/<契約 ID>      # 記録（Redline Data.json・loop-log.md）。git に入れない

# 0. 入口で1回：相手の宛先と、届いたメールのスレッド・メッセージを登録する（Hook がこれで相手へのメールを見分ける）
python3 -I $T/gate.py watch $C --to <相手のアドレス> --thread <threadId> --message <messageId>

# 1. 原本を展開する（Drive の <契約フォルダ名>_vX.1.0_<相手> Original.docx）
python3 -I -c "import sys,zipfile; zipfile.ZipFile(sys.argv[1]).extractall(sys.argv[2])" $W/original.docx $W/work
rm -rf "$W/work/[trash]"        # どこからも参照されていない古い部品があれば消す

# 2. 段落の ID を調べて、changes JSON を書く（view.py や、下の「段落の ID の調べ方」）

# 3. 変更履歴を入れる
python3 -I $T/redline.py $W/work "$C/Redline Data.json"            # 作成者は JSON の "author"（--author で上書きできる）

# 4. コメントを入れる（作成者・頭文字は JSON か config.json から。コメントの ID は既存の最大＋1 から）
python3 -I $T/add_comments.py $W/work "$C/Redline Data.json"

# 5. 再圧縮して、形式を検査する
python3 -I $T/validate_docx.py $W/work
(cd $W/work && zip -qXrDy ../redline.docx .)

#    内側のループを1周回すたびに数える（その送付の中＝Y が同じ間で数える）。予算切れなら終了コード 3 → 司令塔に上げる
#    合否は、検証役の出力（$W/review-*.md に保存）を道具で数え直して決める
#    条・項の参照は機械でも確かめる（誤りは必ず致命的）
python3 -I $T/check_refs.py $W/work --out $W/review-refs.md
python3 -I $T/count_findings.py $W/review-*.md
python3 -I $T/budget.py cycle $C --version vX.Y.Z && python3 -I $T/budget.py check $C

# 6. 確認する：変更のある段落と、承諾後の本文
python3 -I $T/view.py $W/work changed
python3 -I $T/view.py $W/work accept > $W/accepted.txt   # 最後に検証した直しの本文と突き合わせる

# 7. 内側のループが通ったら、社内用の gdoc を1回だけ作る（Issue #33。gcloud は使わない）。
#    Google ドライブのつながりの create_file で、$W/redline.docx を Drive の契約フォルダに Google ドキュメントとして作る。
#    名前は <契約フォルダ名>_vX.Y.Z_<自社名> Comments。前に作った同じ版の gdoc があれば、ゴミ箱に移す（リンクは変わる）。
python3 -I $T/gate.py mark $C gdoc --id <作った gdoc の ID>

# 8. gdoc を開き、提案と開いているコメントの数が changes JSON の comments の数と同じことを確かめる。
#    代表に gdoc のリンクと「何を変えたか」を3行で知らせて止まる。代表が「最終 OK」と言ったら：
python3 -I $T/gate.py mark $C approval

# 9. specs/legal-001 の「送る前のゲート」を通す（文書のプロパティ・社内向けの混入・承諾後の本文・添付名）。
#    相手に送るのは清書。redline.docx（履歴付き）は社内用の gdoc に取り込むだけにする
#    1つのコマンドで、反映・コメント外し・情報消し・検査・圧縮までする。検査に通らなければ終了コード 1 で止まり、
#    clean.docx は残らない（前からあったものも消す）。$W/work は書き換えない。手で zip しない
#    --record を付けると gate.json に記録され、これが無いと Hook は返信の下書きを作らせない
python3 -I $T/make_clean.py $W/work --out $W/clean.docx --date <changes JSON の date> --record $C
#    清書を PDF に書き出して目で確かめる（下線の残り・署名欄の折れ）。通ったら、clean.docx を
#    <契約フォルダ名>_vX.Y.Z_<自社名> Comments.docx として契約フォルダに置く

# 10. 返信メールの本文を作る（手で書かない）。下書きは、相手のメールのスレッドの中に作り、添付は代表が付ける
#    --record で reply.txt の写しを $C に置く（Hook が下書きの検査で使う）
python3 -I $T/make_reply.py "$C/Redline Data.json" --out-text $W/reply.txt --out-html $W/reply.html --record $C
#    下書き：create_draft（replyToMessageId・body＝reply.txt・htmlBody＝reply.html・添付なし）のあと、
#    すぐ同じ下書きを update_draft（htmlBody＝reply.html・body＝reply.txt）。reply.html の最後の短い引用の枠があるので、
#    相手のメールの引用（画像入り）は付き直らず、スレッドの中の返信のまま画像が消える（Issue #12、2026-11-23 に確かめた）

# 11. 送る前のゲート（下書き）：下書きを作ったら、Gmail のつながりの get_draft を messageFormat=RAW で呼ぶ。
#    Hook がその結果をその場で検査し、gate.json に記録する（ファイルに写す手間は要らない。Issue #34）。
#    手で走らせるときは、結果を保存したファイルで：
#    --record を付けると gate.json に記録される。下書きを作ったあと、これが OK になるまで Hook はターンを終わらせない
python3 -I $T/check_draft.py <get_draft の結果のファイル> --expect-attachments 0 --reply $W/reply.txt --record $C
#    返信の下書きには、コネクタが相手のメールを引用として足し、その中の署名ロゴやボタンの画像（<img>）も入る。
#    送ると Gmail がそれを添付に変え、相手に意味のない画像が届く。引用の枠の無い本文で差し替えると引用は付き直るが、
#    reply.html（引用の枠つき）で update_draft すれば付き直らない。
#    → それでも <img> や画像のパーツが残っていたら、代表に「Gmail の画面で引用部分を消してから、清書を添付する」と頼む。
#    代表が添付を付けて引用を消したら、送る直前にもう一度：--expect-attachments 1（契約書の1つだけ）で OK になること

# 12. 送った後の確認：送信済みのメッセージ（get_message の RAW）を同じ道具で調べる
python3 -I $T/check_draft.py <get_message の結果のファイル> --expect-attachments 1 --reply $W/reply.txt
#    添付が契約書の1つだけ、画像のパーツ 0 であること。違えば INCIDENT（specs/legal-001 の「柵：INCIDENT → 柵を1つ足す」）
```

- 取り込む前の版は、Drive の版の履歴に残る。戻すときは、前の版の .docx をもう一度取り込む。
- 相手に送る .docx は清書（`clean.docx`）。変更履歴とコメントはなく、何を直したか・理由はメール本文（make_reply.py）で伝える。`<契約フォルダ名>_vX.Y.Z_<自社名> Comments.docx` という名前で、Drive の契約フォルダに変換なしで置く（送った版の記録。N は相手との境目をまたいだ回数。specs/legal-001 の「版の決まり」）。Gmail の添付名は 120 文字までなので、長いときは役割名を短くする。

### 段落の ID の調べ方

```bash
python3 -I - "$W/work/word/document.xml" <<'EOF'
import re, sys
x = open(sys.argv[1], encoding='utf-8').read()
for p in re.findall(r'<w:p\b[^>]*?(?:/>|>.*?</w:p>)', x, flags=re.S):
    pid = re.search(r'w14:paraId="([^"]+)"', p)
    t = ''.join(re.findall(r'<w:t[^>]*>([^<]*)<', p))
    if pid: print(pid.group(1), t[:40])
EOF
```

署名欄が表になっていることがある（左に甲・乙、右に住所と名前）。右の欄の空の段落を `insert_before` の `anchor` にする。

## changes JSON の形

```json
{
  "schema": "axla-legal-loop/changes v1",
  "author": "<作成者名（例：Reviewer┊Sample Studio）>",
  "initials": "AX",
  "date": "<送った版で使った日時（UTC）。例 2026-01-01T00:00:00Z>",
  "changes": [
    {"op": "rebuild",      "para": "<paraId>", "text": "<この段落の新しい本文の全体>", "clear_underline": false},
    {"op": "substitute",   "para": "<paraId>", "old": "<段落の中の語句>", "new": "<置き換える語句>"},
    {"op": "insert_after", "anchor": "<paraId>", "template": "<書式をまねる段落>", "texts": ["<足す段落>", "..."]},
    {"op": "insert_before","anchor": "<paraId>", "items": [{"template": "<paraId>", "text": "<足す段落>"}]},
    {"op": "delete",       "para": "<paraId>"}
  ],
  "comments": [
    {"start": "<paraId>", "text": "<理由。相手に見せてよい書き方で>"},
    {"start": "<paraId>", "end": "<paraId>", "text": "<複数の段落にまたがるとき>"}
  ],
  "reply": {
    "template": {"opening": ["<宛名>", "", "<あいさつ>", "…"], "closing": ["…", "<署名>"]},
    "items": [
      {"article": "<第◯条（見出し）>", "summary": "<何を直したか（1行）>", "reasons": ["<理由にするコメントの start の paraId>"]}
    ]
  }
}
```

- `rebuild` は元の本文と新しい本文の差分を文字単位で取り、変わった所だけを変更履歴にする（2文字以下の一致は、前後の変更にまとめる）。元のランの書式は保つ。
- `clear_underline: true` を付けると、その段落の残す文字と足す文字から下線を外す（雛形で空欄を示していた下線が、埋めた文字に残らないように）。外した下線は書式の変更履歴（`w:rPrChange`）として残る。
- `substitute` は、段落の中に `old` がちょうど1回あるときだけ動く。長い段落の一部を変えるときに使う。
- **制約**：`rebuild`・`substitute`・`delete` は、段落を「ランの文字」だけで組み直す。段落の中にハイパーリンク・ブックマーク・タブ・改行・フィールド・コメントの印・図・既存の変更履歴などがあると消えてしまうので、`redline.py` はその段落で止まる（エラーで終わる）。そういう段落は Word などで手で直すか、`insert_after`／`insert_before` で別の段落として足す。
- `author`／`initials` は、`--author`／`--initials` を省いたときの既定値。JSON にもなければ、利用側の `loop/legal/config.json` の `author`／`initials` を使う（ひな形は `templates/config.json`）。どこにも無ければ、redline.py と add_comments.py は止まる（作成者名をコードに決め打ちしない）。社内 gdoc に取り込んだコメントには、名前だけが出る（顔写真は付けられない）。
- `add_comments.py` のコメントの ID は、原本にある既存のコメントの ID の最大＋1 から振る（`--comment-id-start` で指定もできる）。
- `insert_after`／`insert_before` で足した段落には、`--new-para-id-start`（既定 `1A000000`）の次の番号から順に `w14:paraId` が振られる（`1A000001`、`1A000002`、…）。コメントの `start`／`end` には、この番号を使える。
- 変更履歴の `w:id` は `--rev-id-start`（既定 9000）の次から振る。原本の既存の ID とぶつからないようにする。
- `--date` を省くと、changes JSON の `"date"`、それもなければ実行時刻（UTC）になる。送った版で使った日時を `"date"` に残しておけば、同じ JSON から毎回同じ `document.xml` ができる（再現できる）。コメントの日時も同じ `"date"` を使い、ID は既存の最大＋1 から振るので、コメントの部品も毎回同じになる。

### ダミーの例（契約とは関係のない作り話）

```json
{
  "schema": "axla-legal-loop/changes v1",
  "author": "サンプル合同会社",
  "initials": "SP",
  "changes": [
    {"op": "rebuild", "para": "0A1B2C3D", "text": "甲及び乙は、新しい焼き菓子の共同開発の可否の検討のため、本契約を締結する。"},
    {"op": "substitute", "para": "0A1B2C3E", "old": "甲の取引先", "new": "相手方の取引先"},
    {"op": "insert_after", "anchor": "0A1B2C3F", "template": "0A1B2C3F",
     "texts": ["３　持ち込んだレシピは、持ち込んだ側のものとする。"]},
    {"op": "delete", "para": "0A1B2C40"}
  ],
  "comments": [
    {"start": "0A1B2C3D", "text": "いまは試作を話し合う段階だと分かるよう、目的の書き方を変えています。"},
    {"start": "1A000001", "text": "持ち込んだレシピの扱いを、新しい項で決めています。"}
  ]
}
```

## 返信の送り方（案：スレッド外の新規の下書き。2026-11-19 に試験済み、まだ標準ではない）

スレッド内の返信の下書き（create_draft に replyToMessageId を付ける）には、次の2つの弱みがある。
- 相手のメールの引用が自動で付く。引用を外す引数はない（update_draft も同じ）。引用の中の画像は、送るときに Gmail が添付に変える（INCIDENT 2回）。
- 手元のファイル（清書）を付けるのは、アプリの決まりで止まる。代表が「ドライブから挿入」で付ける。

**試験の結果（2026-11-19）：** スレッド外の新規の下書き（replyToMessageId なし）なら、手元のファイルを付けられた。宛先は自分だけ、ダミーの .txt、送らずにすぐ消した。
- create_draft の attachments にファイル参照（`sha256:<ハッシュ>:<絶対パス>`）を渡すと、アプリの決まりで止まらずに作れた。
- check_draft.py の結果は、<img> 0・画像のパーツ 0・添付 1 で OK だった。引用も、In-Reply-To／References のヘッダーもない。
- Gmail 側では、最初から別のスレッドになる（threadId が新しい）。

**本番で使うときの注意（相手側でスレッドがつながるか）：**
- 新規の下書きには In-Reply-To／References を付けられない（コネクタに欄がない）。
- 相手側でつながるかは、件名しだいになる。そのため、件名は相手の最新のメールの件名に「RE: 」を付けたものにそろえる。
- Outlook の会話ビューは、件名（RE: などを除いた部分）が同じなら、まとめて表示することが多い。ただし、ヘッダーがないとつながらない設定や、つながらない場合もある。
- Gmail（相手が Gmail の場合）は、件名が同じでも、ヘッダーがないと別のスレッドになることがある。
- どちらも未確認なので、最初の1回は相手の画面でどう見えたかを、代表がそれとなく確かめる。

**手順の案：**
1. make_reply.py で本文を作る。
2. create_draft を次の形で呼ぶ。
   - replyToMessageId なし。
   - 宛先と CC は相手の最新のメールと同じにする。件名は「RE: <相手の最新の件名>」にする。
   - includeSignature は true。
   - attachments には清書の .docx をファイル参照で渡す。
3. get_draft（RAW）を保存し、check_draft.py --expect-attachments 1 --reply reply.txt を通す。<img> 0・画像のパーツ 0・添付 1 になるはず。
4. 代表が下書きを見て送る。送った後も check_draft.py を、送信済みメールに対して同じ条件で通す。
5. 本文の冒頭か結びに、前のやりとりを一言で書く（引用がないため）。例：「11月18日にいただいたご修正について」。

## 相手の返事を受け取る（PPAP の zip）

```bash
C=loop/legal/contracts/<契約 ID>
# 1. Gmail コネクタの download_gmail_attachment で zip を取り、受け取った名前のまま $C/received/ に置く（git に入れない）
# 2. 展開する。パスワードはメールの決まり（例：受信日の8桁）から人かループが作り、標準入力で渡す。どこにも書かない
<パスワードを出すコマンド> | python3 -I $T/intake_ppap.py "$C/received/<zip>" "$C/received"
# 3. 展開した .docx は1バイトも変えずに、Drive の契約フォルダへ <契約フォルダ名>_vX.Y.Z_<相手> Comments.docx として置く
#    （Y は境目の回数を1つ進める。Z はいまの通算のまま）。読む用の gdoc も同じ名前で作る。zip は Drive に置かない
# 4. 相手の変更履歴・コメント・文書のプロパティを確かめ（view.py changed など）、送った清書との本文の違いを取る
```

## 入口の自動検知（試運転）の設定

1. Gmail にフィルタを作る：`from:<相手のドメイン>` → ラベル「Legal/返信あり」を付ける。
2. Google Apps Script に `apps-script/notify_reply.gs` と `apps-script/appsscript.json`（権限を絞る。エディタの設定で「appsscript.json を表示」をオンにして貼る）を置く。スクリプトのプロパティに `ROUTINE_URL`・`ROUTINE_TOKEN`（claude.ai のタスク画面で発行した API の合鍵）を人が貼る。コードには書かない。beta の値が変わったら `ROUTINE_BETA` に貼る。
3. `install()` を1回だけ手で実行して、1分ごとのトリガーを作る。
4. 見張りタスクは、[routines/reply-watcher.md](../routines/reply-watcher.md) のとおりに設定する（止める道具の一覧とプロンプト）。`permitted_tools` では絞れず、`allowed_tools` に無い Bash も動いたので、禁止は `disallowed_tools` に明示する。設定したら、同じファイルの「試し方」（指示入りのダミーのメール）で確かめる。
5. 大きいスレッドは get_thread が溢れるので、search と get_message で読む。返事が別スレッドで来ることもある。

## 再現テスト（道具を直したら必ず）

1件目の送付版で確かめた手順。Drive の `_vX.1.0_<相手> Original.docx` と `loop/legal/contracts/<契約 ID>/Redline Data.json` から作り直し、送った `_vX.Y.Z_<自社名> Comments.docx` と比べる。

- `word/document.xml`：同じ `--date` なら、バイト単位で一致する（2026-11-16 に確認）。
- `word/comments.xml`：同じ JSON（`date` を含む）からは、バイト単位で一致する（乱数の ID は使わない）。
- `make_reply.py`：同じ JSON から2回作り、プレーンテキストと HTML が1文字も違わないこと。相手向けのコメントが、すべてメール本文に入っていること（入っていなければ止まる）。
- 清書（`make_clean.py`）：同じ JSON と `--date` から2回作り、すべての部品がバイト単位で同じこと。変更履歴・コメントが 0 であること。
- 自動テスト：`python3 -I -m unittest discover -s "$T/tests"`（作り話の契約書で、清書が通る例と止まる例を確かめる）。
- 違ってよいのは、コメントの4つの部品（`comments.xml`・`commentsExtended.xml`・`commentsExtensible.xml`・`commentsIds.xml`）の日時と乱数の ID だけ。

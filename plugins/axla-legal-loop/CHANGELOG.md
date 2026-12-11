# Changelog (Axla Legal Loop)

**English** | [日本語](#日本語)

Versions follow [Semantic Versioning](https://semver.org/). Every version bump adds an entry here (CI checks it). Release tags are `axla-legal-loop--vX.Y.Z`, made with `claude plugin tag`; pushing a tag is a human gate.

## Road to 1.0.0
1.0.0 means "we will not break outside users without notice". It is released when all of these hold:
- Every issue of this plugin from #5 to #37 is closed, or has a written reason for not doing it.
- CI is green on `main` (tests, `claude plugin validate --strict`, repository checks).
- One real contract has gone through the whole loop to Signed and the outer loop (tracking issue #31, step 6).
- The listing information, privacy policy and icon are in place (#18, #23, #24).

## 0.20.1
- The install steps default to `--scope user` (every project on this Mac), with the terminal `claude plugin` commands. `--scope project` is shown as the option for sharing through one repository.

## 0.20.0
- Renamed from `axla-legal` to `axla-legal-loop` (display name "Axla Legal Loop"), so the name says it runs a loop. Commands are now `/axla-legal-loop:…`. The marketplace maps the old name in `renames`, and old changes JSON files are still read.
- If you installed `axla-legal`: run `claude plugin marketplace update axla-inc-plugins`, then `claude plugin install axla-legal-loop@axla-inc-plugins` with the same `--scope` as before (for project scope, run it inside that repository), and open a new session. Do no contract work until `claude plugin list` shows `axla-legal-loop` enabled: the guard hooks do not run before that. Rewrite `/axla-legal:…` by hand in your own notes and scheduled tasks.

## 0.19.0
- Fixes from the first full run on a fictional contract (#67): intake says where a downloaded original goes; `config.json` can hold the registered address and representative; `gate.py mark g1` / `g1_answered` and the entry stops on an open G1; review counts cycles with the version being sent; PDF checks need Word or LibreOffice.

## 0.18.0
- Reply drafts stay in the thread without quoted images: create the draft, then update it at once with the reply HTML, which ends in a short image-free quote block, so the connector does not re-add the original quote (#12).

## 0.17.2
- Category is the department name (`legal`); owner and author URLs point to this repository; no `network` declaration (README lists the destinations) (#30).

## 0.17.1
- Small fixes from #30: `GOOGLE_ACCESS_TOKEN` instead of `T` and a timeout in `resolve_comments.py`; the changes JSON format is now named `axla-legal/changes v1` (the old name is still read); the spec's version wording follows vX.Y.Z; the entry skill says it is for Japanese .docx contracts and when not to use it.

## 0.17.0
- Reply watcher: versioned routine settings (blocked tools, prompt that treats mail as data, spoofing rule, setup steps, test with an instruction-laden dummy mail); Apps Script scopes, lock, minimal logs, beta header as a property (#28).

## 0.16.1
- Added this changelog and the 1.0.0 conditions; CI now checks that a version bump has a changelog entry (#29).

## 0.16.0
- Comments and the format check are written in the plugin itself (`add_comments.py`, `validate_docx.py`); no outside skill or virtual environment (#8, #9).

## 0.15.0
- No hard-coded company: author name and company name come from the user's `loop/legal/config.json`; reviewer prompts use placeholders (#5, #6, #7, #25).

## 0.14.0
- Directory listing preparation: README requirements, data and network, data handling, troubleshooting; plugin.json listing fields; `PRIVACY.md`; `LICENSE` in the plugin folder (#23, #24).

## 0.13.0
- Starter kit: fictional NDA, sample redline and review, templates, "try it in 5 minutes", example prompts (#17).

## 0.12.0
- One entry `/axla-legal:loop` and parts `intake`, `redline-contract`, `review`, `gdoc`, `send`, `learn`; `loop.py` decides the next step; the internal Google Doc is created once with the Drive connector (#13, #26, #33, #36).

## 0.11.0
- Reference errors are found by `check_refs.py` and always counted as critical (#35).

## 0.10.0
- Contract files are kept out of the user's git: records refuse to be written unless ignored; hooks block adding or committing contract files (#22).

## 0.9.0
- The clean-copy check covers headers, footers, footnotes, moves, format changes and side information; small tools no longer stop half-way (#21, #27).

## 0.8.0
- The pre-send check runs on every draft read as RAW, and fails with zero correction lines (#20, #34).

## 0.7.0
- Templates exported from Google Docs can be redlined (#32).

## 0.6.0
- Outer loop procedure, `outer_loop.py`, `count_findings.py`, reviewer prompts 2.0.0 (#16).

## 0.5.0
- Budget limits and the out-of-budget exit; `budget.py` (#15).

## 0.4.0
- Hooks enforce the pre-send gate and the closed world; `gate.py` (#10, #14).

## 0.3.0
- The clean-copy tool leaves no file when a check fails (#11).

## 0.2.x
- Renamed from `legal-loop` to `axla-legal`; English metadata and bilingual READMEs.

---

## 日本語

# 変更履歴（Axla Legal Loop）

版は [Semantic Versioning](https://semver.org/lang/ja/) で付けます。版を上げるたびに、ここに1つ足します（CI が確かめます）。リリースのタグは `axla-legal-loop--vX.Y.Z` で、`claude plugin tag` で作ります。タグの push は人間ゲートです。

## 1.0.0 への道
1.0.0 は「外の利用者を、予告なしに壊さない」と約束する版です。次をすべて満たしたら出します。
- このプラグインの Issue #5〜#37 が、すべて閉じているか、やらない理由が書いてある。
- `main` で CI が緑（テスト・`claude plugin validate --strict`・リポジトリの検査）。
- 本物の契約1件が、署名（Signed）と外側のループまで、ループを1周した（まとめの #31 の6番目）。
- 掲載の情報・プライバシーポリシー・アイコンがそろっている（#18・#23・#24）。

## 0.20.1
- 入れ方の既定を `--scope user`（この Mac の全部のプロジェクト）にし、ターミナルの `claude plugin` コマンドで書いた。1つのリポジトリで共有するときの `--scope project` は、別の選択肢として添えた。

## 0.20.0
- 名前を `axla-legal` から `axla-legal-loop`（表示名「Axla Legal Loop」）に変えた。ループを回す道具だと名前で分かるようにするため。呼び方は `/axla-legal-loop:…` になる。旧名はマーケットプレイスの `renames` で移し、旧い形式名の changes JSON も読める。
- `axla-legal` を入れている場合：`claude plugin marketplace update axla-inc-plugins` のあと、`claude plugin install axla-legal-loop@axla-inc-plugins` を前と同じ `--scope` で実行し（project のときは、そのリポジトリの中で実行する）、新しいセッションを開く。`claude plugin list` で `axla-legal-loop` が有効になるまで、契約の仕事はしない（柵の Hook が動かないため）。自分の手順や定期タスクに書いた `/axla-legal:…` は手で直す。

## 0.19.0
- 作り話の契約で通しの1周を回して見つかった所を直した（#67）：取り込んだ原本の置き場所、config.json の本店・代表者、`gate.py mark g1`／`g1_answered` と答えの出ていない G1 で止まる入口、送る版で周回を数える、PDF の目視に Word か LibreOffice が要る。

## 0.18.0
- 返信の下書きを、スレッドの中のまま、引用の画像なしにする：下書きを作ったら、すぐ返信文の HTML（最後に画像の無い短い引用の枠）で差し替える。枠があると、つながりは相手のメールの引用を付け直さない（#12）。

## 0.17.2
- category を部署名（`legal`）にした。owner と author の URL を、このリポジトリにそろえた。`network` の宣言はしない（通信先は README の表に書く）（#30）。

## 0.17.1
- #30 の小さな直し：`resolve_comments.py` のトークンを `T` から `GOOGLE_ACCESS_TOKEN` にし、待ち時間の上限を付けた。changes JSON の形式名を `axla-legal/changes v1` にした（旧名も読める）。spec の版の書き方を vX.Y.Z にそろえた。入口のスキルに、日本語の .docx 向けであることと、使わない場面を書いた。

## 0.17.0
- 返事の見張り：止める道具・メールの本文をデータとして扱うプロンプト・なりすましの扱い・設定の手順・指示入りのダミーのメールでの試し方を、版付きで置いた。Apps Script は権限を絞り、二重起動を止め、ログを最小にし、beta の値をプロパティに出した（#28）。

## 0.16.1
- この変更履歴と 1.0.0 の条件を足した。版を上げたら変更履歴に書いてあるかを、CI が確かめる（#29）。

## 0.16.0
- コメントの書き込みと形式の検査を、プラグインの中で行う（`add_comments.py`・`validate_docx.py`）。外のスキルも venv も要らない（#8・#9）。

## 0.15.0
- 会社名の決め打ちをなくした。作成者名と自社名は、利用側の `loop/legal/config.json` から読む。指示文は差し込みにした（#5・#6・#7・#25）。

## 0.14.0
- 掲載の準備：README の前提・通信先・データの扱い・困ったとき、plugin.json の掲載用の項目、`PRIVACY.md`、プラグインのフォルダの `LICENSE`（#23・#24）。

## 0.13.0
- お試しセット：作り話の NDA、直しと検証の見本、ひな形、5分で試す、例のプロンプト（#17）。

## 0.12.0
- 入口 `/axla-legal:loop` と、部品 `intake`・`redline-contract`・`review`・`gdoc`・`send`・`learn`。`loop.py` が次の1歩を決める。社内用の Google ドキュメントは、ドライブのつながりで1回だけ作る（#13・#26・#33・#36）。

## 0.11.0
- 参照の誤りを `check_refs.py` で見つけ、必ず致命的として数える（#35）。

## 0.10.0
- 契約ファイルを利用側の git に入れない：除外に入っていなければ記録を書かない。Hook が契約ファイルの add・commit を止める（#22）。

## 0.9.0
- 清書の検査を、ヘッダー・フッター・脚注・移動・書式の変更・付随の情報まで広げた。小さな道具が途中で半端に終わらない（#21・#27）。

## 0.8.0
- 送る前の検査は、RAW で読んだ下書きのたびに走り、修正点0行で止まる（#20・#34）。

## 0.7.0
- Google ドキュメントから書き出した雛形でも、直しを入れられる（#32）。

## 0.6.0
- 外側のループの手順、`outer_loop.py`、`count_findings.py`、指示文 2.0.0（#16）。

## 0.5.0
- 予算の上限と「予算切れ」の出口、`budget.py`（#15）。

## 0.4.0
- Hook が、送る前のゲートと閉じた世界を止める。`gate.py`（#10・#14）。

## 0.3.0
- 清書の道具は、検査に通らなければファイルを残さない（#11）。

## 0.2.x
- `legal-loop` から `axla-legal` に改名。英語のメタデータと、英日の README。

# Changelog (Axla Marketing Loop)

[日本語は下にあります](#japanese)

Versions follow [Semantic Versioning](https://semver.org/). Every version bump adds an entry here (CI checks it). Entries start at 0.11.0; earlier changes are in the git history.

## 0.11.0
- Renamed from `axla-marketing` to `axla-marketing-loop` (display name "Axla Marketing Loop"). Commands are now `/axla-marketing-loop:…`. The marketplace maps the old name in `renames`. The data folder in your repository (`loop/marketing/`) does not change.
- If you installed `axla-marketing`: run `claude plugin marketplace update axla-inc-plugins`, then `claude plugin install axla-marketing-loop@axla-inc-plugins` with the same `--scope` as before (for project scope, run it inside that repository), and open a new session. Do no event-ops work until `claude plugin list` shows `axla-marketing-loop` enabled: the guard hook may not run before that. Rewrite `/axla-marketing:…` by hand in your own notes and scheduled tasks.

---

<a id="japanese"></a>

# 変更履歴（Axla Marketing Loop）

版は [Semantic Versioning](https://semver.org/lang/ja/) で付けます。版を上げるたびに、ここに1つ足します（CI が確かめます）。この記録は 0.11.0 からで、それより前の変更は git の履歴にあります。

## 0.11.0
- 名前を `axla-marketing` から `axla-marketing-loop`（表示名「Axla Marketing Loop」）に変えた。呼び方は `/axla-marketing-loop:…` になる。旧名はマーケットプレイスの `renames` で移す。使う側のデータ置き場（`loop/marketing/`）は変わらない。
- `axla-marketing` を入れている場合：`claude plugin marketplace update axla-inc-plugins` のあと、`claude plugin install axla-marketing-loop@axla-inc-plugins` を前と同じ `--scope` で実行し（project のときは、そのリポジトリの中で実行する）、新しいセッションを開く。`claude plugin list` で `axla-marketing-loop` が有効になるまで、event-ops の仕事はしない（柵の Hook が動かないおそれがあるため）。自分の手順や定期タスクに書いた `/axla-marketing:…` は手で直す。

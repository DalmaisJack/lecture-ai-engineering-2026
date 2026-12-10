# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP 1 は合格、STEP 2 は不合格（退行ケース 3 件のうち 3 件が、出典・根拠の回のルールで不合格）、STEP 3 は合格。ゲートの終了コードは 0 → 1 → 0
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：MLflow で STEP 1 の run と「出典の指示なし」の run を比べると、答えを決める条件で値が違ったのは instructions_sha だけだった（b922c00126d0 → f5b3ae3f5037。model・model_version・index_sha・tools_sha・eval_set などは同じ）。citation_rate は 1.00 → 0.00、pass_rate は 1.00 → 0.00 に下がった。トレースで search_materials の span の出力を見ると、回とページ（第1回 p.32、第1回 p.34、第1回 p.51 など）が返っていた。検索はページを取れていたのに、回答に出典が付いていなかったので、原因は検索ではなく、出典の指示を消したこと
- 気づき・疑問：テスト（28 件）は STEP 2 でもすべて通った。テストの TestModel は決まった応答を返す偽のモデルなので、出典が消えても分からない。品質の低下は、段階1で実際に回答を作って初めて見つかった。段階0の「ベースラインから変わったもの: 指示」は LLM を呼ばずに出るので、何が変わったかで段階1を走らせるかを決めれば、API の回数を節約できる。疑問：ルールは「第N回・PDF p.N」の形だけを見るので、形は合っていても、検索していないページを書いた出典は通ってしまうのではないか

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  - `lectures/08/gate.yml` の中身を、GitHub の画面（Add file → Create new file）で `lec08` に `.github/workflows/gate.yml` として置いた。Codespaces に取り込み、雛形と同じ中身であることを `cmp` で確かめた
  - fork の Settings → Secrets and variables → Actions に `GEMINI_API_KEY` を登録した（Codespaces の secret とは別）
  - `lec08` から `lec08-gate-test` を作り、STEP 2 と同じ出典の指示の 1 行を消して commit（`c06207d`）・push し、自分の fork の `lec08` への PR（#9）を出した
  - ✗ を確かめたあと、`git revert` で元に戻す commit（`417d04c`）を push し、✓ に変わるのを確かめた。PR はマージせずに閉じた
  - 結果は PR の画面と Details で見て、同じ内容を、GitHub API で取った実行の記録とログから書き写した
- 結果：

| | 指示を消した commit（`c06207d`） | revert した commit（`417d04c`） |
|---|---|---|
| PR の画面 | ✗（failure） | ✓（success） |
| 段階0（テスト） | ✓ 28 passed、「ベースラインから変わったもの: 指示」 | ✓ 28 passed、「ベースラインから変わったもの: なし」 |
| 段階1（退行ケース） | ✗ 3 件中 3 件が不合格（出典・根拠の回のルール）、終了コード 1 | ✓ 3 件すべて合格 |
| 出典付与率／合格率 | 0.00／0.00（ベースライン 1.00／1.00） | 1.00／1.00 |
| 1回の質問のモデル応答 | 2.33 回 | 2.00 回 |
| 実行にかかった時間 | 37 秒（うち段階1 20 秒） | 44 秒（うち段階1 24 秒） |

  - PR を出してから ✗ が付くまで、約 43 秒だった
  - ✗ のときの段階1の表示（Actions のログから抜粋）：

```text
[条件] モデル gemini-3.5-flash-lite ／ 指示 f5b3ae3f5037 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 6825ca0
[段階0] テストを実行します（LLM を呼びません）
  28 passed, 1 warning in 2.09s
  ベースラインから変わったもの: 指示（答えが変わりうるので、段階1で測る必要があります）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・2.1 秒）
      回答の冒頭: 第1回講義資料によると、AIエンジニアリングにおける5つの工程は以下の通りです。  1. **問題設定**    - 入力と出力を決める    - 評価方法を決…
  lec02-lora     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・1.8 秒）
      回答の冒頭: 第2回の講義資料によると、LoRAでは以下のようになっています。  * **固定するもの**：元の重み（本体）は固定して学習しません。 * **学習するもの**…
  lec03-loop     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 3 回・11.0 秒）
      回答の冒頭: 第3回講義資料では、エージェントの「ループ」の基本的な仕組みとして、モデルが次の操作を書き、モデルを動かすプログラム（ハーネス）がそれを実行して結果をコンテキス…
[集計]
  退行ケースの合格率: 0.00（ベースライン 1.00 ± 0.00）
  出典付与率: 0.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 5.0 秒・中央値 2.1 秒・最大 11.0 秒（ベースライン 平均 2.6 秒）
[判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
```

  - 段階0のテストは 28 件とも通り、「ベースラインから変わったもの: 指示」と出た。LLM を呼ぶ前に、指示が変わったことは分かっていた
  - 段階0のテストは、段階0のステップと段階1のステップで 2 回走っていた（`app.gate` は段階1の前に必ず段階0を走らせる）
  - Actions の [条件] に出たコミットは `6825ca0` で、PR の head（`c06207d`）ではなかった。pull_request では、PR を `lec08` に仮にマージしたコミット（refs/pull/9/merge）で動くため
  - 演習の PR（#8）では、secret を登録する前に gate.yml を置いたので、段階1は skipped になり、「GEMINI_API_KEY が Actions の secret に登録されていないので、段階1は走らせていません」の warning のまま ✓ になった
- 気づき・疑問：
  - テストは通るのに品質が落ちる変更を、PR を出すだけで機械が止めた。差分を見ても、指示の 1 行が出典にどれだけ効いているかは分かりにくいが、PR の画面の ✗ と Details の「出典 ✗・根拠の回 ✗」で、何が壊れたかまで分かった
  - ただし ✗ は表示であって、マージを止めてはいない。`lec08` にはブランチ保護がなく（GitHub API の branches/lec08 で protected: false）、✗ のままでも PR のマージボタンは押せる状態だった
  - このゲートを、変更する側が書き換えられないようにするには（AI ツールも使って公式ドキュメントで調べたこと）：
    1. pull_request で走るワークフローは、PR を仮にマージしたコミットの版で動く。つまり PR の中で gate.yml の段階1を消したり、`data/eval/lec08_regression.jsonl` から落ちるケースを消したりすれば、その PR のゲートは ✓ になる。中身の検査だけでなく、検査の定義を変える PR を人が承認する仕組みが要る
    2. 必須のチェックにする：ruleset（Settings → Rules → Rulesets）で `main` と `lec08` を対象にし、「Require status checks to pass」に `gate` を入れる。✗ のときはマージできなくなる
    3. ゲートの部品に持ち主を決める：`.github/CODEOWNERS` にゲートを決めるファイルの持ち主を書き、ruleset の「Require a pull request before merging」で「Require review from Code Owners」を有効にする。CODEOWNERS 自体にも持ち主を付ける（下の例）
    4. 押し通しを防ぐ：「Block force pushes」「Restrict deletions」を有効にし、bypass できる人を最小限にする。「Dismiss stale pull request approvals when new commits are pushed」で、承認のあとに足した変更は承認し直させる

```text
/.github/workflows/ @DalmaisJack
/.github/CODEOWNERS @DalmaisJack
/app/gate.py @DalmaisJack
/data/eval/ @DalmaisJack
/tests/ @DalmaisJack
```

  - gate.yml は、API キーがないと段階1を skipped にしたまま ✓ を返す（上の演習の PR で実際に起きた）。fork からの PR には secret が渡らないので、外部からの PR は段階0だけで通ってしまう。チームで使うなら、キーがないときは ✗ にする（止める側に倒す）必要がある
  - 疑問：PR を出した本人は自分の PR を承認できないので、1 人の fork で「Require review from Code Owners」を有効にすると、自分でもマージできなくなる。bypass を自分に許すと、守りが自分の注意力に戻ってしまう。1 人で開発するときは、ゲートをどう守るのがよいか
  - 参照（2026-12-10 に確認）
    - CODEOWNERS：https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners
    - ruleset のルール：https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
    - pull_request の GITHUB_SHA・fork の secret：https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows

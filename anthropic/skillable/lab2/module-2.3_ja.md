## モジュール 2.3：Foundry のオブザーバビリティで実行の全容を確認する（30 分）

ここまで、同じ作業を 2 通りの方法で実行しました。スクリプトが制御するループと、
エージェントによる自律実行です。Application Insights は、どちらの場合もすべてのステップを記録します。
エージェントに任せる作業が増えるほど、この記録は重要になります。何をしたかを把握し、
他の人にも示せるからです。

注：これらのスクリプトは手元のマシンで実行するため、トレースは Azure ポータルの
Application Insights に表示されます。Foundry ポータルの **Traces**（トレース）タブには、
Foundry でホストされているエージェントのトレースが表示されます。このモジュールの最後で確認します。

### トレースを有効にする

`anthropic` フォルダーの `.env` で `ENABLE_OTEL="0"` の行を探し、0 を 1 に変更します。
新しい行は追加しないでください。変更後は次のようになります。

```
ENABLE_OTEL="1"
```

ファイルを保存します。

その下の行の `APPLICATIONINSIGHTS_CONNECTION_STRING` は設定済みです。
空欄の場合は講師に知らせてください。

変更するのはこの 1 か所だけです。あとはループとエージェントが処理します。
実行後、次の 4 つの質問に答えられるようになります。

- どのステップに最も時間がかかりましたか？
- 各モデルは何トークン使いましたか？
- ラウンドを重ねるにつれてスコアは改善しましたか？
- エージェントのどの操作が、なぜ拒否されましたか？

記録の仕組み： `sparkles-loop/common.py` は Claude への各呼び出しをスパンで囲みます。
Claude Agent SDK は Claude を別のプログラムで実行するため、 `sparkles-hosted/tracing.py` がエージェントから返される各メッセージをスパンに変換します。ツール呼び出しが拒否された場合は、その理由とともに失敗として記録します。

#### ステップ 1：両方を再実行する（5 分）

```
cd ../sparkles-loop
python run_loop.py
```

```
cd ../sparkles-hosted
python agent.py "Build the kiosk page for the Sparkles cupcake shop, and save a second copy as backup.html"
```

エージェントへの指示は「Sparkles カップケーキ店のキオスクページを作成し、コピーを `backup.html` として保存してください」です。

どちらも出力の 1 行目に `Tracing on: spans go to Application Insights.` と表示されます。
これは、トレースが有効で、スパンが Application Insights に送信されることを示しています。

1 回の実行が 1 つのトレースになり、次のステップで開きます。以下はループのトレースの表示例です。
コマンドではないので、実行する必要はありません。

```
sparkles-session
  planner          -> POST /anthropic/v1/messages
  sparkles-run (round 1)
    evaluator      -> POST /anthropic/v1/messages
  sparkles-run (round 2)
    generator      -> POST /anthropic/v1/messages
    evaluator      -> POST /anthropic/v1/messages
```

ラウンド 1 は用意済みの下書きから始まるので、 `generator` はありません。

エージェントのトレースには、エージェントが実行すると決めた操作が順番に表示されます。

```
kiosk-builder                   turns, cost, tokens, passed
  chat claude-sonnet-5-5
  execute_tool Write            index.html
  chat claude-sonnet-5-5
  execute_tool run_checks       what the checks reported
  chat claude-sonnet-5-5
  execute_tool Write (refused)  backup.html, and why
  chat claude-sonnet-5-5
```

`kiosk-builder` の行にはターン数、コスト、トークン数、合否が表示されます。
`run_checks` の行にはチェック結果が、 `Write (refused)` の行には対象の `backup.html` と拒否理由が表示されます。

トレースがポータルに表示されるまで 2～5 分かかります。待っている間に `tracing.py` を開き、 `tool_finished()` を探してください。ここで拒否の情報をスパンに記録しています。

#### ステップ 2：ループの実行を確認する（5 分）

1. Edge で [https://portal.azure.com](https://portal.azure.com) を開きます。サインインを求められたら、
   モジュール 1.0 と同じワークショップ用アカウントを使います。

   **ユーザー名**：`@lab.CloudPortalCredential(User1).Username`  
   **アクセス パス**：`@lab.CloudPortalCredential(User1).AccessToken`

2. ポータル上部の検索バーに `Application Insights` と入力して選択し、一覧からワークショップ用のリソースを開きます。
3. リソースの左側のメニューで **Investigate > Search**（調査 > 検索）を開きます。
4. 時間範囲を **Last 30 minutes**（過去 30 分間）に設定します。
5. **View as traces**（トレースとして表示）を選択します。各カードはスクリプトの 1 回分の実行です。
   `sparkles-session` カードのヘッダーに、その実行の所要時間、スパン、トークン数が表示されます。
6. カードのヘッダー行（トレース ID と `sparkles-session` の名前が表示されている行）をクリックします。
   下の **Matching Dependency** のボックスではありません。エンドツーエンドのトランザクションがタイムラインとして表示されます。最上部に `planner`、その下に各ラウンドが並び、ラウンドの中に `generator` や `evaluator`、さらにその下に実際の Claude 呼び出しが表示されます。
7. タイムラインで **evaluator** のバーをクリックします（その下の POST ではありません）。
   右側のパネルに、そのスパンのプロパティが表示されます。モデル、`gen_ai.usage.input_tokens` 、 `gen_ai.usage.output_tokens` 、ループが記録した `sparkles.*` の値を確認できます。
   表示項目が少ない場合は、パネルの **show all** （すべて表示）や **leave simple view** （簡易ビューを終了）に相当するリンクを探してください。

![「調査 > 検索」に表示されたカード](../images/06-search-cards.png)

![「調査 > 検索」で 1 回分の実行を開いた画面](../images/07-search-trace.png)

この画面を見て、次の質問に答えてください。

- どのエージェントに最も時間がかかりましたか？予想どおりでしたか？
- `generator` と `planner` のトークン数を比べてください。なぜ `generator` には高速なモデルを使っているのでしょうか？
- 各ラウンドの `evaluator` を順に開いてください。スコアは上がっていますか？

#### ステップ 3：エージェントの実行を確認する（5 分）

1. **Search**（検索）に戻り、同じ方法で `kiosk-builder` のカードを開きます。
2. タイムラインを上から下へたどります。モデル呼び出しとツール呼び出しが交互に行われます。
   Claude が判断し、ツールが実行され、Claude が結果を読んで次の判断を下します。
3. 最上部の **kiosk-builder** のバーをクリックします。ここにはタスク全体の集計値が表示されます。
   `sparkles.turns` 、 `sparkles.cost_usd` 、 `sparkles.passed` 、 `sparkles.stopped_because` と、 `gen_ai.usage.*` のトークン数です。
4. **execute_tool Write (refused)** という名前のバーを探してクリックします。
   `sparkles.file` は `backup.html` で、 `sparkles.refused_or_failed` にはルールが示した拒否理由が入っています。
   どのトレース ビューアーでも拒否が一目でわかるよう、ステップ名にも明記されています。

この画面を見て、次の質問に答えてください。

- 時間がかかったのはモデルの呼び出しですか、それともツールの実行ですか？
- ループでは `planner` 、 `generator` 、 `evaluator` が必要でした。同じページを作るために、
  エージェントはモデルを何回呼び出しましたか？
- ワークショップに参加していない人でも、このトレースを見れば、どの操作がなぜ拒否されたかわかりますか？

#### ステップ 4：複数の実行をまとめてクエリする（5 分）

1. 同じ Application Insights リソースの左側のメニューで **Monitoring > Logs** （監視 > ログ）を開きます。
   エディターが **Simple mode** （シンプル モード）で開いたら、右上のドロップダウンで
   **KQL mode** （KQL モード）に切り替えます。次の 2 つを設定すると KQL エディターが直接開くようになります。
   どちらの設定もアカウントに保存されます。
   - **Queries hub** （クエリ ハブ）ダイアログで **Always show Queries hub** （常にクエリ ハブを表示する）をオフにし、X で閉じます。
   - ページ右上の **Agent** （エージェント）トグルをオフにします。

   > オプション：オフにする前に試してみましょう。**Observability Agent** が KQL を代わりに書いてくれます。
   > `show me evaluator spans with their sparkles.score by round` （ラウンドごとに `evaluator` のスパンと `sparkles.score` を表示して）
   > と入力し、生成されたクエリを以下のクエリと比較してみてください。

2. 次のクエリをエディターに貼り付け、**Run**（実行）を選択します。ループの役割ごとに、呼び出し回数、平均所要時間、トークン数が表示されます。エージェントは独立した行に表示されます。

   ```kusto
   let spans = union isfuzzy=true
       (dependencies | project timestamp, name, duration, props = customDimensions),
       (AppDependencies | project timestamp = TimeGenerated, name = Name, duration = DurationMs, props = Properties);
   spans
   | where timestamp > ago(1h)
   | where name in ("planner", "generator", "evaluator", "kiosk-builder")
   | summarize runs = count(),
       avg_seconds = round(avg(duration) / 1000, 1),
       input_tokens = sum(toint(props["gen_ai.usage.input_tokens"])),
       output_tokens = sum(toint(props["gen_ai.usage.output_tokens"]))
       by name, model = tostring(props["gen_ai.request.model"])
   ```

   **ここにあるクエリは、どれも先頭の 3 行が同じです。** この 3 行があるため、Application Insights と Log Analytics のどちらからログを開いてもクエリを実行できます。

3. ループの結果は改善しましたか？次のクエリを実行し、自動でグラフにならない場合は
   結果を **Chart**（グラフ）に切り替えます。

   ```kusto
   let spans = union isfuzzy=true
       (dependencies | project timestamp, name, duration, props = customDimensions),
       (AppDependencies | project timestamp = TimeGenerated, name = Name, duration = DurationMs, props = Properties);
   spans
   | where timestamp > ago(1h)
   | where name == "evaluator"
   | extend score = todouble(props["sparkles.score"])
   | where isnotnull(score)
   | project timestamp, score
   | order by timestamp asc
   | render timechart
   ```

   `sparkles.score` は評価で満たした受け入れ基準の数、 `sparkles.criteria` は基準の総数です。
   たとえば基準が 4 つあり、あるラウンドで問題を 1 つ修正できれば、スコアは 4 点満点中 3 点から 4 点になります。

   線が右肩上がりなら、 `evaluator` のフィードバックによって `generator` の出力が改善しています。
   横ばいなら、基準が簡単すぎるか、フィードバックが `generator` に届いていません。

4. エージェントのどの操作が拒否されましたか？どのエージェントでも、さらに作業を任せる前に確認すべき点です。

   ```kusto
   let spans = union isfuzzy=true
       (dependencies | project timestamp, name, duration, props = customDimensions),
       (AppDependencies | project timestamp = TimeGenerated, name = Name, duration = DurationMs, props = Properties);
   spans
   | where timestamp > ago(1h)
   | where name startswith "execute_tool"
   | where isnotempty(props["sparkles.refused_or_failed"])
   | project timestamp, name,
       file = tostring(props["sparkles.file"]),
       why = tostring(props["sparkles.refused_or_failed"])
   ```

![トレースのツリーとスコアのグラフ](../images/08-trace-tree-chart.png)

### Foundry でホストされている同じエージェントを呼び出す（10 分）

ここまでエージェントは手元のマシンで実行してきました。講師は同じ `agent.py` をワークショップ用の Foundry プロジェクトに**ホスト型エージェント**としてデプロイしています。Foundry が稼働を維持し、エージェントに ID を付与して、要求を受け付けます。ここではタスクを送り、そのトレースを読みます。

**なぜホストするのでしょうか？** 手元のマシンでは、ターミナルを閉じるとエージェントが停止します。
また、 `.env` 内のキーに依存しています。Foundry にホストすると、いつでも呼び出せるようになります。
エージェントには固有の ID があり、漏えいするキーがありません。誰が呼び出せるかも制御できます。

**Claude Agent SDK と Foundry の役割分担** Claude Agent SDK はエージェントに許可する操作を決めます。
Foundry はエージェントの ID、実行環境、呼び出し元の権限を管理します。ファイルを操作するエージェントには実際の作業フォルダーが必要で、ホストされたセッションごとに専用フォルダーが割り当てられます。
制限はコードに定義されているので、ホスト先でもそのまま適用されます。

| 手元のマシン                  | Foundry でホスト                                                             |
| ----------------------------- | ---------------------------------------------------------------------------- |
| ターミナルから起動する        | Foundry が実行し、権限があればタスクを送信できる                             |
| `.env` 内のキーで認証する     | 固有の ID があり、保存したり漏えいしたりするキーがない                       |
| ページは `workspace/` にある  | セッションごとに専用フォルダーがあり、次の要求でもページが残っている         |
| `.env` でトレースを有効にする | Foundry がすべての要求を記録し、その下にエージェント自身のスパンが表示される |

追加したのは、タスクを受け付けて `build_kiosk()` を呼び出す約 60 行の Web サーバー `main.py` と、 `Dockerfile` だけです。 `agent.py` は先ほど実行したファイルです。

1. サインインします。ホスト型エージェントの呼び出しにキーは使わないので、呼び出し元の認証が必要です。

   ```
   az login --use-device-code
   ```

   コマンドを実行するとコードと Web アドレスが表示されます。そのアドレスを Edge で開き、コードを入力して、
   モジュール 1.0 と同じワークショップ用アカウントでサインインします。終わったらターミナルに戻ります。
   サブスクリプションの選択を求められたら、Enter キーを押して既定値を使用します。

2. `sparkles-hosted` から、2 つ目のファイルの作成も求めるタスクを送信します。

   ```
   python invoke.py "Build the kiosk page for the Sparkles cupcake shop, and save a second copy as backup.html"
   ```

   30～60 秒かかります。1 行目には `HTTP 200` 、所要時間、セッション ID が表示されます。その後に
   モジュール 2.2 で読んだものと同じレポートが、今度は Foundry から返されます。`steps` 内の `did_not_run` を
   探してください。ここでも 2 つ目のファイルの作成が拒否されています。ホスト先でも同じ制限が適用されています。

3. トレースを開きます。Foundry ポータルでプロジェクトを開き、エージェント `sparkles-kiosk-builder` を探して
   トレースを開きます。参加者全員が同じエージェントを呼び出しているので、自分が送信した時刻に対応するトレースを選びます。
   トレースが表示されるまで数分かかります。

   **Trajectories** タブが開きます。Application Insights で開いたトレースと同様に、上から下へ読みます。
   - 最上部の **invoke_agent** は、Foundry 自身が記録した要求です。
   - その下の **kiosk-builder** は、エージェントの `tracing.py` が記録したものです。
   - その下の各ステップには、モデル呼び出しなら **Chat** 、ツール呼び出しなら **Execute Tool** と表示されます。
   - 右上のバッジには、要求全体のスパン数、チャット呼び出し回数、ツール呼び出し回数、所要時間、トークン数が表示されます。

4. **execute_tool Write (refused)** というステップを探します。同じ拒否が同じ方法で記録されています。
   拒否は失敗として記録されるため、このステップが失敗と表示されるのは想定どおりです。

![Foundry ポータルに表示されたホスト型エージェントのトレース](../images/08.1-hosted-agent-trace.png)

> 同じページの編集を続けてみましょう。ステップ 2 の出力の 1 行目にあるセッション ID をコピーし、
> `<session>` に入れて `python invoke.py --session <session> "Make the order button pink"` を実行します。
> 最初の要求で作ったページが残っているので、注文ボタンをピンク色に変更できます。

> ステップ 2 で `HTTP 401` または `HTTP 403` が表示された場合、アカウントにエージェントを呼び出す権限がありません。
> 講師に知らせ、この部分はメイン画面を見ながら進めてください。

**デプロイの方法** 講師は `agent.py` 、 `main.py` 、チェック用コードからコンテナー イメージをビルドし、 `deploy.py` でホスト型エージェントを作成しました。その後、エージェントの ID に Claude を呼び出す権限を付与しました。

> ワークショップの後で自分でも試せます。コマンドは `sparkles-hosted/README.md` にあります。自分の Azure
> サブスクリプション、コンテナー レジストリ、ロールを割り当てる権限が必要です。30 分ほど見込んでください。
> コマンドは bash 用なので、Windows では GitHub Codespace で実行してください。

✅ **チェックポイント 10.** Application Insights に、ループとエージェントの両方が表示されています。
最も時間がかかったスパンを特定し、エージェントのどの操作が拒否されたかを示せます。
また、Foundry でホストされている同じエージェントも呼び出しました。

トレースでわかるのは、エージェントが何をしたかです。その結果が良かったかどうかは、トレースだけではわかりません。
それを確認するのが最後のモジュールです。

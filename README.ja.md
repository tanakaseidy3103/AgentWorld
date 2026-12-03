# AgentWorld

[English](README.md) | **日本語**

**AgentWorld は、Meta Llama で動く協調型 AI エージェントを作り、テストし、評価するためのオープンソースのビジュアル実験室です。**

![Grace が 3 か所を調査し、Linus が建設中。Mission Control には Llama の会話、判断、検証、タスク、共有メモリが表示されています。v1.1.0 Windows ビルドで撮影。](docs/screenshots/v1.1-mission-control.png)

AgentWorld は Unity 6 で作られたピクセルアートの世界で、3 人の AI エージェントが一緒に計画し、会話し、偵察し、建設します。
判断を下すのは **Ollama 経由でローカル実行される** Meta Llama 3.2 です。Unity は何かが起きる前に、すべての判断を
現在の世界の状態と照らし合わせて検証します。誰が何を決め、何がチェックされ、何が建てられたのか、その過程をすべて見ることができます。

Meta Global AI Developer Hackathon 2026 のために制作 · Unity **6000.0.60f1** · Windows · Meta Llama 3.2 3B（ローカル）

---

## 課題

AI エージェントはチャット画面の外へ出始めています。ゲーム、ツール、ロボットの中で行動するようになり、
それを作る開発者は同じ 3 つの疑問に何度も直面します。

1. **モデルは何を決め、なぜそう決めたのか？** 多くのエージェントのデモは最終的な答えだけを見せ、過程を隠しています。
2. **その行動は有効で安全だったか？** 行動を起こせるモデルは、存在しない場所や数値、能力をでっち上げることもあります。
3. **チームはどれくらい信頼できるか？** 1 回の成功では何も証明できません。再現可能なシナリオと計測された指標が必要です。

AgentWorld は、この 3 つすべてに、目で見て確かめられる 1 つの場所で答えます。

## 単なる AI NPC ゲームではない理由

村はテストベンチであって、製品そのものではありません。AgentWorld が提供するのは、モデルを支える仕組みです。

- **見える協調。** Ada（コーディネーター）、Grace（探索者）、Linus（建築家）が同じ世界で計画し、会話し、行動します。
  Mission Control には、モデルのすべての判断、Unity による検証、タスク、共有メモリがリアルタイムで表示されます。
- **モデルが提案し、Unity が判断する。** Llama は *スキル* を指定した JSON を返します。Unity は各アクションを実行する前に、
  スキルレジストリ、エージェントの権限、現在の世界の状態と照合します。モデルの出力がコードとして実行されることはありません。
- **計測結果は捏造できない。** 何かを計測するスキルは `SkillResult` を返します。エージェントが数値を報告するとき、
  それは Llama が予想した数値ではなく、Unity が計測した数値です（詳細は後述）。
- **再現可能な評価。** 組み込みのシナリオが、計測されたレポート（ステータス、建設数、無効なモデル応答、リカバリー、所要時間）を
  テキストと JSON で出力します。
- **拡張可能なスキル。** ゲーム内の Skill Library ですべてのスキルを閲覧・テストでき、`agents.json` でエージェントにスキルを与え、
  C# で新しいスキルを追加できます。

## ミッションの流れ

ゲーム中に **M** を押し、`Build a small village near the lake`（湖の近くに小さな村を作って）と入力します。

1. **Ada が Llama に質問します。** このミッションはチームで実現可能か、Grace がどこを偵察すべきか、家と農場をいくつ建てるか。
   チームでは実現できない依頼（たとえば湖の上の城）は、Ada の説明とともに **Unsupported** で終了します。
2. **Grace が各地点へ歩いて行きます。** Unity が空いている建設用地を計測し、Grace が調査の旗を立て、結果が共有メモリに書き込まれます。
3. **エージェント同士が会話します（Llama）。** Grace が計測した数値を Ada に報告し、Linus が実現可能性についてコメントします。
4. **Ada が Llama に建設地を選ばせます。** 報告と会話をもとに選びます。Unity は、探索されていない場所や空きがない場所を却下し、
   モデルにはエラーメッセージ付きで 1 回だけ再試行の機会が与えられます。
5. **Linus が建設します。** 各建設地へ歩いて行き、足場と土ぼこりが現れる中で建物が立ち上がります。途中でその場所が埋まった場合、
   Unity は報告済みの別の場所へ移します。
6. **結果は実際に起きたとおりに報告されます：** Succeeded（成功）、Partial（一部成功）、Failed（失敗）、Cancelled（中止）、Unsupported（対象外）。

![実際の村ミッション後の評価レポート：PASS、家 2/2、無効なモデル応答 0。v1.1.0 Windows ビルド。](docs/screenshots/evaluation-report.png)

## Meta Llama との統合

| | |
|---|---|
| モデル | **Meta Llama 3.2 3B Instruct**（`llama3.2`、約 2 GB）、オープンウェイト |
| 実行環境 | **あなたのコンピューター上の Ollama**（`http://localhost:11434`）。ライブ推論にはローカルで Ollama が起動している必要があります |
| 使用しないもの | ホスト型推論、Meta Model API、有料 API、API キー |
| Llama が決めること | 実現可能性、タスクの割り振り、建設地の選択、専門エージェントへの振り分け、単独エージェントの行動計画、エージェント同士の会話、NPC との会話 |
| Unity が決めること | どの場所が存在するか、空いている土地の広さ、正確な配置、衝突、移動、再試行、リカバリー、最終的な結果 |

AgentWorld は Llama 3.2 のみを使用しており、Muse Glimmer や Muse Spark は使用していません。

## スキル、権限、安全な実行

エージェントが行えるすべての行動は、登録されたスキルです。各スキルには ID、許可されたロール、パラメーター、バリデーター、
実行関数、安全上の注意があります（`Assets/AgentWorld/Scripts/Runtime/AI/SkillRegistry.cs`）。実装済みのスキルは 8 つです。

| スキル | 使えるエージェント | Unity が行うこと |
|---|---|---|
| `move_to` | 全員 | 指定された場所へ歩く（必要に応じて研究所のドアを通る） |
| `inspect` | 全員 | その場所へ歩き、近くの目印や人物を説明する |
| `report_findings` | 探索者 | ある場所の空き建設用地を計測し、その数を報告する |
| `count_people`（カスタム） | 探索者（Grace） | ある場所へ歩き、半径 5 ユニット以内にいる他のキャラクターを数える |
| `build_house` | 建築家 | 指定場所の近くに空き用地を見つけ、そこへ歩き、家を建てる |
| `build_farm` | 建築家 | 同上。歩いて入れる柵付きの農場を建てる |
| `speak` | 全員 | 吹き出しを表示する（最大 200 文字） |
| `wait` | 全員 | 0.5〜10 秒待つ |

検証は次の順に行われます。そのアクションは登録されたスキルか？ このエージェントはそのスキルを持っているか（`agents.json`）？
パラメーターは現在の世界で有効か（実在する場所の ID、範囲内に収めた数値）？ 8 個を超えるアクションを含む計画は却下されます。
建物の配置は常に Unity が決めます。マップの内側、道路と研究所を避け、重ならず、各建物の周りに余白を確保します。

### Skill Library（K キー）

![v1.1.0 Windows ビルドの Skill Library](docs/screenshots/skill-library.png)

ワールド内のどこでも **K** を押すと開きます。ライブラリには次のものが表示されます。

- 実装済みのすべてのスキル（`count_people` は **custom** と表示）
- ドキュメントのみのアイデア 2 つ（`water_crops`、`trade_items`）。登録されておらず実行できないため、グレー表示です。

選択したスキルについて、パラメーター、モデルが書く JSON そのもの、そのスキルを持てるロール、安全上の注意、そして
**誰が実行できるか** を表示します。エージェントが実行できない場合は、その理由も表示します。ロールが許可されていないのか、
ロールは許可されているが `agents.json` で有効になっていないのか、のどちらかです。

画面下部には **安全なテスター** があります。
- **Validate** は、モデルの計画に使われるのと同じバリデーターによるドライランです。何も実行されません。
- **Run** はまず検証し、その後エージェントが通常の実行関数でアクションを行います。LLM は使われません。
- エラーは具体的です。たとえば `builder does not have skill 'count_people'` や `invalid location 'moon'` のあとに、
  有効な場所の一覧が続きます。

キー操作：PgUp/PgDn でスキル選択、Tab でエージェント選択、Enter で検証、Ctrl+Enter で実行、Esc で閉じる。同じ機能は
研究所のターミナルにもあります：`skill <id>`、`skill test <agent> <json>`、`skill run <agent> <json>`。

### count_people と SkillResult：Llama がでっち上げられない結果

`count_people` は `Assets/AgentWorld/Scripts/Runtime/AI/CustomSkills.cs` で公開 API を通じて登録されたカスタムスキルで、
Grace は `agents.json` でこのスキルを持っています。Grace に *「how many people are in the lab right now?」*（今、研究所に何人いる？）
と聞くと、Llama 3.2 はたいてい `move_to lab → count_people → speak` という計画を立てます。

小さなモデルは、まだ何も数えていないのに答えを計画に書き込んでしまいがちです。そこで AgentWorld は、スキルの **実行** と
結果の **報告** を分けています。

- 計測を行うスキル（`count_people`、`report_findings`、`inspect`）は、Unity が計測した値を持つ `SkillResult` を返します。
- 何かを計測する計画の中で、結果（数値や「nobody」など）を述べる `speak` アクションは、そのタスクでまだ何も計測されていなければ
  **スキップ** され、計測済みであれば計測された `SkillResult` に **置き換え** られます。どちらが起きたかは Mission Control のログに表示されます。
- 結果が以前のタスクから引き継がれることはなく、スキルが失敗した場合は、それ以降の発言の前にタスクが終了します。

捏造された数、計測前に主張された数、失敗したスキル、古い結果については、回帰テストで確認しています（`ResultReportingPlayModeTests`）。

![Llama が move_to、count_people、speak を計画し、Unity が研究所の近くに 2 人いると計測。v1.1.0 Windows ビルド。](docs/screenshots/count-people.png)

## エージェントの設定とスキルの追加

`Assets/StreamingAssets/agents.json` で、既存の各エージェントの肩書き、性格、スキルを設定します。このファイルは起動時に
検証されます。不明なスキル、そのロールに許可されていないスキル、不明なロールは報告されたうえで除外されます。Windows ビルドでは
`AgentWorld_Data/StreamingAssets/agents.json` にあります。

```json
{ "id": "grace", "role": "explorer", "title": "Explorer",
  "skills": ["move_to", "inspect", "report_findings", "count_people", "speak", "wait"] }
```

注意点：
- `agents.json` は既存の 3 人のエージェント（Ada、Grace、Linus）を設定するもので、新しいキャラクターは作れません。
- **JSON だけでは新しいスキルは作れません。** 新しいスキルは C# で `SkillRegistry.Register(...)` を使って書き、そのあとエージェントの
  `skills` に追加します。

### 新しい C# スキルの追加

1. `CustomSkills.RegisterAll()` の中で `SkillRegistry.Register(new Skill { ... })` を使って登録します。ID、許可するロール、
   パラメーター、`Validate` 関数（アクションを却下するときはエラー文字列を返す）、Unity のメインスレッドで動く非同期の `Execute`
   関数を指定します。何かを計測するスキルなら `ReportsResult = true` にします。
2. そのスキルの ID をエージェントの `skills`（`agents.json`）に追加します。
3. ゲーム中に **K** を押してスキルを選び、**Validate** と **Run** で試します。
4. **AgentWorld → Update Skill Docs** を実行して、開発者ガイドのスキルリファレンスを再生成します。リファレンスが古いとテストが失敗します。

動作する `count_people` の完全なソースは [docs/DEVELOPER_GUIDE.md](docs/DEVELOPER_GUIDE.md) にあります。

## はじめに

### 1. Ollama とモデルをインストールする

1. Windows 版 Ollama をインストール：<https://ollama.com/download/windows>
2. ターミナルを開いて `ollama pull llama3.2` を実行
3. `ollama list` で確認（`llama3.2:latest` が表示されれば OK）

ライブ推論を使うときは Ollama が起動している必要があります。起動していない場合、ゲームには *offline (start Ollama)* と表示されます。
Ollama はローカルだけで使い、ポート 11434 をインターネットに公開しないでください。

### 2a. Windows ビルドを実行する

[GitHub Releases](https://github.com/tanakaseidy3103/AgentWorld/releases) から Windows 用 ZIP をダウンロードし
（v1.1.0 は `AgentWorld-Windows-x64-v1.1.0.zip`。Skill Library を含みます）、**フォルダー全体** を解凍して `AgentWorld.exe` を実行します。
実行ファイルと同じフォルダーに `AgentWorld_Data/`、`UnityPlayer.dll`、`MonoBleedingEdge/`、`D3D12/` が必要です。

### 2b. Unity プロジェクトを開く

1. Unity Hub → **Add project from disk** → このフォルダー → エディター **6000.0.60f1**
2. 初めて開いたときに、ワールド（アート、プレハブ、シーン）が自動生成されます。**AgentWorld → Rebuild World** でいつでも再生成できます。
3. `Assets/AgentWorld/Scenes/Main.unity` を開いて **Play** を押します。
4. プレイヤーを自分でビルドするには：**AgentWorld → Build Windows**（出力先は `Builds/Windows/`）。

任意の環境変数：`AGENTWORLD_MODEL`（既定値 `llama3.2`）、`AGENTWORLD_OLLAMA_URL`（既定値 `http://localhost:11434`）、
`AGENTWORLD_TIMEOUT`（1 リクエストあたりの秒数、既定値 90）。

### 操作方法

| キー | 操作 |
|---|---|
| WASD | 歩く |
| M | ミッションバー：自由な文章で依頼を入力 |
| K | Skill Library：スキルの閲覧、確認、安全なテスト |
| E | 研究所のコンピューターの前：ターミナル。エージェントの隣：会話 |
| Tab | Mission Control の表示／非表示 |
| F5 / F9 | セーブ／ロード |

### ターミナルコマンド（研究所のコンピューター）

```
mission <objective>           複数エージェントのミッションを開始。mission status | mission stop
<3 語以上の任意の文>           Ada が振り分け：ミッション、偵察、"What is Linus doing?"、"What can Linus build?" など
agent builder|explorer|assistant <task>    1 人のエージェントが単独で計画・行動
skills                        登録済みスキルと各エージェントの権限
skill <id> | skill test <agent> <json> | skill run <agent> <json>   1 つのスキルを確認・安全にテスト
eval list | eval run <scenario> | eval report
world status | world structures | ai status | help
```

## 評価

```
eval list
eval run village        # ほかに: farm, unsupported
eval report             # 直近のミッションのレポート
```

レポートには、期待されたステータスに対するミッションのステータス、建設された建物、完了・失敗したタスク、無効なモデル応答
（バリデーターによる再試行）、リカバリー、会話のターン数、所要時間が含まれます。JSON のコピーは
`%USERPROFILE%\AppData\LocalLow\DefaultCompany\AgentWorld\evaluations\` に保存されます。

## 結果

2026 年 11 月 4 日、ノート PC（Intel i7-13650HX、16 GB RAM、RTX 3050 6 GB）上で実際の Llama 3.2 3B を使って計測。
所要時間はハードウェアと、モデルがすでに読み込まれているかどうかによって変わります。

| 実行内容 | 結果 |
|---|---|
| 評価 `village` | Succeeded（合格）、家 2/2、無効な応答 0、18.0 秒 |
| 評価 `farm` | Succeeded（合格）、家 2/2 と農場 1/1、28.8 秒 |
| 評価 `unsupported`（「湖の上の巨大な石の城」） | Unsupported（合格）、説明付きで拒否、1.9 秒 |
| 専門エージェントへの振り分け、典型的な依頼 5 件 | 5/5 が期待どおりに振り分け |
| Windows ビルド（1920x1080）での村ミッション | Succeeded、家 2/2、プレイヤーログに例外なし |
| v1.1.0 Windows ビルド：評価 `village`（デモ動画で使用） | Succeeded（合格）、家 2/2、タスク 5 件完了、無効な応答 0、44.2 秒 |
| v1.1.0：Grace に「how many people are in the lab right now?」 | Llama が `move_to → count_people → speak` を計画、Unity が 2 人と計測 |
| v1.1.0 ライブテスト `LiveLlama_GraceCountsPeople_SpeaksOnlyTheMeasuredCount` | 合格：Llama が `count_people` を選び、計測されていない数値は発言されなかった |

開発中に村ミッションをさらに 10 回実行し、9 回が Succeeded、1 回が Partial でした（Ada が計画より少ない建設地を選んだため）。
所要時間はハードウェアと、モデルがすでに読み込まれているかどうかによって変わります。

## テスト

```
Unity.exe -batchmode -quit -projectPath . -executeMethod AgentWorld.EditorTools.WorldBuilder.Build
Unity.exe -batchmode -projectPath . -runTests -testPlatform EditMode -testResults edit.xml
Unity.exe -batchmode -projectPath . -runTests -testPlatform PlayMode -testResults play.xml
```

2026 年 11 月 4 日時点（v1.1.0）：**EditMode 33/33 合格、PlayMode 42 合格・0 失敗**。オプトインのライブ Llama テスト 6 件は
既定でスキップされます。以前のフル実行で 1 度、Linus がまだ歩いている途中で `Builder_BuildsHouseNearLake_AndItPersists` が
タイムアウトしました。テストの待ち時間は 30 秒でしたが、歩行には最大 40 秒かかることがあります。現在のタイムアウトは 90 秒で、
繰り返し実行で 5/5 合格しました。テストには決定的なモック LLM を使い、その結果は `mock-llama` と表示され、Llama の結果として
報告されることはありません。ライブモデルのテストはオプトインです。例：

```
Unity.exe -batchmode -projectPath . -runTests -testPlatform PlayMode -testFilter AgentWorld.Tests.MissionPlayModeTests.LiveLlama_EvaluationSuite
Unity.exe -batchmode -projectPath . -runTests -testPlatform PlayMode -testFilter AgentWorld.Tests.ResultReportingPlayModeTests.LiveLlama_GraceCountsPeople_SpeaksOnlyTheMeasuredCount
```

## アーキテクチャ

```
Player ─► M bar / terminal ─► ExpertRouter (Ada, Llama): mission | scout | status | capabilities | explain | unsupported
                                  │
                                  ▼
                         MissionControl: delegation (Llama) → scouting (Unity measures) → dialogue (Llama)
                                         → site selection (Llama, validated) → construction (Unity, with recovery)
                                  │
  LlamaAgentBrain (per agent): state machine, memory, timeouts, cancellation
  SkillRegistry: id · roles · parameters · Validate · Execute · safety        agents.json → AgentConfigs
  PlanValidator: registered skill? allowed for this agent? valid in the current world?
  ILlmClient → OllamaClient (async UnityWebRequest) → Ollama → Meta Llama 3.2 (local)
  WorldSaveManager → world.json v3 · Evaluation → JSON reports
```

詳細（英語）：[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · 開発者ガイド：[docs/DEVELOPER_GUIDE.md](docs/DEVELOPER_GUIDE.md) ·
デモ台本：[docs/DEMO.md](docs/DEMO.md) ·
リリースノート：[v1.1.0](docs/RELEASE_NOTES_v1.1.0.md)、[v1.0.0](docs/RELEASE_NOTES_v1.0.0.md)

## 既知の制限

- 建物は家と農場の 2 種類のみです（1 ミッションにつき家は最大 3 軒、農場は 1 つ。エージェントが建てる建物は合計 12 個まで）。
  道路や橋などの建物はありません。
- `agents.json` で設定できるのは既存の 3 人のエージェントだけです。新しいキャラクターやロールにはコードが必要です。すべてのエージェントが同じモデルを使います。
- 新しいスキルは C# で書きます。プラグインの読み込みやスクリプト機能はありません。`water_crops` と `trade_items` は
  ドキュメントのみのアイデアで、実装されていません。
- SkillResult によるガードが認識するのは、数字や一般的な英語の数詞（"two"、"nobody" など）で述べられた結果です。会話の中の
  それ以外の自由な主張はチェックされません。
- Llama 3.2 3B はミッションで指定された場所以外の建設地を選ぶことがあり、エージェントの会話はモデルが生成したテキストです。
  検証されるのは選ばれた建設地と行動だけで、会話の中のすべての主張が検証されるわけではありません。
- 移動は直線と横へのよけ動作によるもので、完全な経路探索ではありません。
- ミッションは 1 つずつ実行され、セーブデータをロードしても再開されません。
- ゲーム内の UI とドキュメントは英語です。依頼は、Llama が理解できるほかの言語でも入力できます。

## ハッカソン期間中に制作

このリポジトリのすべてのコードとアートは、ハッカソン期間中に制作されました（git の履歴は 2026 年 11 月 3 日から）。
ピクセルアートは自作のコード（`WorldBuilder.cs`、`RuntimeArt.cs`）によって手続き的に生成されており、サードパーティの
アートアセットは使用していません。

## ライセンス

[MIT](LICENSE)

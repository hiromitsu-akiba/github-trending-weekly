---
layout: default
title: "GitHubトレンドリポジトリ レビュー(週間: 2026年12月3日時点)"
---

# GitHubトレンド週間レビュー（2026年12月3日時点）

## 全体トレンドの概観

AIエージェントが作った画面や成果物を、人が確認・修正するための道具が引き続き中心となっている。Plannotatorは計画や図へのコメント、Open Code Reviewはコードの点検、Chrome DevTools MCPはブラウザーでの調査を担う。Stitch Skills、Modern Web Guidance、Astryxではエージェントに設計情報や実装の規約を渡す使い方が共通する。

今回はObsidianのスキル集も加わり、既存のノートや調査メモをAIから扱う用途が目を引く。Nodは個人のアプリをまたぐ継続作業、last30days-skillは複数サイトの調査、ffmpeg-skillは動画編集と出力検査を支援する。新しい情報を生成する作業に加え、手元の情報や成果物を整理する作業にも利用先が広がっている。

個別の更新では共有キャンバス、取得失敗の表示、終了コード、出力ファイルの照合などが見どころとなる。業務で試す場合は、できたという応答に加え、保存結果や実行履歴まで確かめたい。スター数は注目の目安であり、品質や自社業務への適合性を保証するものではない。

## リポジトリ別サマリー

### 1. backnotprop/plannotator

- **リンク**：[https://github.com/backnotprop/plannotator](https://github.com/backnotprop/plannotator)
- **概要・目的**：AIエージェントが作った計画、仕様、コード変更などをブラウザーで確認し、コメントをエージェントへ返すレビュー用ツール。
- **主な特徴**：計画、Markdown、HTML、動作中のローカル画面、コード差分へコメントを付ける。Inboxでは複数のエージェントから届く質問や成果物をまとめて確認できる。Apache-2.0またはMITのデュアルライセンス。[README](https://github.com/backnotprop/plannotator#readme)
- **想定用途・対象者**：実装前に計画を承認したい開発者、AIの変更内容をレビューする担当者、並行する作業の質問や成果物を確認する人。
- **その他特筆事項**：v0.29.9のインストーラー変更などについて、作者はWindows実機での確認が未実施と説明している。利用するエージェントのバージョンと連携動作を確かめたい。総スター16,208（今週+1,177）。
- **トレンド入りの理由**：12月1日のv0.29.9ではInboxの各スレッドで人とエージェントが共有するキャンバスと、図の部分ごとにコメントする機能を追加した。文章やコードに加えて、構成図を使って意図を伝えたい需要が注目の背景として考えられる。掲載との直接的な因果は未確認。[v0.29.9公式リリース](https://github.com/backnotprop/plannotator/releases/tag/v0.29.9)

### 2. google-labs-code/stitch-skills

- **リンク**：[https://github.com/google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)
- **概要・目的**：Google Stitchをコーディングエージェントから利用し、画面設計と実装を進めるためのスキル・プラグイン集。
- **主な特徴**：設計、実装、補助機能の3プラグインに16のスキルを収録する。既存コードからの設計抽出、Stitchへの取り込み、ReactやReact Nativeへの展開、複数画面の生成などを扱う。Apache-2.0。[README](https://github.com/google-labs-code/stitch-skills#readme)・[ライセンス](https://github.com/google-labs-code/stitch-skills/blob/HEAD/LICENSE)
- **想定用途・対象者**：画面の試作から実装への受け渡しを短くしたい開発者、既存サイトの見た目を整理したい担当者、複数画面のデザインをそろえたいチーム。
- **その他特筆事項**：StitchのMCP接続設定や、スキル同士の依存関係を確認する必要がある。Googleが公式サポートする製品ではない旨が明記されている。総スター15,696（今週+2,668）。
- **トレンド入りの理由**：公式プラグインではコードからの設計復元、設計情報の管理、生成した画面の実装を一連の作業として提供している。既存画面の改修にも使い道があり、試作と実装を往復する負担を減らせる点が継続的な関心の背景と考えられる。今回の増加を説明する新しい公式発表は確認できていない。[公式プラグイン紹介](https://github.com/google-labs-code/stitch-skills/releases/tag/v1.0)

### 3. GoogleChrome/modern-web-guidance-src

- **リンク**：[https://github.com/GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)
- **概要・目的**：コーディングエージェントへ、現在のWeb標準やブラウザー互換性を踏まえた実装指針を渡すModern Web Guidanceの原稿・評価用リポジトリ。
- **主な特徴**：HTML、CSS、ブラウザーAPI、アクセシビリティ、性能改善のガイドを備える。既存コードを調べる近代化ワークフローや評価資料も含む。コードはApache-2.0、ガイドはCC BY 4.0。通常利用向けの配布先と、この原稿リポジトリは分かれている。[README](https://github.com/GoogleChrome/modern-web-guidance-src#readme)
- **想定用途・対象者**：AIが生成したフロントエンド実装の古い書き方を見直したい開発者、互換性やアクセシビリティを確認するレビュー担当者。
- **その他特筆事項**：導入にはNode.js 22以降が必要。匿名の利用情報送信は無効化できる。ガイドの推奨を採用する場合も、対象ブラウザーで動作を確認したい。総スター12,411（今週+1,420）。
- **トレンド入りの理由**：公式の1.0紹介では既存コードを調べる近代化手順、専門家によるガイドの確認、ブラウザー互換性の情報、Firefox・Edgeとの協力を説明している。AIが生成した古い書き方を、互換性を確かめながら見直す用途が関心の背景と考えられる。今週の掲載の直接要因は未確認。[Chrome開発者ブログ](https://developer.chrome.com/blog/modern-web-guidance-v1)

### 4. n8n-io/nod

- **リンク**：[https://github.com/n8n-io/nod](https://github.com/n8n-io/nod)
- **概要・目的**：個人のアプリやWebサイトにつなぎ、依頼した作業を実行するn8n LabsのパーソナルAIエージェント。n8n本体とは別のアプリ。
- **主な特徴**：ローカルの作業環境とブラウザー、外部アプリ接続、定期実行を備える。記憶した情報を利用者が確認・編集でき、作業のルールと承認を管理する。Apache-2.0。[README](https://github.com/n8n-io/nod#readme)
- **想定用途・対象者**：請求書の収集、会議前の情報整理、個人用の定期確認などを、複数のアプリをまたいで自動化したい利用者。
- **その他特筆事項**：研究プレビューで、Windows 11版にはWSL 2が必要。利用情報送信は既定で有効。AI提供元や接続サービスへの通信があり、安全性の判定にもモデルを使うため、承認機能だけで誤操作を防げるとは限らない。総スター6,260（今週+2,709）。
- **トレンド入りの理由**：11月10日の公式発表では一人のアカウントにつないだ継続的な作業を担当するアプリとして公開した。現在のREADMEは会議前の整理、請求書の回収、記憶の編集、実行履歴まで具体的に説明している。個人の仕事を継続して任せる用途が関心の背景と考えられるが、週間増分が拡大した直接要因は未確認。[n8n公式発表](https://blog.n8n.io/meet-nod/)

### 5. alibaba/open-code-review

- **リンク**：[https://github.com/alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- **概要・目的**：コード変更やファイル群を調べ、不具合候補とその根拠を提示するAIコードレビューツール。
- **主な特徴**：差分レビューとファイル全体の検査に対応する。CLIが対象選択やルール、網羅状況を管理し、モデルが周辺コードを調べる。委譲モードではホスト側エージェントが分析を担当し、ネイティブモードとは実行経路が異なる。Apache-2.0。[README](https://github.com/alibaba/open-code-review#readme)
- **想定用途・対象者**：変更範囲の見落としを減らしたいレビュー担当者、既存のAI開発環境へコード点検を組み込みたいチーム。
- **その他特筆事項**：作者の評価結果を、そのまま自社コードでの精度保証とは扱えない。指摘の妥当性と、検査されなかった範囲の両方を確認したい。総スター57,899（今週+1,678）。
- **トレンド入りの理由**：12月2日のv1.14.7ではAntigravity連携や解析試行の記録を追加し、直前のバージョンでは除外ファイルの記録とレビュー状態の表示を修正した。導入先を増やしつつ、何を調べ、何を除外したか確認しやすくする更新は実務上の関心につながると考えられる。更新と掲載の直接的な因果は未確認。[公式リリース](https://github.com/alibaba/open-code-review/releases)

### 6. mvanhorn/last30days-skill

- **リンク**：[https://github.com/mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **概要・目的**：テーマに関連する最近の投稿、議論、公開情報を複数の情報源から調べ、出典付きの調査結果をまとめるスキル。
- **主な特徴**：Reddit、Hacker News、GitHubなどの情報源に加え、設定に応じてSNSや動画も扱う。検索計画、重複整理、コメントの収集、ローカルへの調査保存を備える。MIT。[README](https://github.com/mvanhorn/last30days-skill#readme)
- **想定用途・対象者**：技術選定の下調べ、利用者の不満の把握、勉強会や提案資料の話題探しを行う開発者・調査担当者。
- **その他特筆事項**：情報源ごとに認証や取得制限が異なる。候補を並べ替える標準の処理では、環境変数にある他用途のAPIキーも使い、調査テーマや候補文をAI提供元へ送る場合がある。送信範囲と一次資料を確認したい。総スター79,567（今週+4,684）。
- **トレンド入りの理由**：v4.9.0では、GitHubの調査期間の適用、将来日付の除外、証拠と元投稿の対応、取得失敗の表示などを修正した。情報源を増やすだけでなく、調査範囲や根拠を正しく扱う改善が利用継続の背景として考えられる。スター増加の直接要因は未確認。[v4.9.0公式リリース](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.9.0)

### 7. ChromeDevTools/chrome-devtools-mcp

- **リンク**：[https://github.com/ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- **概要・目的**：AIエージェントがChromeを操作し、画面、通信、コンソール、性能情報を調べるためのMCPサーバーとCLI。
- **主な特徴**：Puppeteerによる操作、性能トレース、ネットワーク調査、CSSの確認などを提供する。画面上の問題とブラウザー内部の情報を組み合わせて調べられる。Apache-2.0。[README](https://github.com/ChromeDevTools/chrome-devtools-mcp#readme)・[ライセンス](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/HEAD/LICENSE)
- **想定用途・対象者**：Web画面の不具合調査、通信失敗時のテスト、描画や速度の問題を再現したい開発者・テスト担当者。
- **その他特筆事項**：公式の対象はChromeとChrome for Testing。利用統計の送信と、性能調査時のCrUXへのURL照会は別の設定で無効化する。接続先ブラウザーで扱う情報の範囲も確認したい。総スター60,211（今週+922）。
- **トレンド入りの理由**：12月2日のv1.15.0ではCodex向けプラグイン定義、一定時間使わないブラウザーやCLI常駐処理の終了、ツール失敗時にCLIが非ゼロの終了コードを返す修正などを加えた。継続実行時の資源管理と、失敗を検知できる自動テストへの需要が背景として考えられる。掲載との直接的な因果は未確認。[v1.15.0公式リリース](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.15.0)

### 8. tradermonty/claude-trading-skills

- **リンク**：[https://github.com/tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)
- **概要・目的**：市場の確認、銘柄調査、リスクの点検、取引記録の振り返りを支援するClaude向けスキル集。
- **主な特徴**：毎日の市場確認、週次の保有状況レビュー、取引前の確認、記録からの改善をワークフローとして整理する。API不要で始める経路と、データ提供サービスへ接続する経路を分けている。MIT。[README](https://github.com/tradermonty/claude-trading-skills#readme)
- **想定用途・対象者**：金融情報の調査を定型化したい人、判断材料と記録をそろえたい利用者。開発面では複数スキルを順番に実行する構成の参考になる。
- **その他特筆事項**：必要な市場データやAPI契約は機能ごとに異なる。分析の出力は利益の保証や、そのまま実行する取引指示として扱えない。総スター9,508（今週+1,076）。
- **トレンド入りの理由**：公式READMEは個別の分析スキルを列挙するだけでなく、開始手順、実行する順序、継続的な記録と振り返りまで示す。専門分野の作業を再利用可能な手順へまとめる構成が注目背景と考えられる。今回の掲載を説明する特定の公式発表は確認できていない。[公式の開始手順・ワークフロー](https://github.com/tradermonty/claude-trading-skills#readme)

### 9. ag-ui-protocol/ag-ui

- **リンク**：[https://github.com/ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)
- **概要・目的**：エージェントのバックエンドと、利用者が操作する画面をつなぐためのイベント通信プロトコル。
- **主な特徴**：応答の逐次表示、ツールの実行状況、画面とエージェントの状態共有、中断・再開、子エージェントの実行元の識別を扱う。JSON Schemaと複数言語のSDKを提供する。MIT。[README](https://github.com/ag-ui-protocol/ag-ui#readme)
- **想定用途・対象者**：AIの途中経過を表示する業務アプリ、利用者の確認を挟む処理、複数エージェントの作業状況を示す画面を開発する人。
- **その他特筆事項**：通信形式をそろえても、認証、権限、切断後の再接続、イベントの重複処理などはアプリ側で設計する必要がある。総スター22,493（今週+808）。
- **トレンド入りの理由**：公式の1.0告知では仕様を固定し、バックエンドと画面が共有できる安定した通信仕様として提供する方針を示した。応答の途中表示や人の介入を、エージェントの実装ごとに作り直す負担を減らしたい需要が関心の背景と考えられる。1.0は以前から公開されており、今週の掲載の直接要因は未確認。[公式1.0告知](https://github.com/ag-ui-protocol/ag-ui/discussions/2792)

### 10. meta/astryx

- **リンク**：[https://github.com/meta/astryx](https://github.com/meta/astryx)
- **概要・目的**：Metaが公開する、Reactアプリ向けのUIコンポーネントと開発用ツール群。
- **主な特徴**：React 19とStyleXを基盤に、多数のUI部品、テーマ、CLIを提供する。利用側からのスタイル調整に加え、エージェントが実装規約を参照するためのガイドも用意する。MIT。[README](https://github.com/meta/astryx#readme)
- **想定用途・対象者**：業務画面の部品を統一したいReact開発チーム、人とAIで同じ部品・規約を使って画面を実装したい担当者。
- **その他特筆事項**：ベータ版。ReactやStyleX、CLIの動作条件を既存環境と照合したい。導入支援が生成するエージェント用ガイドも、既存のプロジェクト規約と合わせて確認する。総スター34,478（今週+1,429）。
- **トレンド入りの理由**：公式変更履歴にはスマートフォン向けダイアログの動きや幅、短縮されたボタン名のキーボード操作時の表示など、画面部品の細部を整える更新がある。人とAIが共通の部品を使い、操作性のばらつきを抑えられる点が継続的な関心の背景と考えられる。個別更新と掲載の直接的な因果は未確認。[公式変更履歴](https://astryx.atmeta.com/changelog)

### 11. pookjw/HermesEnabler

- **リンク**：[https://github.com/pookjw/HermesEnabler](https://github.com/pookjw/HermesEnabler)
- **概要・目的**：Apple WatchでHermèsの文字盤を有効化するための個人向けカスタマイズツール。
- **主な特徴**：対応するwatchOS環境の機器情報を変更し、文字盤の利用条件へ働きかける。通常の文字盤アプリとは異なり、機器側の設定変更と復元手順を伴う。MIT。[README](https://github.com/pookjw/HermesEnabler#readme)・[ライセンス](https://github.com/pookjw/HermesEnabler/blob/HEAD/LICENSE)
- **想定用途・対象者**：対応OSや署名・導入方法を理解したうえで、個人所有のApple Watchの表示を調べたい技術利用者。
- **その他特筆事項**：READMEのv2はwatchOS 27.0から27.3 beta 1を対象とし、watchOS 26は非対応。アプリ削除前にMobileGestaltのバックアップを復元する注意がある。すべての機種・OSでの動作を保証するものではない。総スター2,760（今週+251）。
- **トレンド入りの理由**：現在のREADMEでは対応OSの条件と復元時の注意に加え、ビルドや導入、問題の切り分けを扱うエージェント向けプラグインも案内している。個人端末のカスタマイズを調べる利用者の関心が背景として考えられる。今週の増加を説明する公式告知や直接要因は確認できていない。[作者のREADME](https://github.com/pookjw/HermesEnabler#readme)

### 12. we-promise/sure

- **リンク**：[https://github.com/we-promise/sure](https://github.com/we-promise/sure)
- **概要・目的**：収支、口座、資産、予算などをまとめて管理する、自己ホスト可能な個人向け財務管理アプリ。
- **主な特徴**：金融データの取り込み、分類、支出や資産の表示、外部クライアント向けAPIなどを提供する。開発が終了したMaybeをコミュニティが継承している。AGPL-3.0。[README](https://github.com/we-promise/sure#readme)
- **想定用途・対象者**：個人の財務データを自分の環境で管理したい人、金融データ連携や家計管理アプリの構成を調べる開発者。
- **その他特筆事項**：金融機関や地域によって利用できる連携が異なる。通貨・取引日の解釈、重複取り込み、バックアップと復元を確認してから利用範囲を広げたい。総スター18,836（今週+945）。
- **トレンド入りの理由**：12月1日公開のv2026.11.30では、ブラウザー通知、週次の整理チェック、収支の可視化、取引編集時のルール適用などを追加した。日々の財務データで確認すべき箇所を見つけやすくする改善が関心の背景と考えられる。通知や資産統合表示にはプレビュー設定などの条件があり、掲載との直接的な因果も未確認。[公式リリース](https://github.com/we-promise/sure/releases/tag/v2026.11.30)

### 13. obsidianmd/obsidian-skills

- **リンク**：[https://github.com/obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)
- **概要・目的**：Obsidianのノートや関連する公開形式を、AIエージェントが正しく作成・編集するための公式スキル集。
- **主な特徴**：Obsidian独自のMarkdown、表形式でノートを扱うBases、図や接続を表すJSON Canvas、CLI操作、デスクトップ画面を開かない同期・公開、Web記事の抽出などを扱う。スキル集はMIT。[README](https://github.com/obsidianmd/obsidian-skills#readme)・[ライセンス](https://github.com/obsidianmd/obsidian-skills/blob/HEAD/LICENSE)
- **想定用途・対象者**：調査メモをノート間リンクで整理する人、既存のObsidian資産から資料の下地を作る担当者、ノートの書式を保って一括編集したい利用者。
- **その他特筆事項**：スキル集とObsidian本体・同期・公開サービスの利用条件は別。CLIやHeadlessにはそれぞれの環境が必要で、クラウド上のエージェントへVaultを同期する構成では保管先も変わる。総スター55,855（今週+2,082）。
- **トレンド入りの理由**：公式リリースでは複数エージェント向けのプラグイン化、Headless対応、対応クライアントの拡大を進めている。初回同期前の確認や、抽出したWebページを命令として扱わない修正もある。ノート資産を既存のAI環境から使いたい需要が関心の背景と考えられるが、今回の掲載の直接要因は未確認。[公式リリース](https://github.com/obsidianmd/obsidian-skills/releases)

### 14. dream-num/univer

- **リンク**：[https://github.com/dream-num/univer](https://github.com/dream-num/univer)
- **概要・目的**：表計算や文書の編集機能をWebアプリへ組み込むためのOffice SDK。完成したOfficeアプリを導入するだけでなく、自社の画面へ編集体験を埋め込む用途を持つ。
- **主な特徴**：データモデル、数式、描画、編集、プラグイン、コマンドと取り消し処理を備える。画面を表示せず処理する使い方にも対応する。公開コアはApache-2.0で、商用拡張とは提供範囲が分かれる。[README](https://github.com/dream-num/univer#readme)
- **想定用途・対象者**：業務データを表や文書で編集するアプリ、AIの変更案を利用者が確認・修正する画面を開発するチーム。
- **その他特筆事項**：公式の1.0製品紹介には複数種類のエディターが含まれるが、すべてがこのリポジトリだけで利用できるわけではない。必要機能のライセンス、Office形式の互換性、関連パッケージのバージョンを確認したい。総スター32,415（今週+731）。
- **トレンド入りの理由**：公式1.0紹介では異なる種類の文書を埋め込んだまま編集する機能や、表計算・文書などで共有するプラグインとコマンドを説明している。AIの結果を業務データとつなぎ、人が編集・修正できるアプリを作る用途が注目の背景として考えられる。製品紹介には商用機能も含まれ、今週の掲載の直接要因は未確認。[Univer 1.0公式紹介](https://docs.univer.ai/blog/univer-1-0)

### 15. kajisho5/ffmpeg-skill

- **リンク**：[https://github.com/kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
- **概要・目的**：AIエージェントからFFmpegを使い、動画・音声の編集と、編集結果の検査を進めるためのスキル・ツール群。
- **主な特徴**：ローカルのPythonツールを備え、切り出し、結合、字幕、縦横比調整、音量調整などを扱う。入力の調査、編集、検査、出力ファイルの再確認を手順化し、HTMLのレビュー画面も生成できる。スキルはMIT、FFmpeg本体などは別のライセンス条件に従う。[README](https://github.com/kajisho5/ffmpeg-skill#readme)
- **想定用途・対象者**：研修や操作デモの録画を整える担当者、同じ編集を繰り返す人、編集条件と出力検査を記録したい開発者。
- **その他特筆事項**：FFmpeg 6.1以降などの動作条件がある。安定した互換性を約束するコアと、変更の可能性があるベータのツールを分けている。検査結果に加え、字幕の意味、編集位置、音や映像の最終確認が必要。総スター13,713（今週+2,675）。
- **トレンド入りの理由**：v4.39.0では透過映像を連番PNGと管理用ファイルへ書き出し、フレーム数や透過情報を元映像と照合する機能を追加した。その前の更新では黒画面・静止・無音を検出した区間の表示も改善した。編集後の検査から修正箇所の特定まで支援する点が注目背景と考えられる。掲載との直接的な因果は未確認。[公式リリース](https://github.com/kajisho5/ffmpeg-skill/releases)

レビュー対象15件／サマリー完成15件。

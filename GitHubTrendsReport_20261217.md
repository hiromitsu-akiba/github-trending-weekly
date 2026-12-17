---
layout: default
title: "GitHubトレンドリポジトリ レビュー(週間: 2026年12月17日時点)"
---

# GitHubトレンド週間レビュー（2026年12月17日時点）

## 全体トレンドの概観

AIに渡す情報と、作業の継続方法を整える道具が目立つ。Context Modeは大量のツール出力から必要な部分を取り出し、Hindsightは履歴から情報を保存・検索する。icm-architectはフォルダとMarkdownで手順や状態を表す。同じ情報管理でも、入力の節約、長期記憶、作業構造の設計では役割が異なる。

エージェントを日常の作業へつなぐ仕組みも多い。MiniMax CodeやHermes Agentは実行環境、Orcaは複数の作業と端末、LangBotはチャットからの利用を支援する。SalesforceやOpenAIのプラグイン集、個人のスキル集も並び、指示文だけでなく接続設定や確認手順をまとめて配る用途が広がっていると読める。

MagnitudeとBasaltはローカル推論の継続的な検討対象になる。一方で、ニュース集約、顧客管理、成人向けメディアのクライアントなど、利用者も目的も異なるアプリを含む。掲載全体を企業のAI導入需要と同一視せず、業務で試す対象は必要機能、送信範囲、実行権限で選びたい。

## リポジトリ別サマリー

### 1. mksglu/context-mode

- **リンク**：[https://github.com/mksglu/context-mode](https://github.com/mksglu/context-mode)
- **概要・目的**：コーディングエージェントへ大量のツール出力をそのまま渡さず、必要な箇所を検索して返すプラグイン。
- **主な特徴**：ローカルのSQLite索引、出力の検索、セッションの再開、コードを使ったデータ処理を備える。ライセンスはソース公開型のELv2。[README](https://github.com/mksglu/context-mode#readme)
- **想定用途・対象者**：長いログ、テスト結果、多数の文書を調べる開発者や、長時間のエージェント作業で入力情報を整理したい利用者。
- **その他特筆事項**：ローカル版と別契約のGatewayでは保存先と送信範囲が異なる。実行コードは利用者の権限で動くため、エージェント自体の権限制御が必要。総スター41,766（今週+6,499）。
- **トレンド入りの理由**：12月16日のv2.2.21では大きなツール出力の分割処理やセッション再開、保存情報の削除などを修正した。大量の出力を扱う実用面の改善は注目材料と考えられるが、スター増加の直接要因は未確認。[公式リリース](https://github.com/mksglu/context-mode/releases)

### 2. BitterSecurity/Decepticon

- **リンク**：[https://github.com/BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **概要・目的**：複数の専門エージェントと検証用ツールを組み合わせる、レッドチーム向けのセキュリティ検証基盤。
- **主な特徴**：調査・分析などの役割分担、ブラウザーや解析ツールとの連携、知識グラフ、実行環境の分離を備える。Apache-2.0。[README](https://github.com/BitterSecurity/Decepticon#readme)
- **想定用途・対象者**：所有者の明示的な許可を得た環境で、検証手順やエージェントの挙動を評価するセキュリティ担当者。
- **その他特筆事項**：Rustへの移植とデスクトップ版は開発中。自己ホストするWeb版もREADMEでは予告扱いで、現在利用できるOSS版と区別が必要。総スター17,964（今週+7,756）。
- **トレンド入りの理由**：作者は有料だったWebアプリを無償の自己ホスト用Dockerイメージとして提供する方針とプレビューを案内している。検証状況を画面から追える構想は注目材料と考えられる。ただし、公開予告を配布完了とは扱えず、今週の増加との因果も未確認。[公式README](https://github.com/BitterSecurity/Decepticon#readme)

### 3. twobirdsfly/Hentai-Park

- **リンク**：[https://github.com/twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)
- **概要・目的**：第三者サイトの成人向けメディアを扱う、個人利用向けのクライアントアプリ。
- **主な特徴**：複数形式の表示、閲覧状態やコレクションの管理、設定のバックアップなどを備える。AGPL-3.0。[README](https://github.com/twobirdsfly/Hentai-Park#readme)
- **想定用途・対象者**：READMEでは成人の個人利用者を対象としている。業務向けツールとは利用目的が異なる。
- **その他特筆事項**：作者が日常利用向けとして確認しているのはAndroidスマートフォン版で、他の端末向けは試作・検証段階を含む。第三者サイトのコンテンツ自体はホストしない。総スター18,585（今週+12,710）。
- **トレンド入りの理由**：現在のREADMEはAndroid向けから複数端末向けへの開発と、メディア管理機能を案内している。個人向けクライアントへの関心が背景として考えられるが、今週の増加を説明する公式告知は特定できなかった。[公式README](https://github.com/twobirdsfly/Hentai-Park#readme)

### 4. langbot-app/LangBot

- **リンク**：[https://github.com/langbot-app/LangBot](https://github.com/langbot-app/LangBot)
- **概要・目的**：Slack、Discord、TelegramなどのチャットへAIエージェントを接続するボット基盤。
- **主な特徴**：知識ベース、視覚的なワークフロー、定期実行、MCP、複数のモデルや外部エージェントとの連携を備える。自己ホストとクラウドを選べる。Apache-2.0。[README](https://github.com/langbot-app/LangBot#readme)
- **想定用途・対象者**：社内資料の問い合わせ、コミュニティ対応、通知や定期報告をチャットへ組み込みたい担当者。
- **その他特筆事項**：接続先ごとに対応機能と保守範囲が異なる。デスクトップ版はベータで、PC停止中には動かない。総スター25,307（今週+5,035）。
- **トレンド入りの理由**：12月15日のv4.12.3で、返信を画像へ変換する機能、描画・検索サービスの選択、承認モード、定期タスクのツール制限などを更新した。チャット運用での制御を増やす改善は注目材料と考えられるが、スター増加との直接的な因果は未確認。[公式更新情報](https://langbot.app/en/changelog/v4.12.3)

### 5. MiniMax-AI/minimax-code

- **リンク**：[https://github.com/MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)
- **概要・目的**：ツールの実行、会話履歴の整理、長時間の作業を管理するコーディングエージェントの実行基盤。
- **主な特徴**：対話型ターミナル、CI向けCLI、TypeScript・Python SDK、ACP接続、QuickJSによるツール処理、複数作業を管理するBunnyのプレビューを備える。自社コードの基本ライセンスはMIT。[README](https://github.com/MiniMax-AI/minimax-code#readme)
- **想定用途・対象者**：既存モデルを使う開発エージェントの挙動を調べたい開発者、CIや独自アプリへ実行機能を組み込みたい担当者。
- **その他特筆事項**：公開ソースにはデスクトップアプリのUIを含まない。モデル利用料や外部サービスへの送信、個別ファイル・依存物のライセンスは別に確認する必要がある。総スター3,691（今週+1,071）。
- **トレンド入りの理由**：現在のREADMEでは入力の整理やツール呼び出しの実装と技術報告を公開している。同じモデルを動かす際の費用や監督作業を、実行基盤の設計から改善する方針が注目材料と考えられる。作者の評価値を一般的な性能保証とは扱えず、今週の増加原因も未確認。[公式README](https://github.com/MiniMax-AI/minimax-code#readme)

### 6. magnitudedev/magnitude

- **リンク**：[https://github.com/magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)
- **概要・目的**：GPUメモリ、通常のメモリ、SSDを組み合わせて大きなAIモデルを動かすローカル推論エンジン。
- **主な特徴**：MoEモデルの必要部分を予測して読み込み、機材に合わせた実行処理や共有キャッシュを使う。デスクトップ、CLI、OpenAI互換APIを備える。Apache-2.0。[README](https://github.com/magnitudedev/magnitude#readme)
- **想定用途・対象者**：ローカルモデルをコーディングツールへ接続したい開発者、手持ち機材での推論を比較する利用者。
- **その他特筆事項**：対応モデルの系列、必要なGPUメモリ、通常のメモリ、SSD帯域によって実用速度が変わる。接続するエージェントの外部通信も個別に確認する。総スター21,232（今週+6,972）。
- **トレンド入りの理由**：READMEは機材に合わせたモデル案内と既存エージェントへの接続を示す。大容量GPUを用意する負担を抑える方式は継続的な注目背景と考えられる。ただし、今週の増加を特定の更新に結び付ける根拠は未確認。[公式README](https://github.com/magnitudedev/magnitude#readme)

### 7. koala73/worldmonitor

- **リンク**：[https://github.com/koala73/worldmonitor](https://github.com/koala73/worldmonitor)
- **概要・目的**：ニュースや公開情報を地図上に集約する、国際情勢とインフラなどの監視ダッシュボード。
- **主な特徴**：地政学、海運、航空、市場、サイバー、気候などの情報層を持ち、AIによる整理や外部ツール向けの連携も用意する。AGPL-3.0-only。[README](https://github.com/koala73/worldmonitor#readme)
- **想定用途・対象者**：海外拠点や供給網に関わる情報を調べる担当者、ニュースの地理的な広がりを確認したい調査者。
- **その他特筆事項**：自己ホスト、無料公開版、有料サービスでは利用できるデータやAI・API機能が異なる。地図上の表示でも、原典、更新時刻、取得漏れの確認は必要。総スター95,222（今週+3,507）。
- **トレンド入りの理由**：現在のREADMEは複数分野の公開情報と出典を一つの画面へまとめる構成を案内している。個別のニュースを地理・インフラ情報と合わせて調べる用途は関心の背景と考えられる。特定の国際的出来事や更新が今週の増加を引き起こしたかは未確認。[公式README](https://github.com/koala73/worldmonitor#readme)

### 8. PurpleDoubleD/locally-uncensored

- **リンク**：[https://github.com/PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)
- **概要・目的**：チャット、画像・動画生成、コーディングエージェントを一つの画面で扱うローカルAIアプリ。
- **主な特徴**：モデル選択、生成物の管理、エージェントの操作画面を備え、任意でクラウド実行も利用できる。AGPL-3.0-only。[README](https://github.com/PurpleDoubleD/locally-uncensored#readme)
- **想定用途・対象者**：複数のAI機能をデスクトップで試したい利用者、モデルごとの必要機材や操作感を比較する開発者。
- **その他特筆事項**：画像・動画用のGPUメモリや機能の対応範囲はモデルとOSによって異なる。ローカル実行と有料クラウドの送信範囲も分けて確認する。総スター9,631（今週+3,813）。
- **トレンド入りの理由**：12月15日の3.1.8で、デスクトップ版の動作修正やWindowsの実行隔離機能のベータを追加した。複数のAI機能を一つのアプリで扱う使いやすさは注目背景と考えられる。隔離機能は既定で無効とされ、更新とスター増加の直接的な因果は未確認。[公式リリース](https://github.com/PurpleDoubleD/locally-uncensored/releases/tag/v3.1.8)

### 9. jesdga95/basalt

- **リンク**：[https://github.com/jesdga95/basalt](https://github.com/jesdga95/basalt)
- **概要・目的**：NVIDIA Blackwell向けに、大きな言語モデルのローカル実行を最適化する推論エンジン。
- **主な特徴**：GPUに収まらないMoEモデルの一部を通常のメモリへ配置し、複数GPUも利用できる。OpenAI・Anthropic互換APIを備える。MIT。[README](https://github.com/jesdga95/basalt#readme)
- **想定用途・対象者**：対応するRTXやDGX Sparkなどで、推論速度とメモリ配分を比較したい開発者。
- **その他特筆事項**：GPUの世代、ドライバー、CUDA、OSに条件があり、一般的なNVIDIA GPUすべてに対応するわけではない。総スター7,723（今週+2,714）。
- **トレンド入りの理由**：READMEは対応モデル別の実行条件と、VRAM・通常のメモリを組み合わせる構成を示す。対象機材を絞った最適化はローカル推論への関心に合うと考えられる。今週のスター増加の直接要因は未確認。[公式README](https://github.com/jesdga95/basalt#readme)

### 10. KKKKhazix/khazix-skills

- **リンク**：[https://github.com/KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)
- **概要・目的**：複数モデルの協働、目標の定義、調査、文書整理などの作業手順をまとめたスキル集。
- **主な特徴**：Agent Skills形式で、agent-cast、leader、調査・執筆・保存領域の整理などのスキルを収録する。MIT。[README](https://github.com/KKKKhazix/khazix-skills#readme)
- **想定用途・対象者**：繰り返す調査や開発の手順をそろえたい利用者、複数のAIツールを併用する開発者。
- **その他特筆事項**：スキルによってファイル変更や外部ツールの起動を伴う。agent-castの読み取り専用制約はOSによる強制隔離ではない旨が明記されている。総スター23,968（今週+1,082）。
- **トレンド入りの理由**：v1.4系で複数ツールを呼び分けるagent-castを追加し、Windows対応や配布物の整理を更新した。手元のAIツール同士を組み合わせる用途は注目材料と考えられるが、今週の増加をこの更新に帰する根拠は未確認。[公式リリース](https://github.com/KKKKhazix/khazix-skills/releases)

### 11. forcedotcom/sf-skills

- **リンク**：[https://github.com/forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills)
- **概要・目的**：Salesforce上のアプリ開発を支援する、公式・コミュニティのスキル、プラグイン、サンプル集。
- **主な特徴**：Apex、SOQL、LWC、Flow、Agentforce、権限セットなどを扱い、プラグインでは手順と接続機能をまとめる。Apache-2.0。[README](https://github.com/forcedotcom/sf-skills#readme)
- **想定用途・対象者**：Salesforceの実装・テスト・展開を行う開発者や、社内の開発手順を整える担当者。
- **その他特筆事項**：各クライアントで読み込める部品が異なる。スキルやプラグインは変更が頻繁で、一般公開済みプラットフォームAPIと同じ安定性は保証されない。総スター1,723（今週+483）。
- **トレンド入りの理由**：現在のREADMEではSalesforceアプリを作成・検証・展開するプラグインと実演を案内する。製品固有の手順を実行環境まで含めて配る使い方は注目材料と考えられる。今週の掲載を特定の発表に結び付ける根拠は未確認。[公式README](https://github.com/forcedotcom/sf-skills#readme)

### 12. NousResearch/hermes-agent

- **リンク**：[https://github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **概要・目的**：作業経験から手順を残し、会話や端末をまたいで使うことを目指す汎用AIエージェント。
- **主な特徴**：会話検索、記憶、スキル作成、定期実行、複数チャットへの接続、ローカル・Docker・SSHなどの実行先を備える。MIT。[README](https://github.com/NousResearch/hermes-agent#readme)
- **想定用途・対象者**：継続的な調査や定期作業を任せたい利用者、モデルと実行環境を選んでエージェントを運用する開発者。
- **その他特筆事項**：使うモデルや接続サービスに応じて外部送信と費用が生じる。記憶や自動作成されたスキルが、後続作業へ何を引き継ぐかの確認も必要。総スター273,552（今週+4,237）。
- **トレンド入りの理由**：現在のREADMEは経験の保存、スキルへの整理、過去の会話検索を一つの実行環境へまとめる方針を示す。単発で終わらない作業を支える点は関心の背景と考えられる。自動的な学習が品質を保証するわけではなく、今週の増加の直接要因も未確認。[公式README](https://github.com/NousResearch/hermes-agent#readme)

### 13. stablyai/orca

- **リンク**：[https://github.com/stablyai/orca](https://github.com/stablyai/orca)
- **概要・目的**：既存のコーディングエージェントを、複数の作業環境や端末から動かして管理する開発アプリ。
- **主な特徴**：Git worktree、差分レビュー、ボット、リモートサーバー、モバイル連携、CLIやプラグインを備える。MIT。[README](https://github.com/stablyai/orca#readme)
- **想定用途・対象者**：複数の修正や調査を並行して進める開発者、離れた実行端末の作業を確認する担当者。
- **その他特筆事項**：ボットを動かすアカウントの権限、依頼者の範囲、接続サービスへの送信を確認したい。別端末の稼働が必要な構成もある。総スター188,920（今週+19,863）。
- **トレンド入りの理由**：12月16日のv1.4.312では作業状況を追うActivity Center、プラグイン一覧、複数端末のフォルダ連携などを更新した。継続作業を管理する機能の拡充は注目材料と考えられるが、スター増加との因果は未確認。[公式リリース](https://github.com/stablyai/orca/releases/tag/v1.4.312)

### 14. hindsightai/hindsight

- **リンク**：[https://github.com/hindsightai/hindsight](https://github.com/hindsightai/hindsight)
- **概要・目的**：エージェントが扱う情報を保存し、後で検索・再検討するための長期記憶基盤。
- **主な特徴**：保存するretain、検索するrecall、記憶を基に回答を組み立てるreflectを備える。意味・キーワード・関係・時間による検索を組み合わせる。MIT。[README](https://github.com/hindsightai/hindsight#readme)
- **想定用途・対象者**：過去の対応や判断を引き継ぐエージェントを作る開発者、継続的な問い合わせ対応や調査のシステム担当者。
- **その他特筆事項**：情報の抽出などにモデルを使うため、誤った記憶、更新・削除の反映、利用者ごとの検索範囲、モデル提供元への送信を確認する必要がある。総スター74,045（今週+7,890）。
- **トレンド入りの理由**：v1.3.2でPydantic AI 2.xとの連携、記憶の検索や時間条件の扱いなどを更新した。履歴を保存するだけでなく、必要な情報を取り出す改善は注目材料と考えられる。今週の増加との直接的な因果は未確認。[公式リリース](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2)

### 15. RinDig/icm-architect

- **リンク**：[https://github.com/RinDig/icm-architect](https://github.com/RinDig/icm-architect)
- **概要・目的**：フォルダ構造とMarkdownを使い、エージェントが作業を進めるための手順や状態を設計するスキル。
- **主な特徴**：新規構成の作成と既存フォルダの再構成に対応する。順序付きの工程、索引、同形式の資料群を組み合わせ、状態をファイルで確認する。MIT。[README](https://github.com/RinDig/icm-architect#readme)
- **想定用途・対象者**：繰り返す調査・資料作成・開発の引き継ぎを整えたい担当者、複数のエージェントで同じ作業資料を使う人。
- **その他特筆事項**：既存構成を移行する際は参照先やファイルの分類を検証する。過去の会話を持たないエージェントが、ファイルだけで作業を再開できるか確かめる方法を示している。総スター13,035（今週+2,534）。
- **トレンド入りの理由**：READMEでは読みやすい作業フォルダと確認工程で長い作業を管理する方法を公開している。特定製品に依存せず手順を引き継ぐ考え方は注目背景と考えられる。今週に対応する新規公開や公式発表は確認できなかった。[公式README](https://github.com/RinDig/icm-architect#readme)

### 16. DietrichGebert/ponytail

- **リンク**：[https://github.com/DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
- **概要・目的**：必要な変更と既存実装の再利用を優先し、エージェントの開発・レビュー手順をそろえるスキル集。
- **主な特徴**：差分レビュー、リポジトリ全体の監査、作業量の記録、独立した作業場所からPRまで進める手順を備える。MIT。[README](https://github.com/DietrichGebert/ponytail#readme)
- **想定用途・対象者**：過剰な実装を抑えたい開発者、レビューや検証の基準を共有したいチーム。
- **その他特筆事項**：作者のベンチマークは特定のモデル・課題での結果。短い実装や指摘のないレビューだけで、検証の十分さを判断しない。総スター214,740（今週+7,014）。
- **トレンド入りの理由**：現在のREADMEは5.4の機能として、独立したworktreeで実装・テストを行い、新しいレビュアーとの反復を経てPRを作る手順を紹介する。変更からレビューまでの運用をまとめる点は注目材料と考えられるが、今週の増加原因は未確認。[公式README](https://github.com/DietrichGebert/ponytail#readme)

### 17. openai/plugins

- **リンク**：[https://github.com/openai/plugins](https://github.com/openai/plugins)
- **概要・目的**：Codex向けプラグインの構成と使い方を示す、OpenAIの公式サンプル集。
- **主な特徴**：マニフェストにスキル、MCP、接続アプリ、エージェント、コマンド、フックなどをまとめる例を収録する。Figma、Notion、Web・モバイルアプリ開発などを扱う。[README](https://github.com/openai/plugins#readme)
- **想定用途・対象者**：社内の定型作業をプラグインにまとめたい担当者、Codex向け連携を作る開発者。
- **その他特筆事項**：利用可能な機能はクライアント、認証方法、接続先によって異なる。共通READMEには一括のライセンス表記がなく、再利用前に各収録物の条件を確認する。総スター10,103（今週+907）。
- **トレンド入りの理由**：公式開発者文書はスキルとMCPをまとめ、認証やUIを含めてテスト・公開する流れを案内している。実例を基に業務用の拡張を設計できる点が関心の背景と考えられる。今週の新機能やスター増加の直接要因は未確認。[公式開発者文書](https://developers.openai.com/plugins)

### 18. ArnasDon/wacrm

- **リンク**：[https://github.com/ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)
- **概要・目的**：WhatsApp Business APIを使う、自己ホスト可能な顧客管理・問い合わせ対応アプリのひな型。
- **主な特徴**：共有受信箱、連絡先と商談管理、配信、自動化、AI返信支援、REST API、MCPを備える。Next.jsとSupabaseを使用。MIT。[README](https://github.com/ArnasDon/wacrm#readme)
- **想定用途・対象者**：WhatsAppで顧客対応を行い、自社向けの画面や処理へ改修したいチーム。
- **その他特筆事項**：サイトはFabula CRMの名称へ移行した案内がある。Metaなどの利用条件・費用と、AI提供元へ送信する会話の範囲を確認する。総スター4,920（今週+906）。
- **トレンド入りの理由**：現在のREADMEは顧客管理、AI支援、外部からの操作を一つのアプリへまとめる構成を示す。具体的な業務アプリを自社向けに調整できる点は関心の背景と考えられる。サイト名の変更をスター増加の理由とは断定できず、今週の直接要因は未確認。[公式README](https://github.com/ArnasDon/wacrm#readme)

レビュー対象18件／サマリー完成18件。

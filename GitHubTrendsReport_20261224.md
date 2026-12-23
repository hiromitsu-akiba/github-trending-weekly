---
layout: default
title: "GitHubトレンドリポジトリ レビュー(週間: 2026年12月24日時点)"
---

# GitHubトレンド週間レビュー（2026年12月24日時点）

## 全体トレンドの概観

今週は14件。前週からの継続はopenai/pluginsとDecepticonの2件で、残る12件は前週版にない顔ぶれである。目立つのはエージェント向けのスキル集とプラグイン集で、OpenAI、Googleの組織が公開するものに加え、個人やコミュニティの収集物も並ぶ。CineticはスキルをAIの開発支援から映像制作へ広げた例といえる。

節目となる公開も重なった。openpilotは12月15日に1.0を公開し、DeepSeekの3FSは18日に推論キャッシュ向けの機能を強化した。ArgusとanarlogはRustとGPUIで作るデスクトップアプリで、手元で速く動く道具への関心もうかがえる。今週のスター増加が最も多いのはArgusの11,708だった。

DecepticonとHexStrike AIはセキュリティ診断を、Reverse API Engineerは通信の解析を、Vibe-Tradingは売買をAIに任せる。便利さと引き換えに実行権限や法的な責任も大きいため、業務で試す際は対象の許可、送信する情報、人の承認を先に決めたい。

## リポジトリ別サマリー

### 1. Leonxlnx/cinetic

- **リンク**：[https://github.com/Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
- **概要・目的**：短い説明文から、告知映像や機能紹介のモーション映像をコーディングエージェントに作らせるスキル。
- **主な特徴**：台本、動き、音楽との同期、書き出し確認までの手順と、8種類の合成効果を収録する。映像と一緒に、修正できるコードも残る。MIT。[README](https://github.com/Leonxlnx/cinetic#readme)
- **想定用途・対象者**：製品告知や機能紹介の短い映像を、コードで直しながら作りたい開発者・広報担当者。
- **その他特筆事項**：同梱ツールはPython 3.10以上とFFmpegを使う。v2までのRemotion向け部品も引き続き使える。総スター11,569（今週+8,028）。
- **トレンド入りの理由**：12月16日のv3.0.0で、企画から書き出しまでを扱うCinetic Studioを追加した。公開後に複数の技術メディアが取り上げ、18日の記事で3,256だったスターは24日に11,569へ増えた。新版の公開と紹介記事の広がりが主な要因とみられる。[公式変更履歴](https://github.com/Leonxlnx/cinetic/blob/main/CHANGELOG.md)、[紹介記事](https://explainx.ai/blog/cinetic-motion-design-skill-v3-coding-agents-launch-films-github-trending-guide-december-2026)

### 2. openai/plugins

- **リンク**：[https://github.com/openai/plugins](https://github.com/openai/plugins)
- **概要・目的**：Codex向けプラグインの構成と使い方を示す、OpenAIの公式サンプル集。
- **主な特徴**：必須のマニフェストに、スキル、MCP、接続アプリ、エージェント、フックなどを組み合わせる例を収録する。Figma、Notion、iOS・Webアプリ開発などを扱う。[README](https://github.com/openai/plugins#readme)
- **想定用途・対象者**：社内の定型作業をプラグインにまとめたい担当者、Codex向け連携を作る開発者。
- **その他特筆事項**：前週から継続掲載。APIキー利用者向けの一覧は別に用意される。共通READMEに一括のライセンス表記はなく、再利用前に収録物ごとの確認が必要。総スター12,929（今週+3,920）。
- **トレンド入りの理由**：OpenAIが脆弱性の発見と修正案の作成を支援するDaybreakプラグインを発表し、12月中旬にセキュリティ系メディアが報じた。このリポジトリでも14日以降、関連スキルの追加と更新が続く。別の解説記事は、プラグインの作り方を知る公式の手本になる点を注目理由に挙げている。[報道](https://cybersecuritynews.com/openai-unveils-daybreak-plugin/)、[解説記事](https://andrew.ooo/posts/openai-codex-plugins-review-official-marketplace-plugin-eval/)

### 3. shanraisshan/claude-code-best-practice

- **リンク**：[https://github.com/shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
- **概要・目的**：Claude Codeの機能、設定、開発の進め方を一か所にまとめた非公式の資料集。
- **主な特徴**：サブエージェント、スキル、フック、MCPなどの説明と実装例、84件のコツ、他モデルとの併用手順を収録する。MIT。[README](https://github.com/shanraisshan/claude-code-best-practice#readme)
- **想定用途・対象者**：Claude Codeの機能を見渡したい利用者、チームの使い方をそろえたい担当者。
- **その他特筆事項**：個人が運営する資料のため、設定や仕様は公式文書と照合したい。ベータ機能の項目も多い。総スター75,434（今週+5,211）。
- **トレンド入りの理由**：新版の公開ではなく、定番資料の再浮上とみられる。12月16日に899、18日に1,179のスターが1日で増えたと報じられ、トレンド掲載が続いた。機能の変化が速いClaude Codeを一覧できる点が支持の背景と考えられる。再浮上のきっかけは特定できなかった。[紹介記事](https://explainx.ai/blog/claude-code-best-practice-github-71k-stars-trending-skills-subagents-workflows-guide-december-2026)、[報道](https://blockchain.news/news/shanraisshan-claude-code-best-practice-github-trending)

### 4. deepseek-ai/3FS

- **リンク**：[https://github.com/deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)
- **概要・目的**：AIの学習と推論向けに、多数のSSDと高速ネットワークを束ねるDeepSeekの分散ファイルシステム。
- **主な特徴**：強い整合性、FUSEと専用の高速入出力、学習データの読み込み、途中保存、推論用キャッシュの保存に対応する。MIT。[README](https://github.com/deepseek-ai/3FS#readme)
- **想定用途・対象者**：大規模なAI基盤のストレージを設計・検証する技術者。
- **その他特筆事項**：SSDとRDMAネットワークを前提とし、手元のPCで試す用途とは規模が異なる。README掲載の性能は、240〜300ノードの自社環境での値。総スター12,539（今週+1,383）。
- **トレンド入りの理由**：12月18日にvnextを公開した。少ない容量で冗長性を確保する消失訂正符号と、推論キャッシュ専用のクライアントを加え、運用をまとめた論文も収録する。今週の公開と時期が重なり、有力な注目材料と考えられる。[公式README](https://github.com/deepseek-ai/3FS#readme)

### 5. fastrepl/anarlog

- **リンク**：[https://github.com/fastrepl/anarlog](https://github.com/fastrepl/anarlog)
- **概要・目的**：会議にボットを参加させず、端末の音声から記録と要約を作るAIメモアプリ。
- **主な特徴**：メモと文字起こしは手元のSQLiteに保存する。端末内での文字起こし、自分のAPIキー、Ollamaなどのローカルモデルを選べる。本体はMIT。[README](https://github.com/fastrepl/anarlog#readme)
- **想定用途・対象者**：会議内容の送信先を自分で選びたい利用者、Granolaの代替を探す人。
- **その他特筆事項**：WindowsとLinux版はベータ。有料版のクラウドは米国で動き、同期は既定で有効。enterpriseフォルダは商用ライセンス。録音時は参加者の同意と社内規程の確認が必要。総スター13,808（今週+2,823）。
- **トレンド入りの理由**：2.0で画面をRustとGPUIに作り直し、作者はmacOSでの起動が約4.4秒から0.25秒、使用メモリが985MiBから52MiBに減ったと公表した。12月18日の2.0.20では録音し忘れへの対処も加えた。大幅な軽量化と、会議にボットを入れない方式が注目理由とみられる。数値は作者の測定。[公式ブログ](https://anarlog.so/blog/rebuilding-anarlog-in-gpui/)、[更新の紹介記事](https://www.aigcage.com/en/radar/aigc-open-source-weekly-2026-12-16-22)

### 6. google-gemini/gemini-skills

- **リンク**：[https://github.com/google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)
- **概要・目的**：Gemini APIの新しい仕様と推奨手順を、コーディングエージェントに伝えるスキル集。
- **主な特徴**：API開発、コマンド操作、検索拡張（RAG）、音声・映像のリアルタイム処理、動画生成などを分けて収録する。Apache-2.0。[README](https://github.com/google-gemini/gemini-skills#readme)
- **想定用途・対象者**：Geminiを組み込むアプリの開発者。Claude Code、Codex、Cursorからも利用できる。
- **その他特筆事項**：Googleの組織で公開されているが、READMEには公式サポート対象の製品ではないと明記されている。Vertex AI向けのスキルは別の場所へ移った。総スター7,877（今週+2,379）。
- **トレンド入りの理由**：12月16〜18日に、RAG用スキルの追加、Live APIの文書とモデルの更新、gemini-heliumの追加が続いた。新しいモデルへの対応は注目材料と考えられるが、直接の因果は未確認。[公式コミット履歴](https://github.com/google-gemini/gemini-skills/commits/main)

### 7. BitterSecurity/Decepticon

- **リンク**：[https://github.com/BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **概要・目的**：複数の専門エージェントと検証用ツールを組み合わせる、レッドチーム向けのセキュリティ検証基盤。
- **主な特徴**：工程別の16エージェント、知識グラフ、Kali Linuxの隔離環境を備える。導入できるのは端末操作のCLIとDocker構成。Apache-2.0。[README](https://github.com/BitterSecurity/Decepticon#readme)
- **想定用途・対象者**：所有者の書面による許可を得た環境で、検証手順やエージェントの挙動を評価するセキュリティ担当者。
- **その他特筆事項**：前週から継続掲載。Rust版は試験公開、デスクトップ版は未公開で待機登録のみ。無許可の対象への使用は禁止されている。総スター23,175（今週+7,614）。
- **トレンド入りの理由**：新版の公開ではなく、12月上旬からの話題が続いている。10日に日別トレンド2位、15日には1日で1,689のスターを集めたと報じられた。攻撃手順をAIに任せる新しさと、公開ベンチマークで98%という作者側の成績が紹介記事で繰り返し取り上げられている。[報道](https://blockchain.news/news/bittersecurity-decepticon-github-trending)、[紹介記事](https://alphasignal.ai/news/bittersecurity-s-decepticon-hits-98-on-web-hacking-benchmark-with-16-ai-agents)

### 8. Ray-lea/Argus

- **リンク**：[https://github.com/Ray-lea/Argus](https://github.com/Ray-lea/Argus)
- **概要・目的**：Windows標準のタスクマネージャーを置き換えられる、Rust製の監視アプリ。
- **主な特徴**：過去30日の負荷の振り返り、ファイルを使用中のプロセスの特定、ポート確認、SSDの状態表示を備える。AIからはMCPで読み取り専用の照会ができる（既定は無効）。AGPL-3.0-or-later。[README](https://github.com/Ray-lea/Argus#readme)
- **想定用途・対象者**：PCの重さやファイルのロック、通信元を調べたいWindows利用者、開発者、サポート担当者。
- **その他特筆事項**：Windows 10 22H2以降に対応。READMEは中国語が中心で、画面は14言語に対応する。CPU温度の表示にはカーネル用ドライバーが必要。社用PCでは導入可否の確認が必要。総スター34,580（今週+11,708）。
- **トレンド入りの理由**：12月17日にv0.9.0、21日にv0.9.2が続いた。17日の台湾の解説記事は、標準のタスクマネージャーが高負荷時に重くなる不満と、ローカルAIや開発ツールの負荷を軽快に監視したい需要を人気の背景に挙げている。[公式リリース](https://github.com/Ray-lea/Argus/releases)、[解説記事](https://www.aiposthub.com/raylea-argus-rust-gpui-windows-task-manager-20261217/)

### 9. kalil0321/reverse-api-engineer

- **リンク**：[https://github.com/kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
- **概要・目的**：Webサイトの操作中の通信を記録し、そのサイトを呼び出すAPIクライアントのコードを生成するツール。
- **主な特徴**：ブラウザーは手動でもエージェントでも操作できる。Python、TypeScript、Go、Javaなど10言語の出力に対応する。MIT。[README](https://github.com/kalil0321/reverse-api-engineer#readme)
- **想定用途・対象者**：公式APIがない自社システムや、許可を得たサイトとの連携を作る開発者。
- **その他特筆事項**：既定の構成は普段のChromeを使い、ログイン状態も引き継ぐ。通信記録には認証情報が含まれ得る。対象サイトの利用規約と許可の確認が必要。総スター8,544（今週+1,718）。
- **トレンド入りの理由**：12月23日のv0.19.0で、サイト別のCLIとMCPサーバーの生成、ローカルモデルだけで処理する隔離実行を加えた。AI系ニュースレターにも取り上げられ、12月7日に約5,300だったスターは24日に8,544へ増えた。紹介の広がりと活発な更新が重なったとみられる。[公式変更履歴](https://github.com/kalil0321/reverse-api-engineer/blob/main/CHANGELOG.md)、[紹介記事](https://alphasignal.ai/repo/reverse-api-engineer-turns-browser-traffic-into-ready-made-api-clients)

### 10. commaai/openpilot

- **リンク**：[https://github.com/commaai/openpilot](https://github.com/commaai/openpilot)
- **概要・目的**：市販車の運転支援を強化する、comma.aiのオープンソースソフトウェア。
- **主な特徴**：ハンドル、アクセル、ブレーキを一つの学習モデルで扱う。READMEでは325車種以上に対応。MIT。[README](https://github.com/commaai/openpilot#readme)
- **想定用途・対象者**：対応車と専用機器を持つ利用者、運転支援やロボット制御を研究する開発者。
- **その他特筆事項**：専用機器comma fourと車種別の接続部品が必要。走行データは既定で送信され、停止もできる。READMEは研究目的のアルファ品質と記載し、各地の法令順守を利用者に求めている。総スター66,653（今週+2,160）。
- **トレンド入りの理由**：12月15日に1.0を公開した。対応車では、信号での停止やカーブでの減速を含む速度調整が正式機能になった。初版から10年の節目でもあり、今週の有力な注目材料と考えられる。[公式リリースノート](https://github.com/commaai/openpilot/blob/master/RELEASES.md)、[公式ブログ](https://blog.comma.ai/)

### 11. HKUDS/Vibe-Trading

- **リンク**：[https://github.com/HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)
- **概要・目的**：金融に関する質問から、調査レポート、売買戦略の過去検証、模擬運用を作るエージェント。
- **主な特徴**：開示資料の調査、バックテスト、オプション分析、複数口座の集計を備える。CLI、Web画面、MCPから使える。MIT。[README](https://github.com/HKUDS/Vibe-Trading#readme)
- **想定用途・対象者**：投資戦略の検証方法を学びたい人、金融調査の自動化を研究する開発者。
- **その他特筆事項**：証券会社を通じた実売買の機能は実験的で、作者は実口座では検証していないと明記している。投資助言ではなく、過去の成績は将来を保証しない。総スター43,128（今週+2,103）。
- **トレンド入りの理由**：12月19日にv0.1.21を公開し、24日まで戦略比較や会話検索などの更新をほぼ毎日案内している。更新の多さは関心の背景と考えられるが、直接の因果は未確認。[公式README](https://github.com/HKUDS/Vibe-Trading#readme)

### 12. sickn33/agentic-awesome-skills

- **リンク**：[https://github.com/sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)
- **概要・目的**：コーディングエージェント用のスキルを3,925件以上集めた、導入可能なカタログ。
- **主な特徴**：目的や技術で検索でき、個別導入と版の固定に対応する。AAS Coreは手元での検索、選択、導入計画の確認を支援する。コードはMIT、文章はCC BY 4.0。[README](https://github.com/sickn33/agentic-awesome-skills#readme)
- **想定用途・対象者**：既存のスキルを探して比較したい開発者、社内標準の候補を集める担当者。
- **その他特筆事項**：外部から取り込んだスキルには個別の条件が付く。件数は品質の保証ではなく、導入前に中身と実行権限の確認が必要。適用と復旧の機能は実験段階。総スター54,688（今週+2,515）。
- **トレンド入りの理由**：12月23日のv23.2.0で12件を追加し、作業内容と技術を組み合わせて絞り込めるようにした。探しやすさの改善は注目材料と考えられるが、直接の因果は未確認。[公式変更履歴](https://github.com/sickn33/agentic-awesome-skills/blob/main/CHANGELOG.md)

### 13. 0x4m4/hexstrike-ai

- **リンク**：[https://github.com/0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)
- **概要・目的**：AIエージェントから150以上のセキュリティ検査ツールを呼び出すMCPサーバー。
- **主な特徴**：ネットワーク、Web、クラウド、バイナリ解析などのツールをまとめ、ツール選択と進行管理を支援する。MIT。[README](https://github.com/0x4m4/hexstrike-ai#readme)
- **想定用途・対象者**：書面による許可を得た診断や、自分で用意した演習環境で使うセキュリティ担当者。
- **その他特筆事項**：READMEは隔離環境や専用の仮想マシンでの実行を求めている。強力なツールをAIが実行するため、対象範囲の制限、人の承認、記録が必要。総スター16,558（今週+1,867）。
- **トレンド入りの理由**：新版の公開はなく、最終更新は8月3日。悪用と防御の両面で話題が続いている。11月にGoogleの脅威分析部門が攻撃者による試用を報告したと伝えられ、12月19日には防御側に向けた解説記事が出た。ツールの改善よりも、AIによる攻撃への警戒が関心の背景とみられる。[解説記事](https://explainx.ai/blog/hexstrike-ai-mcp-pentest-framework-cisa-named-15000-stars-defender-guide-december-2026)、[悪用状況の記事](https://www.orcarouter.ai/blog/hexstrike-ai-mcp-attack-surface)

### 14. mattpocock/skills

- **リンク**：[https://github.com/mattpocock/skills](https://github.com/mattpocock/skills)
- **概要・目的**：要件の確認、テスト、不具合調査など、日々の開発手順を小さく分けた個人のスキル集。
- **主な特徴**：着手前にAIから質問させるgrill-me、テスト駆動のtdd、原因調査のdiagnosing-bugsなどを備える。MIT。[README](https://github.com/mattpocock/skills#readme)
- **想定用途・対象者**：AIとの認識違いや検証不足を減らしたい開発者、チームの開発手順を整えたい担当者。
- **その他特筆事項**：開発工程全体を固定せず、必要なスキルだけを選んで改変できる。プラグイン版とファイル版の両方を入れると、スキルが重複する。総スター356,196（今週+7,707）。
- **トレンド入りの理由**：12月も手順と文書の更新が続くが、版のタグは10月29日のv1.3.2が最新。小さく組み合わせやすい設計は継続的な注目背景と考えられ、今週の直接要因は未確認。[公式README](https://github.com/mattpocock/skills#readme)

レビュー対象14件／サマリー完成14件。

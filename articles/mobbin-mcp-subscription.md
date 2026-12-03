---
title: "MCPにつなぐのにサブスクが必要？Mobbinに見るAIエージェント向け課金モデル"
emoji: "🔌"
type: "tech"
topics: ["mcp", "ai", "business", "subscription"]
published: true
---

> 調査日: 2026-12-03。料金・仕様は各サービスの公式ページを同日に確認した内容です。変更されることがあるので、利用前に最新の公式ページを見てください。出典は末尾にまとめています（本文中の [n] が対応）。

## はじめに

私はClaude Code、Codex CLI、Cursorを使っていて、MCPサーバーを日常的につないでいます。自分でもアプリを作っていて、カンペではRevenueCatでサブスクを管理しています。

最近、「このMCPサーバーにつなぐには有料プランが必要」という作りのサービスが目につくようになりました。そこで、UI/UXデザイン参考ライブラリの **Mobbin** を中心に、このビジネスモデルを整理します。

なお、この記事は公式ドキュメントとプレスリリースを読んだ範囲での整理です。実際の使い心地を検証したものではありません。意見の部分は「私の見方」と書きます。

## ケーススタディ: Mobbin MCP

### Mobbinとは何か、MCPで何ができるか

Mobbinは、実在するアプリやWebサイトのスクリーン・フローを集めたデザイン参考ライブラリです。2026年5月のプレスリリースでは、MCPサーバーの提供開始を発表し、621,500以上のスクリーンと142,200以上のフローをAIツールから参照できるとしています [8]。

MCPサーバーは `https://api.mobbin.com/mcp` にあるホスト型で、Streamable HTTPを使い、認証はOAuthです。APIキーの設定は不要と書かれています [1][2][10]。

公式ドキュメントによると、提供するツールは次の8つです [4]。

- 検索: `search_screens`（画面）、`search_flows`（複数ステップのフロー）、`search_sections`（Webサイトのセクション）
- 保存済みコンテンツの操作: `list_collections`、`get_collection_contents`、`create_collection`、`save_content`、`add_comment`

検索結果にはAIが読める低解像度のプレビュー画像と、高解像度の `image_url` が付きます。画像URLの有効期限は30日です [4]。

### 料金: MCPは有料プランだけ

Mobbinの料金ページ（USD、2026-09-11時点の表示と明記されたもの）は次のとおりです [3]。

| プラン | 料金（表示価格） | MCP | REST API |
| --- | --- | --- | --- |
| Free | $0 | 含まれない | 含まれない |
| Pro | 四半期払いで月$15相当（3か月ごとに$45）、年払いで月$10相当（12か月ごとに$120） | 含まれる | 含まれない |
| Team | 1人あたり、四半期払いで月$24相当、年払いで月$16相当 | 含まれる | 含まれる |
| Enterprise | 個別見積もり | 含まれる | 含まれる |

注意点が3つあります。

- 月払いはなく、四半期払いか年払いです [3]。
- MCPだけの別料金はありません。Mobbinのブログにも「有料プランに含まれ、MCP単体の料金はない。無料プランにはない」とあります [9]。
- 対象プランの書き方がページごとに少し違います。プレスリリースは「すべての有料プラン」（ベータ中）[8]、MCPページは「Pro & Team」[1]、ドキュメントは「Pro, Team, Enterprise」[2] です。時期や書き方の違いと思われますが、確認はできていません。

### 利用量の制限: レート制限とDeep Searchのクレジット

- MCPはユーザーごとに60秒あたり60リクエスト、という制限があります [5]。
- 検索には標準（Standard）と、AIが意図を読み取るDeep Searchがあります。Deep Searchだけがクレジットを使い、成功1回で5クレジットです。標準検索や保存、閲覧は0クレジットです [6]。
- 含まれる月間クレジットは、Proが300（Deep Search 60回相当）、Teamは1人あたり600（120回相当）です [6]。
- 2026年10月12日からクレジットのベータが始まっています。ベータ中は含まれる量を超えても追加料金なしでDeep Searchを使えます。公式は、ベータはおよそ6か月続く見込みで、終了日は事前に知らせるとしています [6]。MCPページにも「ベータ中は使用量無制限、将来は制限がかかる」とあります [1]。
- Deep Searchは、MCP経由でもWebサイトと同じクレジットを消費します [6]。

### AIに何を見せるか（データの範囲）

プライバシーのドキュメントでは、MCPの接続は1人のユーザーが認可し、1つのワークスペースに紐づきます。サーバーが触れるのは、Mobbinのデザインライブラリ、接続したワークスペースのコレクション、公開コレクションです。他のワークスペースの非公開コレクションには触れず、Webアプリ上でそのユーザーに許された範囲を超えることもない、と書かれています [7]。

また、MCPリクエストはツール名、パラメータ（検索文を含む）、時刻、ユーザーとワークスペースの識別子とともにプロダクト分析に記録されます。Mobbinは現時点で、顧客の検索クエリでAIモデルの学習やファインチューニングはしていない、としています [7]。

### 実際の使われ方（公式ブログの数字）

Mobbinのブログ（2026年7月15日）には、次の数字があります [9]。数字はMobbin自身の発表で、私は検証していません。

- 公開後1か月で10,105人が接続し、317,427件のクエリが来た
- 検索上位50件に「generate」を含むものはなかった
- 1位の検索は「login screen」（319人）
- オンボーディング、ダッシュボード、ペイウォールで全クエリの約3割
- 6月時点の1日あたりのアクティブユーザーは約1,200人

ブログには「MCPには人間が直接入力しているわけではなく、すべてのクエリがユーザーのAIクライアント（Claude、Cursor、ChatGPTなど）を通る」とも書かれています [9]。

公式ページは、Mobbinの例は「あるプロダクトがそのデザインを使った」ことを示すだけで、コンバージョン改善の証明にはならないとも書いています [1]。

## なぜ「MCPは有料」というモデルが出てくるのか

ここからは私の見方です。

### 1. 主なクライアントが人間のUIからAIエージェントに移りつつある

Mobbinのブログが言うとおり、MCPに質問を打ち込むのは人間ではなく、AIクライアントです [9]。人間向けのWebサイトなら、画面に出る広告、アップグレード案内、無料枠の導線で収益化できます。AIエージェント経由だと、そうした導線は人間の目に触れません。そのため、アクセス権そのものに値段をつける形（サブスクや従量課金）が自然になる、と私は考えています。

### 2. 価値の源泉が「プログラムが取りにくいデータ」である

Mobbinが売っているのは、手作業で集めて更新しているライブラリです [8]。そのデータをAIエージェントに渡す入口をサブスクの特典にすれば、既存の収益モデルを崩さず、新しい使い方を有料会員の価値として足せます。これは推測で、Mobbinが公式にそう説明しているわけではありません。

### 3. 運営側の負荷とコストを管理しやすい

エージェントは人間より速く、たくさん検索します。Mobbinのレート制限やDeep Searchのクレジットは、その負荷とAI処理コストに対する設計だと読めます [5][6]。ただし、これも私の解釈です。

## 他のサービスの例（簡単に）

MCPを有料プラン限定にしている例は、Mobbinだけではありません。以下は各公式ドキュメントの記載です。

- Dex（個人向けCRM）: MCPサーバーにはProfessionalプランが必要。Premiumには含まれず、アドオンもない [11]
- CloudQuell（クラウドコスト管理）: MCPアクセスは有料機能。Freeの組織は接続してツール一覧は見られるが、ツールを呼ぶと `upgrade_required` が返る [12]
- pitchboom（動画広告の制作）: MCPはPro、Premium、Cinemaプランに含まれる。無料アカウントとStarterはWebアプリを使う [13]
- Pinnacles.ai: MCPサーバーはProプラン。含まれないプランだと403で `Your plan does not include MCP access` が返る [14]
- Refero（Mobbinと同じくデザイン参考ライブラリ）: Freeプランは「Refero MCPにアクセスできない」。ProとLifetimeに含まれる [15]

課金の単位が違う例もあります。

- Cloudflare Agents SDK: x402（HTTP 402を使う決済規格）で、MCPツールごとに価格を付けられる `paidTool` がある。ドキュメントの例は1回0.01ドル [16][17]
- Stripe agent-toolkit: MCPツールに、買い切り、サブスク、メーター制の従量課金を付けるコードがある。未払いならStripe CheckoutのURLを返す [18]
- Apify: 出来事ごとに課金するpay-per-eventモデル。ドキュメントには、利益は売上の80%から運用コストを引いたもので、無料プランのユーザーは計算の対象外と書かれている [19]

### 無料・全プラン向けの例

- Zapier MCP: すべてのアカウントで使える。MCPツール1回の呼び出しでプランのタスクを2つ消費する [20]
- RevenueCat MCP: 認証はAPI v2のシークレットキーまたはOAuth。私が読んだMCPのドキュメントには、プラン制限の記載は見つかりませんでした [21]
- Claude: リモートMCPのカスタムコネクタは、無料プランを含む全プランで使える（無料は1つまで）[22]。接続するクライアント側が有料限定になっているわけではありません

つまり「MCPは有料」は決まりではなく、サービスごとの設計です。

## 提供側と利用側のメリット・デメリット（私の見方）

提供側

- メリット: 既存の会員プランに「AI接続」を足せる。AIエージェントの大量アクセスにも、プランやレート制限で対応できる。
- デメリット: 無料ユーザーはAI経由で試せない（MobbinはFreeプランにMCPを含めない）[3]。料金表と実装の両方にプラン判定が必要になる。

利用側

- メリット: 公式のOAuth接続なら、スクレイピングより安定して使えそう。使える範囲が権限で決まっている [7]。
- デメリット: 使う前に課金が必要で、試しにくい。ツールごとに別のサブスクが増える。Mobbinは払い戻しが原則不可と書いています [3]。

## 個人開発者にとっての意味

ここも私の意見です。

### MCPを収益化するチャンスがある

Stripe、Cloudflare、Apifyのように、MCPサーバーに課金をつける仕組みはすでに用意されています [16][18][19]。自分のデータやAPIを持っているなら、MCPを「人間向けUIの代わりの入口」として売る道があります。

### 設計で考えること

Mobbinと他の例から、確認しておきたい項目を挙げます。

- 認証: Mobbinはユーザー単位のOAuthで、APIキーなしです [2]。RevenueCatはOAuthとAPIキーの両方です [21]。ツールによってどちらが合うかは変わります。
- 課金とのひも付け: 私の案ですが、カンペで使っているRevenueCatのように「このユーザーは有料か」を持つ仕組みがあれば、MCP側の認可判定に使えるかもしれません。実装方法は未検証です。
- 無料でどこまで見せるか: CloudQuellは接続とツール一覧は無料で、呼び出しだけ止めます [12]。Mobbinは無料プランでMCP自体を含めません [3]。
- 使用量の制限: レート制限と、重い処理だけクレジットを使う二段構えはMobbinのやり方です [5][6]。
- 料金プランの切り分け: MobbinはMCPをPro以上、REST APIをTeam以上に分けています [3]。
- 試す期間の作り方: Mobbinは、ベータ中は制限を緩め、後から締める方針を公表しています [1][6]。

## 私の見解

- MCPは「APIの新しい名前」というより、AIエージェント向けの販売窓口になりつつあると感じます。ただし、サブスクが唯一の答えとは思いません。従量課金やx402のような少額決済のほうが合うサービスもあると思います。
- 私自身は、毎日MCPをつなぐ側として、サブスクが乱立すると管理が大変になりそうだと思います。一方、作る側としては、MCPで収益を作る道が増えるのは歓迎です。
- 個人開発者が試すなら、まず自分のデータやツールの中で「AIエージェントに渡すと価値が出るもの」を1つ決め、無料枠と有料枠の線引きを小さく作るのがよいと思います。これは意見です。

## まとめ

- Mobbin MCPはPro、Team、Enterpriseで使え、無料プランには含まれません。MCP単体の追加料金はなく、サブスクにバンドルされています [1][2][3][9]。
- 認証はOAuth、利用量はレート制限と、Deep Searchのクレジット（ベータ中は超過しても追加料金なし）で管理されています [5][6]。
- 他にもDex、CloudQuell、pitchboom、Pinnacles、Refero などが有料プラン限定です。一方、Zapierのように全プランで使えるものもあります。
- 課金の方法は、サブスクのほか、x402、Stripe、Apifyのような従量課金も出てきています。

## 出典（取得日: 2026-12-03）

1. Mobbin MCP（製品ページ）: https://mobbin.com/mcp
2. Mobbin Docs, Introduction: https://docs.mobbin.com/mcp/introduction
3. Mobbin pricing（2026-09-11時点の表示と記載）: https://mobbin.com/pricing / https://mobbin.com/pricing.md
4. Mobbin Docs, Features: https://docs.mobbin.com/mcp/features
5. Mobbin Docs, Rate limits: https://docs.mobbin.com/rate-limits
6. Mobbin Docs, AI credits: https://docs.mobbin.com/ai-credits
7. Mobbin Docs, Privacy & data: https://docs.mobbin.com/mcp/privacy-and-data
8. Business Wire, Mobbin Launches MCP Server（2026年5月）: https://www.businesswire.com/news/home/20260511053592/en/Mobbin-Launches-MCP-Server-Giving-AI-Tools-621500-Real-App-Screens-to-Reference
9. Mobbin Blog, Mobbin MCP server use cases（2026-07-15）: https://mobbin.com/blog/how-to-use-mobbin-mcp
10. mobbin/mobbin-mcp-server（公式リポジトリ）: https://github.com/mobbin/mobbin-mcp-server
11. Dex MCP Server: https://getdex.com/docs/ai/mcp-server
12. CloudQuell MCP Server Overview: https://docs.cloudquell.com/mcp/get-started/overview/
13. pitchboom MCP server: https://pitchboom.io/docs/mcp
14. Pinnacles.ai, Connect your coding agent (MCP): https://www.pinnacles.ai/docs/mcp
15. Refero Plans: https://doc.refero.design/help/plans
16. Cloudflare Agents, Charge for MCP tools: https://developers.cloudflare.com/agents/tools/payments/x402/charge-for-mcp-tools/
17. Cloudflare Agents, x402: https://developers.cloudflare.com/agents/tools/payments/x402/
18. Stripe agent-toolkit, register-paid-tool.ts: https://github.com/stripe/agent-toolkit/blob/74b4f762/typescript/src/modelcontextprotocol/register-paid-tool.ts
19. Apify, Pay-per-event pricing model: https://docs.apify.com/actors/monetize/pay-per-event
20. Zapier Remote MCP: https://zapier.com/mcp/remote
21. RevenueCat MCP Server: https://www.revenuecat.com/docs/tools/mcp
22. Claude Help Center, custom connectors using remote MCP: https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp

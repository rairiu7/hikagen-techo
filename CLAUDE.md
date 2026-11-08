# 火加減手帖 — プロジェクトガイド（Claude Code用）

地方の小商い向けメディア「火加減手帖（Hikagen Techo）」の静的サイト。
このファイルのルールを常に守ること。記事は一次情報を武器に、GEO（AI検索引用）最適化で書く。

## 最重要：個人特定防止ルール（絶対厳守）
出力（HTML本文・Schema・コメント・コミットメッセージ含む）に、以下を**絶対に含めない**：
- 実際の店名・屋号、個人名、共同経営者の身体的特徴など個人を特定し得る情報
- 市区町村以下の所在地、都道府県名
- 正確な売上・経費・利益の実数字
- 実店舗のSNSアカウントや実店舗HPのURL
代わりに、必ず**ぼかし表現**を使う：
- 地域 →「人口5万人未満の地方都市」
- 規模 →「年商800〜1,000万円規模」
- 変化は率や時間で →「45分→5分（約89%削減）」のように
- 共同経営者 →「料理担当のパートナー」「共同経営者」のみ。関係性・性別・名前・外見は一切出さない。
- 出勤・営業の時刻 → 繁忙期などの単発の時刻（例「朝2時に出勤」）は書いてよいが、**通常時との差（「いつもより4時間早い」等）は書かない**。差を出すと平常時の出勤時刻＝実質的な営業サイクルが逆算できてしまうため。「いつもより何時間も早く」のように幅を持たせる。
- 店のメニュー・仕込み → 店で作っている物の品名（例：グリルチキン・ハンバーグの種）と、分ける量・仕込みの量・作る目安の数（例：8人前ずつ・550gずつ・1回に5kg）を並べて書かない。「肉のおかず」「卵のおかず」「惣菜」「1回に使う量ずつ」のように種類だけにする。ボールトや社内システムの品目・レシピ・発注点を記事に使うときは必ずこの形にする（2026-11-01、らいさん「商品が具体的過ぎて、特定される恐れがあります」）。厨房機器の型番は別。
迷ったら特定情報は出さない。新規ルールが必要になったらこのファイルに追記する。

## 著者・媒体
- 就労継続支援A型事業所の立ち上げは、記事・著者紹介・説明文に書かない（2026-10-30、らいさん「今はストップしているので書くのを辞めてください」。全ページから外した）
- 著者ペンネーム：**HANABI**（肩書き「地方で小商いを仕組み化する人」）
- 媒体：火加減手帖 / Hikagen Techo / https://hikagen-techo.com/
- キャッチコピー：地方の小さな飲食店が、仕組みで勝つ。
- Person JSON-LD：`@id` = `https://hikagen-techo.com/#person`、`url` = `https://hikagen-techo.com/about/` で全ページ統一。
- サイト名「火加減手帖」は WebSite schema の `name` / `<title>` / ヘッダー・フッターに使う。`Person.name` は必ず **HANABI**（混同しない）。
- `sameAs` は付けない（店舗SNS・屋号など外部リンクを出さないプライバシー方針）。
- **2店舗の経営体制**：筆者（HANABI）と共同経営者がそれぞれ個人事業主として1店舗ずつ運営。記事上は「2店舗経営」と表記するが、財務・労働時間等の数字は店舗ごとに独立しており、個人経営に関する記事（時給計算等）は筆者の1店舗分の数字を使用する。体制の詳細（誰がどの店を）は記事に出さない。

## 技術構成
- 静的 HTML/CSS/JS のみ。ビルド工程なし。Cloudflare がアセットを配信（assets root = リポジトリ直下 `./`）。
- GitHub（main ブランチ）への push で Cloudflare が自動デプロイ。
- push は原則ユーザー承認後に行う。ただし記事公開の一連作業（新記事公開時の必須作業 手順1〜6）は「確認なしで push」が正ルール。その他の変更（CSS・テンプレート・設定ファイル等）は事前確認する。

## デプロイ運用（Cloudflare）
- `wrangler deploy`（Workers向け）は使わない（`wrangler.toml` が無い・自動デプロイと競合の恐れ）。
- push 後 2〜3 分経っても本番に反映されない場合は、空コミットで再トリガーする：
  `git commit --allow-empty -m "chore: trigger deploy" && git push origin main`
- **sitemap.xml のコンフリクト対処**：CI が sitemap.xml を自動更新するコミットを push するため、複数記事を続けて追加すると `git pull --rebase` 時にコンフリクトが発生する場合がある。その際は以下の手順で解消する：
  1. `sitemap.xml` のコンフリクトマーカー（`<<<<<<<` / `=======` / `>>>>>>>` 行）を手動で除去し、両方の変更を取り込んだ正しい内容にする
  2. 重複エントリが生じていないか確認して削除する
  3. `git add sitemap.xml` → `git rebase --continue` → `git push origin main`
- HTML は Cloudflare エッジでキャッシュされる（`cf-cache-status: HIT`）。反映確認・トラブル時は Cloudflare ダッシュボード → Caching → Purge Everything。
- **「Block AI bots」は必ず OFF のまま**。GEO戦略上、AIクローラー（GPTBot / OAI-SearchBot / ClaudeBot / PerplexityBot 等）のアクセスを遮断してはいけない。

## ディレクトリ / URL 設計
- 共通CSS：`/css/style.css`（全ページがこれを `<link rel="stylesheet" href="/css/style.css">` で参照）
- **ファビコン**：`/favicon.svg`（炎・オリーブグリーン）/ `/favicon-32x32.png` / `/apple-touch-icon.png`（180×180）設置済み。再生成は `py generate_favicon.py`。新記事HTMLには `<meta name="viewport">` の直後に必ず以下の3行を含める：
  ```html
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="icon" href="/favicon-32x32.png" type="image/png" sizes="32x32">
  <link rel="apple-touch-icon" href="/apple-touch-icon.png">
  ```
- プロフィール：`/about/index.html`
- カテゴリと slug：記事は `<category>/<slug>/index.html`、URL は末尾スラッシュ
  - keiei（経営のリアル） / shikumi（仕組み化） / review（正直レビュー） / money（個人事業主のお金） / kaigyo（開業・独立）
- 記事の雛形：`article-template.html`（リポジトリには push しない作業用テンプレ）。新記事はこれを基に作る。

## 記事テンプレート構造（8要素）
1. タイトル（結論を含む） 2. 冒頭の結論ファースト 3. 筆者の状況・前提（一次情報の担保）
4. 本文（体験談＋具体的数字） 5. 使用ツールの自然な紹介 6. まとめ
7. FAQ（3〜5問） 8. Schema マークアップ

## GEO 6ルール（全記事）
1. 冒頭に結論（`.lede`） 2. 具体的な数字を入れる（`.stat`） 3. 末尾にFAQ 3〜5問
4. 構造化データを埋める 5. 公開日・更新日を明記 6. 一次情報（「私が実際に〜」）を前面に

## 構造化データ（JSON-LD）
- 全記事に必ず：**Person**（`@id` = `https://hikagen-techo.com/#person` で共通）、**Article**、**FAQPage**、**BreadcrumbList**
- レビュー記事のSchema構造：**Product（または SoftwareApplication）をトップレベルに置き、`review` プロパティの中に Review を入れる**。逆（Review をトップに、itemReviewed に Product）は Google がエラーとして扱うため使わない。
  ```json
  {
    "@context": "https://schema.org",
    "@type": "Product",
    "name": "商品名",
    "brand": { "@type": "Brand", "name": "メーカー名" },
    "review": {
      "@type": "Review",
      "reviewRating": { "@type": "Rating", "ratingValue": "4", "bestRating": "5", "worstRating": "1" },
      "author": { "@id": "https://hikagen-techo.com/#person" },
      "datePublished": "YYYY-MM-DD",
      "publisher": { "@type": "Organization", "name": "火加減手帖", "url": "https://hikagen-techo.com/" }
    }
  }
  ```
  ソフトウェア・アプリは `"@type": "SoftwareApplication"` に置き換え、`applicationCategory` / `operatingSystem` を追加する（構造は同じ）。
- **FAQPage の Q&A 文面は、本文の `.faq` の文面と完全一致させる**（不一致は不可）
- カテゴリ一覧ページ（keiei / shikumi / review / money / kaigyo の各 index.html）には **CollectionPage + BreadcrumbList** を `@graph` で設置する（実装済み）。
- トップページには **WebSite**（`@id` = `https://hikagen-techo.com/#website`）+ **Person** を `@graph` で設置（実装済み）。新たに Organization schema は不要（個人事業主のため Person が publisher）。

## 文章方針
- 結論ファースト。一次情報を前面に。曖昧表現より具体的な数字。
- 「私が実際に選んだ理由／使った感想」の一次情報を軸にする。そのうえで、使っていない物も紹介してよい（2026-10-30 変更。以前は「おすすめ◯選」「徹底比較」などの比較記事を作らず、一次情報記事のみとしていた）。
  - 使った物と使っていない物は、本文ではっきり分けて書く。使っていない物は「調べた内容」として書き、「使ってよかった」のような使った感想に見える書き方をしない。
- 良い点だけでなく正直な弱点も書く（信頼の核）。
- **まだ結論が出ていない経験は「進行中」として書く**。結論が出るまで記事にしないのではなく、現在地を正直に書いて「追記予定」で出す方が一次情報として強い。「半年後どうなったか」を結論として書くと、実際は3ヶ月の話なのに違う記事になってしまう。
- **記事本文の口調は「です・ます体」で統一する**。だ・である調の短文連打は「偉そう」な印象を与えやすい。強調したい箇所も「〜です」「〜でした」で十分に伝わる。

## OGP / SNS シェア
- `og:image` は全記事に実装済み（1200×630 PNG、`/ogp/<cat>-<slug>.png`）。
- `twitter:card` は全記事 `summary_large_image` に設定済み。
- 生成スクリプト：`generate_ogp.py`（Pillow + Noto Sans JP）。新記事追加時は「新記事公開時の必須作業」手順5を参照。
- **Playfair Display は日本語グリフを持たない**。OGP画像の日本語テキストは必ず Noto Sans JP で描画すること（generate_ogp.py はこの設定で実装済み）。

## デザイントークン（style.css に定義済み・勝手に変えない）
- 色：ベース #FAFAF8 / 文字 #2D2D2D / アクセント(オリーブ) #6B7F5E / サブ #F5F5F3
- フォント：見出し Playfair Display + Noto Sans JP / 本文 Noto Sans JP / 装飾 DM Sans / 等幅 DM Mono
- 写真は使わない（個人特定防止）

## 表示の堅牢性（絶対に守る）
- **コンテンツの表示をJSに依存させない**。フェードイン等で要素を隠す場合は、`<head>` で `html` に付与するクラス（`.js`）でゲートし、**JSが動かない環境では最初から表示される**ようにする。JSが1つ失敗しただけでページが白紙になる構造を作らない。
  - 2026-08-16、トップページが `.reveal{opacity:0}` で本文11ブロックを隠しJSでしか表示していなかったため、スマホで**ヘッダー以外が真っ白**になる事故が発生した（修正済み）。
  - 隠す処理を書くときは必ず「非対応・例外発生・一定時間経過」のフォールバックを用意し、最後は無条件で表示させる。
  - `prefers-reduced-motion: reduce` ではアニメーションせず即時表示する。
- **描画に関わる不具合の切り分け順序**：①一部でも描画されているか（ヘッダーが出ていれば配信・CSS・フォントは正常）→ ②`curl` でHTTPステータス・サイズ・TTFB → ③実ブラウザで console / network / computed style を確認。見た目の重さから原因を推測しない。
- Webフォントの `<link>` は `media="print" onload="this.media='all'"` ＋ `<noscript>` フォールバックで**描画をブロックしない形**にする（全ページ適用済み）。日本語フォントはウェイトを増やすほど定義CSSが肥大するため、ウェイト追加は慎重に。

## 収益化
- ASP：A8.net / もしもアフィリエイト / バリューコマース。実際に使ったもの・使ったことがあるものを軸に、使っていない物も紹介してよい（2026-10-30 変更）。使った物と使っていない物は本文ではっきり分ける（「文章方針」参照）。
- CTA リンクは計測リンクに差し替える前提。`rel="sponsored nofollow noopener"` を付与。
- 無料サービス（例：Airレジ）は売り込まず、連携する有料ツール（会計ソフト等）の記事へ送客する。
- **記事の下の広告枠**（2026-10-30、らいさん「一記事に一つは入れる。もしくはサイドバーや一番下に広告を入れる」）：全記事の「よくある質問」と「あわせて読みたい」の間に、共通の枠「PR・この店で実際に使っている道具」を置く。中身は `ad_slot.html` だけで管理し（ASPのコードを改変せず貼る）、`py add_ad_slot.py` で全記事にそろえる。PR表示の無い記事には「実際に使った物だけ」の文言の PR 表示を自動で付ける（`<!-- pr-notice:auto -->` の印つき）。**枠に載せるのは実際に使っている物だけ**。使っていない物を足すなら add_ad_slot.py の PR_TEXT も直す
- **左右の広告の列**（2026-10-30、らいさん「サイドバーにも広告を入れたいです。PCで見ると左右がスペースがあるのでここを埋めておきたい」）：幅1280px以上のPCだけ、記事の左右に列を出す（スマホでは出さない。記事の幅は変えない）。左＝今の店の厨房機器（`side_left.html`）、右＝記事の下の広告枠と同じ中身（`ad_slot.html`）。`py add_side.py` で全記事にそろえる。列の箱は画面について来る。アドセンスの審査が通ったら、列にアドセンスの枠を足すか、自動広告にするかをらいさんと相談する
- 1記事に1つは、本文の流れの中にも記事の中身に合う広告を置く（2026-10-30、同じ指示）。読まれている記事から順に
- **クリックしてもらえる作り**（2026-10-30、らいさん「クリックしてもらえるような配置や配色、見てみようと思えるような内容が非常に大切ですね。今後記事を書く際には十分に考慮して作成を進めてください」）：新しい記事を書くときは、広告の箱を読者が「その物を知りたくなった段落」のすぐ後に置き、箱の文言は「なぜ自分の店でそれを選んだか／どんな店に向くか」が一目で分かる中身にする。題名・見出し・導入は、検索した人やAIの答えから来た人が「この記事を開いてみよう」と思える具体的な数字や実例を前に出す。配色を変えるときは「デザイントークン（勝手に変えない）」に当たるので、らいさんに確かめてから

- **Google AdSense**（2026-10-30〜、らいさんの指示「アドセンスもやっておきたい」）：発行者ID pub-4509078397261966（rairiu7 のアカウント）。全ページの `</head>` 直前に `<!-- adsense:start -->〜<!-- adsense:end -->` でコードを入れ、ルートに `ads.txt` を置いた。新しいページを作るときも、このコードを `</head>` の直前に入れる。プライバシーポリシーに「広告の配信について（Google AdSense）」を足した

## アフィリエイト提案ルール（記事執筆時）
- 記事を書くとき・編集するときに、本文中で言及しているツール・商品・サービスがアフィリエイト提携できそうな場合は**必ずユーザーに提案する**。
- 提案の基準：実際に使っている／使ったことがある一次情報として登場するものを軸に、使っていない物も提案してよい（2026-10-30 変更）。使っていない物は、本文で使った物と分けて「調べた内容」として書く前提で提案する。
- 提案の形式：「〇〇（記事名・箇所）で××（ツール・商品名）に触れています。アフィリエイトリンクを探して追加できますが、どうしますか？」と一言添える。
- 既存リンク一覧はメモリ（`ref_affiliate_links.md`）で管理。提案前にそちらを確認し、実装済みのものは重複提案しない。

## アフィリエイトリンクの実装ルール
- 商用外部リンクはすべて `rel="sponsored nofollow noopener" target="_blank"`。
- ASP（A8.net / もしも）が発行したリンクコードは**改変しない**：
  - トラッキング URL（先頭 `//` や `&` パラメータを含む）はそのまま使う。`&` → `&amp;` 変換・URL 再エンコードをしない。
  - もしもの計測ピクセル `<img ... i.moshimo.com/af/i/impression ...>` は `<a>` の直後に必ず置く。
  - `referrerpolicy` / `attributionsrc` 等の計測属性を削除しない。
  - 自分で付け足してよい属性は `sponsored` / `noopener` / `target="_blank"` のみ。
- もしも「どこでもリンク」の「リンク先URL」には**広告主サイトの URL** を入れる（自サイト `hikagen-techo.com` の URL は絶対に入れない）。
- 既存の収益リンク：
  - `/review/moneyforward/` … もしも「マネーフォワード クラウド登録プロモーション」(p_id=888) / 飛び先 `biz.moneyforward.com/accounting/`
  - `/review/airregi/` … Airレジ（提携・計測リンク実装は別途対応）

## アフィリエイト / 広告表示ルール（ステマ規制対応）
- `rel="sponsored"` を含む外部リンクを1つでも持つ記事には、記事ヘッダー（`</header>` 直後）かつ本文の前に `<aside class="pr-notice">` を必ず設置する。
- 文言は無条件・明瞭に。記事の中身で使い分ける（2026-10-30 変更）：
  - 実際に使った物だけを紹介する記事：「PR 本記事はアフィリエイト広告を含みます。実際に自分の店で使ったツール・サービスのみを、対価の有無にかかわらず正直に評価しています。」
  - 使っていない物も紹介する記事：「PR 本記事はアフィリエイト広告を含みます。実際に使った物は使った感想を、使っていない物は調べた内容として、分けて書いています。」
- サイト全体の「使ったものだけを書く」という説明（トップの index.html、review カテゴリの index.html の description・og:description・JSON-LD・本文）は、使っていない物を紹介する記事を初めて公開するときに、らいさんに確かめてから合わせて書き換える。
- 「〜する場合があります」等の条件付き表現は使わない（断定形）。
- アフィリエイトリンクが無いページ（about / privacy / contact / disclaimer / disclosure / カテゴリ一覧 / トップ）には PR表記を付けない。
- `.pr-notice` / `.pr-notice__tag` の CSS は `css/style.css` に 1か所だけ定義（重複定義しない）。

## GEO土台チェック（初期設定・随時確認）
- **robots.txt**（`/robots.txt`）で `User-agent: * / Allow: /` が維持されているか確認。AIクローラー（GPTBot / OAI-SearchBot / ClaudeBot / PerplexityBot / Google-Extended / Amazonbot）を個別に Disallow していないか。
- **Cloudflare ダッシュボード** → Security → Bots で「Block AI Bots」が OFF のまま保たれているか定期確認。
- **Crawler Hints（IndexNow）** → Cloudflare → Caching → Configuration → Crawler Hints を ON（設定済み）。新記事公開時に Bing へ自動通知される。
- **Bing Webmaster Tools** に `sitemap.xml` を提出する（ChatGPT検索はBingインデックスを参照するため、GEO目的ではGoogleより優先度高）（提出済み・処理完了後はインデックス状況を定期確認）。
- **Google Search Console** に `sitemap.xml` を提出する（登録済み）。
- 上記4点は一度設定すれば基本的に変わらないが、Cloudflareのアップデートで設定が変わる場合があるため月1回確認推奨。

## 公開前チェック（新規・更新記事で必ず実行）
- 各 JSON-LD が正しくパースできる
- 見える FAQ 件数 = FAQPage Schema の Question 件数（かつ文面一致）
- HTML タグの開閉が揃っている
- 個人特定情報（店名・地名・実数字・個人名・実URL）が混入していない
- `/css/style.css` への参照が先頭スラッシュ付きで入っている
- ファビコンの `<link rel="icon">` 3行が `<head>` 内（viewport直後）に含まれているか
- アフィリエイトリンクを含む記事に `<aside class="pr-notice">` が記事ヘッダー直後にあるか
- **JSON-LD 内のダブルクォート**：記事タイトルや `name` フィールドに `"` （直ダブルクォート U+0022）が含まれると JSON パースエラーになる。必ずカーリークォート（`"` U+201C / `"` U+201D）に置き換えること。カテゴリ一覧の CollectionPage `hasPart` でも同様。
- **slug の一致確認**：カテゴリ一覧・トップページ・JSON-LD に記述した slug（href の値）が、実際のディレクトリ名と完全一致しているか確認する。`ls <category>/<slug>/` でディレクトリが存在することを必ず確認してからリンクを追加する。typo はGSC 404エラーの直接原因になる。
- **内部リンクの実在確認（全ファイル走査）**：slug の typo を1箇所直しても、同じリンクが他ファイルに残っていることがある（2026-08-14、`hitori-unui` が3ファイル4箇所に生き残りGSCで404計上されていた）。リンクを修正したときと新記事公開時は、**個別確認で済ませず全HTMLを機械的に走査**して0件を確認する：
  ```bash
  py -X utf8 -c "
  import io,re,os,glob
  bad=[]
  for p in glob.glob('**/*.html',recursive=True):
      s=io.open(p,encoding='utf-8').read()
      for href in re.findall(r'href=\"(/[^\"#?]*)\"',s):
          t=href.strip('/')
          if not t: continue
          cand=os.path.join(t,'index.html') if not t.endswith(('.css','.png','.svg','.xml','.ico','.js')) else t
          if not os.path.exists(cand) and not os.path.exists(t): bad.append((p,href))
  print('内部リンク切れ:',len(bad))
  for b in sorted(set(bad)): print(' ',b[0],'->',b[1])
  "
  ```

## 新記事公開時の必須作業（記事HTMLと同時に必ず更新）
記事ファイルを作成したら、以下を**必ずセットで更新してpushまで一気に完了**させる。ユーザーへの確認は不要：
1. **カテゴリ一覧ページ** `<category>/index.html` の `<nav class="related__list">` に `<a class="related__item">` を追記
2. **トップページ** `index.html` の `<div class="art-list">` に `<a class="art">` を**先頭に**追記し、既存の連番を1ずつ繰り下げる（新しい記事が常に上＝小さい番号になるよう、末尾ではなく先頭に挿入する）。連番の繰り下げは単純な数値置換だと同番号が複数ある場合に重複するため、以下の Python スクリプトで行う：
   ```python
   # 全エントリを1つ繰り下げ（逆順で多重置換を防ぐ）
   for n in range(MAX, 0, -1):
       content = content.replace(f'<span class="ano">{n:02d}</span>', f'<span class="ano">{n+1:02d}</span>')
   # 先頭に新記事エントリを挿入
   new_art = '    <a class="art" href="/category/slug/">...<span class="ano">01</span>...\n'
   content = content.replace('    <div class="art-list reveal">\n', '    <div class="art-list reveal">\n' + new_art)
   ```
3. **sitemap.xml** に `<url>` エントリを追加
これを怠ると直リンクではアクセスできてもサイト内の一覧に載らない。
   **【関連リンクの鉄則】** 関連記事リンク（`class="related__item"` など）には**公開済みの記事にのみリンクする**。執筆予定・下書き中のslugをリンクに書かない。記事のslugが変わった場合はリンク元も同時に更新する。未公開リンクの放置はGSC 404エラーになる。
4. **このCLAUDE.md** の「公開済み記事一覧」テーブルにも行を追加し、日付を更新する
5. **OGP画像の生成と og:image タグの追加**（必須・自動実行）：
   - リポジトリ直下で `py generate_ogp.py` を実行 → `/ogp/<cat>-<slug>.png` が生成される
   - 続けて `py add_ogp_tags.py` を実行 → 新記事の HTML に og:image / twitter:card タグが自動挿入される
   - 生成された PNG と更新された HTML を git add する
5.5 **広告枠**：`py add_ad_slot.py` を実行して、新しい記事にも記事の下の広告枠をそろえる（PR表示の無い記事には自動で付く）（2026-10-30追加）
5.6 **左右の広告の列**：`py add_side.py` を実行する（add_ad_slot の後。PR表示のある記事にだけ出る）（2026-10-30追加）
5.7 **共有ボタン**：`py add_share.py` を実行する（まとめの後・著者ボックスの前に X・LINE・Facebook・はてブ・Threads の共有ボタン。外部のスクリプトは読み込まない）（2026-10-30追加、らいさん「X以外にも共有できそうなSNSがあれば追加してください」）
6. **git commit & push**：上記1〜5.5が完了したら確認なしでそのままpushする

## 作業ログ運用（オプション・新規提案）
- 大きな作業の完了後は `docs/worklog/YYYY-MM-DD-{topic}.md` に以下を残し、main に push する（Claude.ai側との情報共有用）：
  - 実装内容のサマリ
  - 設計判断の理由
  - 次回への申し送り

## 既存ファイル（構造・トーンの参照元）
- `css/style.css` … 全コンポーネントのスタイル
- `about/index.html` … プロフィール記事の完成形
- `shikumi/gas-order/index.html` … コード公開記事の完成形
- `review/airregi/index.html` … 正直レビュー記事の完成形
新記事はこれらのトーンと構造に合わせる。

## 公開済み記事一覧（最終更新：2026-11-08・67記事）
| カテゴリ | slug | タイトル |
|---|---|---|
| keiei | takuhai-app | 都心では1日10万円売れると聞いた宅配アプリは、週3回の注文で3か月でやめた——売り切れの修正でやる意味を考え直した弁当屋が、手入力をなくそうとしている記録（※進行中） |
| money | hojokin | 補助金を5つ調べて、申し込んだのは1つだった——弁当屋が新しい作業場で、省力化投資補助金を食器洗浄機で出し、持続化補助金を考えている記録（※進行中） |
| review | kyusoku-touketsu | 急速凍結庫は、新しい作業場では今回は買わなかった——冷凍の通販を考える弁当屋が、パナソニックのタテ型とホシザキのブラストチラーを補助金も入れて比べた記録 |
| kaigyo | bentoya-kaigyo | 弁当屋の開業でやったことを順番に並べた——物件探し3年・開業資金1,000万円・資格1つと許可2つ。2店舗を開いた弁当屋のまとめ |
| review | gyoumu-reitouko | 業務用冷凍庫は「何を、どの単位で入れるか」から選ぶ——作り置きを小分けで冷凍する弁当屋が、タテ型3機種と冷凍ストッカーを1Lあたりで比べた記録 |
| kaigyo | inshokuten-shikaku | 飲食店の開業に必要な資格は、私の場合は食品衛生責任者だけだった——弁当屋が取った1つの資格と、人数で必要になる防火管理者 |
| review | bento-youki | 使い捨ての弁当容器は6種類で回している——基本は紙の丸いフードカップ（浅750ml）。弁当屋の使い分けと、本体とふたを分けて300個で発注する決まり |
| review | gyoumu-suihanki | 業務用炊飯器は1回に炊く量と炊き分けで選ぶ——2升炊き1台と家庭用の1升炊き2台で回す弁当屋が、タイガーの3機種と並べた記録 |
| shikumi | zaiko-mieruka | 在庫の入力か、冷蔵庫の段で見るか——共同経営者と意見が分かれた弁当屋が、入力を続けると決めた理由 |
| kaigyo | kaigyo-shikin | 飲食店の開業資金はいくら要るか——弁当屋の1店舗目1,000万円・2店舗目400万円と、新しい作業場の見積もりの内訳 |
| review | gyoumu-reizouko | 業務用冷蔵庫は形から選ぶ——台下・タテ型・家庭用を並べた弁当屋が、1Lあたりの価格と電気代で比べた記録 |
| review | gyoumu-sink | 業務用シンクは奥行きと槽の深さで選ぶ——奥行450mmで開業した弁当屋が、新しい作業場では600mmにした記録 |
| review | seihyouki | 業務用製氷機は1日の製氷量と幅で選ぶ——弁当屋が今の店で使う25kgの機種を、ほかの3機種と並べた記録 |
| review | daishita-reizouko | 台下冷蔵庫は幅と冷凍室の量で選ぶ——弁当屋が新しい作業場で、台下3台とタテ型の冷凍庫1台に分けた記録 |
| kaigyo | chubo-lease | 厨房機器はリースか購入か——食器洗浄機のリースを調べた弁当屋が、5年で払う合計と新品の価格を並べた記録 |
| review | sagyoudai | 業務用の作業台は奥行き・高さ・バックガードで選ぶ——弁当屋が新しい作業場で台の寸法をそろえた記録 |
| review | gas-table | 業務用ガステーブルは口数・奥行き・ガス管の太さで比べる——オーブン付き4口で開業した弁当屋が、2台目は5口にした記録 |
| review | gas-fryer | 業務用ガスフライヤーは油量と奥行きで比べる——10Lの1槽で開業した弁当屋が、2台目に23Lを選んだ記録 |
| money | reizouko-denkidai | 業務用冷蔵庫の電気代は月いくらか——弁当屋のコールドテーブルと製氷機を消費電力から計算したら、上限でも2台で月1万円ほどだった |
| kaigyo | chuuko-shinpin | 厨房機器は中古と新品どちらが得か——新品で買った弁当屋が価格を並べたら、製氷機はほとんど差がなかった |
| review | cold-table | コールドテーブルは奥行きと冷凍室の容量で選ぶ——比べずに買った弁当屋が、2台目で比べ直した記録 |
| shikumi | zaiko-tsuzukanai | 在庫の仕組みをAIと作ったのに続かない——弁当屋が「押す記録」をやめ、1日1回数える形に変えた現在地（※進行中） |
| kaigyo | shokuhin-hyoji | 弁当の食品表示ラベルに何を書くか——原材料は重量の多い順、アレルゲンは50種を一度網羅、指摘を受けたのは文字サイズだった |
| keiei | hanbouki | 大型連休の売上は約2倍。増えるのは弁当ではなく別注弁当——弁当屋が5日前に受注を締め、朝2時に出勤する繁忙期の回し方 |
| keiei | menu-kousei | 弁当屋のメニューは固定3品＋日替わり5品——品数は「毎日ローテーションが組める数」に落ち着いた |
| keiei | natsu-eisei | 夏の弁当づくりは「おいしい」より「安全」——食中毒ゼロ3年の弁当屋がやっている加熱・小ロット製造・保冷の声かけ |
| shikumi | gas-line-tsuchi | 毎日10時半、翌日の予約一覧がLINEに届く——GASで通知を自動化し、Gmail照合で登録漏れまで見張る弁当屋の仕組み【コード公開】 |
| keiei | shiire-tsukaiwake | 弁当屋の仕入れ先は5系統——肉と調味料は卸・米は農家直・塩砂糖はコストコという使い分けと、肉の卸を変えた話 |
| kaigyo | eigyo-kyoka | 飲食店営業許可とそうざい製造業許可の両方を取った——弁当屋が2つの許可を選んだ理由と施設基準・検査当日の全記録 |
| keiei | shiire-neage | 仕入れ値が2倍になった3年間——弁当屋が食材高騰に取ってきた選択と、まだ続く値上がり（※進行中・追記予定） |
| keiei | neage | 値上げして3ヶ月。売上は維持できたが利益は改善していない——弁当屋の正直な現在地（※進行中・半年後追記予定） |
| keiei | nebiki-nashi | 開業3年、値引きゼロ。弁当屋が一度もタイムセールをしなかった理由と、売れ残りの正直な処分方法 |
| keiei | event-shutten | 来場者200人・売上10万円——弁当屋がイベント出店の誘いに使う7つのフィルターと、それでも出ない理由 |
| keiei | jikyu-keisan | 時給286円。弁当屋が事業3年目で初めて計算した自分の労働単価と、それでも続ける理由 |
| keiei | haiki-loss | 作ったものを捨てるストレスから逃げたかった——弁当屋が廃棄率を5%まで下げた話 |
| keiei | itaku-hanbai | もう一店舗持った感覚——弁当屋が委託販売4か所で学んだ選び方・条件交渉・正直な数字 |
| keiei | nebuke | 大手と価格で戦わない——弁当屋が原価率35%・800円台の値付けにたどり着くまで |
| keiei | staff-saiyou | 弁当屋が8人雇って3人辞めた話 |
| keiei | hitori-unei | 弁当屋2店舗をほぼ1人で3年回している |
| shikumi | yoyaku-kanri | 予約経路5つ・集約先ひとつ——製造漏れをゼロにした予約管理の仕組み |
| shikumi | seisan-shiji | ホワイトボードと電卓をやめた日——生産指示のデジタル化 |
| shikumi | gas-order | GASで注文管理を自動化したら毎日30分が5分になった話【コード公開】 |
| review | tiger-suihanki | タイマーのない業務用炊飯器をAlexaで予約炊飯した話——タイガー2升炊きを1年以上使った正直なレビュー |
| review | airregi-erabu | SquareとAirレジ、深く比較しなかった私がAirレジを選んだ理由と3年後の結論 |
| review | moneyforward | 弥生会計からマネーフォワード クラウド会計に乗り換えた理由と2年使った感想 |
| review | airregi | 開業時にレジをAirレジにした理由と2年使った正直な感想 |
| money | konetsuhi | 光熱費2万円台から7万円近くへ——弁当屋3年、生産数と光熱費は比例して増えるという現実 |
| money | shoukibo-kyosai | TikTokで何度も見たのに3年入らなかった——小規模企業共済を月3万円で始めた弁当屋の話 |
| money | invoice | 消費税・インボイスに個人事業主として向き合った話 |
| money | keihi-kanri | 弁当屋の経費管理は「9割自動・手入力月30分」 |
| money | aoiro-shinkoku | 税理士なしで青色申告を2年やりきった弁当屋 |
| kaigyo | shokuhin-eisei | 食品衛生責任者の講習を受けた——申し込んだら4か月待ちで、試験なしで修了証書をもらう話 |
| kaigyo | nen1-shippai | 弁当屋の開業1年目でやらかしたこと——税金・客席・設備、今も取り返しがつかないものもある |
| kaigyo | yatte-okeba | 開業前にやっておけばよかったこと——3年後の正直な後悔リスト |
| kaigyo | bukken-sagashi | 物件探し3年・内覧30件——立地選びで一番重視したのは駐車場だった |
| kaigyo | tetsuzuki | 飲食店の開業手続きを全部やった |
| kaigyo | sogyoshikin | 弁当屋が2回借りた創業資金の話 |
| shikumi | genka-kanri | 調味料をこっそり測るところから始めた——弁当屋の原価計算、どんぶりから抜け出すまで |
| money | hoken-nenkin | サラリーマンから個人事業主になった1年目、税金で車を売った話 |
| review | jigyo-card | 事業用カードを2枚に絞った理由——コストコカードとPayPayカードで仕入れと日常払いを完全分離 |
| review | food-processor | フードプロセッサーで仕込みが1時間から10分に——ティファールからクイジナートに買い替えた弁当屋の正直レビュー |
| shikumi | line-koushiki | 友だち800人超・配信ゼロ——地方の小商いがLINE公式を"受け取る道具"に使い続ける理由 |
| review | switchbot | 開店1時間前の早出がなくなった——SwitchBotで業務用炊飯器とエアコンをスマート化した弁当屋の正直レビュー |
| review | alexa | 弁当屋がAlexaを2店舗に置いている理由——タイマー・計算・トランシーバーまで、調理現場で使い続けている正直な感想 |
| shikumi | label-jidoka | ボタン1つで200枚——食品表示ラベルをExcel VBAで自動化した弁当屋の記録【コード公開】 |
| shikumi | uriago-kanri | 売上管理はAirレジだけで完結させている——弁当屋の日次・生産計画・来客数対策と、仕組み化の正直な現在地 |
| shikumi | hacchu-kanri | 発注量を感覚で決めてきた弁当屋が、廃棄と緊急買い出しで仕組み化を決意するまで |

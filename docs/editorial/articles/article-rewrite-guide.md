# 記事リライトのやり方：対象の選び方と更新日の扱い（article-rewrite-guide）
- 準拠したガイドの版：v6
## 企画
- 主検索語／関連する検索語：記事 リライト ／ SEO リライト、リライト 対象、更新日、公開日
- 表記ゆれ・言い換え：

| 呼び方 | 種類（公式/一般/旧称/略称） | 反映先（title/description/h2/本文） | 入れない理由 |
|---|---|---|---|
| 記事 リライト | 一般 | title/description/h2/本文 | |
| SEO リライト | 一般 | 本文（冒頭） | |
| 更新日／最終更新日 | 一般／公式（署名日の資料のラベル） | title/description/h2/本文 | |
| 公開日 | 公式（署名日の資料のラベル） | description/本文/FAQ | |
| Search Console／サーチコンソール | 公式／一般 | description/本文（初出で併記） | |
| 統合 | 一般 | description/h2/本文/表 | |
| リライト 対象 | 一般 | title（「対象の選び方」）/takeaways | |
| 書き直す | 一般 | h2/本文 | |
| 署名日 | 公式（Google 検索セントラル） | 本文（初出で説明） | |
| リライト 効果 | 一般 | h2（「リライトの効果は…」） | |

- 主検索語の問いへの直接の答え：記事のリライトは、Search Consoleの数字で「表示されているのにクリックされていない記事」と「情報が古くなった記事」を選び、検索した人の疑問に答え直す作業で、更新日を新しくするのは内容を実質的に変えたときだけ。
- summary／takeaways：記事JSONのとおり
- FAQの候補（出どころ）：①リライトで公開日も変えてよいか（jinrai.co.jp のFAQ「公開日」）②上位の記事も大きく書き直すべきか（stock-sun・imitsu の注意点「上位記事を大きく直さない」）③インデックス登録リクエストを何度も送ると早いか（Google 公式「URL の再クロールを Google にリクエストする」）④古い記事を大量削除すると順位が上がるか（Google 公式「有用で…コンテンツの作成」・stock-sun「不要な記事は削除」）。4問
- 独自性の型：①判断基準（h2-1 図1の順番、h2-4 書き直す／統合／削除の表、h2-5 更新日を新しくする条件の表、h2-7 業態別）②チェックリスト（h2-3 自己評価の質問を並べ直した7項目）④条件を明示した試算（h2-2 見込めるクリック数の差）
- 読者・状況・解決したい疑問：自社サイトの記事が数十本を超え、どれを直すべきか・日付をどう扱うべきか迷う事業者の担当者。
- 記事が伝える結論：数字で対象を選ぶ。直す箇所は表示回数→重複→掲載順位→CTRの順。更新日は実質的な変更のときだけ、公開日は変えない。効果は再クロール後、数週間たって同じ日数で比べる。
- descriptionの下書き：JSONのとおり（答えの要点＋「記事が増えてどれから直すか迷う事業者向けに」）
- 新規／リライト：新規。既存の search-console-guide は「数字から直す箇所（タイトル／本文）を決める」まで。本記事は複数記事の優先順位・統合／削除・更新日の扱い・再クロールを扱い、指標の読み方は search-console-guide へリンクして繰り返さない。
- 各h2の1文目：完了報告のとおり
- 確認した既存記事と役割の違い：
  - search-console-guide：指標の定義・合計が合わない理由・直す箇所の判断・前後比較の試算。→本記事から3か所リンク（指標の詳細、タイトル・説明文の書き方、前後比較）
  - seo-basics-for-smb（柱）：SEOの全体像・登録・変更の記録。→冒頭でリンク
  - ai-content-seo：AIで書いた記事の品質。FAQに「日付を新しくしても順位は上がらない」があるが主題が違う
  - website-renewal-seo：URL変更時のリダイレクト手順。→統合の節でリンク
  - local-seo-website：業態の節でリンク
- 検索結果の確認日・検索語・取得環境・参照URL：2026-12-01、「記事 リライト SEO やり方 対象 選び方 更新日」、WebSearch（standard）。本文を読んだ3件:
  - https://jinrai.co.jp/blog/2026/04/15/seo-rewrite-method/ （対象の優先順位：11〜20位・CTR低・情報が古い・順位低下。1回3〜5か所。公開日は変えず更新日だけ。確認時期 1〜2週/2〜4週/2〜3か月。数値の出典なし）
  - https://stock-sun.com/column/how-to-rewrite/ （順位×CTRで選ぶ、11〜20位、上位記事は大きく直さない、不要な記事は削除、1週間後に計測。出典なし）
  - https://imitsu.jp/matome/hp-design/seo-rewrite （6〜20位、50〜100記事で開始。出典なし）
- 参照ページから分かった論点／自社が追加できる価値：上位記事は順位の目安（11〜20位等）に出典がなく、更新日の扱いは「中身を変えずに更新しない」程度。本記事は①Googleの公式資料（有用なコンテンツ・サイトマップ lastmod・署名日）で更新日の条件を変更の種類別に表にした ②表示回数×CTRの差で優先順位を出す試算 ③書き直す／統合（301）／削除の判断表 ④業態別の見直し対象、を追加。
- 構成・内部リンク先：seo-basics-for-smb（柱・登録）、search-console-guide（指標・タイトル・前後比較）、website-renewal-seo（URL変更）、local-seo-website（地域名の記事）、/services/operations（SEO運用代行の作業範囲）
- 被リンク元：search-console-guide（h3「表示はあるのに掲載順位が低いページは、本文を直す」の自己評価の質問の文の後）、seo-basics-for-smb（h2「SEOの効果は、変更を記録して…」の「1か所ずつ変えるのは…」の文の後）
- 図解の候補：

| 図解の候補（箇所） | 図の種類 | 判断 | 作らない理由 |
|---|---|---|---|
| h2-1 対象と直す箇所を決める順番 | 分岐 | 作成（図1） | |
| h2-2 先に直す記事の試算 | 計算 | 作成（図2） | |
| h2-3 書き直す前のチェックリスト | 流れ | 作らない | 番号付きリストで十分（図にすると言い換えになる） |
| h2-4 2本の記事の統合と転送 | 構造 | 作成（図3） | |
| h2-4 書き直す／統合／削除の判断 | 比較 | 作らない | 表のほうが根拠の列まで正確に示せる |
| h2-5 そろえる3つの日付 | 構造 | 作成（図4） | |
| h2-5 変更の種類と更新日 | 比較 | 作らない | 表のほうが正確（根拠の列がある） |
| h2-6 リライト後の時系列 | 時系列 | 作成（図5） | |
| h2-7 業態別の見直し対象 | 比較 | 作らない | 表で十分 |

- 業種別の当てはめ例：問い合わせ型、予約・来店型、EC型（h2-7の表）
- 次回見直し予定日：2027-06-01（Google 検索セントラルの資料は改定されることがあるため6か月後）
## 主張と根拠
| 主張・掲載箇所 | 一次資料URL・資料名 | 確認日・適用条件 | 判定 |
|---|---|---|---|
| 内容を実質的に変えずに日付を変えることは警告サインの質問（冒頭・h2-5表） | https://developers.google.com/search/docs/fundamentals/creating-helpful-content?hl=ja | 2026-12-01、英語版 "Are you changing the date of pages to make them seem fresh when the content has not substantially changed?" と照合 | 確認済み |
| 大量追加・大量削除で新鮮に見せても順位は上がらない（FAQ4） | 同上 | 2026-12-01、英語版 "(No, it won't)" と照合 | 確認済み |
| 自己評価の質問（独自の情報、他のページと比べた価値、単なる書き換え、見出し・タイトルが要約し誇張しない、事実誤認、十分な情報、文字数は存在しない）（h2-3・h2-7） | 同上 | 2026-12-01 | 確認済み（並べ直しは判断基準） |
| 検索パフォーマンスはクエリ・ページ等で4指標を表示、CTRの定義、暫定データは点線（h2-1・h2-2・h2-6） | https://support.google.com/webmasters/answer/7576553?hl=ja | 2026-12-01 | 確認済み |
| 平均掲載順位はすべての表示についての平均（h2-1） | https://support.google.com/webmasters/answer/7042828?hl=ja | 2026-12-01 | 確認済み |
| ［+ フィルタを追加］→［ページ］、異なる期間（今週と先週）の比較（h2-3・h2-6） | https://support.google.com/webmasters/answer/17011165?hl=ja | 2026-12-01 | 確認済み |
| 公開済みコンテンツを確認して必要なら更新、的外れなら削除（h2-1・h2-4表） | https://developers.google.com/search/docs/fundamentals/seo-starter-guide?hl=ja | 2026-12-01 | 確認済み |
| 反映は数時間〜数か月、一般に数週間待つ／必ず変化が出るとは限らない（h2-2・h2-6・FAQ2） | 同上 | 2026-12-01、glossary「SEO」行で英語版照合済み | 確認済み |
| ページ削除して新しいページへ誘導する場合にリダイレクトが役立つ、URL変更は可能な限りサーバー側の永続的なリダイレクト、301と308（h2-4） | https://developers.google.com/search/docs/crawling-indexing/301-redirects?hl=ja | 2026-12-01 | 確認済み |
| リダイレクトはリダイレクト先が正規になるべき強いシグナル（h2-4） | https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls?hl=ja | 2026-12-01 | 確認済み |
| lastmod は最後の重要な更新を反映、メインコンテンツ・構造化データ・リンクは重要、著作権の日付は重要でない、一貫して正確なら使う（h2-5） | https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap?hl=ja | 2026-12-01、条件の文を英語版 "consistently and verifiably ... accurate" と照合 | 確認済み |
| 署名日は複数要素で公開日・大幅更新日を推定、「公開日」「最終更新日」のラベル、構造化データとの整合、必ず表示されるとは限らない（h2-5・FAQ1） | https://developers.google.com/search/docs/appearance/publication-dates?hl=ja | 2026-12-01 | 確認済み |
| 公開日はリライトで変えない（h2-5・FAQ1） | 署名日の資料の「公開日」「最終更新日」の区別 | — | 定義からの帰結 |
| 最終更新日・dateModified・lastmod の3か所をそろえる（h2-5 図4） | 署名日の資料（表示と構造化データの整合）＋サイトマップの資料 | — | 判断基準 |
| クロールは数日〜数週間、すぐ表示されるとは限らない、所有者かフルユーザー、同じURLを何度送っても早くならない、上限、多数ならサイトマップ（h2-6・FAQ3） | https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl?hl=ja | 2026-12-01 | 確認済み |
| 見込めるクリック数の差＝表示回数×CTRの差（h2-2） | CTRの定義 | 仮定の数値（28日・比べるCTR2.0%） | 計算 |
| 表示回数が少ないとCTRが大きく動く（h2-2） | CTRの定義 | — | 定義からの帰結 |
| 対象の選び方の順番（図1）、書き直す／統合／削除の判断、業態別の見直し対象、季節の記事は同じ時期どうしで比べる | 上記の資料 | — | 判断基準 |
| 運用代行（SEO運用代行）の作業範囲 | hp/src/lib/services.ts | — | 自社の公開情報 |
## 未解決事項
- 上位記事の「11〜20位から直す」「6〜20位」「1回で3〜5か所」「50〜100記事で開始」は出典がないため本文に入れず、「出典を確かめられなかった」とだけ書いた。
- 「重複した URL の統合」資料（consolidate-duplicate-urls）の日本語版の表の行「リダイレクト先の URL よりもリダイレクト元の URL のほうが適したバージョンであることを Google に伝えます」は意味が逆に読める（翻訳の誤りの可能性）。引用していない。
- frmw.jp 自身の記事ページで updatedAt が dateModified・サイトマップ lastmod に反映されているかは engineer 側の実装（writing-guide では「サイトマップの更新日を実際の更新日だけに」対応済みとある）。本記事では読者のサイト一般として書いた。
- 検索結果の広告・関連する質問・順位は観測していない（WebSearch で見える範囲のみ）。
## 検証
- 実施コマンドと結果（2026-12-01）：`npm run check:articles` 60記事成功・本記事の警告0（初回の警告3件＝CTRの初出説明・summary と冒頭の重複・表記ゆれの語を修正）。`npm run lint` はエラー1件（src/app/frame-study/page.tsx の `<a>`。本記事と無関係の既存ファイル）
- 表示確認：read-page.mjs で http://localhost:3100/blog/article-rewrite-guide を幅390px・1280pxで確認。横はみ出しなし、読み込めない画像なし、表3。SVGの文字の見た目は目視していない（座標と文字数から幅を計算して確認）
- 反映ファイル：hp/content/blog/article-rewrite-guide.json、hp/public/images/blog/article-rewrite-guide/*.svg（5枚）、本メモ、被リンク: hp/content/blog/search-console-guide.json、hp/content/blog/seo-basics-for-smb.json

# ローカルSEOの基本：地域名で検索される自社サイトの作り方（local-seo-website）
- 準拠したガイドの版：v6
## 企画
- 主検索語／関連する検索語：ローカルSEO／地域名 SEO、地域SEO、LocalBusiness 構造化データ、地域ページ、NAP
- 表記ゆれ・言い換え：

| 呼び方 | 種類（公式/一般/旧称/略称） | 反映先（title/description/h2/本文） | 入れない理由 |
|---|---|---|---|
| ローカルSEO | 一般（Googleの用語ではない） | title/description/h2/本文 | |
| 地域名 SEO（地域名のSEO） | 一般 | title（地域名）/description/本文 | |
| 地域SEO | 一般 | 入れない | 上位記事（sungrove）で「ローカルSEOと同義」とされる言い換え。「地域名のSEO」「地域の検索」で意味が通り、同義語の詰め込みを避けた |
| MEO | 一般（Googleの用語ではない） | 本文（冒頭で「地図検索の対策」と併記）・FAQ | |
| ローカル検索結果 | 公式 | 本文（h2-1 の1文目で「地図の枠」と併記） | |
| Googleビジネスプロフィール（旧Googleマイビジネス） | 公式／旧称 | description/本文 | |
| LocalBusiness 構造化データ | 公式（Google 検索セントラル） | description/h2/本文 | |
| 地域ページ | 一般 | h2/本文 | |
| ローカルランディングページ | 一般 | 入れない | 上位の検索要約で見た呼び方だが読者向けに「地域ページ」「拠点ページ」で統一 |
| NAP | 略称（業界用語） | 本文（初出で Name・Address・Phone と説明し、Googleの用語でないと明記） | |
| サイテーション | 一般（業界用語） | 入れない | Googleの資料で確認できる語ではない。知名度の説明は公式の「リンクしているウェブサイトの数」で書いた |

- 主検索語の問いへの直接の答え：ローカルSEOは地図の枠（プロフィール）と通常の検索結果（自社サイト）の両方で地域の検索に備えること。自社サイトでは①NAP・営業時間をプロフィールと同じ表記で書く②実際の情報がある地域だけページを作る③LocalBusiness構造化データでページの内容を伝える。
- summary／takeaways：JSONのとおり
- FAQの候補（3問）：①ローカルSEOとMEOの違い（sungrove・stock-sun・koukoku のFAQ）②効果が出るまでの期間（sungrove「3〜6か月」・koukoku のFAQ。公式の値で答える）③構造化データで地図の順位は上がるか（sungrove がナレッジパネルの表示方法に構造化データを挙げる記述への誤解の訂正）
- 独自性の型：①判断基準（h2-2 役割分担の表、h2-4 図2「地域ページを作るか」の2つの問い、h2-7 業態×プロフィールの種類×構造化データの表）②チェックリスト（h2-3 表記をそろえる5点）③診断の順序（h2-8 図4）
- 読者・状況・解決したい疑問：プロフィールは作ったが、自社サイトで地域の検索に何をすればよいか分からない店舗・クリニック・工務店・士業の担当者。業者から「地域ページの量産」「構造化データ」を提案されている
- 記事が伝える結論：サイトはプロフィールの情報源でもあるので同じ情報で整える。地名差し替えページは誘導ページの例に近い。構造化データは表示を保証しない
- descriptionの下書き：JSONのとおり
- 新規／リライト：新規。柱 google-business-profile-meo はプロフィール側（順位要素・種類・ガイドライン違反・業者）で、サイト側は「ウェブサイトは受け皿」の1行のみ。seo-basics-for-smb は全国向けの基本で地域ページ・構造化データは扱わない
- 各h2の1文目：完了報告のとおり
- 確認した既存記事：google-business-profile-meo（柱）、google-business-profile-setup（登録）、seo-basics-for-smb（業態別に先に整えるページ）、search-console-guide（地域名を含むクエリの絞り込み）、website-renewal-seo（プロフィールに登録したURL）、google-ads-location-targeting
- 検索結果の確認日・検索語・取得環境：2026-11-30、WebSearch（standard）「ローカルSEO とは 自社サイト 対策 地域名」「地域名 SEO ホームページ 地域ページ 作り方」「LocalBusiness 構造化データ 書き方 ローカルビジネス」。順位・広告・関連する質問は観測していない
- 参照ページ（本文を読めた3件。WebFetchの要約で確認）：sungrove.co.jp/local-seo/、stock-sun.com/column/local-seo-attracting-customers、koukoku.jp（ローカルSEOとは？地域密着型ビジネス…）。webtan.impress.co.jp/e/2025/03/13/48790 は403、squareup.com は取得失敗
- 参照ページから分かった論点／自社が追加できる価値：上位はGBP最適化・NAP統一・口コミ・地域キーワード・サイテーションの列挙が中心で、NAP統一を順位要因として出典なしで書く、効果の期間「3〜6か月」「1年以上」に出典がない、構造化データは「NAPをマークアップ」程度。追加価値は①サイトとプロフィールの役割分担を公式の情報源の説明から整理（表）②誘導ページ・キーワードの乱用の公式の例から「地域ページを作ってよい条件」を2つの問いにした分岐（図2）③LocalBusinessの必須・推奨と、自社の口コミが星評価の対象外・表示されない住所を書かない等の注意④業態×プロフィールの種類×構造化データの表⑤効果を確かめる順番（図4）
- 構成・内部リンク先：google-business-profile-meo（プロフィール側・パフォーマンス）、google-business-profile-setup（ウェブサイト欄の管理）、/services/production/web（拠点・事例ページの制作）、dental-clinic-marketing（医療広告）、seo-basics-for-smb（業態別）、google-ads-location-targeting（EC型・地域指定）、search-console-guide（クエリの絞り込み）、website-inquiry-increase（問い合わせまでの点検）
- 被リンク元（反映済み）：google-business-profile-meo の冒頭第2段落末尾（「…オーナー確認の手順</a>で説明しています。」の後）／seo-basics-for-smb の h2「業態によって、先に整えるページが違う」の「…にまとめています。」の後／search-console-guide の h2「業態によって、絞り込むクエリとページが違う」の「…で扱っています。」の後
- 図解の候補：

| 図解の候補（箇所） | 図の種類 | 判断 | 作らない理由 |
|---|---|---|---|
| 地図の枠と通常の検索結果、そのつながり（h2-1） | 構造 | 作成（図1） | |
| プロフィールと自社サイトの役割分担（h2-2） | 比較 | 作らない | 5行×3列の比較で表のほうが正確 |
| 表記をそろえる5点（h2-3） | チェックリスト | 作らない | 番号付きリストで十分。図にすると本文の言い換えになる |
| 地域ページを作るかの判断（h2-4） | 分岐 | 作成（図2） | |
| LocalBusinessのプロパティ（h2-5） | 比較 | 作らない | 8行の項目説明で表のほうが正確 |
| 構造化データの追加から確認まで（h2-6） | 流れ | 作成（図3） | |
| 業態別の当てはめ（h2-7） | 比較 | 作らない | 4行×4列で表のほうが正確 |
| 効果を確かめる順番（h2-8） | 流れ（診断の順序） | 作成（図4） | |
| JSON-LDの記述例 | 構造 | 作らない | 本文に code タグが使えず、画像のコードは写せない。公式ページの例へ出典リンクで誘導 |

- 子記事ができたら本文にリンクを足す位置：structured-data-basics（#90）ができたら h2「LocalBusiness構造化データは〜」の1文目の後に「構造化データの仕組み全体は〜」
- 業種別の当てはめ例：予約・来店型（美容室・クリニック）、問い合わせ型（工務店・リフォーム、士業）、EC型（h2-7 の表）
- 次回見直し予定日：2027-05-30
## 主張と根拠
| 主張・掲載箇所 | 一次資料URL・資料名 | 確認日・適用条件 | 判定 |
|---|---|---|---|
| 関連性は所在地・言語・デバイスなど多くの要素で決まる、「自転車修理店」でローカル検索結果が高い確率で表示 | https://developers.google.com/search/docs/fundamentals/how-search-works?hl=ja | 2026-11-30（read-page で原文） | 確認済み |
| 順位は主に関連性・距離・知名度、依頼・金銭に応じない、知名度はリンクしているウェブサイトの数・口コミの数などにも基づく | https://support.google.com/business/answer/7091?hl=ja | 2026-11-30。AI翻訳注記あり。英語版と照合（"based on info like how many websites link to your business"）一致。日本語版「ランキングが高くなります」は英語版 "can help" のため本文では使わない | 確認済み |
| プロフィールの情報源に企業の公式ウェブサイトなど一般公開の情報 | https://support.google.com/business/answer/2721884?hl=ja | 2026-11-30 | 確認済み |
| 名称は店舗・ウェブサイト・ビジネスレターで一貫、説明にリンク不可、拠点に直接つながる電話、拠点を表すウェブサイト、別のLP・SNSのページへ送るURL不可、カテゴリをウェブサイトや書き込みから検出、非店舗型は住所を非表示、ハイブリッド型の条件 | https://support.google.com/business/answer/3038177?hl=ja | 2026-11-30（read-page --all）。英語版と照合: "provide a website that represents your individual business location"（日本語版「拠点ごとに1つ」より控えめな「拠点を表す」で記述）、"should hide your business address" | 確認済み |
| タイトルに会社の住所などの重要な情報を含められる、反映は数時間〜数か月・数週間待って確認 | https://developers.google.com/search/docs/fundamentals/seo-starter-guide?hl=ja | 2026-11-30 | 確認済み |
| 誘導ページの不正使用の例（地域や都市を対象とした複数のページ、内容が類似する複数のページ）、キーワードの乱用の例（都市名・地域名の羅列） | https://developers.google.com/search/docs/essentials/spam-policies?hl=ja | 2026-11-30（read-page で原文。本文は原文を引用） | 確認済み |
| LocalBusinessで伝えられる情報、任意のページに追加可・ビジネス情報のページがよい場合、必須 name・address、推奨の各プロパティと注意、具体的なサブタイプ、review・aggregateRatingは収集サイトのみ推奨、リッチリザルト テスト・URL 検査ツール・サイトマップ、CMSプラグイン、検出まで数日、違反で手動による対策 | https://developers.google.com/search/docs/appearance/structured-data/local-business?hl=ja | 2026-11-30（read-page で原文） | 確認済み |
| 見えない内容をマークアップしない、ページの内容を正しく表す、表示は保証されない | https://developers.google.com/search/docs/appearance/structured-data/sd-policies?hl=ja | 2026-11-30（WebFetch で英語原文を抜き出し） | 確認済み |
| 自分についてのレビューを管理する場合、LocalBusiness・Organizationのページは星評価の対象外 | https://developers.google.com/search/docs/appearance/structured-data/review-snippet?hl=ja | 2026-11-30（WebFetch で英語原文） | 確認済み |
| 検索パフォーマンス レポートのディメンション（クエリ・ページ・国・デバイス等） | https://support.google.com/webmasters/answer/7576553?hl=ja | 2026-11-30 | 確認済み |
| 表記が違うとGoogleにも利用者にも食い違った情報が届く（h2-3） | 2721884（情報源の説明） | — | 定義からの帰結 |
| 拠点ごとのページを各プロフィールから指定するとガイドラインに沿う（h2-2） | 3038177 | — | 定義からの帰結 |
| 非店舗型が表示しない住所を構造化データにだけ書くと一般ガイドラインに反する（h2-5） | sd-policies | — | 定義からの帰結 |
| 関連性が所在地で変わるため1か所の順位で判断できない（h2-8） | how-search-works | — | 定義からの帰結 |
| 役割分担の表、表記の5点、地域ページの2つの問い（図2）、対応地域を1ページにまとめる、業態別の表、確かめる順番（図4） | 上記の公式資料 | — | 判断基準 |
| Webサイト制作の支援 | hp/src/lib/sub-services.ts（production/web） | — | 自社の公開情報 |

## 未解決事項
- 第三者記事との食い違い・未確認（本文に入れていない）：sungrove・koukoku はNAPの統一を順位に影響する要因として書くが、確認したGoogleの資料に記載なし（本文で「影響は書かれていない」と明記）。効果の期間「3〜6か月」「1年以上」、プロフィール更新「月1回、できれば週1回以上」は出典なし。sungrove は「ローカルSEOとMEOは同じ意味とする説明もある」とし定義が分かれる（この記事の定義を明示）
- サービス提供地域だけで営業する事業（住所非表示）のLocalBusiness構造化データの書き方（areaServed 等）はGoogleのページに記載がなく、本文では「住所を公開しているページで使う」とだけ書いた
- 「クチコミ抜粋（Review、AggregateRating）の構造化データ」の日本語ページ名は、WebFetchが英語版を返したため LocalBusiness ページ内の表記「クチコミ抜粋」から推定。英語の h1 は "Review snippet (Review, AggregateRating) structured data"
- 構造化データの一般ガイドラインの日本語原文は取得できず、英語原文で確認（意味は本文と一致）
- 参照できた上位記事は3件（webtan は403）
## 検証
- 実施コマンドと結果／表示確認／未確認事項：2026-11-30 `npm run check:articles` 58記事 成功58／失敗0、本記事と被リンクを足した3記事の警告0（途中で出た260字超の段落・略語SEOの初出・summaryの重複・readTimeを修正。被リンクで google-business-profile-meo の冒頭段落が327字になったため段落を分け、アンカーから「SEO」を外した）。search-console-guide の既存の警告（h2 1,689字・338字の段落・summary重複・表記ゆれ）は今回の変更前からあり未対応。`npm run lint` はエラー1件（src/app/frame-study/page.tsx の `<a>`。本記事と無関係の既存ファイル）。表示確認 http://localhost:3100/blog/local-seo-website を read-page.mjs で幅390px・1280px：ページ幅はみ出しなし、読み込めない画像なし、表3。`npm run build` は未実施
- 反映ファイル：hp/content/blog/local-seo-website.json、hp/public/images/blog/local-seo-website/（two-results.svg・area-page-branch.svg・structured-data-steps.svg・check-order.svg）、被リンク: google-business-profile-meo.json・seo-basics-for-smb.json・search-console-guide.json

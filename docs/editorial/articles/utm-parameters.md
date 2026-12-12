# UTMパラメータの付け方：流入元を正しく分ける管理ルール（utm-parameters）
- 準拠したガイドの版：v6
## 企画
- 主検索語／関連する検索語：UTMパラメータ 付け方／utm_source、キャンペーンURL、UTM 命名ルール、GA4 utm_medium
- 表記ゆれ・言い換え：

| 呼び方 | 種類（公式/一般/旧称/略称） | 反映先（title/description/h2/本文） | 入れない理由 |
|---|---|---|---|
| UTMパラメータ | 一般（ヘルプも「UTM パラメータ」） | title/description/h2/本文 | |
| utm_source／utm_medium | 公式（パラメータ名） | description/h2（utm_medium）/本文 | |
| キャンペーンURL | 一般（topic-mapの表記ゆれ） | 本文（「UTM付きのURL（キャンペーンURL）」） | |
| URL 生成ツール（Campaign URL Builder） | 公式 | 本文・FAQ | |
| 命名ルール | 一般 | title（管理ルール）/description/h2/本文 | |
| 自動タグ設定 | 公式（Google広告） | description/h3/本文 | |
| UTMタグ | 一般 | — | 公式の表記ではなく、「タグ」は計測タグ（Googleタグ等）と紛らわしいため本文では使わない |
| カスタムキャンペーン | 公式（ヘルプの旧来の呼び方） | — | 読者が検索で使う語として上位記事・検索結果で確認できず、GA4の現在のヘルプでも見出しは「URL 生成ツール」のため使わない |

- 主検索語の問いへの直接の答え：リンク先URLの末尾に「?utm_source=参照元&utm_medium=メディア&utm_campaign=キャンペーン名」の形で3つを付ける。値は小文字・命名表から選ぶ。
- summary／takeaways：JSON参照
- FAQの候補：①utm_id は必要か（出どころ：上位記事 nexly の「utm_idの使いどころ」、ヘルプ）②既存投稿を広告にしたとき自然なクリックにも付くか（Meta公式ヘルプの記述）③URL生成ツールでキャンペーン名が任意なのはなぜか（公式同士の食い違い）
- 独自性の型：①判断基準（「UTMを付けるかは、リンクの種類で4つに分かれる」図3）②チェックリスト（「公開前の4項目と公開後の症状で…」番号付きリスト＋症状→原因の表）。加えて、上位記事にない公式由来の論点（Meta：公開後のURLパラメーター変更で情報収集期間に戻る可能性・名前ベースのパラメーターは初回公開時の名前で固定・自動追加パラメーターの上書き／GA4：参照元が一覧外なら「その他（有料）」・キャンペーン名のshop/cross-network条件・サイト内UTMはセッションではなくイベント単位のアトリビューションに影響）
- 読者・状況・解決したい疑問：メール・SNS・広告・チラシからの流入をGA4で分けたい中小事業者の担当者。何を付ければよいか、値をどう決めるか、付けてはいけない所はどこか。
- 記事が伝える結論：3つを常に付け、utm_medium はGA4のチャネル定義に当たる値を命名表で固定する。Google広告（自動タグ）とサイト内リンクには付けない。Meta広告は公開前に値を決める。
- descriptionの下書き：JSON参照
- 新規／リライト：新規（既存記事は UTM を1〜2文で触れるのみ。付け方・命名を主題にした記事はない）
- 各h2の1文目：
  - UTMパラメータは「?」の後に3つの値を付けて流入元を記録する｜UTMパラメータは、リンク先のURLに付ける「utm_」で始まる文字列で、そのリンクから人がサイトに来ると値がGA4に送られ、［トラフィック獲得］レポートに表示されます。
  - utm_mediumの値で、GA4のどのチャネルに入るかが決まる｜GA4は、手動で付けたUTMの utm_medium と utm_source の値を決まったルールに照らし、「メール」「オーガニック ソーシャル」などのデフォルト チャネル グループに自動で振り分けます。
  - 命名ルールは、小文字・区切り記号・値の一覧を先に決める｜UTMの命名ルールで先に決めるのは、①すべて小文字にする、②単語の区切りはハイフンかアンダースコアのどちらか1つにする、③使ってよい値を一覧にする、の3点です。
  - UTMを付けるかは、リンクの種類で4つに分かれる｜UTMを付けるかどうかは、自社サイト内のリンクか、自動タグ設定のあるGoogle広告か、Meta広告か、それ以外か、の4つで決まります。
  - Meta広告は［URLパラメーター］欄に入れ、値を公開前に決める｜Meta広告にUTMを付けるときは、広告の作成画面の［トラッキング］にある［URLパラメーター］欄に入れ、値は広告を公開する前に決めます。
  - 業態ごとに、UTMを付ける主なリンクと見る成果が変わる｜業態で変わるのは、UTMを付ける主なリンクと、流入元ごとに見る成果です。
  - 公開前の4項目と公開後の症状で、付け方を確かめる｜UTM付きのURLは、公開前に次の4項目を確かめ、公開後はGA4の［集客］の［トラフィック獲得］レポートで…確かめます。
- 確認した既存記事と役割の違い：conversion-tracking-design（柱。何を成果とするか）／ga4-key-events（成果の数え方）／ad-attribution（媒体の貢献の比べ方。UTMは1文）／meta-vs-google-ads（流入元の見分け方を1項目で）／instagram-professional-insights（プロフィールのリンクにUTMを付けると1段落）／real-estate-lead-generation（台帳の手順で1項目）／page-speed-core-web-vitals（UTMとキャッシュ）。いずれも付け方・命名ルールは扱わず重複しない。
- 検索結果の確認日・検索語・取得環境・参照URL：2026-12-13、WebSearch「UTMパラメータ 付け方」（standard。英語圏の結果が中心で不十分）、「UTMパラメータ 付け方 命名ルール GA4 utm_source utm_medium」（extended）。本文を読んだのは3件：DECA Lab https://deca.marketing/lab/utm-naming-rules/ 、Nexly https://nexly.co.jp/column/utm-parameters/ （19,125字中6,000字まで）、MYARM AI https://myarm-ai.jp/blog/utm-parameter-guide/ 。順位・広告・関連質問は観測していない。
- 参照ページから分かった論点／自社が追加できる価値：上位3件とも3項目必須・小文字・命名表・自動タグとの関係・チャネルの定義（DECA・Nexly）を扱う。MYARMはサイト内リンクのUTMで「流入元の情報が上書きされる」と書くが、GA4公式はセッション途中の新しいキャンペーン値はセッションに結び付かず、イベント単位のアトリビューションに使われると説明（食い違い→公式を採用）。追加価値：Meta広告の公式仕様（公開後の変更と情報収集期間、名前ベースの値の固定、自動追加パラメーターの上書き、既存投稿の広告では自然なクリックに付かない）、参照元が一覧外のときの「その他（有料）」、キャンペーン名の shop・cross-network 条件、症状→原因の表。
- 構成・内部リンク先：conversion-tracking-design（冒頭。成果の設計は柱へ）／google-ads-conversion-setup（自動タグの確認）／ga4-key-events（サイト内のクリック・成果の数え方）／meta-ads-how-to-start（Meta広告の作成手順）／instagram-professional-insights・line-official-account-guide（業態の当てはめ）／conversion-tracking-troubleshooting・ad-attribution（次の疑問）／/services/consulting/analysis（支援範囲）
- 被リンク元（今回反映）：instagram-professional-insights（GA4のヘルプのUTM説明の直後）、ad-attribution（「GA4で媒体をまたいで比べるには…UTM（…）」の括弧内）、meta-vs-google-ads（流入元の見分け方の項目の末尾）
- 図解の候補：

| 図解の候補（箇所） | 図の種類 | 判断 | 作らない理由 |
|---|---|---|---|
| UTM付きURLの組み立て（h2-1） | 構造 | 作成（図1 url-anatomy.svg） | |
| パラメータの一覧（h2-1） | 比較 | 作らない | 4列の表のほうが正確 |
| utm_mediumの値とチャネルの対応（h2-2） | 分岐 | 作成（図2 medium-channel.svg） | |
| 命名表の例（h2-3） | 比較 | 作らない | 値をそのまま写せる表のほうが用途に合う |
| 付けるリンク・付けないリンク（h2-4） | 分岐 | 作成（図3 tag-or-not.svg） | |
| 自動タグと手動UTMが重なったときの値（h2-4 h3） | 構造 | 作成（図4 auto-vs-manual.svg） | |
| サイト内UTMとセッション・イベントの関係（h2-4 h3） | 時系列 | 作らない | 公式の記述は2文で、図にすると公式にない因果を描き足すおそれがある |
| Meta広告での入れ方（h2-5） | 流れ | 作らない | 1画面の1欄に入れるだけで、図にする手順の流れがない |
| 業態別の当てはめ（h2-6） | 比較 | 作らない | 箇条書きで十分（数値なし） |
| 公開後の症状と原因（h2-7） | 分岐 | 作らない | 症状→原因→確かめる箇所の3列の表のほうが正確 |

- 子記事ができたら本文にリンクを足す位置：該当なし（子記事）。google-tag-manager-basics（#92）ができたら、h2-4 の h3「自社サイト内のリンクに…」の「サイト内のどのボタンが押されたかはイベントで計測し」の後に、GTMでクリックを計測する記事へのリンクを足す候補。
- 業種別の当てはめ例：問い合わせ型（工務店・士業・BtoB）、予約・来店型（美容室・クリニック・飲食店）、EC型
- 次回見直し予定日：2027-03-13（GA4のチャネル定義・Metaの自動追加パラメーターは変わりやすい）
## 主張と根拠
| 主張・掲載箇所 | 一次資料URL・資料名 | 確認日・適用条件 | 判定 |
|---|---|---|---|
| 3つを常に使う／値は大文字小文字を区別／小文字が標準／「?」「=」「&」・順序自由／1つでも付けるなら関連項目をすべて（強く推奨）・不足は(not set)／creative_format・marketing_tactic はレポートに含まれない／utm_id はアップロードと同じID／ベストプラクティス（プラットフォームごとに1つのsource、チャネルごとに1つのmedium、キャンペーン名と完全一致、SpringSaleとSpring_Saleは別）／utm_content で同じメールの2つのリンクを区別／ランディング ページ + クエリ文字列ではUTM省略／［集客］>［トラフィック獲得］で確認（冒頭・h2-1・h2-3・h2-6・h2-7・FAQ） | アナリティクス ヘルプ「URL 生成ツール」https://support.google.com/analytics/answer/10917952?hl=ja | 2026-12-13。日本語版はAI翻訳の注記あり→英語版と照合。日本語「どのようなケースでも…使用する必要があります」は英語 "should always use" のため、本文は「常に使うよう案内」と控えめに書いた。「強くおすすめ」は英語 "strongly recommend" と一致 | 確認済み |
| チャネルの手動トラフィックの定義（有料の正規表現 ^(.*cp.*|ppc|retargeting|paid.*)$ と参照元一覧、display/banner、email、social/sm、referral/link/app、affiliate、unassigned、cross-network・shop/shopping のキャンペーン名条件、定義は大文字小文字を区別しない、編集不可、カスタム チャネル グループで独自区分）（h2-2・h2-3・h2-7） | アナリティクス ヘルプ「デフォルト チャネル グループ」https://support.google.com/analytics/answer/9756891?hl=ja | 2026-12-13（AI翻訳注記あり。定義の表は正規表現・値のため照合不要と判断） | 確認済み |
| 参照元が一覧外＋paid系medium →「その他（有料）」／qr は unassigned（参照元も一覧外の場合）／social はどの参照元でもオーガニック ソーシャル | 同上 | 定義の条件（AND/OR）から導いた | 定義からの帰結 |
| 手動と自動を同時に使うと分類は自動の値、utm_content・utm_term は手動の値（手動広告コンテンツ・手動キーワード） | アナリティクス ヘルプ https://support.google.com/analytics/answer/11242870?hl=ja | 2026-12-13 | 確認済み |
| セッション途中の新しいキャンペーン値は新セッションを始めず、セッションに結び付かないが、イベントに結び付きイベント単位のアトリビューションに使われる | アナリティクス ヘルプ「[GA4] キャンペーンとトラフィック ソース」https://support.google.com/analytics/answer/11242841?hl=ja | 2026-12-13 | 確認済み |
| サイト内リンクのUTMで成果の貢献が社内リンクの値に割り当てられる可能性 | 同上 | 上の定義から導いた（「可能性」と書く） | 定義からの帰結 |
| 自動タグ設定＝GCLID付与、新規アカウントで既定で有効、GA4はオーバーライドがなく自動が優先、確認場所［管理］［アカウント設定］［自動タグ設定］ | Google 広告ヘルプ https://support.google.com/google-ads/answer/3095550?hl=ja | 2026-12-13（AI翻訳注記。条件・優先の記述は他のGA4ヘルプと一致） | 確認済み |
| ［トラッキング］の［URLパラメーター］欄、［ウェブサイトURL］より優先、Instagramの既定パラメーター等を上書き、自動追加の可能性（Facebook/Instagram・paid）、既存投稿の広告は広告クリックのみ | Meta「Meta広告マネージャで広告にURLパラメーターを追加する方法」https://www.facebook.com/business/help/1016122818401732 | 2026-12-13（read-page.mjs で原文確認） | 確認済み |
| ダイナミックURLパラメーター（site_source_name＝fb/ig/msg/an/th、campaign.name、ad.name）、名前ベースは初回公開時の名前、公開後の変更で情報収集期間に入る可能性、空白は%20 | Meta「ダイナミックURLパラメーターの仕様」https://www.facebook.com/business/help/2360940870872492 | 2026-12-13（--all で折りたたみ部分も確認） | 確認済み |
| URL生成ツールはキャンペーン名かIDのどちらかを要求 | Campaign URL Builder https://ga-dev-tools.google/campaign-url-builder/ | 2026-12-13 | 確認済み |
| 値は半角英小文字・数字・区切り記号だけ（空白なし） | 上の小文字推奨と%20の例から | — | 判断基準 |
| 命名表で utm_medium を固定し source・campaign を施策ごとに変える／表の値の例 | GA4のチャネル定義とベストプラクティスから | 値はこの記事の例と明記 | 判断基準 |
| 付けるか否かの4分岐（図3） | 上記GA4・Google広告・Metaの資料 | — | 判断基準 |
| 自社のGA4タグがない外部予約ページにはUTMの値が届かない | UTMはサイトのタグがパラメータを読んでGA4に送る仕組み（ga-utm「URLパラメータがアナリティクスに送信され」、ga-campaign「ドキュメントの場所」フィールド） | — | 定義からの帰結 |
| 公開前チェックリスト・症状→原因の表 | 上記資料の定義を並べ直したもの（本文で「Frameworkが確かめる順に並べた」と明記） | — | 判断基準 |
## 未解決事項
- GA4の参照元カテゴリの一覧（ソーシャル・検索サイト等のリスト）はPDF（Google スプレッドシートの書き出し）で本文を読めず、fb・ig・insta・line・x などが一覧にあるか未確認。本文は「一覧に一致するかで決まる。レポートで確かめる」と書き、具体的な判定は書かなかった。
- 公式同士の食い違い：アナリティクス ヘルプは3つを常に使うよう案内、Campaign URL Builder の表は utm_campaign を「Required: No」とし「キャンペーン名かIDのどちらか」を要求。本文はヘルプに合わせ、FAQで食い違いに触れた。
- 第三者との食い違い：MYARM AI はサイト内リンクのUTMで流入元が「上書きされる」と書くが、GA4公式はセッションに結び付かずイベントに結び付くと説明。公式を採用。
- Metaの自動追加パラメーターの具体的なキー名（utm_source 等として付くのか）はヘルプに「Campaign Source = Facebook or Instagram」としか書かれておらず未確認。本文は「参照元」「メディア」とだけ書いた。
- GA4でUTMの値が標準レポートに反映されるまでの時間は確認していないため本文に書かない。
- 本文から除いた主張：#（アンカー）の後ろにパラメータを置くと計測されない（上位記事にあるが一次資料未確認）、UTM付きURLとSEO（重複URL・canonical）の関係（未確認）、Googleビジネスプロフィールのリンクに付けたときの扱い（未確認）。
## 検証
- 実施コマンドと結果：`npm run check:articles` 成功（83記事・失敗0）。utm-parameters の警告は「略語の初出に説明がない（UTM）」1件のみ。冒頭で「UTMパラメータ（流入元を記録するためにURLに付ける文字列）」と説明済みで、「UTM」と「（」の間が5字（パラメータ）のため検出が4字以内の判定から外れる誤検出と判断。`npm run lint` はエラー1件（src/app/frame-study/page.tsx の `<a>`。記事と無関係の既存コード・engineer の担当）、記事データ由来のエラーなし。被リンクを足した meta-vs-google-ads の「1,500字を超えるh2の節（1562字）」警告は既存（今回は既存の語にリンクを付けただけで字数は増やしていない）。
- 表示確認：http://localhost:3100/blog/utm-parameters を read-page.mjs で確認。幅390px・1280pxとも横はみ出しの報告なし、読み込めない画像なし、表3つ。SVGの見た目（文字の収まり）は画像として目視できず、座標と文字数からの見積もりのみ
- 反映ファイル：hp/content/blog/utm-parameters.json、hp/public/images/blog/utm-parameters/（4枚）、hp/docs/editorial/articles/utm-parameters.md、被リンク：hp/content/blog/instagram-professional-insights.json・ad-attribution.json・meta-vs-google-ads.json

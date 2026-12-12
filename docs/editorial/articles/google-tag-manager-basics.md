# Googleタグマネージャー（GTM）の使い方：始め方と権限の分け方（google-tag-manager-basics）
- 準拠したガイドの版：v6
## 企画
- 主検索語／関連する検索語：タグマネージャー 使い方／GTM 設定、Googleタグマネージャー 始め方、GTM 権限
- 表記ゆれ・言い換え：

| 呼び方 | 種類（公式/一般/旧称/略称） | 反映先（title/description/h2/本文） | 入れない理由 |
|---|---|---|---|
| Google タグ マネージャー | 公式（空白あり） | 本文（冒頭で公式の表記と明記）・出典名 | |
| Googleタグマネージャー | 一般（空白なし。検索で使われる形） | title/description/summary/本文冒頭 | |
| タグマネージャー | 一般 | title/description（主検索語の語） | |
| GTM | 略称 | title/description/h2/本文 | |
| GTM 設定 | 一般（topic-mapの表記ゆれ） | description（「使うかの判断」「5段階」）／本文（設定の手順） | |
| コンテナ | 公式 | description/h2/本文 | |
| GTM 権限 | 一般 | title（権限の分け方）/description/h2/本文 | |
| プレビュー | 公式（プレビューとデバッグ） | 本文・図3 | |
| Tag Assistant | 公式 | 本文 | |
| GTM 導入 | 一般 | — | 「始め方」「設置」で同じ意図を拾っており、語を足すと詰め込みになるため本文の言い換えで扱う |

- 主検索語の問いへの直接の答え：サイトの全ページにコンテナのコードを1度だけ入れ、その後はタグを管理画面で追加し、プレビューで確かめてから公開する。
- summary／takeaways：JSON参照
- FAQの候補：①無料か（出どころ：上位記事 xserver・stock-sun のFAQ「無料版と有料版の違い」／公式製品ページ）②管理者がいなくなったらサポートで戻せるか（公式ヘルプ英語版の記述。上位記事にない）③コードは head と body の2か所か（上位記事 stock-sun・issoh が「2つ」と書き、現在の公式手順は1ブロック＝食い違いを公式で正す）
- 独自性の型：①判断基準（h2-2「GTMを使うかは…」図2、h2-4 の立場別の割り当て表・「公開まで任せるかで決める」）②チェックリスト（h2-7 の7項目）。加えて上位記事にない公式由来の論点：管理者不在でアカウント・コンテナが自動削除／サポートでユーザー追加不可／30日の書き出し期限、移行ガイドの公開の順番（重複か欠損か）、現在のコードは1ブロック、gtag.js へのGTM機能の組み込み。
- 読者・状況・解決したい疑問：GA4や広告のタグをまとめたい、外注先・制作会社とGTMを共有する中小事業者。何から始めるか、使う必要があるか、誰にどの権限を渡すか。
- 記事が伝える結論：Google以外のタグや条件の細かい計測が要るならGTM。5段階で始め、公開するまで反映されない。管理者は社内に2人以上、公開は少人数。無料版は承認機能がないので公開権限とバージョンで管理。
- descriptionの下書き：JSON参照
- 新規／リライト：新規（既存記事はGTMを手順の一部として触れるだけで、GTM自体の始め方・権限を主題にした記事はない）
- 各h2の1文目：
  - GTMは、コンテナの中でタグ・トリガー・変数を組み合わせて動かす｜GTMでは、サイトに入れた1つのコンテナの中で、「何を送るか」のタグ、「いつ動かすか」のトリガー、条件や値を入れる変数を組み合わせてタグを動かします。
  - GTMを使うかは、Google以外のタグや細かい条件の計測が要るかで決める｜GTMを使うべきかは、Meta広告・LINEヤフー広告などGoogle以外のタグも入れるか、クリックやフォーム送信など条件の細かい計測が要るかで決まります。
  - GTMの始め方は、作成から公開までの5段階で進める｜GTMの始め方は、①アカウントとコンテナを作る、②コンテナのコードをサイトの全ページに入れる、③Google タグを追加する、④プレビューで動作を確かめる、⑤公開する、の5段階です。
  - GTMの権限は、管理者を社内に2人以上置き、公開を少人数に絞る｜GTMの権限は、アカウントの管理者を社内に2人以上置き、コンテナの「公開」の権限は変更を確かめられる少人数に絞るのが基本です。
  - 無料版には承認機能がないため、公開の権限とバージョンで管理する｜無料のGTMには公開前の承認を申請する機能がないため、公開の権限を持つ人を絞り、公開のたびに残るバージョンで変更を管理します。
  - 業態ごとに、GTMで入れる主なタグと計測の条件が変わる｜業態で変わるのは、GTMで入れる主なタグと、トリガーにする条件です。
  - 外注・引き継ぎの前に、7項目でGTMの持ち主と中身を確かめる｜GTMの作業を外注する前や担当者が替わる前には、次の7項目を確かめます。
- 確認した既存記事と役割の違い：conversion-tracking-design（柱。何を成果とするか）／google-ads-conversion-setup（Google広告のCVをGTMで設定する手順）／meta-pixel-conversions-api（MetaピクセルをGTMで置く手順）／conversion-tracking-troubleshooting（GTMのプレビュー・公開の不具合の確認）／ga4-key-events（成果の数え方）／ad-agency-switching・ad-agency-preparation・ad-operations-inhouse-or-outsource（GTMの権限を外注の文脈で1〜2段落。管理者2人以上・組織内管理の記述は本記事と一致）／privacy-policy-website・page-speed-core-web-vitals（タグの一覧・整理で1文）。GTM自体の始め方・構成・権限設計を主題にした記事はなく重複しない。線引き（#11は設計、#92はツール別の設定）に従い、成果の設計は柱にリンクした。
- 検索結果の確認日・検索語・取得環境・参照URL：2026-12-13、WebSearch「タグマネージャー 使い方」（standard）。本文（見出し構成と論点）を確認したのは3件（WebFetch の要約経由）：エックスサーバー ビジネス https://www.xserver.ne.jp/bizhp/google-tag-manager 、ストックサン https://stock-sun.com/column/google-tag-manager-setting/ 、一創 https://www.issoh.co.jp/md/column/20531 。順位・広告・関連質問は観測していない。
- 参照ページから分かった論点／自社が追加できる価値：3件とも構成要素・導入手順・プレビュー・公開・バージョンを扱う。権限はxserverなし、stock-sunは1項目、issohは5段階の権限と360のみの承認・無料版は公開権限を絞る、を扱う。stock-sun・issohはコードを2つ（head/body）と説明するが、現在の公式手順は1ブロック（以前の形は2パーツで引き続き機能）。追加価値：GTMを使うかの判断（gtag.jsへのGTM機能の組み込みを含む）、移行時の公開の順番、立場別の権限割り当て表、管理者不在時の自動削除とサポート不可、引き継ぎ7項目、業態別の当てはめ。
- 構成・内部リンク先：conversion-tracking-design（冒頭。設計は柱へ）／google-ads-conversion-setup・meta-pixel-conversions-api（h2-3。GTMで入れる具体的なタグ）／ad-agency-switching・ad-agency-preparation（h2-4。外注時の権限）／ga4-key-events・privacy-policy-website（h2-6）／conversion-tracking-troubleshooting・/services/consulting/analysis（h2-7）
- 被リンク元（今回反映）：meta-pixel-conversions-api（GTMで置く手順の段落の末尾）、google-ads-conversion-setup（GTMの h2 の「Google タグが見つかりません」の文の後）、conversion-tracking-troubleshooting（チェックリスト「GTMの変更を公開したか」の項目の末尾）
- 図解の候補：

| 図解の候補（箇所） | 図の種類 | 判断 | 作らない理由 |
|---|---|---|---|
| アカウント・コンテナ・ワークスペース・タグ・トリガー・変数・バージョンの関係（h2-1） | 構造 | 作成（図1 structure.svg） | |
| 用語の一覧（h2-1） | 比較 | 作らない | 3列の表のほうが正確（図1と役割を分けた） |
| GTMを使うかの判断（h2-2） | 分岐 | 作成（図2 choose.svg） | |
| 移行時の公開の順番（h2-2） | 時系列 | 作らない | 図2の最下段に要約を入れた。2通りの順番の得失は文章で十分 |
| 始め方の5段階（h2-3） | 流れ | 作成（図3 setup-steps.svg） | |
| 権限の段階と割り当て（h2-4） | 構造 | 作成（図4 permissions.svg） | |
| 権限ごとのできること（h2-4） | 比較 | 作らない | 表のほうが正確 |
| 立場別の割り当て（h2-4） | 比較 | 作らない | 表のほうが正確（図4に要点を入れた） |
| バージョンで戻す流れ（h2-5） | 流れ | 作らない | 操作は「以前のバージョンを選んで公開」の1手順で、図にする流れがない |
| 業態別の当てはめ（h2-6） | 比較 | 作らない | 箇条書きで十分（数値なし） |
| 引き継ぎのチェックリスト（h2-7） | — | 作らない | 番号付きリストのほうが写して使える |

- 子記事ができたら本文にリンクを足す位置：該当なし（子記事）
- 業種別の当てはめ例：問い合わせ型（工務店・士業・BtoB）、予約・来店型（美容室・クリニック・飲食店）、EC型
- 次回見直し予定日：2027-03-13（GTMの導入画面・コードの形・gtag.jsとの統合が2026年に変わっており、変わりやすい）
## 主張と根拠
| 主張・掲載箇所 | 一次資料URL・資料名 | 確認日・適用条件 | 判定 |
|---|---|---|---|
| GTMはタグを管理画面から更新できるタグ管理システム／コンテナの定義／手作業のタグはコンテナに置き換え／会社ごとにアカウント1つで十分（冒頭・h2-1） | タグ マネージャー ヘルプ「タグ マネージャーの概要」https://support.google.com/tagmanager/answer/6102821?hl=ja | 2026-12-13。AI翻訳の注記あり。定義の説明のみ | 確認済み |
| 利用は無料／上位版 360 がある（冒頭・FAQ1） | Google マーケティング プラットフォーム「Google タグ マネージャー」https://marketingplatform.google.com/intl/ja/about/tag-manager/ | 2026-12-13 | 確認済み |
| アカウント権限（ユーザー/管理者）とコンテナ権限5種類の定義／管理者が1人だと締め出しのおそれ・追加を推奨／組織内の担当者が管理／権限を渡せるのはGoogleアカウントのみ／共有ログインでなく実際のアカウント／サポートでユーザー追加不可／管理者不在で自動削除・30日の書き出し／ユーザー追加の画面（冒頭・h2-4・h2-7・FAQ2） | タグ マネージャー ヘルプ「ユーザーと権限の管理」https://support.google.com/tagmanager/answer/6107011?hl=ja （英語版 ?hl=en と照合） | 2026-12-13。日本語版はAI翻訳の注記あり。日本語「管理者を少なくとも1人追加」・英語冒頭 "at least 2 active administrator accounts" → 本文は「2人以上」。自動削除・サポート不可・共有ログインの記述は英語版で確認（日本語版では未確認のため本文に「英語版」と明記） | 確認済み |
| 作成手順・コンテナ名は最上位URL・ページごとに不要・種類5つ（h2-1・h2-3） | 「1. アカウントとコンテナを作成する」https://support.google.com/tagmanager/answer/14842164?hl=ja | 2026-12-13 | 確認済み |
| コンテナIDはGTMで始まる／［Google タグ マネージャーをインストールする］ダイアログ／［プラットフォームを選択］でCMS連携／最初のコードを head のできるだけ上／以前の形は2パーツで貼り直し不要（h2-1・h2-3・h2-6・FAQ3） | 「2. ウェブコンテナをインストールする」https://support.google.com/tagmanager/answer/14847097?hl=ja （英語版と照合："as high in the <head> tag as possible"） | 2026-12-13 | 確認済み |
| ［タグ］→［新規］・タグ ID・トリガー「初期化 - すべてのページ」（h2-3） | 「3. Google タグ マネージャーで Google タグを追加する」https://support.google.com/tagmanager/answer/14842872?hl=ja | 2026-12-13 | 確認済み |
| ［プレビュー］→Tag Assistant→［接続］、［送信］→「バージョンの公開と作成」→［公開］（h2-3） | 「4. タグを検証して公開する」https://support.google.com/tagmanager/answer/14842769?hl=ja | 2026-12-13 | 確認済み |
| デバッグ画面はプレビューを始めたブラウザと共有を受けた人だけ／どのタグがどの順で動いたか（h2-3） | 「コンテナのプレビューとデバッグ」https://support.google.com/tagmanager/answer/6107056?hl=ja | 2026-12-13 | 確認済み |
| バージョンの定義・公開ごとに記録・以前のバージョンを公開し直せる・［公開済み］列・バージョン名と説明の例／承認は360のみ・公開権限を経験のある少人数に（h2-1・h2-4・h2-5・FAQ1） | 「公開、バージョン、承認」https://support.google.com/tagmanager/answer/6107163?hl=ja （英語版と照合："container owners may choose to grant Publish access to a smaller set of more experienced users"） | 2026-12-13。本文は「挙げています」と控えめに書いた | 確認済み |
| 通常は既定＋2つ・360は無制限／未完成の変更の誤公開を防ぐ／更新の通知と競合の解決（h2-1・h2-5・FAQ1） | 「ワークスペース」https://support.google.com/tagmanager/answer/7059647?hl=ja （英語版と照合："add up to 2 additional workspaces for regular accounts"） | 2026-12-13。競合の記述は日本語版（WebFetch で原文を抜き出し） | 確認済み |
| 少なくとも1つのトリガーが必要・既定で全イベント・フィルタ（Page URL 含む /products/）（h2-1） | 「トリガーについて」https://support.google.com/tagmanager/answer/7679316?hl=ja | 2026-12-13 | 確認済み |
| 変数の定義（Page URL）（h2-1） | 「変数について」https://support.google.com/tagmanager/answer/7683056?hl=ja | 2026-12-13 | 確認済み |
| gtag.jsはGoogleのサービスにのみ送信／既定の指標だけならGoogle タグで準備完了／GTMは第三者・カスタムタグに対応／いつでも移行可／gtag.jsにGTM機能が組み込まれた（h2-2） | 「Google タグ マネージャーと gtag.js の比較」https://support.google.com/tagmanager/answer/7582054?hl=ja | 2026-12-13。gtag.js・GTMの説明部分は日本語版でも英文のまま | 確認済み |
| 複雑な測定・第三者タグならGTMでGoogle タグを設定／GA4とGoogle広告でもGoogle タグは1つ／データ収集開始まで最大30分（h2-2・h2-3） | 「Google サービスのリンク先を設定する」https://support.google.com/tagmanager/answer/12002338?hl=ja | 2026-12-13 | 確認済み |
| 移行時はGTMに用意して公開せず、古いタグを1回の更新で外してから数分以内に公開／順序を逆にすると重複が1回発生しうる（h2-2・図2） | Google for Developers「Google タグ マネージャーに移行する」https://developers.google.com/tag-platform/devguides/migrate?hl=ja | 2026-12-13（最終更新 2024-07-29） | 確認済み |
| Google以外のタグ・細かい条件ならGTM、標準の計測だけならGoogle タグを直接（h2-2・図2） | 上記 7582054・12002338 | — | 判断基準 |
| 外注先の権限は公開まで任せるかで編集／公開を選ぶ・立場別の割り当て表（h2-4・図4） | 6107011 の権限の定義、6107163 の推奨 | — | 判断基準 |
| バージョンの説明に依頼者・内容・理由を書くと後でたどれる（h2-5） | 6107163（バージョン名と説明が記録される） | — | 定義からの帰結 |
| 予約サービス側でGTMを入れられるかが決まる（h2-6） | 一般的な仕組み（自社が編集できないページにはコードを入れられない） | — | 定義からの帰結 |
| 引き継ぎ7項目（h2-7） | 6107011・6107163・7548399（Google タグを再度追加しない） | — | 判断基準 |
## 未解決事項
- 公式同士の食い違い：「Google タグ マネージャーと gtag.js の比較」（7582054）は「GTMを使うには各ページに2つのスニペットを追加」と書くが、「2. ウェブコンテナをインストールする」（14847097）の現在の手順は head の1ブロックで、2パーツは以前の形としている。本文は手順のページに合わせ、「ダイアログに表示されるコードを使う」と書いた。
- 公式同士の食い違い：製品ページ（marketingplatform）は「無制限に使えるワークスペース」と書くが、ヘルプ「ワークスペース」は通常のアカウントは既定＋2つ、無制限は360。ヘルプを採用（製品ページの記述は360の機能紹介と解釈）。
- 第三者の記述との食い違い：上位記事（stock-sun・issoh）はコードを2つ（head/body）と説明。公式の現在の手順と異なるため採用せず、FAQ3で扱った。
- 「管理者がいなくなると自動削除」「サポートでユーザー追加不可」は英語版でのみ確認（日本語版の該当部分は未取得）。本文に「英語版のヘルプによると」と明記。
- 日本語版ヘルプはすべてAI翻訳の注記あり。条件・推奨の程度を表す文（権限・承認・ワークスペース数・コードの位置）は英語版と照合済み。トリガー・変数・プレビューは定義と操作の説明のみのため照合していない。
- 本文から除いた主張：Google タグ マネージャー 360 の料金（公式で金額を確認できない）、サーバーサイドのコンテナ、同意モード、カスタム HTML タグの制限（主題から外れるため）。
## 検証
- 実施コマンドと結果／表示確認／未確認事項（2026-12-13）：`npm run check:articles` → 84記事 成功84／失敗0、本記事は警告なし（本文6,918字、readTime 14分）。途中で faq 内の `<head>` 表記（エラー）、260字超の段落、GA4の初出説明、summary と冒頭の重複を検出して修正。被リンクを足した3記事も成功（meta-pixel-conversions-api の267字の段落の警告は追加前から出ていたもの。追加文は別段落にした）。`npm run lint` → 1 error（src/app/frame-study/page.tsx の `<a>` 使用。記事と無関係・未変更のファイル）。表示：read-page.mjs で http://localhost:3100/blog/google-tag-manager-basics を幅390px・1280pxで確認、横はみ出しなし・読み込めない画像なし・表3。SVGの見た目（文字の重なり）は画像として目視していない（座標と文字数から幅に収まることを計算で確認）。
- 反映ファイル：hp/content/blog/google-tag-manager-basics.json、hp/public/images/blog/google-tag-manager-basics/{structure,choose,setup-steps,permissions}.svg、被リンク：hp/content/blog/meta-pixel-conversions-api.json、google-ads-conversion-setup.json、conversion-tracking-troubleshooting.json

# 人間への依頼

## 1. [x]Cloudflare Pages 紐づけ（優先度：高）
1. Cloudflare ダッシュボード → Workers & Pages → Create → Pages → Connect to Git
2. リポジトリ `kt-claudebot/ai-venture` を選択
3. Build command: （空欄） / Build output directory: `products/01-invoice-tax-calc`
4. 公開URLを `ASSETS.md` に追記してください。

## 2. [x]収益化口（優先度：中、公開後）
- Google AdSense 申請（公開URLが必要）または、A8.net / もしもアフィリエイトに登録し、会計ソフト（freee/マネーフォワード等）や税理士紹介の提携リンクを取得して `ASSETS.md` に記載。

## 3.[x] 検索インデックス登録（優先度：中）
1. Google Search Console に `https://ai-venture.k1mutomo-dev.workers.dev/` をURLプレフィックスで登録
2. サイトマップ `sitemap.xml` を送信
3. Cloudflare Web Analytics を有効化しビーコンタグを `ASSETS.md` に貼付

## 4. [x] Search Console を新ドメインで再登録（優先度：中）
1. Search Console で `https://invoice.tascube.win/` をURLプレフィックスで追加
2. サイトマップ `sitemap.xml` を送信

## 5. [x] 流入・収益データの共有（優先度：高、所要5分）
ページ数は15に達し、これ以上の量産より「どのページが検索に拾われているか」の実測が最優先です。以下を `ASSETS.md` の末尾に「## 実績メモ（日付）」として貼ってください。
1. Cloudflare → Web Analytics → `invoice.tascube.win` の直近7日: 訪問数(Visits)・ページビュー・上位5ページ
2. Search Console → 検索パフォーマンス（直近28日）: 合計表示回数・クリック数・上位5クエリ
3. A8.net → レポート: iCLUSTA+ のクリック数・成果件数
4. （任意）Search Console「URL検査」で `tools.html` と `furusato-nozei.html` のインデックス登録をリクエスト

## 6. [ ] 外部集客の初動（優先度：高、所要10分）
検索流入が立ち上がらないため、外部の入口を作ります。`marketing/distribution-kit.md` の A（X投稿3本）をコピペして投稿し、可能なら B を note か Zenn に公開してください。その後 C のURL検査リクエストを行い、数日後に実績メモを ASSETS.md に更新してください。

（追記 2026-12-10）B の記事は完成原稿 `marketing/article-2wari-vs-kani.md` を用意しました。タイトルと本文をそのまま note または Zenn に貼って公開するだけです（所要5分）。年末の確定申告前〜2027年の簡易課税届出期限(12/31)に需要が高まるため、早めの公開が有効です。

（追記 2026-12-11）2本目の完成原稿 `marketing/article-freelance-rate.md`（フリーランス時給の逆算）も追加しました。1本目と同様にそのまま貼って公開できます（余力があれば）。

（追記 2026-12-12）3本目の完成原稿 `marketing/article-furusato.md`（ふるさと納税の上限額・12/31駆け込み向け）も追加しました。年内が旬なので、1本だけ選ぶならこれ→1本目の順がおすすめです。

（追記 2026-12-20）4本目の完成原稿 `marketing/article-yearend.md`（12/31までにやること5選）を追加。年末まで残り11日のため、公開するなら furusato → 本記事 → 1本目の順がおすすめです。

（追記 2026-12-23）年内期限まで残り8日。記事公開が難しければ、`marketing/x-posts-yearend.md` のX投稿5本（12/24〜12/31用）を日付順に1日1本投稿するだけでもOKです（所要各1分）。

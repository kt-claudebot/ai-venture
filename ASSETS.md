# 利用可能なリソース・武器一覧（人間が更新）

## インフラ・公開先
- **GitHub:** `kt-claudebot/ai-venture`（PR作成・マージ権限あり）
- **ホスティング:** Cloudflare Workers (Static Assets)
  - **`01-invoice-tax-calc` 公開URL:** `https://invoice.tascube.win/`
  - **変更メモ:** 独自ドメインへ移行済み。`sitemap.xml`、OGP、`canonical` URL などを `https://invoice.tascube.win/` へ更新すること。

   
## 集金・収益化口
- **A8.net 提携案件①: iCLUSTA+ byGMO（法人・個人事業主向けレンタルサーバー）**
  - **広告コード（改変厳禁）:**
    `<A HREF="https://px.a8.net/svt/ejp?a8mat=4BGSTJ+9CDXKI+2KX0+15T9TE" rel="nofollow">おすすめレンタルサーバー 『iCLUSTA+ byGMO』の詳しくはこちら</A><img border="0" width="1" height="1" src="https://www15.a8.net/0.gif?a8mat=4BGSTJ+9CDXKI+2KX0+15T9TE" alt="">`
  - **報酬・特徴:** 新規成約 3,500〜8,000円（ミニ〜プロ）。適格請求書・領収書発行対応、独自ドメイン・メール環境構築向け。
  - **AIへの実装ルール:**
    - 広告コードのURL（`a8mat=...`）および `1x1` 計測用 `<img>` タグは1文字も改変・削除しないこと（リンクテキストの変更やCSSによるボタン化も禁止。A8規約遵守のためそのまま設置すること）。
    - 広告の近くに必ず「PR」または「広告」表記を明記すること（景品表示法・ステマ規制対応）。
    - 現在のインボイス計算ツール（`01-invoice-tax-calc`）に置く場合は、計算結果の邪魔にならない下部などに「開業・法人化の準備（独自ドメインメール・公式サイト作成）」等の自然な文脈で配置するか、この案件と相性の良い第2号プロダクト・関連記事での活用を検討すること。


## 集客・分析
- **Cloudflare Web Analytics:** 有効化済み（自動セットアップのためHTMLへのビーコン手動埋め込み不要）


## 実績メモ（2026-11-25）

### 1. Cloudflare Web Analytics（直近7日）
- **訪問数 (Visits):** 125
- **ページビュー (Page views):** 170
- **上位5ページ:**
  1. `/` (68 PV)
  2. `/startup-checklist` (12 PV)
  3. `/register-or-not` (12 PV)
  4. `/withholding 12` (PV)
  5. `/after-2wari 12` (PV)

### 2. Google Search Console（直近28日）
- **合計表示回数:** （データなし）
- **合計クリック数:** （データなし）
- **上位5クエリ:** （データなし）

### 3. A8.net レポート（iCLUSTA+）
- **クリック数:** 0
- **成果件数:** 0

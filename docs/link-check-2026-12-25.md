# くらしの選び方ガイド リンク点検（2026-12-25）

点検元は main の `e0faa33`。公開先は `https://affiliate-auto-site-1tk.pages.dev/`。広告を除く重複なしの52 URLにGETを試み、49件が最終的にHTTP 200、3件は到達を確認できなかった。404や内部パスの誤記は検出されなかった。

## 範囲と集計

全19 HTML（公開ページ18件とGoogle確認用1件）の `href`・`src` を抽出した。表は修正前の出現数。相対参照は各ページを基準に解決した。

| 種別 | 箇所 | 確認結果 |
| --- | ---: | --- |
| 内部リンク・canonical・CSS・JS・画像 | 243 | フラグメント込みで31種類。全ファイルが存在し、ページ内リンク39箇所の対象IDをローカルと公開先で確認 |
| 外部の通常リンク | 39 | 23 URL中20件が最終200。残り3件は下記参照 |
| A8.net | 25 | リンク9、画像・計測ピクセル15、スクリプト1。重複を除くと23 URL |
| 非表示の広告枠 | 8 | `href="#"` は全件が hidden 付き。設定が空のため非表示 |
| 合計 | 315 | 同じURLの複数掲載を含む |

HTTP集計はフラグメントを除き、転送前のURLを1件として数えた。広告と非表示枠は通信対象外。転送の各段階で広告計測先を除外し、HTMLのタイトルと最終応答を確認した。

- 内部26件はHTML内の25 URLと `robots.txt` が指すサイトマップ。全件が最終200。`sitemap.xml` の17件、JSON-LDのページURL、OGPのURLも既集計の参照先と照合した。
- 外部26件は通常リンク23件、運用設定で追加された日本電機工業会・消費者庁の2件、JSON-LDの `https://schema.org/`。追加3件はすべて200。`ops/topics.json` と `ops/official_sources.json` の計6箇所のうち4箇所はHTMLと重複する。
- `site.js`、`affiliate-links.js`、`style.css`、運用PythonとワークフローのサイトURLも確認した。テスト用データ、過去の報告書、セットアップ文書の記入例は集計外。

## 修正したリンク

`expressvpn.html` と `expressvpn-blackfriday.html` の「ExpressVPN公式サイト」各1箇所で、通常リンクの `https://www.expressvpn.com/jp/` を301転送先の `https://www.expressvpn.com/jp` に更新。修正先への直接GETで200を再確認した。

## 未修正・要確認

| 掲載元 | URL | 再試行結果と確認事項 |
| --- | --- | --- |
| `sim-comparison.html`、`ops/topics.json` | `https://ahamo.com/` | この環境ではTLS接続時に `unsafe legacy renegotiation disabled`。HTTP応答前に失敗したため、通常のブラウザで表示を確認する |
| `switchbot.html` | `https://www.switchbot.jp/collections/smart-remote` | 429（local_rate_limited）。時間を置いてカテゴリページを再確認する |
| `switchbot.html` | `https://www.switchbot.jp/products/switchbot-hub3` | 同じく429。A8広告の遷移先指定にも同じ商品URLがあるため、商品ページとASP管理画面の登録先を確認する |

上記3件はリンク切れと断定できない。A8広告は運用方針に従い静的に点検し、9箇所すべてでリンクと対応する計測ピクセルの `a8mat` が一致した。広告の実際の転送先・有効性は未確認で、広告コードの変更はない。

- **広告台帳との不一致** — `chef-tsukurioki.html` の広告コードから算出した指紋が `ops/affiliate_registry.json` の登録値と一致しない。Python 3.12で変更前のmainと修正後の両方で35テスト中同じ4件が失敗した。A8管理画面で発行済みの素材と掲載コードを照合する必要があるため、登録値の更新は保留とした。

- 公開先では `index.html` がルートへ、他の17ページが拡張子なしの同名パスへ308転送される。全件で対応するページが表示された。ローカル閲覧と `ops/check_site.py` のcanonical判定が拡張子付きパスを前提とするため、URL形式の一括変更は保留とした。
- `expressvpn-blackfriday.html` は公開先で最終200、robots指定は `index,follow`。他ページからの通常リンクとサイトマップへの掲載がない。セール記事を継続掲載するか確認してから導線の追加を判断する。

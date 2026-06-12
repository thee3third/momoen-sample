# PARTS.md — 田中桃園サイト 部品カタログ

このサイトは「色変数・文言・写真の差し替えで8割完成する」ことをゴールに、
再利用可能な部品（パーツ）で構成しています。
HTML 内では各パーツの先頭に `<!-- @parts: 名前 -->` コメントを置いています。
別案件への流用時は、**まず `style.css` の `:root` を差し替え** → 文言・写真を差し替える、の順が最短です。

居酒屋サンプル（izakaya-sample）で確立した部品設計と同思想で、農園向けに最適化しています。
（このワークスペースには izakaya-sample の PARTS.md / style.css のコピーは置かれていなかったため、
同等の構造を新規実装しました。）

---

## 部品一覧

| @parts 名 | 役割 | 主なクラス | 設置ページ |
|---|---|---|---|
| `header` | ロゴ＋グローバルナビ（スマホはハンバーガー） | `header` `.header-inner` `.logo` `.nav-toggle` | 全ページ |
| `sales-status` | **本日の販売状況枠（更新デモ部品）**★ | `.sales-status` `.is-open/.is-soldout/.is-closed` | index |
| `hero` | ファーストビュー（桃の写真ドン） | `.hero` `.hero-photo` `.hero-copy` | index |
| `variety-calendar` | **シーズンカレンダー（品種リレー表）**★ | `.variety-calendar` `.relay-track` `.relay-bar` | index / momo |
| `info-card` | 営業情報カード | `.info-card` `.info-table` | index / access |
| `news-list` | お知らせリスト | `.news-list` `.news-date` `.news-tag` | index |
| `access-section` | アクセス（地図iframe＋道順） | `.map-frame` `.split` `.route-card` | index / access |
| `photo-placeholder` | ラベル付きダミー写真 | `.ph` `.ph-icon` `.ph-label` `.ph-tag` | 全ページ |
| `phone-bar` | **スマホ固定電話バー [電話する][地図を見る]** | `.phone-bar` `.pb-tel` `.pb-map` | 全ページ |
| `footer` | フッター（※サンプル注記を必ず含む） | `footer` `.footer-top` `.footer-sample` | 全ページ |

★ = 今回この農園サンプルで新規追加した部品。

---

## 新部品の使い方

### ★ sales-status（本日の販売状況枠）
居酒屋サンプルの「本日のタップ」に相当する**更新デモ部品**。トップ最上部に置きます。
季節商売のため、状況に応じて `<section>` のクラスと中身を入れ替えるだけで表示が切り替わります。
`index.html` に **4パターンをコメントで併記**してあります（差し替えるだけ）。

| 状態 | クラス | バッジ | 用途 |
|---|---|---|---|
| シーズン中・販売あり | `sales-status is-open` | 本日 販売中 | 通常営業日（既定） |
| シーズン中・売り切れ | `sales-status is-soldout` | 本日 完売 | その日売り切れた |
| シーズン外・休業 | `sales-status is-closed` | シーズン外 | 6月下旬〜8月中旬の外 |
| 開園前 | `sales-status is-open` | まもなく開園 | シーズン直前 |

```html
<section class="sales-status is-open" aria-label="本日の販売状況">
  <div class="sales-status__inner">
    <span class="sales-status__badge">本日 販売中</span>
    <div class="sales-status__body">
      <p class="sales-status__title"><span class="dot"></span>本日も朝採れの桃をご用意しています</p>
      <p class="sales-status__note">9:00〜16:00／売り切れ次第終了。現在の旬は 日川白鳳 です。</p>
    </div>
  </div>
</section>
```

### ★ variety-calendar（シーズンカレンダー・品種リレー表）
品種ごとの食べ頃を表＋帯（ガント風）で見せる部品。`.relay-bar` の `left` / `width`（%）で
シーズン全体（6月下旬〜8月中旬）の中での旬の位置を表現します。
品種の増減は `<tbody>` の行を足し引きするだけ。

```html
<tr>
  <td class="v-name">日川白鳳</td>
  <td class="v-period">6月下旬〜</td>
  <td><div class="relay-track"><span class="relay-bar" style="left:0%;width:30%"></span></div></td>
</tr>
```

### phone-bar（スマホ固定電話バー）
768px 以下でのみ画面下に固定表示。`[電話する]`＝`tel:` リンク、`[地図を見る]`＝Googleマップ検索リンク。
本文が隠れないよう、`body { padding-bottom: var(--phonebar-h); }` を 768px 以下で効かせています。

### photo-placeholder（ラベル付きダミー写真）
実画像が用意できるまでの仮表示。`<div class="ph">…</div>` を `<img src="images/xxx.jpg" alt="…" loading="lazy">` に
置き換えるだけで写真に差し替わります（`.card-img img` 等のスタイルが効きます）。
撮影が必要な写真は **撮影リスト.md** にまとめています。

---

## 色・余白の差し替え（流用の起点）
`style.css` 冒頭の `:root` にすべて集約しています。別案件ではここだけ差し替えれば全体のトーンが変わります。

```css
:root {
  --peach:      #F2A3AB;  /* 基準の桃色 */
  --peach-deep: #D9737E;  /* 濃いめ（文字・ボタン） */
  --leaf:       #6FA368;  /* 葉の緑（アクセント） */
  --cream:      #FBF7F1;  /* 生成りベース */
  /* …余白・角丸・最大幅なども変数化済み… */
}
```

## フォント
- 本文：Noto Sans JP
- 見出し：Shippori Mincho
（かけこみ寺サンプル共通の組み合わせ。`style.css` 冒頭で Google Fonts を読み込み）

## 文言・店舗情報の差し替えポイント
- 園名 / 住所 / 電話 / 営業時間：各 HTML の `header` `footer` `info-card`、および `tel:` リンク
- 電話番号は全ページの `tel:0553000000`（footer・phone-bar・contact）をまとめて置換
- 構造化データ（JSON-LD）は `index.html` の `<head>` 内

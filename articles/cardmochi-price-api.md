---
title: "日本版ポケカ・ワンピースカードの相場を円で返す API を公開しました"
emoji: "🃏"
type: "tech"
topics: ["api", "pokemon", "onepiece", "javascript", "openapi"]
published: false
---

ポケモンカードとワンピースカードゲームの**日本版**の相場を、円で JSON として返す API「CardMochi Price API」を公開しました。無料プランは 1 日 1,000 リクエストまで使えます。

- API ページ: https://cardmochi.com/api/
- OpenAPI 仕様とサンプル: https://github.com/cardmochi/cardmochi-api

## なぜ作ったか

カードの価格 API はいくつかありますが、ほとんどが英語版カードを対象にしていて、価格もドル建てです。日本版のカード、とくにパラレルやミラーなどのバージョン違いを 1 枚ずつ区別して円で引ける API は、探してもなかなか見つかりませんでした。ワンピースカードについてはさらに選択肢が少ないです。

また、英語版向けの定番だった pokemontcg.io は 2027 年 3 月 1 日に停止予定と告知されています（新規登録はすでに終了）。移行先を探している方の選択肢の一つになればと思います。

## 何が返ってくるか

1 枚のカードのバージョンごとに、市場別（日本は円、米国はドル、欧州はユーロ）の CardMochi 価格を返します。各価格には信頼度（`high` / `medium` / `low`）と日付が付きます。

例えば `GET /cards/SV2a-201/`（ポケモンカード151 のリザードンex SAR）は次のようになります。数値は実際の週次ビルドのもので、毎週変わります。

```json
{
  "data": {
    "id": "SV2a-201",
    "game": "pokemon",
    "set": "SV2a",
    "number": "201",
    "name": { "en": "Charizard ex", "ja": "リザードンex" },
    "rarity": "Special illustration rare",
    "version": "regular",
    "language": "ja",
    "kind": "card",
    "price": {
      "jp": { "value": 44460, "currency": "JPY", "confidence": "high", "date": "2026-11-29", "approx": false },
      "us": { "value": 350, "currency": "USD", "confidence": "low", "date": "2026-11-30", "approx": true },
      "eu": { "value": 340, "currency": "EUR", "confidence": "low", "date": "2026-11-30", "approx": true }
    },
    "converted": {
      "at": "2026-12-02",
      "note": "converted at the European Central Bank rate: not a market price",
      "jp": { "approx": false, "USD": 275.54, "EUR": 253.81 }
    }
  },
  "meta": {
    "api": "v1",
    "published": "2026-12-03",
    "tier": "free",
    "attribution": "Prices from CardMochi (cardmochi.com)"
  }
}
```

（`converted` と `meta` は一部省略しています）

ポイントをいくつか。

- **バージョンごとに別レコード**: ワンピースは Bandai の ID をそのまま使います（`OP05-119` が通常版、`OP05-119_p1` がパラレル 1）。ポケモンは通常版以外の仕上げに `|1ed` などが付きます（URL では `%7C` にエンコード）。
- **市場ごとに独立した価格**: 日本の価格を換算して米国価格として出すことはしません。その市場の数値がなければ `null` です。
- **換算は別ブロック**: `converted` は欧州中央銀行のレートでの換算で、相場ではありません。`?currency=GBP` のように指定すると、その通貨に換算します。
- **信頼度**: `low` の数値は丸められ、`approx: true` が付きます。`?min_confidence=medium` を付けると、それ未満の数値は `value: null` になります（レコード自体は返ります）。
- **週次更新**: データは週 1 回更新です。`GET /meta` はキー不要で、最終更新日を返すので、変わったときだけ取り直せます。

価格は CardMochi 独自の推定値で、算出方法は非公開です。API がショップ名や個別の出品、取引を返すことはありません。

エンドポイントは `/cards/{id}`、`/search`、`/sets`、`/sets/{game}/{set}`、`/sealed`（BOX・パック・デッキ）、`/meta` で、Pro プランでは価格履歴 `/cards/{id}/history` と一括取得 `/bulk/{game}` も使えます。

## 無料プランと表記

無料プランは 1 日 1,000 リクエスト、1 分 10 リクエストまで、非商用で使えます。条件は、価格を表示する場所に「Prices from CardMochi」をリンク付きで表示することです。

```html
<a href="https://cardmochi.com">Prices from CardMochi</a>
```

商用利用は Developer（月 2,900 円）、Pro（月 7,400 円）、Business（要相談）プランが対象です。

## 使ってみる

キーは cardmochi.com にメール確認済みのアカウントでログインし、「My Account → API & billing」で発行します（https://cardmochi.com/account/api.html）。キーは一度しか表示されないので、環境変数に保存してください。

curl:

```sh
export CARDMOCHI_KEY=cm_live_...
curl -G https://cardmochi.com/api/v1/search/ \
  --data-urlencode "q=ルフィ OP05" -d limit=5 \
  -H "Authorization: Bearer $CARDMOCHI_KEY"
```

JavaScript（Node 18 以降、依存なし）:

```js
const res = await fetch("https://cardmochi.com/api/v1/sets/onepiece/OP-05/", {
  headers: { Authorization: `Bearer ${process.env.CARDMOCHI_KEY}` },
});
const { data, meta } = await res.json();

// 日本の価格が高い順に 5 枚
const top = data.cards
  .filter((c) => c.price.jp)
  .sort((a, b) => b.price.jp.value - a.price.jp.value)
  .slice(0, 5);

for (const c of top) {
  console.log(c.id, c.name.ja, `¥${c.price.jp.value.toLocaleString()}`, c.price.jp.confidence);
}
console.log(meta.attribution); // 無料プランでは表示が必要
```

キーは URL に入れず、`Authorization: Bearer` ヘッダー（または `X-API-Key`）で送ります。`?key=` は `400 key_in_url` で拒否されます。ブラウザからの呼び出しも CORS で許可していますが、公開ページに置いたキーは誰でも読めるので、サーバー側から呼ぶのがおすすめです。

レート制限は `X-RateLimit-Remaining` などのヘッダーで確認でき、1 分の上限を超えると `429 rate_limited` と `Retry-After` が返ります。

## サンプルと仕様

GitHub リポジトリに OpenAPI 3.1 の仕様と、Python（標準ライブラリのみ）、JavaScript、Discord ボット（`/price` コマンド）のサンプルを置いています。OpenAPI からクライアントを生成したり、AI アシスタントに読ませたりするのにも使えます。

- https://github.com/cardmochi/cardmochi-api
- https://cardmochi.com/api/

仕様の誤りやサンプルの不具合は、リポジトリの Issue で教えてください。

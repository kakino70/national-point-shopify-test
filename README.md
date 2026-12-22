# NATIONAL POINT — Shopify API連携テストサイト

Shopify devストア「kakino」（kakino-x0dwzlmg.myshopify.com）にStorefront APIで接続するヘッドレスECのテストサイトです。

- 商品一覧・詳細：Storefront APIでタグ `national-point-test` の11商品（レザージャケット、24バリエーション、各在庫3点）を取得
- カート：Cart API（cartCreate / cartLinesAdd / cartLinesUpdate / cartLinesRemove）
- 購入手続き：Shopifyチェックアウト（checkoutUrl）へ遷移

devストア接続中のテストサイトです。実販売は行っていません。コードに含まれるのはブラウザ用の公開Storefront APIトークンのみで、秘密用トークンは含まれていません。

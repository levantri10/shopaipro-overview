# Codex CLI の料金と応答時間

ShopAIPro は、Codex CLI に設定する API キーを提供しています。5 時間プランとプリペイドの API クレジットがあり、ShopAIPro のキーと ChatGPT の契約や利用枠は別々に管理されます。

## プランの選び方

- **短時間で修正とテストを行う場合**：[5 時間プラン](https://shopaipro.tech/en/product/146?utm_source=github&utm_medium=referral&utm_campaign=codex_guide_ja) は、利用枠と在庫の範囲で使えます。2026 年 12 月 8 日の英語版の表示価格は US$0.13 でした。
- **複数日に分けて使う場合**：[10 USD 分の API クレジット](https://shopaipro.tech/en/product/155?utm_source=github&utm_medium=referral&utm_campaign=codex_guide_ja) の同日の表示価格は US$1.26 でした。購入前に、利用条件と決済画面の最終金額をご確認ください。

## テスト結果

2026 年 12 月 6 日に、18 のモデル ID と 5 段階の推論設定を組み合わせて、短いリクエストを 90 回実行しました。90 回すべてが完了し、応答完了時間の中央値は 2.52 秒、P90 は 4.82 秒でした。このテストは短い応答の完了時間を測定したものです。コード修正に必要な時間を見積もるには、同じコミットから始め、同じテストが通るまでの時間と費用を計測してください。

- [Codex CLI のセットアップ（英語）](https://shopaipro.tech/en/docs/codex-cli)
- [測定方法（英語）](codex-cli-benchmark.md#english-summary)
- [90 回分の測定データ（CSV）](codex-smoke-timings-2026-12-06.csv)

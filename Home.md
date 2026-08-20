# 着ぐるみ天気予報 Wiki

[着ぐるみ天気予報](https://fursuit-weather.223n.tech/)は、気象データから
着ぐるみ活動の適否を予報するWebサービスです。暑さ指数（WBGT）に
着ぐるみ分の着衣補正を加えて、活動してよいか、何分で休むべきかを示します。

このWikiは、**利用者・イベント主催者・運用担当者**に向けた読みものです。
開発者向けの仕様は、リポジトリ内の`docs/`が正となります。
このWikiに仕様の数値を書き写すと、CIの同期検証が届かないため必ず陳腐化します。
仕様を知りたい場合は`docs/`を参照してください。

## このWikiのページ

- [よくある質問](よくある質問) — なぜWBGTなのか、位置情報の扱いなど
- [判定の読み方](判定の読み方) — 5段階の意味と、連続活動時間の使い方
- [イベント主催者向けガイド](イベント主催者向けガイド) — 会場表示モードとイベント掲載
- [運用トラブル事例](運用トラブル事例) — 実際に起きた障害と切り分けの記録

## 開発者向けドキュメント（リポジトリ内）

| ドキュメント | 内容 |
|------------|------|
| [docs/README.md](https://github.com/223n/FursuitWeather/blob/main/docs/README.md) | ドキュメント一覧と表記ルール |
| [docs/logic.md](https://github.com/223n/FursuitWeather/blob/main/docs/logic.md) | 判定ロジックの仕様（しきい値の正） |
| [docs/api.md](https://github.com/223n/FursuitWeather/blob/main/docs/api.md) | API仕様 |
| [docs/architecture.md](https://github.com/223n/FursuitWeather/blob/main/docs/architecture.md) | アーキテクチャ |
| [docs/accessibility.md](https://github.com/223n/FursuitWeather/blob/main/docs/accessibility.md) | アクセシビリティ設計 |
| [docs/development.md](https://github.com/223n/FursuitWeather/blob/main/docs/development.md) | 開発ガイド |
| [docs/display.md](https://github.com/223n/FursuitWeather/blob/main/docs/display.md) | 会場表示モードの仕様 |
| [docs/events.md](https://github.com/223n/FursuitWeather/blob/main/docs/events.md) | イベント定義（events.json） |
| [docs/release.md](https://github.com/223n/FursuitWeather/blob/main/docs/release.md) | リリース手順 |
| [docs/references.md](https://github.com/223n/FursuitWeather/blob/main/docs/references.md) | 参考資料・出典 |

## 免責

このサービスは気象データにもとづく目安を示すもので、安全を保証しません。
体調の異変を感じたら、表示にかかわらずただちに活動を中止してください。
熱中症が疑われる場合の手順は、サービス内の
[応急対応ページ](https://fursuit-weather.223n.tech/emergency)にまとめています。

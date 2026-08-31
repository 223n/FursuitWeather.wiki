# 着ぐるみ天気予報 Wiki

[着ぐるみ天気予報](https://fursuit-weather.223n.tech/)は、気象データから
着ぐるみ活動の適否を予報するWebサービスです。暑さ指数（WBGT）に
着ぐるみ分の着衣補正を加えて、活動してよいか、何分で休むべきかを示します。

活動の判定にあわせて、洗濯乾燥・静電気・空気のよごれ（黄砂・PM2.5）・
急な暑さ（暑熱順化前）の目安も表示します。予報を見る面は3つあり、
スマートフォンやPCで見るトップページのほかに、イベント会場のモニターへ
掲示する会場表示モードと、告知ページへ貼れる判定バッジ（`/api/badge.svg`）・
カレンダー配信（`/api/events.ics`）があります。

## このWikiについて

このWikiは、**利用者・イベント主催者・運用担当者**に向けた読みものです。
開発者向けの仕様は、リポジトリ内の`docs/`が正となります。
このWikiに仕様の数値を書き写すと、CIの同期検証が届かないため必ず陳腐化します。
しきい値・係数の正は
[`src/constants/`](https://github.com/223n/FursuitWeather/tree/main/src/constants)
（どのファイルが何を持つかは
[`index.ts`](https://github.com/223n/FursuitWeather/blob/main/src/constants/index.ts)
の一覧表）で、その解説が`docs/`にあります。

## このWikiのページ

- [よくある質問](よくある質問) — なぜWBGTなのか、地点の選び方、
  位置情報の扱い、公開しているAPIなど
- [判定の読み方](判定の読み方) — 暑さ・寒さの段階の意味、連続活動時間の
  使い方、熱中症警戒アラートとの関係
- [各指数の見方](各指数の見方) — 洗濯乾燥・着ぐるみ乾燥目安・静電気・
  空気のよごれ（黄砂・PM2.5）・急な暑さ・強風と雷の読み方
- [当日の運用](当日の運用) — 当日ボード・着用タイマー・見守りモードなど、
  見守る側（ハンドラー・アテンド・救護スタッフ）が当日に使う機能
- [イベント主催者向けガイド](イベント主催者向けガイド) — 会場表示モード、
  イベント掲載、判定バッジとカレンダー配信
- [運用トラブル事例](運用トラブル事例) — 実際に起きた障害と切り分けの記録

## 公開されている画面

| ページ | URL | 内容 |
|------|------|------|
| 予報トップ | [`/`](https://fursuit-weather.223n.tech/) | 地点を選んで予報を見る。活動プランナー・実測WBGTツールもここ |
| このサービスについて | [`/about`](https://fursuit-weather.223n.tech/about) | 判定の仕組み、この端末に保存されるもの、API、免責事項、データ出典 |
| 会場表示モード | [`/display`](https://fursuit-weather.223n.tech/display) | イベント会場のモニターへ予報を常時掲示する自動表示ページ |
| もしものとき（熱中症の応急対応） | [`/emergency`](https://fursuit-weather.223n.tech/emergency) | 熱中症が疑われるときの応急対応の手順 |

## 開発者向けドキュメント（リポジトリ内）

| ドキュメント | 内容 |
|------------|------|
| [docs/README.md](https://github.com/223n/FursuitWeather/blob/main/docs/README.md) | ドキュメント一覧と表記ルール |
| [docs/logic.md](https://github.com/223n/FursuitWeather/blob/main/docs/logic.md) | 判定ロジックの仕様（WBGT・着衣補正・低温判定・冷房要否・洗濯乾燥指数） |
| [docs/api.md](https://github.com/223n/FursuitWeather/blob/main/docs/api.md) | API仕様（静電気指数・空気のよごれ指数の仕様もここ） |
| [docs/openapi.yaml](https://github.com/223n/FursuitWeather/blob/main/docs/openapi.yaml) | 機械可読なAPI定義（OpenAPI） |
| [docs/architecture.md](https://github.com/223n/FursuitWeather/blob/main/docs/architecture.md) | アーキテクチャ、キャッシュ設計、エラー処理、プライバシー設計 |
| [docs/accessibility.md](https://github.com/223n/FursuitWeather/blob/main/docs/accessibility.md) | アクセシビリティ設計 |
| [docs/development.md](https://github.com/223n/FursuitWeather/blob/main/docs/development.md) | 開発ガイド（セットアップ・テスト・ビルド・CI/CD） |
| [docs/display.md](https://github.com/223n/FursuitWeather/blob/main/docs/display.md) | 会場表示モードの仕様 |
| [docs/events.md](https://github.com/223n/FursuitWeather/blob/main/docs/events.md) | イベント定義（events.json） |
| [docs/release.md](https://github.com/223n/FursuitWeather/blob/main/docs/release.md) | リリース手順 |
| [docs/references.md](https://github.com/223n/FursuitWeather/blob/main/docs/references.md) | 参考資料・出典 |

## 免責

このサービスは気象データにもとづく目安を示すもので、安全を保証しません。
医学的な助言に代わるものでもありません。安全な活動時間は体調・装備・
活動内容によって変わるため、最終的な判断はご自身で行ってください。
着ぐるみ活動は必ず2人以上で行い、着用者以外の付き添い（ハンドラー・
アテンド）を付けてください。体調の異変を感じたら、表示にかかわらず
ただちに活動を中止してください。熱中症が疑われる場合の手順は、サービス内の
[もしものとき](https://fursuit-weather.223n.tech/emergency)に
まとめています。

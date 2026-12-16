# Android 版の MapLibre 移行検討

現行版は Mapbox を使用しています。[MapLibre Native for Android](https://maplibre.org/maplibre-native/android/api/) は地図描画の移行候補です。描画だけを置き換えても、目的地検索と経路計算は Mapbox に接続します。

| 対象 | 現行実装 | 移行時に必要な対応 |
|---|---|---|
| スマホとメーターの地図 | `NavMap.kt`、`MainActivity.kt` | 車載表示を許可するタイルとスタイルを選び、両画面で帰属表示・日本語ラベル・経路線・追従カメラを確認する |
| 目的地検索 | `MapboxGeocoder.kt` の Search Box API | 日本語の候補検索と座標取得を提供するサービスを選び、結果の保存条件を確認する |
| 経路計算 | `MapboxDirections.kt` の Directions API | 代替経路、回避条件、曲がり角の案内、再検索を検証する |
| 座標とビルド | `Navigator.kt`、`GpxParser.kt` などの Mapbox Point、Gradle の SDK 依存 | 座標型を置き換え、SDK、Maven 設定、トークン参照を取り除く |

まず検索・経路計算の入出力を既存のテストで固定し、各サービスを個別に差し替えられるようにします。その後、実機の仮想ディスプレイから H.264 で地図を投影し、画面消灯中の描画と再接続を確認します。移行完了の条件は、トークンなしのクリーンビルドと、地図・検索・経路案内の各操作で Mapbox への通信が発生しないことです。

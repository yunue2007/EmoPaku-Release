# EmoPaku for YMM4

口パク・感情適用プラグイン。PSD 立ち絵と VOICEPEAK の音声から、**口パク・目パチ・セリフ途中からの感情の切り替え・セリフ間の待機 .mov** に対応した透過 .mov を作って、ゆっくりMovieMaker4（YMM4）のタイムラインに並べます。

配布ページ: https://emopaku.yunue.dev

---

## ダウンロード（v1.0.0）

| 対応ソフト | ダウンロード | 導入方法 |
| --- | --- | --- |
| **ゆっくりMovieMaker4**（通常版 / Lite 版 両対応） | [**EmoPaku.ymme**](https://github.com/yunue2007/EmoPaku-Release/releases/download/v1.0.0/EmoPaku.ymme) | ダブルクリックして導入 |

すべてのリリース一覧: [Releases](https://github.com/yunue2007/EmoPaku-Release/releases)

---

## 導入方法

1. EmoPaku.ymme をダウンロードして **ダブルクリック**し、指示に従ってインストールします。
   ※ 開かない場合は、YMM4 の「ヘルプ → YMM4用拡張子の関連付け」を実行してから再度ダブルクリックしてください（または拡張子を .zip に変えて展開し、中の EmoPaku フォルダーを user\plugin\ へコピー）。
2. YMM4 を再起動します。Python や FFmpeg の追加導入は不要です。

---

## 基本的な使い方

1. **立ち絵の登録**：ツール → 立ち絵 → EmoPaku で「PSD追加…」または「JSON読込…」からキャラを登録し、必要に応じて基本オフセット（座標・拡大率など）を設定します。
2. **音声から立ち絵 .mov を生成**：タイムライン上の音声を右クリック → **EmoPaku → 下に立ち絵 .mov を生成して配置**。
3. **セリフの途中から感情を切り替える**：生成された .mov の途中を右クリック → **ここから違う感情を割り込ませる**（細かい調整は「感情・目パチを細かく編集（波形タイムライン）…」）。
4. **セリフ間の空白に待機 .mov を埋める**：クリップ同士の空白を右クリック → **この空白に待機 .mov を埋める**。

詳しい使い方・よくある質問は配布ページへ: https://emopaku.yunue.dev

---

## 不具合の報告

[Issues](https://github.com/yunue2007/EmoPaku-Release/issues) か、X（[@YNE2026](https://x.com/YNE2026)）まで。

## ライセンス

[MIT License](LICENSE)

# 立ち絵口パクメーカー（SpriteLipSyncMaker）

PSD / PSB 立ち絵と VOICEPEAK 等の音声（.wav / .lab / .vpp）から、**口パク・目パチ・セリフ途中からの感情割り込み・空白への待機 .mov 配置・閉目固定出力**に対応した透過 .mov をタイムラインへ自動生成するプラグインです。

---

## ダウンロード（v1.0.0）

| 対応ソフト | ダウンロード | 導入方法 |
| --- | --- | --- |
| **ゆっくりMovieMaker4**（通常版 / Lite 版 両対応） | [**SpriteLipSyncMaker.ymme**](https://github.com/yunue2007/SpriteLipSyncMaker-Release/releases/download/v1.0.0/SpriteLipSyncMaker.ymme) | ダブルクリックして導入 |
| **AviUtl ExEdit2（AviUtl2）**（64bit / ver2.00 beta33 以降） | [**SpriteLipSyncMaker.au2pkg.zip**](https://github.com/yunue2007/SpriteLipSyncMaker-Release/releases/download/v1.0.0/SpriteLipSyncMaker.au2pkg.zip) | 解凍せず AviUtl2 プレビュー画面へドラッグ＆ドロップ |

すべてのリリース一覧: [Releases](https://github.com/yunue2007/SpriteLipSyncMaker-Release/releases)

---

## 導入方法

### YMM4 版
1. SpriteLipSyncMaker.ymme をダウンロードして **ダブルクリック**し、指示に従ってインストールします。  
   ※ 開かない場合は、YMM4 の ヘルプ → YMM4用拡張子の関連付け を実行してから再度ダブルクリックしてください（または拡張子を .zip に変えて展開し、中の SpriteLipSyncMaker フォルダーを user\plugin\ へコピー）。
2. YMM4 を再起動します。Python や FFmpeg の追加導入は不要です。

### AviUtl2 版
1. SpriteLipSyncMaker.au2pkg.zip をダウンロードし、**解凍せずそのまま AviUtl2 のプレビュー画面へドラッグ＆ドロップ**してインストールします（手動導入する場合は解凍して Plugin\SpriteLipSyncMaker を C:\ProgramData\aviutl2\Plugin\ へコピー）。
2. AviUtl2 を再起動します。
3. **動作要件**:
   - [.NET 10 デスクトップ ランタイム（x64）](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0)（.NET 11 以降でも動作）
   - 透過 .mov 読み込み用入力プラグイン（L-SMASH Works / lwinput.aui2 等）
   - fmpeg.exe（PATH・YMM4 同梱・プラグインフォルダー内のいずれかを自動検出、設定画面からの指定も可能）

---

## 基本的な使い方

1. **立ち絵の登録**:  
   - YMM4: ツール → 立ち絵 → 立ち絵口パクメーカー  
   - AviUtl2: 編集 → 立ち絵口パクメーカー → 立ち絵設定・基本オフセット…  
   「PSD追加…」または「JSON読込…」（.settings.json は YMM4 / AviUtl2 共通）でキャラを登録し、必要に応じて基本オフセット（座標・拡大率など）を設定します。
2. **音声から立ち絵 .mov を生成**:  
   タイムライン上の音声を右クリック → **「下に .mov を生成して配置」**（または「キャラ・表情を選んで下に .mov を生成…」）。
3. **1 セリフの途中から感情を割り込ませる**:  
   生成された .mov の途中を右クリック → **「ここから違う感情を割り込ませる」**（細かい調整は「感情・目パチを細かく編集（波形タイムライン）…」）。
4. **セリフ間の空白に待機 .mov を埋める**:  
   クリップ同士の空白部分を右クリック → **待機 .mov を追加**（表情・閉目固定を選択して隙間にぴったり配置）。

---

## ライセンス

[MIT License](LICENSE)
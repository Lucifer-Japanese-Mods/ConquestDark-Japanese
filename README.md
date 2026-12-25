# Conquest Dark 日本語化Mod（非公式）

*Unofficial Japanese translation patch for Conquest Dark. Free, non-commercial. [English summary](#english-summary)*

Steam版『Conquest Dark』の文章を日本語で表示する、無料の非公式Modです。
開発元・販売元とは関係なく、公認や動作の保証を受けたものでもありません。

公式の翻訳は、2027年の初めごろに予定されています（2026年12月、開発者の発言）。
公式の日本語が出たら、このModを外して公式版をお使いください。

- **確認したゲームの版:** 0.22.0（Windows / Steam）
- **作者:** Lucretia（Steamの表示名）
- **ダウンロード:** [最新版はこちら](https://github.com/Lucifer-Japanese-Mods/ConquestDark-Japanese/releases/latest)
  （`ConquestDark_JP_v○○.zip` を選んでください。`Source code` ではありません）

## 特徴

- ZIPを展開して、`日本語化をインストール.bat` を実行するだけで入ります
- `日本語化を削除.bat` で、いつでも英語に戻せます
- ゲーム本体のファイルは書き換えません。表示される直前の英文を日本語に差し替えます
- 翻訳データを外部の翻訳サービスへ送ることはありません

## 入れ方

1. ゲームを終了します。
2. ZIPを右クリックして「すべて展開」します。場所はどこでもかまいません。
3. 展開したフォルダの `日本語化をインストール.bat` をダブルクリックします。ゲームの場所は自動で探します。
4. 「日本語化が終わりました」と出たら、Steamからゲームを起動します。

> [!IMPORTANT]
> 最初の起動は、準備に数分かかることがあります。画面が出るまで閉じずに待ってください。
> このとき、BepInExが使う部品を `https://unity.bepinex.dev` から自動で取り寄せるため、インターネット接続が必要です。

「WindowsによってPCが保護されました」と出ることがあります。このページから入手したことを確かめ、よければ「詳細情報」→「実行」を押してください。

### 入れる前に

このModはセーブデータを書き換えませんが、念のため控えを取ることをおすすめします。
次のフォルダを、別の場所へコピーしてください。

```text
%USERPROFILE%\AppData\LocalLow\Eldritch Sword Games\Conquest Dark\Saves
```

## 外し方

1. ゲームを終了します。
2. `日本語化を削除.bat` をダブルクリックします（展開したフォルダか、ゲームのフォルダにあります）。
3. 消すものの一覧が出るので、`Y` を入力してEnterを押します。

ゲーム本体とセーブデータは消えません。

## 日本語にしているもの・英語のままにしているもの

| 日本語 | 英語のまま |
|---|---|
| メニュー、ボタン、ガイド | 種族名、クラス名、人物名、ボス名 |
| 効果の説明、能力値 | 武器、防具、アーティファクトなどの固有の名前 |
| 偉業 | アビリティ名、ルーン名、ルーンワード名 |
| 物語や引用の文 | 地名、勢力名、Soul Fragment類 |

名前を英語のままにしているのは、海外の攻略情報やビルドと見比べやすくするためです。訳し忘れではありません。

## 困ったとき

| 症状 | 確かめること |
|---|---|
| 英語のまま | `winhttp.dll` が `Conquest Dark.exe` と同じ場所にあるか |
| 初回の準備に失敗する | [この部品](https://unity.bepinex.dev/libraries/6000.3.29.zip)をブラウザで保存し、展開せずに `BepInEx\unity-libs` へ入れて起動し直す |
| 文字が四角になる、出ない | Windowsの「設定」→「システム」→「オプション機能」で、日本語の補助フォントを追加する |
| 一部だけ英語 | 名前はわざと英語のままです。ゲームの更新で増えた文も、Modを更新するまでは英語で出ます |
| ほかのModが入っている | 壊さないように、インストールを中止します |

Steam Deck / Linux では確認していません。

ゲームの更新後に不具合が出たら、**まず日本語化を外して**、直るかどうかを確かめてください。
このModを入れた状態の不具合は、ゲームの開発元ではなく、このページの [Issues](https://github.com/Lucifer-Japanese-Mods/ConquestDark-Japanese/issues) へお知らせください。

## 翻訳について

翻訳にはAI（Claude）を使い、ゲームの画面で確かめながら直しています。
おかしな訳を見つけたら、画面のスクリーンショットを付けて Issues へお知らせください。

## 使っている部品

BepInEx（LGPL-2.1）、UnityDoorstop（LGPL-2.1）、Il2CppInterop（LGPL-3.0）、XUnity.AutoTranslator（MIT）、TerraFX.Interop.Windows（MIT）を同梱しています。
詳しい表記とライセンスの全文は、ZIPの `data\payload\ConquestDark_JP` にあります。

『Conquest Dark』の権利は、それぞれの権利者にあります。このModに寄付や支払いは必要ありません。

## English summary

A free, unofficial Japanese translation patch for the Steam version of Conquest Dark (tested on 0.22.0, Windows).
It is not affiliated with, or endorsed by, the developer or the publisher.

- Uses BepInEx and XUnity.AutoTranslator to replace on-screen English text. Original game files are not modified.
- Names (races, classes, bosses, items, abilities, runes, places) are intentionally kept in English.
- The translation was made with the help of AI (Claude) and checked in the game.
- Install: extract the ZIP and run `日本語化をインストール.bat`. Uninstall: run `日本語化を削除.bat`.
- Please report problems with this patch here, not to the game's developer.

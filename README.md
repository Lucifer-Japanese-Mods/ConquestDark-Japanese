# Disfigure 日本語化Mod（非公式）

*Unofficial Japanese translation patch for Disfigure. [English summary](#english-summary)*

Steam版『Disfigure』の文章を日本語で表示する、非公式Modです。
公式Discordで許可をいただいて公開していますが、開発元が作ったものではなく、動作の保証もありません。

- **確認したゲームの版:** Steam版 Windows（ビルド 26906167）
- **作者:** Lucretia（Steamの表示名）
- **ダウンロード:** [最新版はこちら](https://github.com/Lucifer-Japanese-Mods/Disfigure-Japanese/releases/latest)
  （`Disfigure_JP_v○○.zip` を選んでください。`Source code` ではありません）

## 特徴

- ZIPを展開して、`日本語化をインストール.bat` を実行するだけで入ります
- `日本語化を削除.bat` で、いつでも元に戻せます
- BepInExなどの追加の部品は要りません
- インターネットへの通信はしません
- 確認していない版のゲームには何もせず、止まってお知らせします

## 入れ方

1. ゲームを終了します。
2. ZIPを右クリックして「すべて展開」します。場所はどこでもかまいません。
3. 展開したフォルダの `日本語化をインストール.bat` をダブルクリックします。ゲームの場所は自動で探します。
4. 「日本語化が終わりました」と出たら、Steamからゲームを起動します。
5. メインメニューの左下にある「Language」を、「言語: 日本語」になるまで切り替えます。

> [!IMPORTANT]
> ゲーム内の「中国語」を日本語に置き換えています。日本語化している間、中国語は選べません。英語は今までどおり選べます。

「WindowsによってPCが保護されました」と出ることがあります。このページから入手したことを確かめ、よければ「詳細情報」→「実行」を押してください。

## 外し方

1. ゲームを終了します。
2. `日本語化を削除.bat` をダブルクリックします（展開したフォルダか、ゲームのフォルダにあります）。
3. 内容を確かめて、`Y` を入力してEnterを押します。

Steamの「ゲームファイルの整合性を確認」でも元に戻せます。

## このModがすること

- `data.unity3d` と `global-metadata.dat` の2つを、あなたのPCの中で日本語版に作り変えます
- 元のファイルの控えを、ゲームのフォルダの `Disfigure_JP` に保存します（空き容量が約600MB必要です）
- セーブデータには触れません
- 配布しているZIPに、ゲームのファイルは入っていません

## 日本語にしているもの・英語のままにしているもの

| 日本語 | 英語のまま |
|---|---|
| メニュー、ボタン | アップグレード名、パーク名、MUTATION名 |
| 効果や武器の説明、能力値 | 武器名、状態異常名 |
| クエストの説明 | クエスト名 |

名前を英語のままにしているのは、海外の攻略情報と見比べやすくするためです。訳し忘れではありません。

## 困ったとき

| 症状 | 対処 |
|---|---|
| 英語のまま | メインメニュー左下の「Language」を「言語: 日本語」に切り替える |
| 更新で日本語が消えた | もう一度インストールする |
| 「対応していない版か、すでに書き換えられたゲーム」と出る | Steamの「ゲームファイルの整合性を確認」のあとで、もう一度実行する。それでも出るときは、新しい版の日本語化をお待ちください |
| ゲームが起動しない | 日本語化を外すか、「ゲームファイルの整合性を確認」をする |

Steam Deck / Linux と、マルチプレイでの動作は確認していません。

このModを入れた状態の不具合は、ゲームの開発元ではなく、このページの [Issues](https://github.com/Lucifer-Japanese-Mods/Disfigure-Japanese/issues) へお知らせください。

## 翻訳について

翻訳にはAI（Claude）を使い、ゲームの画面で確かめながら直しています。
おかしな訳を見つけたら、画面のスクリーンショットを付けて Issues へお知らせください。

『Disfigure』の権利は、権利者にあります。

## English summary

An unofficial Japanese translation patch for the Steam version of Disfigure (tested on Windows, build 26906167).
Shared with permission given on the official Discord. It is not made, endorsed, or supported by the developer.

- Replaces the in-game Chinese text with Japanese. English stays available.
- The download contains only the translation and a small patcher. No game files are redistributed; two files are converted on the player's own PC, with a backup.
- It does nothing on a game version it has not been tested with. Multiplayer has not been tested.
- Names (upgrades, weapons, perks, mutations, status effects, quests) are intentionally kept in English.
- The translation was made with the help of AI (Claude) and checked in the game.
- Install: extract the ZIP and run `日本語化をインストール.bat`. Uninstall: run `日本語化を削除.bat`.
- Please report problems with this patch here, not to the game's developer.

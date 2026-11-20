# Muse Windows Wiki

Muse（muse.ai）を Windows の単独ウィンドウで使えるようにするアプリ「Muse Windows」と、連携プラグイン「Muse Link」の使い方まとめです。

> **これは公式アプリではありません。** Muse / Meta 公式とは関係のない、個人が制作した非公式プロジェクトです。

## 目次

- [インストールと初期セットアップ](インストールと初期セットアップ) — 本体アプリの入れ方、初回起動、ログイン
- [Muse Link のセットアップ](Muse-Link-のセットアップ) — PC連携プラグインの導入と初回設定
- [プラグインの使い方](プラグインの使い方) — プラグイン管理ページの操作（入れる・更新・止める・消す）
- [プラグインの作り方](プラグインの作り方) — 自作プラグインの配布形式（仕様は準備中）
- [トラブルシューティング](トラブルシューティング) — よくある詰まりどころと対処

## ダウンロード

- 本体アプリ: [yorukaze-luru/muse-windows の Releases](https://github.com/yorukaze-luru/muse-windows/releases)
  - インストーラー版は `Muse-Windows-Setup-x.y.z.zip`、Portable 版は別リリース `portable-vx.y.z` の zip
- Muse Link: 本体アプリのプラグイン管理ページから入れるのが正規ルートです（単体配布は [yorukaze-luru/muse-link の Releases](https://github.com/yorukaze-luru/muse-link/releases)）

## ざっくり全体像

- 本体アプリは muse.ai を表示する専用ウィンドウです。ログインは公式ページ上で行い、パスワードを扱う仕組みはありません
- Muse Link は「プラグイン」として本体アプリに追加する連携エージェントで、Muse が PC の指定フォルダ（`C:\MuseWorkspaces`）で作業できるようにします
- エージェントは本体アプリの起動中のみ動作し、本体を終了すると一緒に終了します
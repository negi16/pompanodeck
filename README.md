<div align="center">

<img src="images/icon.svg" alt="Pompano Deck" width="120">

# Pompano Deck

**Windows のための、軽くて速い Bluesky マルチカラムクライアントです**

ホーム・通知・検索・リスト・フィードを横に並べて、タイムラインをまとめて追いかけられます。

[![Version](https://img.shields.io/badge/version-0.4.0-1d9bf0?style=flat-square)](https://github.com/negi16/pompanodeck/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078d4?style=flat-square)](#動作環境)
[![Built with V](https://img.shields.io/badge/built%20with-V-5d87bf?style=flat-square&logo=v&logoColor=white)](https://vlang.io/)
[![WebView2](https://img.shields.io/badge/UI-WebView2-0f6cbd?style=flat-square)](https://developer.microsoft.com/microsoft-edge/webview2/)
[![Bluesky](https://img.shields.io/badge/Bluesky-AT%20Protocol-0085ff?style=flat-square&logo=bluesky&logoColor=white)](https://bsky.app/)
[![Languages](https://img.shields.io/badge/UI-14%20languages-555?style=flat-square)](#特長)
[![License](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](LICENSE)

**[ダウンロード](https://github.com/negi16/pompanodeck/releases/latest)** ・ [特長](#特長) ・ [使い方](#使い方) ・ [ライセンス](#ライセンス)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/screenshot-dark.png">
  <img src="images/screenshot-light.png" alt="Pompano Deck のスクリーンショット（ホーム・通知・検索のカラム）" width="900">
</picture>

<sub>画面は、架空のアカウントと投稿で作った見本です。GitHub をダークモードで見ると、ダークの画面に切り替わります。</sub>

</div>

---

## 特長

- 🗂️ **マルチカラム** — ホーム・通知・検索・リスト・フィード・チャットなど 11 種類のカラムを、好きな順に並べられます
- ⚡ **軽くて速い** — Electron を使わず、Windows の WebView2 で動きます
- ✍️ **投稿** — スレッド、画像 10 枚、動画、引用、下書きに対応しています
- ⌨️ **キーボード操作** — カラムの移動から返信・いいねまで、キーだけで操作できます
- 👥 **複数アカウント** — 起動し直さずに切り替えられます
- 🛡️ **モデレーション** — ミュート・ブロック・ラベラーを、公式アプリと同じ設定で使えます
- 🌐 **14 の言語** — 日本語・英語・韓国語・中国語・スペイン語・フランス語などで表示できます
- 🔒 **安全なログイン** — アプリパスワードだけを受け付け、ログイン情報は暗号化して保存します

私の好きだった、X（旧 Twitter）向けのアプリ [Tweeten](https://tweetenapp.com/) へのリスペクトを込めて、それに近づけるように作りました。たくさんのタイムラインを一度に追いかけられる、あの密度と使い心地を、Bluesky でも味わえるようにするのが目標です。

## 使い方

### 動作環境

- Windows 10 / 11（64 ビット）
- Microsoft Edge WebView2 ランタイム（Windows 11 には最初から入っています）

### 起動とログイン

1. [Releases](https://github.com/negi16/pompanodeck/releases/latest) から `PompanoDeck-<版>.zip` をダウンロードし、すべて展開します
2. 展開したフォルダの `PompanoDeck.exe` を起動します（ほかのファイルも必要なので、exe だけを移さないでください）
3. Bluesky の **設定 → プライバシーとセキュリティ → アプリパスワード** で、アプリパスワード（`xxxx-xxxx-xxxx-xxxx`）を作ります
4. ハンドルとアプリパスワードでログインします

> [!IMPORTANT]
> 配布物には署名を付けていないので、初めて起動するときに「Windows によって PC が保護されました」と出ることがあります。このページの Releases から入手したものであることを確かめたうえで、「詳細情報」→「実行」で起動できます。

> [!NOTE]
> 安全のため、ふだんのパスワードではログインできません。アプリパスワードだけを受け付けます。Bluesky 以外のサーバーのアカウントでは、パスワードを送る前にログイン先を確かめます。

### アプリの削除

インストーラーは使っていないので、フォルダを消すだけで削除できます。アプリの設定は、レジストリには書き込みません。

1. Pompano Deck を終了します
2. 展開したフォルダを削除します
3. データも消すときは、エクスプローラーのアドレス欄に `%APPDATA%` と入力し、開いた場所の `PompanoDeck` フォルダを削除します
4. 使っていたアプリパスワードを、Bluesky の **設定 → プライバシーとセキュリティ → アプリパスワード** で削除します

> [!WARNING]
> `%APPDATA%` の `PompanoDeck` フォルダを削除すると、登録したすべてのアカウントの設定と、この PC だけにある書きかけの投稿・返信の下書き・下書きの画像が消え、元に戻せません。Bluesky に保存した投稿や下書きの本文は残ります。

> [!TIP]
> 新しい版に入れ替えるだけなら、`%APPDATA%` の `PompanoDeck` フォルダは消さないでください。設定とログイン状態をそのまま引き継げます。

## ライセンス

Copyright (c) 2026 negi16 ([@negi16.bsky.social](https://bsky.app/profile/negi16.bsky.social))

Pompano Deck は Bluesky の非公式アプリです。

[MIT License](LICENSE) で配布しています。このリポジトリは配布用で、ソースコードは含みません。

同梱している外部のライブラリ・アイコン・絵文字のデータ（hls.js・Mediabunny・Tabler Icons・Emojibase・Unicode CLDR・Twemoji Country Flags）と、exe に組み込んだ部品など（V・Vulpi・Go・Mbed TLS・bdwgc・FFmpeg・MinGW-w64・WebView2）は、それぞれのライセンスに従います。ライセンス文は、配布物の `ui/vendor/` と `licenses/` に入れています。

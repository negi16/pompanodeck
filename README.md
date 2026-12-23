<div align="center">

<img src="images/icon.svg" alt="Pompano Deck" width="120">

# Pompano Deck

**Windows のための、軽くて速い Bluesky マルチカラムクライアントです**

ホーム・通知・検索・リスト・フィードを横に並べて、タイムラインをまとめて追いかけられます。<br>
見た目は、マルチカラムの名作 Tweeten へのリスペクトを込めて、そっくりに作りました。

[![Version](https://img.shields.io/badge/version-0.3.1-1d9bf0?style=flat-square)](https://github.com/negi16/pompanodeck/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078d4?style=flat-square)](#動作環境)
[![Built with V](https://img.shields.io/badge/built%20with-V-5d87bf?style=flat-square&logo=v&logoColor=white)](https://vlang.io/)
[![WebView2](https://img.shields.io/badge/UI-WebView2-0f6cbd?style=flat-square)](https://developer.microsoft.com/microsoft-edge/webview2/)
[![Bluesky](https://img.shields.io/badge/Bluesky-AT%20Protocol-0085ff?style=flat-square&logo=bluesky&logoColor=white)](https://bsky.app/)
[![Languages](https://img.shields.io/badge/UI-14%20languages-555?style=flat-square)](#機能)
[![License](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](LICENSE)

**[ダウンロード](https://github.com/negi16/pompanodeck/releases/latest)** ・ [特長](#特長) ・ [Tweeten へのリスペクト](#tweeten-へのリスペクト) ・ [機能](#機能) ・ [使い方](#使い方) ・ [ライセンス](#ライセンス)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/screenshot-dark.png">
  <img src="images/screenshot-light.png" alt="Pompano Deck のスクリーンショット（ホーム・通知・検索のカラム）" width="900">
</picture>

<sub>画面は、架空のアカウントと投稿で作った見本です。GitHub をダークモードで見ると、ダークの画面に切り替わります。</sub>

</div>

---

## 特長

<table>
<tr>
<td width="50%" valign="top">

🗂️ **マルチカラム**<br>
ホーム・通知・検索・リスト・フィード・ユーザー・メディア・いいね・ブックマーク・リアルタイム・チャットを、好きな順に並べられます。幅はドラッグで変えられ、ワークスペースで並びを切り替えられます。

</td>
<td width="50%" valign="top">

⚡ **軽くて速い**<br>
通信やデータの変換は V で書いたネイティブのコードが受け持つので、画面が固まりません。Electron は使わず、Windows に入っている WebView2 で描いています。

</td>
</tr>
<tr>
<td width="50%" valign="top">

✍️ **書きやすい投稿欄**<br>
スレッド（連続投稿）、画像 10 枚、動画（大きい動画は送る前に縮めます）、説明文、切り取り、並べ替え、絵文字、引用に対応しています。下書きは公式アプリと共有します。

</td>
<td width="50%" valign="top">

⌨️ **キーボードで操作**<br>
TweetDeck に近いショートカットで、カラムの移動から返信・いいね・リポストまで、キーだけで操作できます。一覧はアプリの中で <kbd>?</kbd> を押すと出ます。

</td>
</tr>
<tr>
<td width="50%" valign="top">

👥 **複数アカウント**<br>
アカウントごとにカラムと設定を分けて保存し、起動し直さずに切り替えられます。

</td>
<td width="50%" valign="top">

🛡️ **モデレーション**<br>
ラベラーの登録、ミュートするワード、ミュートとブロックのリスト、通報に対応しています。設定は公式アプリと共有します。

</td>
</tr>
<tr>
<td width="50%" valign="top">

🌐 **14 の言語**<br>
表示言語は、日本語・英語・韓国語・中国語・スペイン語・フランス語など 14 言語から選べます。読む言語と投稿の言語は、表示言語とは別に選べます。

</td>
<td width="50%" valign="top">

🔒 **安全に**<br>
ログインはアプリパスワードだけを受け付けます。セッションは Windows の DPAPI で暗号化して保存し、画面がアプリのページの外へ移ることもありません。

</td>
</tr>
</table>

## Tweeten へのリスペクト

Pompano Deck の見た目は、X（旧 Twitter）向けのマルチカラムデスクトップアプリ **[Tweeten](https://tweetenapp.com/)** へのリスペクトを込めて、そっくりに作りました。たくさんのタイムラインを一度に追いかけられる、あの密度と使い心地を、Bluesky でも味わえるようにするのが目標です。

- 左端の、アイコンだけの細いサイドバー（投稿・カラムの追加・検索・各カラムへのジャンプ・アカウント・設定）
- 種類のアイコン・名前・@アカウントを並べたカラムの見出しと、右端の「…」にまとめたカラムの操作
- 余白を抑えて情報量を多くした投稿と、種類ごとに色の付いたアイコンで並ぶ通知
- カラムの幅、文字の大きさ、アバターの形（丸・四角）、標準とコンパクトのレイアウト

> [!NOTE]
> Pompano Deck は Tweeten とは関係のない、独立したアプリです。Tweeten のコードは使っていません。

## 機能

<details open>
<summary><b>カラムとタイムライン</b></summary>

- カラムは 11 種類です: ホーム・通知・検索・リスト・ユーザー・メディア・フィード・いいね・ブックマーク・リアルタイム・チャット
- 通知カラムは、種類（いいね・リポスト・フォロー・メンション・返信・引用）の組み合わせごとに複数置けます
- リアルタイムのカラムは Jetstream につなぎ、フォロー中の人の投稿を、更新を待たずに流します
- カラムの並べ替え（ドラッグ）、幅の変更、自動更新の間隔、リポストや返信を隠す絞り込みができます
- ワークスペースで、カラムの並びを最大 10 個まで作って切り替えられます
- 画像（10 枚まで）・動画（その場で再生）・リンクカード・引用・埋め込まれたフィードやリストを表示します。長い本文は省略し、「続きを見る」で広げられます
- スレッド・プロフィール・人の一覧・引用の一覧は、カラムを離れずに小窓で開きます
- 配信中の人の「LIVE」、認証済みの印、編集済みの印、自分の投稿の閲覧数を表示します

</details>

<details>
<summary><b>投稿</b></summary>

- 300 文字（書記素で数えます）までの投稿、返信、引用、スレッド（連続投稿）
- 画像 10 枚まで（ドラッグや <kbd>Alt</kbd>+<kbd>←</kbd> / <kbd>→</kbd> での並べ替え、縦横比を選んだ切り取り、説明文）
- 動画 1 本（MP4・MOV・WebM など。25 MB 以上は、公式アプリと同じ設定で送る前に縮めます）
- 絵文字の一覧（表示言語の言葉で探せます）、言語の選択、書いている言語と選んだ言語が違うときの案内
- 返信と引用の制限、ラベル（成人向けなど）
- 下書き（公式アプリと共有）と、返信の下書き（この PC だけに保存）
- 書きかけの控え: 異常終了や停電のあとでも、次の起動で続きから書けます
- Bluesky の投稿の URL を貼ると引用に、フィードやリストの URL を貼ると埋め込みになります

</details>

<details>
<summary><b>検索とチャット</b></summary>

- 投稿の検索: 新着・人気の切り替えと、言語・期間・返信・画像付き・動画付き・フォロー中の人での絞り込み、除く投稿者やタグの指定ができます
- 検索語の言語を推定して、「〜語の投稿を探していますか？」と案内します
- ユーザーとフィードの検索、トレンド、人気のフィード
- チャット（DM）: 会話の一覧、リクエスト、リアクション、返信、投稿を添えての送信、新しいチャットのお知らせ

</details>

<details>
<summary><b>モデレーション</b></summary>

- 投稿者とスレッドのミュート、ブロック、ミュートとブロックのリスト
- ミュートするワード（期限・タグだけ・フォロー中の人を除く）
- ラベラーの登録と、ラベルごとの見せ方（表示・警告・隠す）
- 投稿とアカウントの通報、返信を隠す、引用を外す

</details>

<details>
<summary><b>見た目と操作</b></summary>

- カラーモード（システム・ライト・ダーク）、フォントサイズ（3 段階）、レイアウト（標準・コンパクト）、アバターの形
- 表示言語（日本語・英語・韓国語・中国語（簡体字）・中国語（繁体字）・広東語・ポルトガル語（ブラジル）・スペイン語・ドイツ語・フランス語・イタリア語・インドネシア語・ベトナム語・タイ語）。初めての起動では、OS の言語に訳があればその言語、無ければ英語で表示します
- タイトルバーのアプリのメニュー、ウィンドウの位置と大きさの記憶、二重起動の防止

</details>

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

## ライセンス

[MIT License](LICENSE) で配布しています。このリポジトリは配布用で、ソースコードは含みません。

同梱している外部のライブラリ・アイコン・絵文字のデータ（hls.js・Mediabunny・Tabler Icons・Emojibase・Twemoji Country Flags）は、それぞれのライセンスに従います。ライセンス文は、配布物の `ui/vendor/` と `licenses/`（exe に組み込んだ部品と WebView2）に入れています。

---

<div align="center">
<sub>Pompano Deck は Bluesky の公式アプリではありません。Tweeten・TweetDeck とも関係ありません。</sub>
</div>

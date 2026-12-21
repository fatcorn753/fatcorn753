# fatcorn753

ブラウザで動く学習サイト、AI コーディングの道具、Chrome / VS Code 拡張、macOS / Android アプリ、Discord Bot を作っています。

## 公開中

| 名前 | 内容 | 公開先 |
|---|---|---|
| [Bilingual Caption Overlay for YouTube](https://github.com/fatcorn753/youtube-bilingual-caption-overlay) | YouTube の字幕を最前面の小窓に 1 行 1 文で表示し、端末内で日本語訳を付ける Chrome 拡張 | [Chrome ウェブストア](https://chromewebstore.google.com/detail/bilingual-caption-overlay/fbkiogggnhmaadaphohfnafjncbainfc)<br>![Chrome Web Store version](https://img.shields.io/chrome-web-store/v/fbkiogggnhmaadaphohfnafjncbainfc?label=version&style=flat-square) |
| [Image List View](https://github.com/fatcorn753/image-list-view) | 選んだ画像を 1 つのタブに並べて見比べる VS Code 拡張 | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=fatcorn753.image-list-view)<br>![VS Code Marketplace version](https://vsmarketplacebadges.dev/version-short/fatcorn753.image-list-view.svg) |
| [C のみち](https://github.com/fatcorn753/c-michi) | 1 行ずつ実行してメモリの中を図で見ながら学ぶ C 言語の練習サイト(自作インタプリタ) | [使う](https://fatcorn753.github.io/c-michi/) |
| [Python のみち](https://github.com/fatcorn753/py-michi) | 名前とオブジェクトの関係を図で見ながら学ぶ Python の練習サイト(Pyodide) | [使う](https://fatcorn753.github.io/py-michi/) |
| [シェルのみち](https://github.com/fatcorn753/sh-michi) | ファイルの木を見ながら Linux コマンドを学ぶ練習サイト(ブラウザ内の自作シェル) | [使う](https://fatcorn753.github.io/sh-michi/) |
| [地図のみち](https://github.com/fatcorn753/map-michi) | ヒントから場所や国を当てて地図を覚える練習サイト | [使う](https://fatcorn753.github.io/map-michi/) |
| [はなせる](https://github.com/fatcorn753/hanaseru) | 会話への怖さを小さな行動実験でほどいていく練習アプリ(PWA・端末内保存) | [使う](https://fatcorn753.github.io/hanaseru/) |
| [残像ランナー](https://github.com/fatcorn753/zanzo-runner) | ブラウザで遊べる 2D アクションゲーム | [遊ぶ](https://fatcorn753.github.io/zanzo-runner/) |
| [波紋プレーヤー](https://github.com/fatcorn753/ripple-player) | ローカルの音楽に合わせて、中央の CD から波紋が広がる水面の音楽プレーヤー(WebGL2) | [使う](https://fatcorn753.github.io/ripple-player/) |
| [ミームずかん](https://github.com/fatcorn753/meme-news) | 日本のネットミームを毎日自動でまとめるサイト | [見る](https://fatcorn753.github.io/meme-news/) |

## 作ったもの

**AI コーディングの道具**

- [tokenguard](https://github.com/fatcorn753/tokenguard) — Claude Code のトークン消費を自分の会話ログで測り、文脈の上限・引き継ぎ・画像の縮小などで抑える道具一式
- [delegate](https://github.com/fatcorn753/delegate) — 作業の一部を agy / GitHub Copilot CLI へ委任するラッパー。秘匿ファイルを委任先ごとに隠し、費用を記録する
- [fatcorn753-design](https://github.com/fatcorn753/fatcorn753-design) — Claude Code が画面を作るときに読み込む個人用デザインシステム(Agent Skill)。姉妹版に [popcorn](https://github.com/fatcorn753/fatcorn753-design-popcorn)
- [independent-review](https://github.com/fatcorn753/independent-review) — レポートとコードを独立したエージェントに採点させる Claude Code プラグイン
- [claude-room](https://github.com/fatcorn753/claude-room) — Claude Code の複数セッション・サブエージェントの状況を、部屋の中の Claude くんで見るローカル画面
- [sakana-code-nav](https://github.com/fatcorn753/sakana-code-nav) / [sakana-dedup-read](https://github.com/fatcorn753/sakana-dedup-read) / [sakana-smart-trim](https://github.com/fatcorn753/sakana-smart-trim) — Sakana Code 向けのトークン節約 WASM プラグイン・ミドルウェア群(Rust)
- [sakana-dev-gate](https://github.com/fatcorn753/sakana-dev-gate) / [sakana-loop-guard](https://github.com/fatcorn753/sakana-loop-guard) / [sakana-batch-hint](https://github.com/fatcorn753/sakana-batch-hint) — 検証漏れ防止・連続失敗検知・呼び出し集約の Sakana Code 用ミドルウェア群(失敗の実験記録: [sakana-ctx-diet](https://github.com/fatcorn753/sakana-ctx-diet), [sakana-result-cap](https://github.com/fatcorn753/sakana-result-cap))

**macOS(Swift)**

- [GIFStash](https://github.com/fatcorn753/GIFStash) — メニューバー常駐の GIF・画像・動画・テキスト保管アプリ。クリックでコピー、ドラッグで Discord などへ貼り付け
- [ScreenWeather](https://github.com/fatcorn753/ScreenWeather) — 画面全体に雨や雪を降らせるオーバーレイアプリ。マウスの傘やウィンドウとの干渉、小さな街もある

**ブラウザ・エディタ拡張**

- [pii-guard](https://github.com/fatcorn753/pii-guard) — AI チャットへ貼り付ける前に、個人情報・秘密情報をローカルで検知して伏せ字にする Chrome 拡張
- [gif-stash-chrome](https://github.com/fatcorn753/gif-stash-chrome) — GIF・画像・動画・テキストを右クリックでためて、サイドパネルからコピー・ドラッグ貼り付けできる Chrome 拡張([GIFStash](https://github.com/fatcorn753/GIFStash) のブラウザ版)
- [tex-sync-view](https://github.com/fatcorn753/tex-sync-view) — TeX と PDF のスクロールを双方向に連動させる VS Code 拡張
- [text-swap](https://github.com/fatcorn753/text-swap) — Cmd+ドラッグで、入力欄の 2 つの範囲を入れ替える Chrome 拡張
- [random-youtube](https://github.com/fatcorn753/random-youtube) — 人気動画をランダムに流し続け、YouTube をテレビのように見る Chrome 拡張
- [dot_cursor](https://github.com/fatcorn753/dot_cursor) — カーソルをドットにし、追いかけるドットも付けられる Chrome 拡張

**Discord Bot(Python)**

- [discord-casino-bot](https://github.com/fatcorn753/discord-casino-bot) — 仮想通貨「ペリカ」で遊ぶ友達向けのカジノ Bot。自宅サーバーで常駐運用中
- [discord-management-bot](https://github.com/fatcorn753/discord-management-bot) — 日本語のサーバー管理 Bot(処罰・認証・チケット・予約投稿・バックアップ)
- [discord-fileshare-bot](https://github.com/fatcorn753/discord-fileshare-bot) — 仲間内で使うファイル共有 Bot。Tailscale Funnel で自宅サーバーから公開
- [mesugaki-bot](https://github.com/fatcorn753/mesugaki-bot) — 指定したチャンネルでの発言に、ときどきメンションしてからかってくる Bot

**Android(Kotlin)**

- [tabiato](https://github.com/fatcorn753/tabiato) — 歩いた場所を地図のマス目として塗りつぶしていく足跡記録アプリ
- [detox-app](https://github.com/fatcorn753/detox-app) — 許可したアプリだけを、決まった時間だけ使える状態にするアプリ
- [workout-app](https://github.com/fatcorn753/workout-app) — カメラで腕立て伏せの回数を自動で数える記録アプリ
- [screenon](https://github.com/fatcorn753/screenon) — 指定した時間だけ画面を消灯させない、シンプルなユーティリティ
- [topicmemo](https://github.com/fatcorn753/topicmemo) — ウィジェットとして置ける、シンプルなメモアプリ
- [goodsleep](https://github.com/fatcorn753/goodsleep) — 睡眠の記録・アラーム・振り返りをまとめたアプリ
- [anata-to-shuukai](https://github.com/fatcorn753/anata-to-shuukai) — ウェーブを進めて敵を倒し、周回して強くなっていく放置系バトルゲーム
- [AppReinstaller](https://github.com/fatcorn753/AppReinstaller) — 指定したアプリのアンインストール→インストールを自動で連鎖実行するアプリ
- [soarly](https://github.com/fatcorn753/soarly) — グライダーで空を飛ぶゲーム

**その他**

- [easyscrape](https://github.com/fatcorn753/easyscrape) — ページ上で要素を選ぶだけで、CSV / JSON に取り出せるスクレイピングツール
- [tsugakuro-risk-score](https://github.com/fatcorn753/tsugakuro-risk-score) — 市川市の通学路の危険区間をスコア化(CODIHA 2026 参加作品)
- [github-profile-badge](https://github.com/fatcorn753/github-profile-badge) — 依存なしで動く、プロフィール用の SVG バッジ集(下のバッジもこれ)

## 使っている技術

- 言語: JavaScript / TypeScript, Python, Kotlin, Swift, Rust, HTML/CSS, Shell
- 開発: Chrome Extension (Manifest V3), VS Code Extension API, SwiftUI (macOS), Android, WebAssembly (WASM), discord.py
- AI: Claude Code と Gemini を開発の相棒として使っています。設計の判断と動作確認は自分で行っています

## ご連絡

[このリポジトリの Issue](https://github.com/fatcorn753/fatcorn753/issues/new) からどうぞ(公開の場なので、個人情報や機密は書かないでください)。

<div align="center">
  <a href="https://github.com/fatcorn753/github-profile-badge">
    <img src="./neon.svg?v=1" width="100%" alt="fatcorn753" />
  </a>
</div>

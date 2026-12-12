# 夜語り (Yogatari)

日本語Web小説を読み上げるPWA（Progressive Web App）。
小説サイトのURLを貼るだけで本文を取得し、端末内蔵の音声、Google Cloud Text-to-Speech、または自宅のMacで動かす Irodori-TTS で読み上げる。話の終わりには次の話へ自動で進む。

- 公開URL: https://burneycherry.github.io/yogatari/
- 対象環境: iOS / Android の Safari・Chrome（ホーム画面に追加してのアプリ利用を推奨）

## 対応サイト

| サイト | 備考 |
|------|------|
| 小説家になろう（ncode.syosetu.com） | 目次URLから話を選べる |
| カクヨム（kakuyomu.jp） | 目次URLから話を選べる |
| エブリスタ（estar.jp） | 話のURLを貼って読み込む。目次からの話選択には非対応 |
| 青空文庫（www.aozora.gr.jp） | 本文ファイル（`/files/〜.html`）のURLを貼る。図書カードのページには本文が無い |

**非対応:** アルファポリス（本文がJavaScriptで後から読み込まれ、コピー防止機能もあるため）、ハーメルン（Cloudflare保護により本文を取得できないため）

## 使い方

1. 小説の目次URLをコピーし、「読む」タブに貼り付ける（例: `https://ncode.syosetu.com/n1234ab/`）
2. 「読込」を押し、表示された話一覧から読みたい話をタップする
3. ▶ で読み上げを開始する。話の終わりに3秒のカウント後、次の話へ自動で進む

アプリ内の「使い方」にも同じ説明がある。

## 主な機能

- **3つの読み上げエンジン** — 端末内蔵音声（APIキー不要）、Google Cloud TTS（高品質・APIキー必須）、Mac の Irodori-TTS（自宅サーバー・無料）を設定タブで切り替える
- **再生コントロール** — 段落単位の前後移動、話をまたぐ移動、速度・ピッチ調整（エンジンごとに記憶）、画面の左右タップで5秒戻る／進む（Google音声・Mac音声時）
- **睡眠タイマー** — 15 / 30 / 60分で自動停止し、画面を暗転する
- **しおり・履歴** — 5段落ごとに自動保存し、履歴タブから再開できる
- **新着話の自動検出** — 起動時に履歴の作品を順にチェックし、未読の話数を表示する
- **省略単語・読み間違い辞書** — 特定の単語を含む段落のスキップや、読み上げ前のテキスト置換
- **読書統計・背景エフェクト** — 読書日数・作品数・話数・読み上げ時間の記録、天候が変わる夜空アニメーション

## Google TTS の設定（任意）

1. [Google Cloud Console](https://console.cloud.google.com) でプロジェクトを作成する
2. 「APIとサービス → ライブラリ」から Text-to-Speech API を有効化する
3. 請求先を設定する（無料枠あり）
4. 「認証情報」でAPIキーを発行し、設定タブに貼り付けて保存する

APIキーはこの端末のlocalStorageにのみ保存され、Google以外の外部サーバーには送信されない。

## Mac の Irodori-TTS の設定（任意）

自宅のMacで Irodori-TTS（日本語音声合成モデル）のサーバーを動かし、iPhone・Androidから [Tailscale](https://tailscale.com) 経由で接続する。料金はかからない。サーバーは次の2つに対応する（アプリが自動で判別する）。

- **[speech.cpp](https://github.com/nyosegawa/speech.cpp)（おすすめ）** — Apple Silicon（Metal）向けのビルド済み実行ファイルで、Python不要。Irodori-TTS v5-Small-MF（4ステップ蒸留版）が速い
- **[Irodori-TTS-Server](https://github.com/Aratako/Irodori-TTS-Server)** — Python製のOpenAI互換サーバー

### speech.cpp の場合

1. インストールする
   ```sh
   curl -fsSL https://raw.githubusercontent.com/nyosegawa/speech.cpp/main/install.sh | sh
   ```
2. 起動する（初回はモデル約1.65GBを自動でダウンロードする）
   ```sh
   speech serve irodori-tts-v5-mf --cors-origin https://burneycherry.github.io
   ```
   - 既定のアドレスは `http://127.0.0.1:8080`
   - **声は登録して使うのがおすすめ。** 「サーバー既定の声」は段落ごとに声（男性・女性など）が変わり、ゆっくり話す声に当たると段落の末尾が欠けることがある
   - 参照音声（WAV、120秒まで）を `--add-voice 名前=ファイル.wav` で登録すると、アプリの「再生音声を選ぶ」の「Mac（Irodori-TTS）」に並び、Googleの声と同じように選べる。`--add-voice` は複数指定できる
   - 参照音声はモデル自身に作らせることもできる。`voice` を `none`、`seed` を1〜5などに変えて何人か生成し、気に入った声のWAVを登録する
   - speech.cpp には認証機能が無い。Tailscale の外へは公開しないこと
3. 下の「Tailscale で接続する」へ進む（ポートは `8080`）

### Irodori-TTS-Server の場合

1. `brew install uv` で uv を入れる
2. 取得して起動する。Mac向けの導入手順は公式READMEに無いため、`uv sync` で入らない場合は公式の案内を確認する
   ```sh
   git clone https://github.com/Aratako/Irodori-TTS-Server.git
   cd Irodori-TTS-Server
   uv sync
   IRODORI_MODEL_DEVICE=mps IRODORI_CODEC_DEVICE=mps IRODORI_PRELOAD=true \
   IRODORI_CORS_ORIGINS='["https://burneycherry.github.io"]' \
   uv run --no-sync python -m irodori_openai_tts --host 127.0.0.1 --port 8088
   ```
   - 参照音声をサーバーの `voices/` に置くと、ファイル名が声の名前になり、アプリの声一覧に出る
   - `IRODORI_API_KEY` を設定した場合は、アプリの「APIキー」欄にも同じ値を入れる
3. 下の「Tailscale で接続する」へ進む（ポートは `8088`）

### Tailscale で接続する

1. Mac と iPhone の両方に Tailscale を入れ、同じアカウントでログインする
2. Tailscale の管理画面（DNS）で MagicDNS と HTTPS Certificates を有効にする
3. Mac で `tailscale serve --bg 8080`（Irodori-TTS-Server なら `8088`）を実行し、表示された `https://（Mac名）.（tailnet名）.ts.net` を控える
4. アプリの設定タブ「Mac の Irodori-TTS」にそのURLを保存する。「✓ 接続できました」と出れば成功
5. 「再生音声を選ぶ」で「Mac（Irodori-TTS）」の声を選ぶ
6. （任意）「話し方」欄に「落ち着いた声で淡々と朗読する」のように書くと、作品全体をその話し方で読む（Irodori-TTS v5 の Style caption。どの声とも組み合わせられる）。変更後は「保存して使う」を押す

- iPhoneからはTailscaleのVPNを接続した状態で使う。外出先のモバイル回線からも使える
- アプリはHTTPSで配信されているため、`http://192.168.…` のようなURLは使えない（ブラウザが遮断する）
- 音声はWAVで受け取るため、1段落あたりの通信量はGoogle音声より大きい
- 音声の生成速度はMacの性能に依存する。1段落の生成が読み上げより遅いと段落の間に待ちが入る

## バックグラウンド再生について

- **画面を消したまま聴けるのはGoogle音声・Mac音声を選んでいるときのみ。** 端末内蔵音声は、iPhone・Androidとも端末側の仕様により画面を消すと停止する
- 電話や他アプリの音声で中断されると、バックグラウンド再生が止まることがある。画面上部に「⚠ 中断 ▶で再開」と表示されたら ▶ をタップする
- ホーム画面に追加（共有 → ホーム画面に追加）すると動作が安定する
- Google音声の再生中に「Load failed」と表示されて読み上げが途切れる場合は、Wi-Fiとモバイル通信の自動切り替えで通信が切れている可能性がある。iPhoneでは 設定 → モバイル通信 → 「Wi-Fiアシスト」をオフにすると改善することがある

## 開発

ビルド・依存パッケージは無い。アプリ全体が `index.html` 1ファイルで完結している。

```sh
python3 -m http.server
# http://localhost:8000/ を開く
```

小説の取得は自前のCORSプロキシを経由する。プロキシは許可したオリジン（公開URLとlocalhost）からのリクエストのみ受け付けるため、`file://` で直接開くと取得できない。

### ファイル構成

| パス | 内容 |
|------|------|
| `index.html` | アプリ本体（HTML・CSS・JavaScript） |
| `manifest.json` / `icon-*.png` | PWAマニフェストとアイコン |
| `CLAUDE.md` | Claude Code向けの作業指針（開発ルール・バージョン管理プロトコル） |
| `docs/guide/` | 仕様・実測事項の詳細資料（音声・サイト・プロキシ・ストレージ） |
| `docs/versions/` | バージョンごとの構造記録と変更履歴 |

開発ルールは `CLAUDE.md`、各機能の詳細は `docs/guide/`、変更履歴は `docs/versions/` の最新版を参照。

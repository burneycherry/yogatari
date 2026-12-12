# v181 リリースノート

## 変更点

### Mac（Irodori-TTS）を3つ目の読み上げエンジンとして追加した

- 自宅Macで動かすOpenAI互換サーバー（`POST /v1/audio/speech`、`response_format: 'wav'`）で読み上げる。speech.cpp（`speech serve`）と Irodori-TTS-Server の2系統に対応し、`probeLocalServer()` が判別する
- 取得した音声はdata URIとして `_prefetchCache` / `gAudioEl` の経路で再生するため、Google TTSと同じく画面を消しても再生できる。使用量カウントの対象外
- 再生経路の判定を `useAudioTts()`（`useGoogleTts() || useLocalTts()`）へ置換した。`yogatari_engine` に `'local'` を追加
- 設定タブに「Mac の Irodori-TTS（自宅サーバー）」セクション（URL・話し方・APIキー）を追加した。声は「再生音声を選ぶ」の「Mac（Irodori-TTS）」から選ぶ。登録した声はサーバーの一覧（speech.cpp は `/v1/models` の `speech.voices`、Irodori-TTS-Server は `/v1/audio/voices`）から並ぶ
- 長い段落は200文字で文単位に分けて送り、返ったWAVを `parseWav()` / `joinWavs()` で結合する。speech.cpp では `duration_scale` 1.2 を送り、文末の欠けを防ぐ
- 話し方（Irodori-TTS v5 の Style caption）を指定できる。speech.cpp は `instructions`（`speech.options` に載っている場合のみ）、Irodori-TTS-Server は `irodori.style_caption` で送る
- Macではピッチを送らないため、ピッチのステッパーを無効にする
- 400/404/422（未登録の声・違うモデル・拒否された項目）は再試行しても直らないため、再生を止める
- 見張りタイマーは、再生位置が進んでいて末尾に達していなければ残り時間で掛け直す（ゆっくり話すMacの声で段落の読み直しが起きていたため）
- 声・エンジン・話し方を変えたときは、次の話の先読み音声（`_nextAudioCache`）も破棄する
- 新規localStorageキー：`yogatari_local_url` / `yogatari_local_key` / `yogatari_local_voice` / `yogatari_local_style`。`yogatari_local_key` はバックアップの対象外

### 速度・ピッチをエンジンごとに記憶する

- `yogatari_rate_by_engine` に端末内蔵音声・Google・Macごとの値を保存し、エンジン切替時に読み込む

### 後書きの省略を強化した

- フィルター `afterword`（既定ON）：ページ後半に `AFTERWORD_RE` に一致する行があれば、その行以降をまとめて省略する。台詞は除いて判定する
- 登録した省略単語がページ末尾3割に出た場合も、その行以降を省略する。照合はNFKC正規化・小文字化して行う
- 小説家になろうは後書き欄（`.p-novel__text--afterword`）をDOMごと除去する

### 「！？」などの記号が「感嘆符」と読み上げられる問題を修正した

- `normalizeSpeechMarks()` が `！` `？` の連続を1文字にまとめる。端末音声では、文字を含まない `！？` だけの行を `。` にする

### プロキシ

- Cloudflare Workersプロキシのサブドメインを `yogatari-proxy.workersfree.workers.dev` に変更した

### ドキュメント

- `docs/guide/roadmap.md` を追加した（Deno Deployプロキシの移行、Mac miniでのローカル音声合成）
- `docs/guide/proxy.md` にDeno Deployのサービス終了予定（2027年4月頃）を追記した
- `README.md` に Mac の Irodori-TTS の設定手順を追記した

## 決定事項

- Macの声は設定タブの手入力ではなく「再生音声を選ぶ」でのみ選ぶ（サーバーから一覧を取れるため）
- 声の説明（Voice caption）は採用しない。高速版 `irodori-tts-v5-mf` が受け付けず、通常版は速度が約3分の1になるため
- 話し方を指定するとノイズが混ざることがある（再現性は低い）。高速版では効き具合を調整できないため、アプリ側では対策しない
- Kokoro-82Mのブラウザ内読み上げは試験ページで検証した後、削除した

## 未実装

- Macの声の説明（Voice caption）
- 記号だけの段落をMacに送ったときの扱いは未確認（サーバーが400を返すと再生が止まる）
- Mac側でモデルを入れ替えた場合、設定タブで保存し直すまで古いモデル情報で送る
- Deno Deployプロキシの移行先は未決定（`docs/guide/roadmap.md`）
- SSMLポーズ最適化、会話文ピッチ・速度変更（SSML）、オフライン動作（v180から変更なし）

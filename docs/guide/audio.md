# 音声パイプライン（詳細）

> `CLAUDE.md` から参照される詳細資料。音声制御（`gAudioEl` / `silentLoopEl` / Web Speech / Media Session / デバッグモード）を変更する前に読むこと。
> 実機ログ・実HTMLで確認した事実を記録する。推測で書き換えないこと。

## 音声パイプライン

3つのTTSモード：
1. **Web Speech API** (`speechSynthesis`): デフォルト。APIキー不要。`speakIdx()` で段落単位に再生する。
2. **Google Cloud TTS**: 高品質。APIキー必須。`fetchGoogleAudio()` で取得し `_prefetchCache` にキャッシュ、`<audio id="gAudioEl">` で再生。
3. **Mac（Irodori-TTS）**: 自宅Macで動かすOpenAI互換サーバー（`POST /v1/audio/speech`、`response_format: 'wav'`）。speech.cpp（`speech serve`）と Irodori-TTS-Server の2系統に対応する。`fetchLocalAudio()` で取得し、Google TTSと同じくdata URIで返して `_prefetchCache` / `gAudioEl` の経路をそのまま使う。使用量カウント（`addUsage()` / `isOverLimit()`）の対象外

`probeLocalServer()` がサーバーの種類を判別し、結果を設定の保存・クリアまでキャッシュする（失敗時は次回やり直す）。
- `model` は `GET /v1/models` の先頭のIDを使う（speech.cpp は `Irodori-TTS-v5-Small-MF` など、Irodori-TTS-Server は `irodori-tts`）。どちらも不一致の `model` を拒否する
- speech.cpp には声一覧のAPIが無いが、`/v1/models` の `speech.voices`（と `voice` オプションの `choices`）に `--add-voice` で登録した声と `none` が載る。`none` 以外を声の選択欄に出す
- `GET /v1/audio/voices` が使えるのは Irodori-TTS-Server のみ。使える場合は声一覧を選択欄に出し、声未指定なら `voice` を省略して `irodori.seed` を送る。使えない場合（speech.cpp）は `voice` が必須のため、未指定なら `'none'` とトップレベルの `seed` を送る。参照音声なしでは要求ごとに話者が変わりうるため、固定シード（`LOCAL_SEED`）で揃える
- **話し方（Irodori-TTS v5 の Style caption）**: 設定の「話し方」欄（`yogatari_local_style`）に入力があるときだけ送る。speech.cpp はトップレベルの `instructions` で、`/v1/models` の `speech.options` に `instructions` があるときのみ送る（受け付けないモデルには400で拒否されるため）。Irodori-TTS-Server は `irodori.style_caption` で送る。Style caption は参照音声（登録した声）とも併用できる。上限は256トークン（超えると切り詰めずエラー）のため、入力欄は120文字までとした
- 話し方を指定すると読み方が変わることを実機で確認した。ただし音声にノイズが混ざることがある。戻って同じ段落を作り直すと直ることがあり、再現性は低い（原因は未特定）。Irodoriの資料には、本文の内容と合わない話し方を指定すると音声が荒れやすいとある。高速版（MF）は話し方の効きの強さ（`cfg_scale_style`）を調整できないため、アプリ側での対策は行っていない
- 声の説明（Voice caption）は未対応。`irodori-tts-v5-mf`（高速版）は受け付けず（speech.cpp は `unsupported` で拒否）、使うには通常版 `irodori-tts-v5`（M5実測で実時間の約2.5倍、高速版は約7.6倍）が必要。参照音声とは併用できない
- speech.cpp は未知のフィールドを400で拒否し、音声形式は `wav` / `pcm` のみ。両方で通る形式として `wav` を使う
- **長い段落は文単位で分割して送る（`localChunks()`、上限は `localChunkChars()` が速度から決める）。** Irodori-TTS は生成前に音声の長さを決めるため、長い段落（速度を上げるほど顕著）では長さが足りず、段落の後半が読まれないまま音声が終わる。アプリからは正常終了に見え、途中で次の段落が始まる（実機で確認。速度1.3で発生）。1文が長すぎる場合は読点でさらに分ける
- **分割後も各まとまりの末尾2〜4文字が欠け、音声が途切れ途切れになる。** speech.cpp は生成前に長さを見積もり、無音になった所で打ち切る方式で、見積もりが短いと文を詰め込んで崩れる。実機（速度1.3）で `keep_tail: true` は効果なし、`duration_scale: 1.15` で解消した。80文字の段落を分割せず1回で送っても最後まで自然に読めたが、末尾付近がわずかに詰まって聞こえたため、`LOCAL_DURATION_SCALE` は1.2とした。`/v1/models` の `speech.options` に `duration_scale` があるときのみ送る（speech.cpp は未知のフィールドを拒否するため一覧で確認する）。Irodori-TTS-Server には送らない
- speech.cpp の `/v1/models` が返すモデルIDは `Irodori-TTS-v5-Small-MF`（コマンドで指定した `irodori-tts-v5-mf` ではない）。違うIDを `model` に入れると404になる
- まとまりの上限は `100 ÷ 速度` 文字（60〜200文字の範囲、`LOCAL_CHUNK_BASE_CHARS` / `LOCAL_CHUNK_MIN_CHARS` / `LOCAL_CHUNK_MAX_CHARS`）。速度1.3で約77文字、1.4で約71文字、1.0以下で100文字以上になる
  - 必要以上に短く分けない理由：一律60文字で分割すると、まとまりのつなぎ目で抑揚が切れ、参照音声なしでは段落の途中で声も変わった。`duration_scale` を送る場合は1回で送る方が自然に読める
  - 上限を速度で割る理由：見積もり不足は速度に比例して大きくなる。上限を200文字に固定すると、速度1.4で109文字の段落の最後の1文（約14文字）が読まれず、途中にノイズも乗った（実機で確認）
- `duration_scale` はまとまりごとに決める（`localDurationScale()`）。末尾を除く区切り記号1か所につき4文字分（`LOCAL_PAUSE_CHARS`）の余裕を足し、`1.2 ×（1 + 4 × 区切り数 ÷ 文字数）` とする。文字数は30未満なら30として計算し（短いセリフが読点1つで大きくならないように）、上限は1.6（`LOCAL_DURATION_SCALE_MAX`）
  - 区切り記号の分を足す理由：見積もりは文字数だけを数え、読点・句点の間（ま）の分を含まないとみられる。一律1.2では、速度1.4で56文字のまとまり（読点1・句点1を含む）の末尾「は実現していた。」が読まれなかった（実機で確認）。この例では1.37になる
- 分割した各WAVは `parseWav()` でPCMを取り出し、`joinWavs()` で0.25秒の無音を挟んで1つのWAVに結合する。1段落＝1音声として扱えるため、キャッシュ・再生・バックグラウンド処理はGoogle TTSと共通のものを使う。要求はサーバー側が1件ずつ処理するため順番に送る
- 正規表現の後読み（`(?<=…)`）はiOS 16.4未満のSafariで構文エラーになりスクリプト全体が動かなくなるため使わない

経路の判定は `useAudioTts()`（`useGoogleTts() || useLocalTts()`）で行う。`gAudioEl` を使う経路（バックグラウンド再生、`checkAudioProgress()`、▶押下時の `rebuildAudioElements()`、先読み）はGoogleとMacで共通であり、以下の「Google TTSモード」の記述はMacにも当てはまる。`useGoogleTts()` はGoogle固有の処理（使用量・Chirp3の速度無効）にのみ使う。音声の取得は `fetchTtsAudio()` がエンジンに応じて振り分ける。

- Macへの接続はHTTPSが必須（HTTPSのページから `http://` へは混在コンテンツとして遮断される）。Tailscale Serveで発行したURLを想定する
- サーバー側でアプリの配信元を許可する必要がある（speech.cpp は `--cors-origin`、Irodori-TTS-Server は `IRODORI_CORS_ORIGINS`）。APIキーが保存されていれば `Authorization: Bearer` で送る（Irodori-TTS-Server の `IRODORI_API_KEY`。speech.cpp には認証機能が無い）
- `fetchLocalAudio()` のエラーメッセージは `HTTP <status>` で始める。`speakIdx()` が401/403（Macでは400/404/422も）を文字列照合して再生を止めるため。未登録の声や違うモデルは再試行しても直らず、止めないと2秒ごとにエラーを出し続ける
- Macではピッチを送らないため、Mac選択時はピッチの調整ボタンのみ無効にする（`updStepperState()`、`#pitchRow`）。速度は送る
- 見張りタイマー（`startWatchdog()`）は約4文字/秒×速度で読み終わりを見積もるが、ゆっくり話すMacの声はこれを超えうる。発火時に `gAudioEl` の再生位置が設定時より進んでいて末尾に達していなければ、残り時間＋余裕で掛け直し、段落の読み直しをしない。再生位置が止まっている場合（iOSのセッション喪失など）は段落を読み直す

サイレント音声ループ（`<audio id="silentLoopEl">`）はセグメント間の無音区間を埋めるために使われる。Androidではこれに加えて、ページがオーディオフォーカスを保持し続けるための役割を持つ（下記「Androidバックグラウンド再生の実測挙動」参照）。

### iOSバックグラウンド再生の実測挙動

実機ログで確認済みの事実。推測で書き換えないこと。

- iOSはバックグラウンド移行時に `silentLoopEl` を**必ず一時停止する**。これは正常動作であり、中断の兆候ではない
- バックグラウンド再生のオーディオセッションを保持しているのは `gAudioEl` 単独である。無音ループはアンカーではない
- バックグラウンドでの `src` 差し替えと `play()` は正常に機能する
- 着信・他アプリの音声などで中断されると、iOSはこのページのバックグラウンド音声を拒否するようになる。**この拒否はJavaScriptから観測できない**
  - `play()` はresolveし、`play` / `playing` イベントも発火する
  - `error` は発生せず、`readyState` は4、`AudioContext` も `running` のまま
  - **`currentTime` だけが進まなくなる。これが唯一の検出手段である**
- 中断時の `AudioContext` の状態は `suspended` であり、`interrupted` ではない

この検出と復旧は `checkAudioProgress()` / `markAudioSessionLost()` / `rebuildAudioElements()` が担う。復旧は音声要素を作り直してセッションを取り直す方式で、▶ 押下時（ユーザー操作の内側）にのみ実行する。

- **拒否状態は再生していない間にも起こり、▶ の時点では検出できない。** 実機ログで確認した症状：アプリを開いたまま放置した後に再生すると、フォアグラウンドでも、画面消灯後の段落送りでも正常に鳴る。しかし章送りで `gAudioEl` が空になり（`src=''` による `G:error code4`）、バックグラウンドで鳴らし直した最初の段落で `currentTime` が `0.00` のまま凍結する。リロード後、または一度中断を検知した後の ▶（作り直し後）では再発しない
- このためGoogle・Macの音声（`useAudioTts()`）では、画面の ▶ で再生を始めるたびに `_audioSessionLost` の有無に関わらず `rebuildAudioElements()` を実行する（`togglePlay()`）。Web Speechモードは `gAudioEl` を使わないため、中断検知後のみ作り直す
- 作り直しはユーザー操作の内側でのみ行う。Media Sessionの再生ハンドラ、キューのチップ（`jumpQ()`、取得の `await` 後に `startPlay()`）、章送りの自動再生は対象外。ユーザー操作の外で作った要素はiOSで `play()` を拒否されるため、ここで作り直すと逆に再生できなくなる
- 作り直した要素では `play()` の連続失敗回数（`_playFailCount`）も0に戻す。前の要素での失敗が残ると、新しい要素の最初の1回の失敗で即座に中断扱いになるため

### Web Speech APIのバックグラウンド挙動（実測）

実機ログで確認済みの事実。推測で書き換えないこと。

**Web Speech API は iOS・Android いずれでもバックグラウンド再生できない。** 中断の有無は無関係で、画面を消した時点で停止する。止まり方はプラットフォームで異なる。

> ※ 読み上げに使われる音声は端末側に依存する。iOSは `Kyoko`、Androidは端末搭載のTTSエンジン（Google音声など）。設定の「再生音声を選ぶ」には、端末が返す音声名をそのまま表示する（`deviceVoiceOptgroupHtml()`）。

| | 挙動 | アプリからの観測 |
|------|------|------|
| iOS | エンジンが無言で凍結。フォアグラウンド復帰時に未読部分を破棄して `end` を発火する | イベントが飛ばないため検出できない |
| Android | バックグラウンド移行の約30ms後に `error: interrupted` で打ち切られる | エラーは飛ぶが `utt.onerror` が `interrupted` を無視するため停止に気付けない |

- `utt.onerror` が `interrupted` / `canceled` を無視するのは、`SS.cancel()` でも同じエラーが出るため二重読み上げを防ぐ意図によるもの。この分岐を変更する場合は二重読み上げの再発に注意すること
- 復帰は `visibilitychange` ハンドラが担い、フォアグラウンドに戻ると `speakIdx()` から再開する
- Google TTSモードと異なり `<audio>` 要素が鳴っていないため、オーディオセッションを保持する主体が存在しない。無音ループを鳴らし直す対策は原理的に効かない
- `checkAudioProgress()` は `gAudioEl` の再生位置のみを見るため、Web Speechモードでは動作しない（誤検知もしない）

### Androidバックグラウンド再生の実測挙動（解決済み）

実機ログとChromiumのソースで確認済みの事実。推測で書き換えないこと。

**原因は「5秒以下の音声は一時音として扱われる」というChromiumの仕様。** `media/base/media_content_type.cc` に規定がある。

```cpp
const int kMinimumContentDurationSecs = 5;
// duration > 5秒 → kPersistent（完全なオーディオフォーカス・バックグラウンド維持）
// duration ≤ 5秒 → kTransient（通知音と同じ一時音扱い・維持しない）
```

- 本アプリは段落ごとに別の音声ファイルを再生するため、**段落ごとに新しいオーディオフォーカス要求が発生する**。段落の多くは5秒以下のため一時音に分類され、バックグラウンド再生権が維持されなかった
- 症状は**画面消灯から15.5〜17.7秒で停止**。停止は必ず**新しい段落の開始時**（フォーカスを要求し直す瞬間）に起きる。段落の途中で止まることはない
- 停止の現れ方はiOSと同じ2種類。`G:playing` 直後に `currentTime` が凍結するか、`pause` イベントが `ended=false` で飛ぶ
- 検出は `checkAudioProgress()` がそのまま機能する。一方 **`rebuildAudioElements()` による▶復旧はAndroidでは効かない**（フォーカスの問題であり要素の問題ではないため）

**対策**: `silentLoopEl` の音源を、MP3のデコードに失敗した環境でのみ**実行時生成の6秒無音WAV**へ切り替える（`silentWavSrc()` / `_silentMode`）。5秒を超えるためChromeが `kPersistent` と判定し、ページが完全なオーディオフォーカスを保持し続ける。

- WAVはPCMのためコーデックを要さず、MP3が再生できない環境でも確実に鳴る
- 判定はUA判定ではなく**デコード失敗の検知**で行う。MP3が再生できるiOSではMP3を使い、WAVには切り替わらない
- しきい値は「5秒**超**」なので、ちょうど5秒では不足する
- 対策後、Androidで停止しなくなり、章をまたぐ自動進行も動作。**Chromeのメディア通知が表示されるようになる**（`kPersistent` として認識された証拠）

### デバッグモード（計測用）

設定タブ最下部のトグルで切り替える。バックグラウンド再生の不具合調査で使った計測機能であり、**既定はOFF**。

- ONのときだけ、音声要素の `play` / `pause` のラッパー、メディアイベントの購読、計測タイマーを生成する。**OFFの間はこれらを一切生成しないため、再生経路に計測処理が入らない**
- ONにすると、トップバーのバージョン表記のタップで計測ログ画面を開閉できる。OFFのときタップしても反応しない
- ログは `currentTime` の進行、アプリ起点の操作（`G.play() APP` 等）とプラットフォーム起点のイベント（`G:pause` 等）の区別、Media Sessionの各ハンドラ呼び出しを記録する
- **この機能を削除・簡略化しないこと。** 画面に出ないため未使用コードに見えるが、iOS・Androidのバックグラウンド再生の問題はいずれもこのログでしか原因を特定できなかった

### その他の実測事項

- Android Chrome では `SILENT_MP3` のデータURIがデコードできない（`MEDIA_ERR_SRC_NOT_SUPPORTED`）。このため `keepAudioSessionAlive()` が段落間を埋めるために `gAudioEl` へ同じ音源を渡す処理は、Android では行わない（`_silentMode !== 'mp3'` で抑止）
- **一時停止時は無音ループも必ず止めること。** 鳴らしたままだとページは音を出し続けている扱いになり、プラットフォームはメディアセッションを再生中のままにする。ロック画面のボタンは見た目が ▶ でも実体は一時停止のままで、押すと `play` ではなく `pause` ハンドラが呼ばれ再生できない
- `stopSilentAudio()` で `src` を空にしてはならない。空srcはページURLの読み込みとして失敗し、そのエラーが `startSilentAudio()` のデコード判定に届いて `_silentMode` を誤って切り替える
- **`volume` はiOSでは読み取り専用で無視されるが、Androidでは有効**。`unlockAudio()` が解除用の無音再生のために `volume=0` にする箇所があり、この復帰処理を成功時のみに書くとAndroidで全編無音になる。`startPlay()` は `unlockAudio()` の直後に `stopGoogleAudioFull()` を呼ぶため、解除用の `play()` は必ず中断され `AbortError` で終わる。iOSでは `volume` が無視されるためこの不具合は表面化しない

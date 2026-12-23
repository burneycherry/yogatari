# ストレージキー一覧（詳細）

> `CLAUDE.md` から参照される詳細資料。新しいキーは必ず `yogatari_` プレフィックスを付け、この一覧に追記すること。

## localStorageキー一覧

| キー | 内容 |
|------|------|
| `yogatari_bk` | しおりJSON（小説 → 章 + セグメントインデックス） |
| `yogatari_skip_filters` | スキップフィルターのON/OFF状態 |
| `yogatari_custom_words` | ユーザー定義スキップワード |
| `yogatari_gkey` | Google TTS APIキー |
| `yogatari_gvoice` | 選択中のGoogle TTS音声名 |
| `yogatari_engine` | 再生エンジンの選択（`'google'` / `'device'` / `'local'`）。未設定時はAPIキーの有無から導出する |
| `yogatari_local_url` | Mac の Irodori-TTS サーバー（speech.cpp / Irodori-TTS-Server）のURL（HTTPS） |
| `yogatari_local_key` | Irodori-TTS-Server のAPIキー（`IRODORI_API_KEY`。未設定なら空）。`yogatari_gkey` と同じくバックアップの対象外 |
| `yogatari_local_voice` | 「再生音声を選ぶ」で選んだMacの声の名前（空ならサーバー既定の声）。旧版の設定タブの手入力欄で入れた値もそのまま使う |
| `yogatari_local_style` | Macの声の話し方（Irodori-TTS v5 の Style caption。空なら送らない） |
| `yogatari_stats` | 読書統計（日数・作品数・話数・秒数） |
| `yogatari_usage_<年>_<月>_<カテゴリ>` | Google TTS月間使用文字数 |
| `yogatari_proxy_hist` | プロキシ選択履歴 |
| `yogatari_rate` / `yogatari_pitch` | 読み上げ速度・ピッチ（最後に使った値。エンジン別の値が無いときの初期値にもなる） |
| `yogatari_rate_by_engine` | エンジン別の速度・ピッチ。`{"device":{"rate":1.1,"pitch":1.0},"google":{…},"local":{…}}`。キーは実際に使われるエンジン（`rateEngine()`）で、エンジン切替時に切替前の値を保存し、切替先の値を読み込む |
| `yogatari_reading_dict` / `yogatari_rdict_on` | 読み間違い辞書とそのON/OFF |
| `yogatari_ssml_dialogue` | **廃止（読み込まない）**。旧・会話文ピッチ（SSML）のON/OFF。機能削除後も既存端末には残り、バックアップにも含まれるが削除はしない |
| `yogatari_bg` | 背景エフェクトのON/OFF |
| `yogatari_debug_mode` | デバッグモードのON/OFF（既定OFF） |
| `yogatari_debug_hud` | 計測ログ画面の開閉状態 |
| `yogatari_debug_log` | 計測ログの本文（最大220行） |
| `yogatari_err_detail` | 取得エラーの詳細表示のON/OFF（`'1'` でON、既定OFF） |

## sessionStorageキー一覧

| キー | 内容 |
|------|------|
| `yogatari_pc_<hash>` | 履歴からの再開（`resumeFrom()`）で保存するページHTMLキャッシュ。キーは `makePageCacheKey()` が生成するURLハッシュ。最大3件・1件600KBまで |

> ※ sessionStorageはタブセッション中のみ有効。ページを閉じると消去される。

# Novel Scripting API

イベントの演出に欠かせない，強力で，なおかつ簡潔に設計されたAPI.

## Novel ビルトインコマンド
Wyte Engine に実装された Novel ランタイムで予め実装されているコマンド．制御構文の実装などを実現する．

### `+goto <#label>`
指定したラベルにジャンプする．

### `+gosub <#label>`
指定したラベルのサブルーチンを呼ぶ．
後述の return コマンドで元に戻る．

### `+return`
サブルーチンの実行を完了し， 呼び出し元まで戻る．

### `+wait <time>`
timeに指定した秒単位の時間だけ，待機する．

### `+end`
スクリプトの実行を停止する．

### `[sprite_tag]+debug [args...]`
任意のタグと引数をそのまま，Unity コンソールに出力するデバッグコマンド． Wyte Engine 開発者向けデバッグコマンドなので，実用性はない．

## Wyte Engine API
Wyte 固有機能にアクセスするためのNovel API．

未実装のものもまだあります．

- [Player API](api-player) - プレイヤー制御
- [Interface API](api-ui) - UI制御
- [Camera API](api-camera) - カメラ制御
- [Map API](api-map) - マップ制御
- [Sprite API][api-sprite] - スプライト制御
- [Sound API][api-audio] - オーディオ制御
- [Flag API](api-flag) - フラグ管理
- [Item API](api-item) - アイテム管理

### `[sprite_tag]+say <text>`
textをメッセージボックスで出力する．sprite_tagが指定されると，その人物のセリフになる．
`[sprite_tag]:<text>` という風に書くこともできる．

<small>ここらへん要追記</small>
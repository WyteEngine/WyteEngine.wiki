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
Wyte 固有機能にアクセスするためのコマンド．

### `[sprite_tag]+say <text>`
textをメッセージボックスで出力する．sprite_tagが指定されると，その人物のセリフになる．
`[sprite_tag]:<text>` という風に書くこともできる．

<small>ここらへん要追記</small>

### `<sprite_tag>+spset <id>, [<x>, <y>]`
スプライトを設置します． id はそのスプライトのアニメーションID， xとyはそれぞれ位置です．デフォルトで0, 0に移動します．

### `<sprite_tag>+spofs <x>, <y>[, <time>[, <linear/easein/easeout/easeinout>]]`
スプライトを移動します． time を指定すると補完移動を行います．第4引数の値によって移動方法を変更できます．デフォルトはlinearです．

### `<sprite_tag>+spclr`
スプライトを削除します．

### `<sprite_tag>+speve <on/off>[, <label>, <mode>]`
スプライトにイベントを登録します．
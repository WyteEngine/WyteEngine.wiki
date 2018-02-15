WyteEngine Novel Scripting APIは，あらゆるイベントの演出を，強力で，なおかつシンプルに実装できるようデザインされたAPIです．

## Novel ビルトインコマンド
ランタイム上で既に定義されているコマンド．主に制御構文を含みます．

### `+goto <#label>`
指定したラベルにジャンプする．

例
```
:やあ！僕はNovelだよ！
+goto #jump
:この部分は実行されないよ！

#jump
:この部分は実行されるよ！
```

### `+gosub <#label>`
指定したラベルのサブルーチンを呼ぶ．
後述の return コマンドで元に戻る．

### `+return`
サブルーチンの実行を完了し， 呼び出し元まで戻る．

例
```
:また会ったね！Novelだよ！
+gosub #sub
:上であいうえお！って喋ったよ！
+end

#sub
    :あいうえお！
+return
```

### `+wait <time>`
timeに指定した秒単位の時間だけ，待機する．

例
```
:また君じゃないか！僕のことが好きなのかい？
+wait 5
:何か言ってよ...(´・ω・`)
```

### `+end`
スクリプトの実行を停止する．

例
```
:やあ僕のハｎ
+end
```

### `[sprite_tag]+debug [args...]`
任意のタグと引数をそのまま，Unity コンソールに出力するデバッグコマンド． Wyte Engine 開発者向けデバッグコマンドなので，実用性はない．

例
```
novel+debug foo, "bar"
```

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
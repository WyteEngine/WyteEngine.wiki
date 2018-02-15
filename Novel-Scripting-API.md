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

- [Player API](Player-API) - プレイヤー制御
- [Interface API](Interface-API) - インターフェイス遷移，制御
- [Camera API](Camera-API) - カメラ制御
- [Map API](Map-API) - マップ制御
- [Sprite API](Sprite-API) - スプライト管理，制御
- [Audio API](Audio-API) - オーディオ制御
- [Flag API](Flag-API) - フラグ管理
- [Item API](Item-API) - アイテム管理
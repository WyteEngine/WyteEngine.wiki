メッセージウィンドウや選択肢ウィンドウなど，UIの表示切り替えを実現します．

### `[sprite_tag]+say <text>`
textをメッセージボックスで出力する．sprite_tagが指定されると，そのEntityのセリフとして表示する．
`[sprite_tag]:<text>` という風に書くこともできる．

### `+yesno [goto/gosub,] <yes>　,<no>`
選択肢を表示する．

goto/gosub はそれぞれジャンプかサブルーチン呼び出しかを指定する．省略時はgoto．

`yes` `no` にそれぞれラベルを指定する． 空欄の場合はジャンプしない．


### `+shop <shopId>`
ショップUIを表示する．
全てのSprite APIでは， `<sprite_tag>` 部分を代わりに第一引数に設定することができます．

例:
```
+spset boy, "entity.npc.boy.stay", 0, 0

// 次の2行は同義．
boy+spofs 40, 0
+spofs boy, 40, 0
```

----

## リファレンス

<p style="background-color: yellow; color: red"><b>この API は策定段階のものです．現在の仕様とは大きく異なりますのでご注意ください．</b></p>

### `<sprite_tag>+spset <id>, [<x>, <y>]`
スプライトを設置します． id はそのスプライトのアニメーションID， xとyはそれぞれ位置です．デフォルトで0, 0に移動します．

### `<sprite_tag>+spofs <x>, <y>[, <time>[, <linear/easein/easeout/easeinout>]]`
スプライトを移動します． time を指定すると補完移動を行います．第4引数の値によって移動方法を変更できます．デフォルトはlinearです．

### `<sprite_tag>+spclr`
スプライトを削除します．

### `<sprite_tag>+speve <on/off>[, <label>, <mode>]`
スプライトにイベントを登録します．
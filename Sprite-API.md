全てのSprite APIでは， `<sprite_tag>` 部分を代わりに第一引数に設定することができます．

また、`sprite_tag` に `player` を指定すると、プレイヤーエンティティを制御できます。

例:
```
+spset boy, "entity.npc.boy.stay", 0, 0

// 次の2行は同義．
boy+spofs 40, 0
+spofs boy, 40, 0
```

----

## リファレンス

### `+spset <sprite_tag>, <char_id>[, <x>, <y>]`

sprite_tag に指定したタグでスプライトを作成します。 char_id には、マネージャーに登録したスプライトアニメーションを指定します。
x, yを指定すると、初期位置を指定できます。

### `+spsetf <sprite_tag>, <char_id>[, <x>, <y>]`

重力の影響を受けないスプライトを作成します。その他は spset と同じ。

### `<sprite_tag>+spofs <x>, <y>`

指定したスプライトの座標を変更します。

### `<sprite_tag>+spchr <char_id>`

指定したスプライトのキャラクターを変更します。 char_id には、マネージャーに登録したスプライトアニメーションを指定します。

### `<sprite_tag>+spevent <label>`

指定したスプライトに話しかけた際に実行するイベントのラベルを設定します。

### `<sprite_tag>+spwalk <distance>, <time>`

指定したスプライトを、distanceに指定した距離だけ、timeに指定した時間(秒単位)で歩かせます。歩行モーションに対応したEntityであれば、自動で歩行アニメーションに遷移します。

### `<sprite_tag>+spclr`

指定したスプライトを削除します。
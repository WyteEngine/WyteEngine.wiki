Flag APIでは，フラグのオンオフ切り替え，分岐などをサポートします．

### `+flag <on/off>, <flag_name>`
指定したフラグの切り替えをします．

|引数|説明|
|---|---|
|on/off|読んで字のごとく，オンオフを指定します．|
|flag_name|フラグ名．|

----

### `<flag_name>+onflag [goto/gosub,] <#on_label>, <#off_label>`

フラグのオンオフに応じて分岐を行います

|引数|説明|
|---|---|
|flag_name|フラグ名|
|goto/gosub|ジャンプ(goto)かサブルーチン呼び出し(gosub)かを指定します．省略時はgotoとなります．|
|#on_label|オンのときのラベル|
|#off_label|オフのときのラベル|

----

### `+sflag <on/off>, <flag_name>`
指定したスキップフラグの切り替えを行います．引数は上記の `flag` コマンドと同様です．

----

### `<flag_name>+onsflag [goto/gosub,] <#on_label>, <#off_label>`
スキップフラグのオンオフに応じて分岐を行います．引数は上記の `onflag` コマンドと同様です．

----

### `+aflag <on/off>, <flag_name>`
指定したエリアフラグの切り替えを行います．引数は上記の `flag` コマンドと同様です．

----

### `<flag_name>+onaflag [goto/gosub,] <#on_label>, <#off_label>`
エリアフラグのオンオフに応じて分岐を行います．引数は上記の `onflag` コマンドと同様です．

----

### `+clearallflags`
種類を問わず，すべてのフラグを初期化します．

引数はありません．
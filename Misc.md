その他，分類するのが難しいコマンドはこちらに記載します．

### `+onplatform <platform_id>, <goto/gosub>, <#label>, ...`

プラットフォーム毎に分岐するコマンドです．

#### プラットフォームID
`platform_id` にはプラットフォームIDを指定します．大文字小文字を区別しません．IDをカンマ区切りすることで，複数指定できます．

次のIDを利用できます．

|ID|説明|
|---|---|
|pc|`windows,mac,linux`と同義です． スタンドアローンプレイヤーを指します．|
|mobile|`ios,android,uwp` と同義です．スマートフォン・タブレット等のモバイルデバイスを指します．|
|web|WebGL．|
|windows|Windows．|
|mac|macOS．|
|linux|Linux．|
|ios|iPhone, iPad, iPod Touch等のiOSデバイス．|
|android|Android デバイス．|
|uwp|Universal Windows Platform ユニバーサルアプリ．|

可変長引数ですが，引数が３の倍数でない場合エラーとなります．
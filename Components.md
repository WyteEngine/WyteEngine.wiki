Wyte Engineは，Unityで利用できる多くのコンポーネントを提供します． `GameObject` にアタッチして利用します．

## ベースクラス
ベースクラスは，Wyte Engine コンポーネントの派生元となるクラスです．各種マネージャーへのアクセスを容易にしたり，複数コンポーネントが同時に存在しないようにすることができます．

- BaseBehaviour
  - すべての Wyte Engine コンポーネントが継承するコンポーネントです．
- SingletonBaseBehaviour<T>
  - このクラスを継承したコンポーネントは，ゲーム上で一つだけ存在できます． static プロパティ `Instance` を介することで，容易にコンポーネントにアクセスできます．

## エンジン
Wyte Engineの様々な挙動を実現するための重要なシステム コンポーネントです．

### GameMaster
Wyte Engineのイベント起動，プレイヤー管理，セーブデータ管理などを行います．Wyte Engineのゲームを起動させる重役です．

### EventController
Novel スクリプトの読み込み，実行を行います．

### ScreenshotHandler
F2 キーでスクリーンショットを取る機能があります．シーンに配置するだけでスクリーンショット機能を実現します．

### PlayerCamera
プレイヤーの追尾，あるいは自由視点に切り替えられるカメラ機能を提供します．

### KeyBinding
ゲームプレイに使用するキーコンフィグの管理，API提供を行います．

## マネージャー
マネージャーは，Wyte Engine上でリソースを効率よく管理し，利用するためのコンポーネントです．

### MusicManager
Music ManagerはBGMを管理します．音源にはUnityがサポートするあらゆる形式が利用できます(例: mp3, ogg, mod)
IDと紐付けて管理し，スクリプトから呼び出すことができます．

### SfxManager
Sfx Manager は効果音を管理します．Music Managerと同様，Unityがサポートするあらゆるサウンドを利用できます．
IDと紐付けて管理し，スクリプトから呼び出すことができます．

### MapManager
Map Managerは，Wyte Engineにおけるマップの管理，遷移をサポートします．

### FlagManager
Flag Managerは，イベントのためのフラグの管理をサポートします．

### AnimationManager
Animation Managerは，Wyte Animation機能に基づくアニメーションデータの管理を行います．

### NpcManager
NPC Managerは，スクリプトから生成可能なNPC，あるいはマップ上のNPCを管理します．また，スクリプト上からランタイムにNPCを生成し，また破棄するためのAPIを提供します．

## ヘルパー
エンジンの機能実現のために補助的に関わるコンポーネントです．

### PixelPerfectCamera
ドット絵のような，引き伸ばしを慎重に行わないと汚くなってしまう画像に配慮して，カメラの解像度を自動調整するシステムです．ドット絵メインのゲームのために欠かせません．
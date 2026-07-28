# 追加された機能

KaizPatchNWS / KaizPatchX で追加された主な機能を、初めて追加されたバージョンごとにまとめています。

> [!NOTE]
> 2026年7月28日更新（最新安定版: [v1.10.1](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.10.1)）
> このページでは、プレイヤーやモデルパック制作者が利用できる機能を中心に掲載しています。バグ修正、内部実装の変更、依存ライブラリの更新を含む完全な変更履歴は [Releases](https://github.com/Kai-Z-JP/KaizPatchX/releases) を参照してください。

## バージョン別早見表

| バージョン | 主な追加機能 |
| --- | --- |
| 1.10.x | Angelica対応、PolygonModelキャッシュ、レール詳細設定、マーカー高さ設定、Namespaced DataMap、List対応、CustomForm |
| 1.9.x | `mods/modelpacks`、モデル選択画面のキーボード操作、車両操作音のカスタム、設置物のScale / Roll / Pitch調整 |
| 1.8.x | CpFin / Joint系サウンドのカスタム、虚無マーカ、NPC「売人」 |
| 1.7.x | 直線レールマーカー、レールをマーカーに戻すレンチモード、半透明架線、地上子等のモデル変更GUI |
| 1.6.x | ブロック同期の軽量化、低床車向け台車操作、方向幕・車内放送のドロップダウン、NPCのNBT付きスポイト |
| 1.5.x | アイテムテクスチャ設定、ATS音声設定、運転操作キー、レールコピー・再敷設、Custom Button Tips |
| 1.4.x以前 | DataMap / Offset、各種オフセット、可変加減速度、WebP、`/rtm summon` など |

## KaizPatchX 1.10

### [v1.10.1](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.10.1)

- **マーカー設定GUI**
  - マーカーアイテムを右クリックするとGUIを開けます。
  - マーカーに高さを設定できます。
- **DataMapの拡張**
  - 値に `,` を含められるようになりました。
  - 名前空間を利用できる Namespaced DataMap を追加しました。
  - Boolean、Double、Int、String、Vec、Hex のListを保存できます（Listのネストには非対応）。
  - Vec入力では `[v]` ボタンから座標を貼り付けられます。
- **CustomForm（DataForm）**
  - 信号機、照明、遮断機のモデルパック側で、DataMapを編集する専用画面を定義できます。
  - 画面レイアウトはCSS Grid Layoutに近い方式で定義します。
  - 実装例は [ModelMachine_Transponder_Debug.json](https://github.com/Kai-Z-JP/KaizPatchX/blob/f2e70edb82c08ef92af093a8b6cb0b2426050dd5/src/main/resources/assets/minecraft/models/json/ModelMachine_Transponder_Debug.json) を参照してください。
- **スクリプト・API向け変更**
  - `TileEntity#getSignal` をサーバー側でも利用できます。
  - `PacketSignal` は削除されました。サーバー側からの変更には `TileEntity#setElectricity` を使用してください。

![CustomFormの表示例](https://github.com/user-attachments/assets/35b67b40-edc8-4a43-9a0c-1e4d7da749c2)

#### Namespaced DataMapの例

```js
var DataMap = Java.type("jp.ngt.rtm.modelpack.state.DataMap");
var data = entity.getResourceState().getDataMap();
var myData = data.namespace("example");

var count = myData.getInt("count");
myData.clear(DataMap.SYNC_FLAG);
```

名前空間名とキー名に `:` は使用できません。

### [v1.10.0](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.10.0)

- **Angelica対応**
  - KaizPatchXと [Angelica](https://github.com/GTNewHorizons/Angelica) を併用できます。
  - GTNHLib 0.10.9以降、Angelica 2.1.23以降が必要です。
  - モデルスクリプト読込時に、AngelicaがリダイレクトするGL呼び出しを自動変換します。
- **PolygonModelのオンデマンドキャッシュ**
  - 使用するモデルだけをメモリに保持し、利用されていないモデルをキャッシュから解放します。
  - 多数のモデルパックを導入したマルチプレイ環境などで、クライアントのメモリ使用量削減が期待できます。
  - F3デバッグ画面でキャッシュのメモリ使用量と状態を確認できます。
- **レール詳細設定画面**
  - レールアイテムをスニークしながら右クリックすると、道床ブロックとレール高さを設定できます。
- **ワイヤ信号伝播の高速化**
  - 接続先への信号伝播が、コネクタごとに1tickではなく、ロード済み範囲内の接続先すべてへ1tickで行われます。
- **操作画面の改善**
  - Offset等の設定画面を開いている間もゲームが停止しません。
  - 「適用」と「適用して閉じる」を個別に選べます。
  - モデル検索で大文字・小文字を区別しません。
- **簡易連結**
  - ノッチ段数が0の車両でも、連結モードの台車を再度クリックしてノッチ段数を1にし、連結できます。
- **モデルパック向け変更**
  - `renderRailStatic` は初回、またはDisplayList再生成時のみ呼ばれます。
  - `renderRailStatic` の `x`, `y`, `z` は常に `0.0D` になります。

![レール詳細設定画面](https://github.com/user-attachments/assets/e80f3770-8348-46ea-b693-3b1479424534)

#### PolygonModelキャッシュ設定

`RTMConfig.cfg` で上限と保護時間を変更できます。

```cfg
# Maximum in-memory size of cached polygon models. [range: 16 ~ 8192, default: 256]
I:"cached model memory limit MiB"=256

# Do not evict cached polygon models used within this number of seconds. [range: 0 ~ 600, default: 10]
I:"cached model protect seconds"=10
```

## KaizPatchX 1.9

### [v1.9.4](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.9.4)

- レンチでブロックを左クリックすると、現在のレンチモードをロックできます。
- TileEntityPlaceable系ブロックの Scale / Roll / Pitch を調整できます。
- F1でUIを非表示にしている間もカメラのキー操作を受け付けます。
- Offsetや回転情報が保存されたItemWithModel系アイテムにエフェクトが表示されます。

### [v1.9.3](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.9.3)

- ミニチュアの明るさが設置場所に応じて変化します。
- ミニチュアでも、バールを使ってブロック単位のOffset / Rotationを設定できます。

### [v1.9.2](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.9.2)

- **モデル選択画面のキーボード操作**

  | キー | 動作 |
  | --- | --- |
  | Home / End | 先頭 / 末尾へ移動 |
  | Page Up / Page Down | 1ページ上 / 下へ移動 |
  | ↑ / ↓ | 1項目上 / 下へ移動 |

- **車両操作音のカスタム**
  - `sound_Notch`: マスコンハンドルの操作音
  - `sound_Reversal`: 逆転ハンドルの操作音
- **モデルパック専用ディレクトリ**
  - 従来の `mods` に加えて、`mods/modelpacks` 内のモデルパックも読み込めます。

### [v1.9.0](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.9.0)

- `TextureProperty` に `displayName` を追加しました。
- 旗、標識、看板などのテクスチャ選択画面に、パスまたは `displayName` が表示されます。

v1.9.1、v1.9.5、v1.9.6は主にバグ修正を行ったリリースです。詳細は各Releaseを参照してください。

## KaizPatchX 1.8

### [v1.8.0](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.8.0)

- 1.12.2のNPC職業「売人」を移植しました。
- 車両ごとに CpFin / Joint / JointReverb の音声を設定できます。
- 線路を敷設せず、距離程だけを表示する白色の「虚無マーカ」を追加しました。
- 線路以外のアイテムでも、表示名にリソース名が表示されます。
- 9周年・10周年の旗を追加しました。

#### 車両サウンド設定

ModelTrainのJSONに次の項目を設定できます。

| 設定名 | 用途 | デフォルト |
| --- | --- | --- |
| `sound_CpFin` | コンプレッサの空気込め終了音 | `rtm:train.cp_fin` |
| `sound_Joint` | 線路を移る際のジョイント音 | `rtm:train.joint` |
| `sound_JointReverb` | 鉄橋などで線路を移る際のジョイント音 | `rtm:train.joint_reverb` |
| `sound_Notch` | マスコンハンドルの操作音（v1.9.2以降） | RTM標準音 |
| `sound_Reversal` | 逆転ハンドルの操作音（v1.9.2以降） | RTM標準音 |

![虚無マーカ](https://github.com/Kai-Z-JP/KaizPatchX/assets/42648535/109962a7-5c4e-4b9b-beff-a06d9f038676)

## KaizPatchX 1.7

### [v1.7.1](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.7.1)

- コネクタ、列車検知器、ATCをクリックするとモデル変更GUIを開けます。
- DataMap編集画面でドロップダウンメニューを利用できます。

### [v1.7.0](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.7.0)

- 音声の可聴範囲をConfigから設定できます。
- 半透明の架線に対応しました。
- 直線レールを作成する薄紫色のマーカーを追加しました。
- 敷設済みレールをマーカーへ戻すレンチモードを追加しました。
- テクスチャ選択画面の行数と列数を可変にしました。
- TileEntityMachineBase継承モデルで、RenderAABBによる描画範囲制限とRotationによる回転を利用できます。

## KaizPatchX 1.6

### [v1.6.2](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.6.2)

- 運転士やNPCをマウス中クリックすると、それぞれのスポーンアイテムを取得できます。
- NPCをスポイトした場合は、モデル名やインベントリなどのNBTがアイテムに保存され、同じ状態で再配置できます。

### [v1.6.1](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.6.1)

- 方向幕・車内放送のGUIボタンをクリックすると、候補をドロップダウンメニューで選択できます。

### [v1.6.0](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.6.0)

- RTMブロックのパケット送信範囲を適正化し、大規模なサーバー環境での負荷を軽減しました。
- 低床車向けに、台車をスニークしながらクリックして車両モデルを変更できます。
- パンタグラフと行き先を変更するキーを追加しました。
- 踏切、警笛、ブレーキ緩解、台車ジョイントなどの可聴範囲を調整しました。

## KaizPatchX 1.5

### [v1.5.2](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.5.2)

- コンテナをマウス中クリックして、対応するアイテムを取得できます。
- Custom Button Tipsを追加しました。
- プレイヤーがログアウトした際、列車を削除せず非常ブレーキをかけます。
- ブレーキ音が編成内の全車両から再生されます。

### [v1.5.1](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.5.1)

- RTMのConfig GUIに対応しました。
- マーカーの距離目標を正確な座標に表示し、レール線の中央に長さを表示します。
- レールのコピー時にレールブロックも保存し、ブロックをクリックしてコピーしたレールを敷設できます。

### [v1.5.0](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.5.0)

- アイテムのテクスチャを設定できます。
- 左Ctrlを押しながらスポイトすると、Offsetなどの設定もアイテムに保存できます。
- 看板にOffsetを設定できます。
- 車両モデルごとにATSチャイムとATSベルの音声を設定できます。
  - `sound_ATSChime`
  - `sound_ATSBell`
- ResourceConfigを利用できます。
- 逆転ハンドル用のキーを追加し、マスコンキーの長押しに対応しました。
- 運転席で `A` / `D` + Spaceを押すと、停車中はドアを開閉、走行中はドアを閉じられます。
- 乗車中の編成を削除する `/rtm delRidingFormation` コマンドを追加しました。
- Tabキーで次の入力欄へ移動できます。

### [v1.4.6](https://github.com/Kai-Z-JP/KaizPatchX/releases/tag/v1.4.6)

- ウクライナ国旗を追加しました。

## v1.4.5以前の主な機能

### KaizPatchNWS

| 初出バージョン | 機能 |
| --- | --- |
| 1.7.10.10.1 | モデルパック読込のマルチスレッド化 |
| 1.7.10.12 | 乗客の視点を列車の方向へ追従 |
| 1.7.10.12 | 車両モデルごとのノッチ・ブレーキ段数、加減速度設定 |
| 1.7.10.12 | 踏切、信号、転轍機、照明、改札、車止め、車両モデルのスポイト |
| 1.7.10.12 | 踏切、信号、転轍機、照明、標識モデルの1度刻み設置 |
| 1.7.10.12 | `/rtm use1122marker (true\|false)` によるレール変形方式の切替 |
| 1.7.10.13 | レール・ワイヤーの描画距離延長 |

### KaizPatchX

| 初出バージョン | 機能 |
| --- | --- |
| 1.1RC1 | コマンドのTab補完、`/rtm flyspeed`、編成全体の車内放送、列車の後退 |
| 1.1RC2 | 音声の同時再生数を1024へ拡張 |
| 1.2RC1 | 踏切、転轍機、照明、改札のOffset、クリエイティブ時のレールクラフト時間削除 |
| 1.2RC2 | マーカー調整時のレンチ吸い付き切替 |
| 1.3RC1 | MCtrlコマンドのTab補完 |
| 1.3RC1.1 | 信号・標識のOffset |
| 1.3.0-RC2 | モデル読込状況の数値表示 |
| 1.4.0-beta1 | サーバースクリプトによる可変加減速度、一部ES6構文、TestTrain専用テクスチャ |
| 1.4.0-beta3 | WebP、TileEntityOrnament / コネクタのOffset、旧形式コネクタ |
| 1.4.1 | 台車の強制チャンクロード |
| 1.4.2 | `/rtm summon` |
| 1.4.5 | アイテムへのDataMap / Offset保存情報表示、FキーによるCustomButton情報の編成内送信 |

## 設定・実装例

### ノッチ・ブレーキ段数と固定加減速度

ModelTrainのJSONで、配列の要素数によってノッチ・ブレーキ段数を設定します。

```json
{
  "maxSpeed": [0.15, 0.30, 0.45, 0.60, 0.75],
  "accelerateions": [0.0005, 0.0007, 0.0009, 0.0011, 0.0013],
  "deccelerations": [-0.0002, -0.0005, -0.0010, -0.0015, -0.0020, -0.0025, -0.0030, -0.0035, -0.0100]
}
```

`accelerateions` と `deccelerations` は、互換性維持のためこの綴りを使用します。

### サーバースクリプトによる可変加減速度

ModelTrainのJSONで `useVariableAcceleration` または `useVariableDeceleration` を `true` にし、サーバースクリプトに関数を追加します。

```js
function onUpdate(entity, scriptExecuter) {
    // onUpdateが存在しない場合は空の関数を用意します。
}

function getAcceleration(train, prevSpeed) {
    // 例: 3 km/h/s。加速度は正の値を返します。
    return 3.0 * 0.0006944;
}

function getDeceleration(train, prevSpeed) {
    // 例: 4 km/h/s。減速度は負の値を返します。
    return -4.0 * 0.0006944;
}
```

`prevSpeed` の単位はm/tickで、km/hへ換算する場合は72倍します。

### `/rtm summon`

```text
/rtm summon [Type]:[SubType] [ModelName] [x] [y] [z] <yaw> <JsonNBT>
```

`yaw` と `JsonNBT` は任意ですが、`JsonNBT` を指定する場合は `yaw` も必要です。`yaw` は線路に合わせて自動補正されます。

```text
/rtm summon ModelTrain:EC 223h 0 4 0 0 {Color:16777215,DataMap:{DataList:[0:{Type:"String",Data:"testValue",Flag:3,Name:"testKey",},],},Name:"TestName",}
```

Typeには `ModelTrain`、SubTypeには `EC`、`DC`、`TC`、`CC`、`Test` を指定できます。

### DataMap / Offsetを保存したアイテム

左Ctrlを押しながらスポイトすると、モデルだけでなくDataMapやOffsetもアイテムに保存できます。保存情報はアイテムの説明に表示されます。

![DataMapとOffsetの保存情報](https://user-images.githubusercontent.com/42648535/161425670-fb8b7550-7bde-4ab8-8f0b-831b13a2c182.png)

---

不足している機能や説明の誤りを見つけた場合は、[Issue](https://github.com/Kai-Z-JP/KaizPatchX/issues) からお知らせください。

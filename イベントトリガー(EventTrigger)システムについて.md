# イベントトリガー (EventTrigger)

* 時間発生、当たり発生、視線発生によって、直下のEventObjectを起動させる。
* 当たり判定と視線当たり判定で起動する場合、何かしらのCollider(Trigger)とRigidbodyが必要。
* インタラクトで起動する場合、TagとLayerをInteractにし、IntearactAreaをAddComponentする必要がある。
* 通常のインタラクト範囲に加え、さらに視線によるインタラクト範囲制限を追加する場合、下記画像の設定が必要になる
* インタラクト用視線判定オブジェクト等分かりづらいシステムはUnityのインスペクタに表示される説明を参照

![EventInteractEyeObject1](https://github.com/tricore-t-yui/tricore-wiki/assets/47301503/1bbb9fbd-9f64-46a3-99b4-a1e6401aed24)
![EventInteractEyeObject2](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/yuoni/EventInteractEyeObject2.png)

# イベントオブジェクト (EventObject)

* Event〇〇という命名規則でEventObjectフォルダ内に存在する。
* 空のゲームオブジェクトにどれか一つをAddComponentすることで作成する。
* デフォルト非表示にする必要がある。
* 基本はEventNormalを使う。
* 子に音を鳴らすオブジェクトを置くことで音もならせる。（その場合は音の長さに合わせて生きている時間を調整する必要あり）

# イベントトリガーグループ (EventTriggerGroup)

* 自分の直下にある複数のイベントトリガーをグループ化し、管理する。
* EventTrigger内のスイッチ機能を使用するための機能で、スイッチ機能を使わなければグループが存在しなくても動作する。
* 実行中は有効なスイッチリストがインスペクタに表示される。

# イベントオブジェクトの種類

## EventNormal

* 自分の寿命を決め、時間が来たらOffになるだけ。通常はこちらを使用。
* （Onになった子のオブジェクトが自動でアニメーションする、音がなる等）

## EventPlayAnimation

* 指定オブジェクトのアニメーション再生。
* 外部のオブジェクトを指定して、そのアニメーションの再生を有効化する。対象のAnimatorのチェックは事前にはずしておく必要あり。
* 「セットするtriggerパラメータの名前」が指定されていれば、その名前のトリガーをOnに出来る。
* (例えば、停止→歩きのアニメーション遷移を作っておいて、条件を「walk」トリガーに設定する。そして「セットするtriggerパラメータの名前」を「walk」にすると、イベント実行時にアニメーションを切り替えることができる)

## EventMove

* 番号を指定して移動する。
* EventMoveController内のEventMoveTargetが持つ番号を指定する必要がある。

## EventScenario

* チャプターとグループ番号を指定してシナリオを開始する。
* シナリオイベントがカメラ操作可能なものだった場合、カメラ移動制限の中心になるオブジェクトを指定できる
  * イベントトリガーのインタラクト用視線判定オブジェクトを指定すると分かりやすい

## EventActiveAcredaPoint

* 指定したアクリーダポイントをアクティブにする。
* 以降アクリーダ出現時には指定した場所から出現する。
* EventScenarioと同じトリガー内に入れることで、シナリオで出てくるアクリーダの場所を指定できる
  * EventActiveAcredaPointの方をEventScenarioより上に置かないと、アクティブなアクリーダポイントがない状態で始まるのでエラーになる

## EventSimpleInfo

* Resoureces->SimpleInfo内のSimpleInfoを表示。
* ID（プレハブ名)で指定したSimpleInfoを表示した上でタグを操作する。
* アイテム取得等が実装できる。

## EventTargetCamera

* ターゲットカメラ
* ターゲットのオブジェクト、FOV、時間を指定することでカメラをそちらに向ける。
* 移動した後は手動で戻す必要あり。
* カメラ補間のイベントが終わった後にON/OFFにするオブジェクトを設定することで、カメラ移動の終わり次第シナリオを開始する、等の操作ができる。

## EventTargetOnOff

* 指定オブジェクトのOn/Off。
* 外部のオブジェクトを指定して、そのオブジェクトの表示状態をコントロールできる。

## EventTargetToggle

* 複数のトグルタイプを持つトグル
* ランダムグループトグル：オブジェクトを複数指定し、その中からランダムでひとつONにする。音のランダム再生などに使用。
* トグルスイッチ：オブジェクトを複数指定し、OnのものはOff、OffのものはONにする。

## EventEnemyCall

* 敵を呼び寄せる。ツン呼びだし(ワープ)、鬼呼び出し(ワープ)、影人間引き寄せ(警戒移動or攻撃移動)が可能。目標位置、ワープ位置等、位置指定にはGameObjectを指定する。

## EventEnemyStateChange

* 敵の状態を変える。プレイヤーを見つけない、攻撃しない、鬼を呼び寄せて消える、のフラグを操作できる。

## EventGetKey

* 番号を指定して鍵を取得する。

## EventSketchBookTrigger
* イベントトリガーに信号を送るだけ。システム都合上作ったので編集者が使うことはない。
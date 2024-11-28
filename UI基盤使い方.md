# 使用可能なクラスやインタフェース一覧

下記以外のクラスについては、UI基盤側が使用するものなので見る必要なし。  
下記のクラスについても、このドキュメントに記載のない機能についてはUI基盤のみで使用する。

- UIContainer
- UIView
- UIPrefabReference
- UIAnimationAsset
- UIIDCollectionAsset
- UIContainerNavigator
- UIContainerTransitionOptions
- IParameterizable< TParameter >

# 注意事項
- UIContainerやUIViewにアタッチされているCanvasGroupのアルファ値やその他プロパティについては、直接変更することを禁止します。
   - これらはの値はUIの遷移と連動しているため、値を直接変更されると不具合が発生する恐れがあります。

- 親のUIContainerから子のUIContainerやUIViewを取得する場合において、SerializeFieldを使用するのを禁止にします。
   - UIContainerの`GetChildContainerByID`や`GetUIViewByID`などのGet系関数を使用して取得してください。
   - もしこれらの関数使用で対応できないケースがあれば、三丸までご相談ください。

# 各クラスの機能詳細
## UIContainer
- 複数のUIViewを管理する、そのUIの親にあたるクラス。
- 実装したいUIのクラスを作成し、このクラスを継承させ、それをUIのルートのオブジェクトにアタッチする。
- あるUIContainerの子として、別のUIContainerを管理する親子関係を構築可能。

<img src="Contents/UIBaseSystem/UIContainer_Inspector.png" width="">

### Override Parameters/Transition Parameters
デフォルト設定の遷移アニメーションのうち、特定のUIContainerやステートごとに別のアニメーションを再生させたい場合に設定する。
- NextState : 遷移先のステート
- Animation : 再生したいアニメーション（UIAnimationAsset）

### Child UI Prefab Creations
自身の子に設定したいUIContainerやUIViewのうち、プレハブから生成したいものをこのリストに設定する。
- UI Prefab: 生成したいプレハブ
  - このパラメータは「UIPrefabReference」というUI基盤独自のクラスで表示しており、Projectウィンドウ内のUIプレハブしかアタッチできません。  
シーンに配置済みのUIを子として登録する場合は、下記の「Child UI Instances」のリストに登録してください。
- Id : 生成されたUIに割り当てる識別ID
- Parent Transform : 生成時のヒエラルキー上の親オブジェクト
- Load On Parent Loaded : 親（自身）のロードと同時に即時生成するかどうか
  - 遷移時のはじめて生成したい場合はオフにする。

### Child UI Instances
自身の子に設定したいUIContainerやUIViewのうち、既にシーンに配置済みのものをこのリストに設定する。
- UI Instance : シーンに配置済みのUI
- Id : UIに割り当てる識別ID

### その他パラメータ
- Default Parameter Asset  
  - UIのデフォルト設定のパラメータがまとめられた「DefaultUIBasicParameterAsset」というアセットがあるのでこれをアタッチする。
  - UIContainerを継承する仕組み上、自動アタッチが難しいので、UI実装者側での手動アタッチを許容する。

- Show On Loaded If Child  
  - 子として登録されているUIContainerの場合において、ロードと同時に表示するかどうか

- Transition Disabled On Deselect  
  - 他のUIContainerに遷移してフォーカスが外れた時に、インタラクションを無効にするかどうか

### 関数群
- TContainer GetChildContainerByID< TContainer >(string id)
  - 引数のIDに一致する子のUIContainerの参照を取得する

- TUIView GetUIViewByID< TUIView >(string id)
  - 引数のIDに一致する配下のUIViewの参照を取得する

- TContainer GetChildContainerFirstByType< TContainer >()
  - TContainer型と一致する子のUIContainerの参照を取得する
  - 複数存在する場合は、最初にヒットしたものを返す

- TUIView GetUIViewFirstByType< TUIView >()
  - TUIView型と一致する配下のUIViewの参照を取得する

- void RequestPushChild(string id, UIContainerTransitionOptions options)
  - 引数のIDに一致する子のUIContainerの遷移を行い、フォーカスを子に移動
  - 遷移履歴の末尾に追加

- void RequestChangeChild(string id, UIContainerTransitionOptions options)
  - 引数のIDに一致する子のUIContainerの遷移を行い、フォーカスを子に移動
  - 遷移履歴の末尾を差し替え

- void RequestClose()
  - 自身を閉じて、フォーカスを親のUIContainerに戻す
  - 遷移履歴の末尾を削除

※遷移系の関数について補足：
- 引数のidに一致するUIが既にシーンに配置済みであれば、そのUIを使用して遷移する。
- シーンに存在しなければ、インスペクタ上にプレハブとして設定されているか探して、あればそのプレハブから生成して遷移する。
- どちらも存在しなければ、idの設定ミスなので例外となる。

## UIView
- UIの各表示物の表示制御を行う。
- UIContainerの配下のオブジェクトのうち、アニメーションで表示切替を行いたい表示物に、このクラスを継承した派生クラスをアタッチする。
- UIViewはひとつのUIContainerで複数表示制御可能なので、そのUIの中で個別に表示切替を行いたい表示物が複数あれば、その数だけ派生クラスを用意してアタッチする。
- **UIViewの初期化を行う際は、自前でUIView側に関数を新設し、UIContainer側でその関数を呼ぶようにしてください。**
   - UIViewの参照取得については、[こちら](https://github.com/tricore-t-yui/tricore-wiki/wiki/UI%E5%9F%BA%E7%9B%A4%E4%BD%BF%E3%81%84%E6%96%B9/_edit#%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85)の注意事項を確認してください。

### Override Parameters/Transition Parameters
（内容はUIContainerと同じ）

### 関数群
- UIOperationHandler OpenAsync(Selectable initSelectedContent = null)
  - UIViewを開く
  - initSelectedContent : 開くと同時に選択状態にしたいオブジェクト

- UIOperationHandler CloseAsync(bool destroyOnClosed)
  - UIViewを閉じる
  - destroyOnClosed : 閉じると同時に破棄するかどうか

- TryGetSelectablesByType< TSelectable >(out IEnumerable< TSelectable > selectables)
  - TSelectableに一致する配下のSelectableオブジェクトを集める

- void SetSelectedContent(Selectable interactableContent)
  - 引数に指定したSelectableを選択状態にする
  - nullを入れたら選択解除

## UIPrefabReference
- Projectウィンドウに配置されたUIプレハブ(※)をUIとして画面に表示したい場合に使用するクラスです。
- 下記の例のように、UIPrefabReference型のメンバ変数を用意することで、インスペクタ上でコンポーネントをアタッチするときと同じように、UIプレハブをアタッチすることができます。
- あとは、そのメンバ変数をUIContainerNavigatorのRequestOpenに渡すことで、UIを画面に表示できます。

`※UIプレハブ：UIContainerやUIViewを継承した派生クラスで実装されたUIをプレハブ化したもの`

```cs
// UIプレハブの参照を受け取る
[SerializeField]
private UIPrefabReference uiPrefab = default;

void Example()
{
    // UIContainerNavigatorに渡してUIを表示する
    UIContainerNavigator.RequestOpen(uiPrefab);
}
```

## UIAnimationAsset
- UIのアニメーションを制御するクラス。個々のアニメーションごとに存在する。
- フェード以外の特殊なアニメーションを再生したい場合に、このクラスを継承して実装を行う。

## 関数群
- virtual void OnStart()
  - 再生開始の瞬間に呼ばれるコールバック

- virtual void OnInitialized(GameObject animationRoot)
  - 初期化の瞬間に呼ばれるコールバック

- abstract void OnCancelRequest();
  - アニメーションが再生中にキャンセルされたときに呼ばれるコールバック
  - アニメーションを中断する際の処理を必ず実装する
    - 途中でステートが変わって別のアニメーションが割り込んでくるときがあるため

## UIIDCollectionAsset
- UIContainerやUIViewごとの個々のUIを識別するIDを管理するクラス。
- IDの追加や削除が行える。

<img src="Contents/UIBaseSystem/UIIDCollection_Inspector.png" width="">

## UIContainerNavigator
- 各種UIの遷移に関する制御を行うクラス。
- パラメータを渡してUIを表示したり、既に表示されているUIを閉じたりできる。

### 関数群
- static void RequestOpen(UIPrefabReference uiPrefab, UIContainerTransitionOptions options = null)
  - UIPrefabReferenceのプレハブの情報からUIContainerを生成して開く。

- static UIOperationHandler RequestCloseActiveAllAsync()
  - ルートのUI含め、現在開いているUIをすべて閉じる。履歴も破棄する。
  - UIOperationHandlerはコルーチンに対応しているので、完全に閉じきるまで待機可能。

## UIContainerTransitionOptions
- UIContainerを遷移させてUIを表示する際に、任意で設定可能なパラメータをまとめたクラス。
- 遷移するUIContainerに任意の型のパラメータを渡したり、生成時のヒエラルキー上の親オブジェクトを指定できる。

### 関数群
- void SetParentTransform(Transform parent)
  - プレハブから生成する際のヒエラルキー上の親オブジェクトを設定する
  - 子のUIContainerやUIViewにおいて、インスペクタで設定した親オブジェクトよりも、こちらの設定を優先する。

- void SetExternalParameter< TParameter >(TParameter parameter)
  - 遷移時にUIContainerに渡す、TParameter型のパラメータを設定する

## IParameterizable< TParameter >
- 遷移するUIContainerに任意の型のパラメータを渡すときに必要なインタフェース。
- パラメータを受け取りたい対象のUIContainerにこのインターフェースを実装する。

### 関数群
- InitializeWithParameter(TParameter parameter)
  - UIContainerの遷移時にパラメータが設定されていた場合、初期化の前にInitializeWithParameterが呼ばれ、引数にパラメータが渡ってくる。

# TODO
- 表示中のUI全体の入力可否を変更できるように
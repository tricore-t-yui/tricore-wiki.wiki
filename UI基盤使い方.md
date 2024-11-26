# 使用可能なクラスやインタフェース一覧

- UIContainer
- UIView
- IParameterizable< TParameter >
- UIAnimationAsset
- UIIDCollectionAsset
- UICreationParameter
- UIContainerNavigator
- UIContainerTransitionOptions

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
- UI Prefab : 生成したいプレハブ（Projectウィンドウのプレハブしかアタッチできない）
- Id : 生成されたUIに割り当てる識別ID
- Parent Transform : 生成時のヒエラルキー上の親オブジェクト
- Load On Parent Loaded : 親（自身）のロードと同時に即時生成するかどうか
  - 遷移時のはじめて生成したい場合はオフにする。

### Child UI Instances
自身の子に設定したいUIContainerやUIViewのうち、既にシーンに配置済みのものをこのリストに設定する。
- UI Instance : シーンに配置済みのUI
- Id : UIに割り当てる識別ID

### その他
- Default Parameter Asset  
  - UIのデフォルト設定のパラメータがまとめられた「DefaultUIBasicParameterAsset」というアセットがあるのでこれをアタッチする。

- Show On Loaded If Child  
  - 子として登録されているUIContainerの場合において、ロードと同時に表示するかどうか

- Transition Disabled On Deselect  
  - 他のUIContainerに遷移してフォーカスが外れた時に、インタラクションを無効にするかどうか

## UIView
- UIの各表示物の表示制御を行う。
- UIContainerの配下のオブジェクトのうち、アニメーションで表示切替を行いたい表示物に、このクラスを継承した派生クラスをアタッチする。
- UIViewはひとつのUIContainerで複数表示制御可能なので、そのUIの中で個別に表示切替を行いたい表示物が複数あれば、その数だけ派生クラスを用意してアタッチする。
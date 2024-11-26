# 使用可能なクラス概要

## UIContainer
- 複数のUIViewを管理する、そのUIの親クラス。
- 実装したいUIのクラスを作成し、このクラスを継承させ、それをUIのルートのオブジェクトにアタッチする。
- あるUIContainerの子として、別のUIContainerを管理する親子関係を構築可能。

## IParameterizable< TParameter >
- 遷移するUIContainerに任意の型のパラメータを渡すときに必要なインタフェース。
- パラメータを受け取りたい対象のUIContainerにこのインターフェースを実装する。

## UIView
- UIの各表示物の表示制御を行う。
- UIContainerの配下のオブジェクトのうち、アニメーションで表示切替を行いたい表示物に、このクラスを継承した派生クラスをアタッチする。
- UIViewはひとつのUIContainerで複数表示制御可能なので、そのUIの中で個別に表示切替を行いたい表示物が複数あれば、その数だけ派生クラスを用意してアタッチする。

## UIAnimationAsset
- UIのアニメーションを制御するクラス。個々のアニメーションごとに存在する。
- フェード以外の特殊なアニメーションを再生したい場合に、このクラスを継承して実装を行う。

## UIIDCollectionAsset
- UIContainerやUIViewごとの個々のUIを識別するIDを管理するクラス。
- IDの追加や削除が行える。

## UICreationParameter
- プレハブからUIを生成して表示する際に必要なパラメータまとめたクラス。
- UIContainerで実装されたUIを画面に表示するときの手順として、このクラス型の変数に「SerializeField」を付け、インスペクタで表示するUIに関する設定を行い、その変数をUIContainerNavigatorに渡す。

## UIContainerNavigator
- 各種UIの遷移に関する制御を行うクラス。
- パラメータを渡してUIを表示したり、既に表示されているUIを閉じたりできる。

## UIContainerTransitionOptions
- UIContainerを遷移させてUIを表示する際に、任意で設定可能なパラメータをまとめたクラス。
- 遷移するUIContainerに任意の型のパラメータを渡したり、生成時のヒエラルキー上の親オブジェクトを指定できる。

# 各クラスの機能詳細
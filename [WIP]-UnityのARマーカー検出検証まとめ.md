# 検証ライブラリ概要
| ライブラリ名 | 特徴 | 主な用途 | 対応プラットフォーム | 
| --- | --- | --- |--- |
| AR Foundation | Unity公式のAR開発全般の統合フレームワーク。 | マーカー検出、平面検出、オブジェクトトラッキング。 | Android、iOS、OpenXR |
| OpenCV for Unity | 画像処理に特化したOpenCVをUnity用にラップ。 | マーカー検出、画像フィルター。 | Windows、Mac、Android、iOS、WebGL etc... |

# 検証詳細
## AR Foundation 5.1.6

### メリット
  - 開発コストが低く、マーカーを用意するだけでノーコードで検出できる
  - ユーザー側の操作が楽で、アプリ起動直後にそのままマーカーをカメラで移すだけでよい
### デメリット
  - 精度が微妙。端末のスペックにもよるが、マーカーがカメラに映ってから検出までにラグがある
  - エディタでの挙動確認ができず開発が手間
    - AR Foundation Remote 2.0で解決できる（後述）

### AR Foundation Remote 2.0とは
- 「AR Foundation」のエディタでの挙動確認を可能にするライブラリ
- 実機のカメラの通じてエディタに表示し、操作系の挙動確認もできる

#### 参考
- [AR Foundation Remote 2.0 (Asset Store)](https://assetstore.unity.com/packages/tools/utilities/ar-foundation-remote-2-0-201106?locale=ja-JP&srsltid=AfmBOoowxnIeUKkHIWwp2t6Dufa_hBsuTz4zRMJ7dOgNBRgnjYyUebQR)
- [【AR Foundation Remote 2.0】Unityエディタ上で実機デバッグする](https://michikoshibuya.com/ar_foundation_remote/)

### マーカー検出の実装手順
- AR用カメラをUnityのワールドに配置
- 検出用のマーカー準備してプロジェクトに設定
    - マーカー用の画像は正方形であればなんでもよい
- 検出時のロジックを実装

#### 参考
- [【AR Foundation】マーカーを使ったARを作る](https://nn-hokuson.hatenablog.com/entry/2020/11/09/133722)

### 詰まりポイント
- 検出用マーカーの見た目がシンプルすぎたり、設定した複数のマーカー同士の違いが無さすぎるとビルドが失敗する。</br>見た目が複雑な画像を用意したり、マーカーのまわりに余白を追加すると解決する。

#### 参考
  - [ARFoundationでArucoMarkerをマーカーに指定すると"Failed to get enough key points from target image"とエラーが出てビルドできない](https://qiita.com/COCA1NE/items/fd7b733f3cd76453226a)


## OpenCV for Unity
- 画像処理に特化したライブラリの「OpenCV」をUnityで利用できるようにしたもの
- AndroidとiOSはもちろん、WebGLとかにも対応してる

### メリット
- マーカー検出は「AR Foundation」よりも精度高め
- WebGL等の対応プラットフォームが多い

### デメリット
- 処理負荷が若干高めなので、低スペック端末は厳しいかも
- 手順が多く実装コストがやや高め
- マーカーから3D座標を求める場合、ユーザー側で事前に「キャリブレーション（後述）」という手順を踏む必要があり、不特定多数に向けたコンテンツには不向き

### キャリブレーション
- 撮影した画像の特徴からカメラ行列等の内部パラメータを算出する機能
- 算出したパラメータを使用することで、検出したマーカーの3D座標を求めることができる。2D座標だけでよければ不要
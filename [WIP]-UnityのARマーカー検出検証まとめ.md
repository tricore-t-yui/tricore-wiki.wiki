# 検証概要
## ライブラリ一覧
| ライブラリ名 | 特徴 | 主な用途 | 
| --- | --- | --- |
| AR Foundation | Unity公式のAR開発全般の統合フレームワーク。 | **画像マーカー（イメージトラッキング）**, 平面検出, オブジェクトトラッキング |
| OpenCV for Unity | 画像処理に特化したOpenCVをUnity用にラップ。 | **Arucoマーカー**, 画像フィルター、3D座標計測 |

## 検出方式・機能比較
| 項目 | AR Foundation | OpenCV for Unity |
| --- | --- | --- |
| マーカー画像 | 任意の画像を使える | 白黒の専用画像を使用 |
| ノーコード対応 | ◎ | × |
| ユーザー側の手軽さ | ◎ | △ |
| エディタデバッグ | △（専用アセットで対応可能）| ◎ |
対応プラットフォーム | Android / iOS / OpenXR | Windows / Mac / Android / iOS / WebGL etc... |

# 検証詳細
## AR Foundation 5.1.6

### メリット
- 開発コストが低く、プロジェクト設定だけで画像マーカー検出が可能（ノーコード対応）
- アプリ起動後、マーカーをカメラで写すだけで自動検出
- Unity公式サポートのためドキュメントが豊富

### デメリット
- 検出までのラグがあり、端末スペックに依存して精度が変動
- Unityエディタ上での動作確認ができず、ビルド→実機確認のサイクルが手間  
  ※「AR Foundation Remote 2.0」により一部解決可能（後述）

### AR Foundation Remote 2.0とは
- 実機のカメラ映像をUnityエディタへ送信し、エディタ上でAR挙動の確認が可能
- タッチやトラッキングのシミュレーションにも対応
- Asset Storeにて提供（有料）

### マーカー検出のざっくり実装手順
1. ARカメラ（AR Session Originなど）をワールドに配置
2. 検出対象となるマーカー画像を正方形で準備し、`ReferenceImageLibrary` に登録
3. イベント処理を `ARTrackedImageManager` 等に実装し、検出後の動作を記述

### 詰まりポイント
- 登録するマーカー画像がシンプルすぎる場合や、類似画像が多い場合は検出に失敗したり、アセット読み込み時にエラーが出ることがある  
  - 見た目が複雑な画像を用意する  
  - マーカーの周囲に余白を追加することで回避可能

### 参考リンク
- [【AR Foundation】マーカーを使ったARを作る](https://nn-hokuson.hatenablog.com/entry/2020/11/09/133722)
- [AR Foundation Remote 2.0 (Asset Store)](https://assetstore.unity.com/packages/tools/utilities/ar-foundation-remote-2-0-201106?locale=ja-JP)
- [【AR Foundation Remote 2.0】Unityエディタ上で実機デバッグする](https://michikoshibuya.com/ar_foundation_remote/)
- [“Failed to get enough key points from target image” エラー対処](https://qiita.com/COCA1NE/items/fd7b733f3cd76453226a)

## OpenCV for Unity
- 画像処理に特化したライブラリの「OpenCV」をUnityで利用できるようにしたもの
- AndroidとiOSはもちろん、WebGLとかにも対応してる

### メリット
- OpenCV本家のアルゴリズムを使用するため、検出精度が高い
- 姿勢推定（マーカーの3D位置・角度）の取得が可能
- WebGLなど多様なプラットフォームに対応

### デメリット
- 実装ステップが多く、Unity初心者にはややハードルが高い
- マーカーの3D座標取得には、**カメラキャリブレーション**が必要（後述）
- 処理負荷が高いため、低スペック端末ではパフォーマンス低下の可能性あり

### キャリブレーションとは
- 撮影画像からカメラの内部パラメータ（焦点距離、光軸位置など）を算出する工程
- 姿勢推定に必須。**2D画像上でのマーカー検出だけであれば不要**

### 対応マーカー形式
- `Aruco`マーカー（白黒のグリッド状の矩形）
- `ChArUco`（チェスボードとArucoを組み合わせた高精度トラッキング）

### マーカー検出のざっくり実装手順
1. チェスボード画像を複数撮影してカメラキャリブレーションを行い、内部パラメータを取得
2. 使用するArucoマーカー画像を作成・登録
3. `cv::aruco`モジュールを使って画像中からマーカーを検出
4. 内部パラメータを使って姿勢推定し、3D座標を計算
5. Unityのカメラやオブジェクトに座標を反映させて描画

### 詰まりポイント
- OpenCV 4.7.0以降で関数の仕様変更があり、古いチュートリアルがそのままでは使えないケースがある  
  - 特にAruco周辺のAPI（例：`cv::aruco::estimatePoseSingleMarkers`など）が非推奨化
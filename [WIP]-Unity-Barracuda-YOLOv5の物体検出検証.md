# 検証用プロジェクト
https://github.com/tr-t-mitsumaru/ar-sandbox.git

# ツール＆ライブラリ
- Unity 2022.3.60f1
- Barracuda 3.0.0 (com.unity.barracuda)
  - Unityで機械学習推論を扱えるようにするための公式パッケージ
  - YOLOv5のAIモデルをもとに推論し、カメラに映ってる物体を検出する
- YOLOv5
  - 物体検出に特化したAIモデル
  - YOLOv5用の学習済みモデルをBarracudaで使える形に変換するために使用する
- Docker
  - 学習済みモデル変換の際にPythonが必要なため、環境構築から変換までを一括で行うために使用する
- Python

# ざっくり手順
1. YOLOv5用の学習済みモデルをBarracudaで使える形に変換

# YOLOv5用の学習済みモデルをBarracudaで使える形に変換
公式から学習済みモデルをダウンロード

https://github.com/ultralytics/yolov5?tab=readme-ov-file#pretrained-checkpoints

性能ごとにいくつかあるので、いずれかをダウンロードする。性能が高いほど必要スペックも上がる。  
今回は「yolov5m.pt」を使用する。

自分で学習させることもできるようだが今回は割愛。

## 学習済みモデルをBarracudaで使える形に変換

https://github.com/tr-t-mitsumaru/ar-sandbox/tree/master/yolo-exporter  
このExporterをDockerで実行すれば変換まで一括でやってくれる。
- ymlファイルと同階層にmodelsフォルダを作成
- modelsフォルダにダウンロードしたptファイルを入れる
- batファイル実行

modelsフォルダに変換されたonnxファイルができる。

### 詰まった点
https://docs.ultralytics.com/modes/export/  
この公式ドキュメントに従えば変換自体はできるが、Barracuda側の仕様のせいでこのままでは使えない。  
Unityにインポートしたときにエラーでる。

https://symfoware.blog.fc2.com/blog-entry-2748.html  
この記事に従って、変換されたファイルに手を加える必要がある。  
記事はYOLO v8用のもの。


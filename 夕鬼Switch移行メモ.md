## MissingScript
- 画像のwindowを出して、クリックした先に無効なスクリプトがついているので右クリック→RemoveComponentで消す
![作業ブランチを作る](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createBranch.png)
## MissingMaterial
### 自動修正
- マテリアルが使っているシェーダーが古いだけの場合は、画像のツールで一発変換できる
![作業ブランチを作る](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createBranch.png)
### モデルのデフォルトマテリアルを再インポート
- fbxにくっついているマテリアルを利用している場合、シェーダーが古くなっているので画像の設定をしたあとfbxのReinportで治る
![作業ブランチを作る](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createBranch.png)
## ボリュームフォグ
- HxVolumetricFogはすべて使えなくなったので、疑似スポットライトのVolumetricLightBeamを使う
- ざっくりとしたプリセットは「Environments\Common\VolumeSpotLightBase.prefab」にプレハブで置いているので、それをもとに微調整してほしい
## 画面の暗さ
- スイッチ画面は結構暗めの模様
## リアルタイムライトの差異
- リアルタイムライトが軒並み明るくなってしまっている。機械的に下げるだけで対応はできそう
## ライトマップの違い
- ShadowMapではなくSubtractiveという設定が必要
- 見た目自体はそこまで変わらない
  - ベイク手順は後述
## カラーグレーディングLUT
- テクスチャを用いたカラーグレーディングにやり方を変える
  - 参考
- 現在テスト用にテクスチャverじゃないものを使っているが、画像のように差し替えを行う
![作業ブランチを作る](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createBranch.png)
## MeshBakerを利用したシェーダー統一
- シェーダーが統一されていないと、ドローコールが増えるので統一する
  - たまにUniversalRenderPipeline/LitがUniversalRenderPipeline/SimpleLitになっていたりするのでLitに統一
  - それ以外の良く知らないシェーダーが使われていたらひとまず由比に相談
- 画像の手順で余計なシェーダーが入っていないかを確認
![作業ブランチを作る](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createBranch.png)
## 極小ライトマップ設定
- ライトマップが設定されているものとされていないものが混ざると、ドローコールが増えることが確認された
  - 元々ライトマップが使われていないものも、ライトベイクをONにすることでドローコールを減らす
  - そのままオンにするとライトマップテクスチャが大きくなるし、個別設定が面倒なので画像のように自動ツールで補助
![作業ブランチを作る](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createBranch.png)
## 元々ベイクされていなかったオブジェクトのCastShadow
- Subtractiveでは動的オブジェクトのライトはベイクされた影に重ねて描画される
- 元々ベイクされていないシャドウをそれなりに配置していたが、見た目が変になるので敵等の動くオブジェクト以外のCastShadowを禁止する
- 画像の手順で自動化
- 動的影を生成するための間仕切りオブジェクトは非表示にする必要がある
![作業ブランチを作る](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createBranch.png)
## Bake
- Subtractiveでベイクをし直す必要がある
- LightingWindowとBakeryWindow両方で設定が必要。LightingWindowで設定を変えてからベイク
- ここまでに説明した極小ライトマップやCastShadow設定のオフを行ってからベイクを行う
![作業ブランチを作る](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createBranch.png)
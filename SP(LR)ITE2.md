# 新規シーンの追加方法
1. 以下のフォルダを丸ごと複製
   - `Assets/MyGameAssets/Scenes/Debug/SceneTemplateSet`
2. 複製したアセットをそれぞれリネームしつつ、以下のように配置（既存のStage01を参考に）
   - `TemplateRoot`: `Assets/MyGameAssets/Scenes/StageXX/StageXXRoot`
   - `TemplateChild`: `Assets/MyGameAssets/Scenes/StageXX/StageXXChild01`
   - `TemplateHx`: `Assets/MyGameAssets/GraphicPrefabAndResources/PostProcess/StageXX/StageXXChild01Hx`
   - `TemplateBeautify`: `Assets/MyGameAssets/GraphicPrefabAndResources/PostProcess/StageXX/StageXXChild01Beautify`
   
**※`StageXX`のXXはステージ数**

3. 複製したシーンをUnityに設定
   1. 「左上のメニューの`File/Build Profiles`」→「左メニューの`Scene List`」の順に移動
   2. `StageXXRoot`と`StageXXChild01`を`Scene List`の欄にドラッグ＆ドロップ
4. シーンの`StageXXRoot`を開き、`SceneRoot_TemplateRoot`のインスペクタを以下のように設定
   1. `Scene Root`→`Sub Scene List`→`Element 0`に`StageXXChild01`を設定（複製したシーン名）
   2. `Scene Root`→`First Sub Scene Name`に`StageXXChild01`を設定（複製したシーン名）
5. シーンの`StageXXChild01`を開き、`SubSceneRoot_TemplateChild`のインスペクタを以下のように設定
   1. `Sub Scene Root`→`Parent Scene Name`に`StageXXRoot`を設定（複製したシーン名）

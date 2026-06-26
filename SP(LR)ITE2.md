# 新規シーンの追加方法
1. 以下のフォルダを丸ごと複製
   - `Assets/MyGameAssets/Scenes/Debug/SceneTemplateSet`
2. 複製したアセットをそれぞれリネームしつつ、以下のように配置（既存のStage01を参考に）
   - `TemplateRoot`: `Assets/MyGameAssets/Scenes/StageXX/StageXXRoot`
   - `TemplateChild`: `Assets/MyGameAssets/Scenes/StageXX/StageXXChild01`
   - `TemplateHx`: `Assets/MyGameAssets/GraphicPrefabAndResources/PostProcess/StageXX/StageXXChild01Hx`
   - `TemplateBeautify`: `Assets/MyGameAssets/GraphicPrefabAndResources/PostProcess/StageXX/StageXXChild01Beautify`
3. 複製したシーンをUnityに設定
   1. 「左上のメニューの`File/Build Profiles`」→「左メニューの`Scene List`」の順に移動
   2. `StageXXRoot`と`StageXXChild01`を`Scene List`の欄にドラッグ＆ドロップ
4. `StageXXRoot`を開いて、以下のように設定
   1. 一番親の「SceneRoot_」

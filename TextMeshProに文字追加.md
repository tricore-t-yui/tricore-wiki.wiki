# 基本的なところ
- https://qiita.com/thorikawa/items/03b65b75fa9461b53efd

# 夕鬼で最適な設定
- FontSource:game-UDMincho-M
- FontSize: custom size 40
- Padding:3
- PackingMethod:Fast
- AtlasResolution: 2048 2048
- CharacterSet:Custom Character
-- 中身はここでつくる
-- シナリオ等全テキストをまとめたものを突っ込んで、重複文字を削除した結果に記号などを足したテキストファイルを作る
-- 記号が入った基本テキストファイルはこれ
- RenderMode:SDF16 (とりあえずちゃんと作れるかどうか試すにはSMOOTHを設定しておくと早い)
- Generate Font Atlas後にgame-UDMincho-M SDFを上書きして完了
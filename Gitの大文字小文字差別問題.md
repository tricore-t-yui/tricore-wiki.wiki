# なにこれ
* gitがファイルの大文字小文字を区別しなくなるので、誰かの大文字小文字ファイルリネームがほかの人に反映されない問題がでる
* インストール時に設定されているはずなのに吹き飛ぶ場合がある
* 全スタッフ手動で作業が必要
* **リポジトリごとに設定が必要**

# 対処方
1. SourceTreeでターミナルを開く
2. `git config core.ignorecase false`を入力
3. エンター（特に反応はないが大丈夫
![大文字小文字問題](https://github.com/tricore-t-yui/tricore-wiki/assets/47301503/2d726985-f0b3-4a65-a985-d688ae35344d)

# 設定の確認方法
1. SourceTreeでターミナルを開く
2. `git config -l --local |findstr core.ignorecase`で確認
3. `core.ignorecase=false`と出てきたら設定完了
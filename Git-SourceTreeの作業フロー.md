# Git+SourceTreeの作業フロー
1. [作業ブランチを作る](#anchor1)
2. [作業のキリのいいところでコミット&プッシュ](#anchor2)
3. [人に見てほしいタイミングでプルリク](#anchor3)
4. [masterに移動して、マージ確認](#anchor4)

# こんなときは
- [機能追加(バグ修正)しましたbyプログラマー](#anchor100)
- [マージしたらなんかエラーでた](#anchor101)
- [プッシュしようとしたら怒られた](#anchor102)
- [プルリクボタン出ない](#anchor103)
- [間違えてmasterで作業しちゃった](#anchor104)

<a id="anchor1"></a>
## 1.作業ブランチを作る
### ブランチ？
(https://backlog.com/ja/git-tutorial/stepup/01/)
### 作業開始時にmasterに移動する
![ブランチ移動](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/branchMove.png)
<a id="anchor1a"></a>
### masterから作業用ブランチを作る
![作業ブランチを作る](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createBranch.png)
- 基本的に作業者は`作業内容を英語`で名前を付けてください
  - 2バイト文字問題のバグが起こる
  - 英語でググる時間がもったいなければローマ字でも可
  - 人に伝わる名前にすること！yui1とかはダメ
- 例：ステージ02のナビメッシュ作るぞー→`CreateStage02Nav`

<a id="anchor2"></a>
## 2.作業のキリのいいところでコミット&プッシュ
### コミット？プッシュ？
- コミットはローカルでの作業記録、プッシュはサーバー(みんなの環境)への反映
### キリのいいところとは？
**一息ついたらコミット&プッシュ(理想は毎日)！**
  - 巻き戻りが一日で済む。ファイルが大量だとプッシュに失敗することがある。なので毎日コミット推奨。
  - 「人に確認してもらいたい時点」までが1作業
    - どこまでで確認してもらうか等は作業内容と状況によって違う
      - 1テクスチャ？マテリアルとモデル含めて全部？一部屋？ステージ全体？
    - 基本は自己判断で問題なし
### やりかた
#### コミットしたいものをインデックスに追加
![コミットしたいものをインデックスに追加](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/addIndex.png)
#### コメントいれてコミット&プッシュ
![コミット&プッシュ](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/commit.png)
- 人が見て何をしたか分かるコメントを
### それぞれのアイコンの意味
![アイコンの意味](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/fileChangeIcon.png)
- 「元々あったファイルを削除しました」という情報もコミットする必要があるのに注意
### 変更してしまったもの、いじった覚えのないものを元に戻したいとき
![破棄](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/revert.png)
- 消えてしまったものも元に戻せる
- 管理外のファイルは消すだけ
- 「削除」と「破棄」は別物！
  - すでに管理されているファイルを削除する場合、「削除したという情報」をコミットしなければならない

<a id="anchor3"></a>
## 3.人に見てほしいタイミングでプルリク
### リモートを見る
<a id="anchor3a"></a>
![リモート](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/remote.png)
### GitHub上で「Compare & pull request」ボタン押してプルリク作成
![プルリクボタン](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createPR1.png)
![プルリク作成](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/createPR2.png)
- あとはプログラマーのマージを待つ
- すぐにマージされなかったら直接「マージせいや！」と言ってください

<a id="anchor4"></a>
## 4.masterに移動して、マージ確認
### masterに移動
- [ローカルのmasterをダブルクリック](#anchor1a)
### プル
![プル](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/pull.png)

### ローカルのブランチ削除
- [masterに移動](#anchor1a)
- SourceTree上で「右クリック→(ブランチ名)を削除」
![削除](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/delBranch.png)
  
  
<a id="anchor100"></a>
## 機能追加(バグ修正)しましたbyプログラマー
### まず現状をコミット&プッシュ
[コミット&プッシュ](#anchor2)
### masterに移動
[masterをダブルクリック](#anchor1a)
### 作業ブランチに戻る
[作業ブランチをダブルクリック](#anchor4)
### masterをマージ
- 右クリックしてマージ
![マージ](https://github.com/tricore-t-yui/tricore-wiki/blob/master/picture/github/merge.png)

<a id="anchor101"></a>
## マージしたらなんかエラーでた
### コンフリクト
- 作業ツリーにビックリマークのアイコンが見えたらこれ
- 自分の修正したファイルを他の人もいじっているのが原因
 - ビックリマークが出ているファイルがお互いいじっているファイル
 - どっちの修正を生かす決めるので直ちに報告

<a id="anchor102"></a>
## プッシュしようとしたら怒られた
### GitHubにログインしていない
- [リモートボタンを押して](#anchor3a)、Githubのページを見てログインしなおしてください
- これ以外が原因だったらプログラマーに相談

### ファイルがでかすぎる
- こまめにコミット&プッシュしなかったのが原因
- コミットをキャンセルして分割してコミットしなおす必要がある
- プログラマーに相談してください

<a id="anchor103"></a>
## プルリクボタン出ない
- [ログインしなおしてください](#anchor3a)

<a id="ancho104"></a>
## 間違えてmasterで作業しちゃった
  - すぐにプログラマに報告
    - 他の人に影響ある状態での更新かどうかによって、作業が変わる
    - コマンド叩くことになるし、失敗したら作業内容消えるのでプログラマ任せが吉

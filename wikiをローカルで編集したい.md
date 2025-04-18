# 概要

できます。

GitHubのwikiも内部的にはリポジトリ（プロジェクト自体のリポジトリとは別）なので、クローンすれば、通常のプロジェクト同様にローカル上で作業することが可能です。

また、リポジトリなので当然ブランチ運用も可能です。  
GitHub上では、masterブランチの内容が表示されているので、作業ブランチで編集を行い、完成した時点でwikiに反映（masterにマージ）することも可能です。

# セットアップ

## wikiをクローンする

<img src="Contents/wiki_clone/clone.png" width="">

wikiのサイドメニュー下にリポジトリのリンクが表示されているので、こちらからクローンできます。

## 編集で扱うツールの導入

マークダウン（xxx.md）が扱えるツールであれば何でもよいですが、ここでは**Visual Studio Code**（以下VSCode）を例に説明します。

[こちら](https://azure.microsoft.com/ja-jp/products/visual-studio-code)からVSCodeをインストールできます。

導入が完了したら、拡張子が.mdのテキストファイルを作成し、VSCodeで開けば編集できます。  
あとは、通常のプロジェクトと同様に作業し、masterにプッシュすればwikiに反映されます。

# wikiの見た目を横に表示しながら編集したい

<img src="Contents/wiki_clone/preview.png" width="">

開いたファイルのタブをクリックし、**Open Preview**でプレビューを横に表示できます。
複数のwiki（ファイル）を編集している場合、表示しているwikiを切り替えれば、プレビューもそれに合わせて表示されます。

<img src="Contents/wiki_clone/preview2.PNG" width="">

# wikiのリポジトリに画像を追加して表示する
`<img src="aaa/bbb.png" width="100">`
リポジトリのルートフォルダからの相対パスを入力する。
widthは画像の横幅を指定する。空白で元サイズ。

# その他補足
- githubでは、`[[wikiをローカルで編集したい|wikiをローカルで編集したい]]`と書くことで他のwikiへ飛べるようになるが、当然github独自の機能なので、コードエディタのプレビューには表示されない。

- [こういった](https://marketplace.visualstudio.com/items/?itemName=bierner.markdown-preview-github-styles)拡張機能を入れれば、プレビュー画面でもgithubと同じ見た目で確認できるようになる。
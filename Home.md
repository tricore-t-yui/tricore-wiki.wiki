# wikiの書き方
- wikiもreadme.mdも、マークダウン記法で記入できます
- [くわしくはここ](https://qiita.com/tbpgr/items/989c6badefff69377da7)

# プロジェクト別ページ
- [夕鬼](https://github.com/tricore-t-yui/tricore-wiki/wiki/%E5%A4%95%E9%AC%BCWiki)
- [SP(L/R)ITE](https://github.com/tricore-t-yui/tricore-wiki/wiki/SPLRITE)
- [Somebody's Sumday](https://github.com/tricore-t-yui/tricore-wiki/wiki/Somebody's-Someday)

# 共通開発ルール
- [C#コーディングルール](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E9%96%8B%E7%99%BA%E6%99%82%E3%81%AEC%23%E3%82%B3%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%AB)
- [Githubでのプルリクエストとブランチ分けのルール](https://github.com/tricore-t-yui/tricore-wiki/wiki/Github%E3%81%A7%E3%81%AE%E3%83%97%E3%83%AB%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%A8%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E5%88%86%E3%81%91%E3%83%AB%E3%83%BC%E3%83%AB)
- [フォルダ分けルール](https://github.com/tricore-t-yui/tricore-wiki/wiki/%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E5%88%86%E3%81%91%E3%83%AB%E3%83%BC%E3%83%AB)
  - [Unityフォルダ分けルール](https://github.com/tricore-t-yui/tricore-wiki/wiki/UnityProject%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E5%88%86%E3%81%91%E3%83%AB%E3%83%BC%E3%83%AB)
- [コードエディタ設定](https://github.com/tricore-t-yui/tricore-wiki/wiki/%E3%82%B3%E3%83%BC%E3%83%89%E3%82%A8%E3%83%87%E3%82%A3%E3%82%BF%E8%A8%AD%E5%AE%9A)
- [gitの大文字小文字問題](https://github.com/tricore-t-yui/tricore-wiki/wiki/Git%E3%81%AE%E5%A4%A7%E6%96%87%E5%AD%97%E5%B0%8F%E6%96%87%E5%AD%97%E5%B7%AE%E5%88%A5%E5%95%8F%E9%A1%8C)
- Redmine運用ルール (未作成)
- 週定例 (未作成)
- 月末定例 (未作成)

# Unityツール説明
- [TextMeshProに文字追加](https://github.com/tricore-t-yui/tricore-wiki/wiki/TextMeshPro%E3%81%AB%E6%96%87%E5%AD%97%E8%BF%BD%E5%8A%A0)
- [モックに入れているアセットの説明](https://github.com/tricore-t-yui/tricore-wiki/wiki/%E3%83%A2%E3%83%83%E3%82%AF%E3%81%AB%E5%85%A5%E3%82%8C%E3%81%A6%E3%81%84%E3%82%8B%E3%82%A2%E3%82%BB%E3%83%83%E3%83%88%E3%81%AE%E8%AA%AC%E6%98%8E)
- [Unityエディタ拡張説明](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity%E3%82%A8%E3%83%87%E3%82%A3%E3%82%BF%E6%8B%A1%E5%BC%B5)
- [Odin機能まとめ(プログラマ向け)](https://github.com/tricore-t-yui/tricore-wiki/wiki/Odin%E6%A9%9F%E8%83%BD%E3%81%BE%E3%81%A8%E3%82%81#%E6%89%8B%E8%BB%BD%E3%81%AB%E3%83%9C%E3%82%BF%E3%83%B3%E3%82%92%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B)
- [Asset Bundle](https://github.com/tricore-t-yui/tricore-wiki/wiki/Asset-Bundle)
- [[Unity Gaming Service|Unity Gaming Service]]
   - [[Cloud Content Delivery|Cloud Content Delivery]]
- [[Addressable Asset System|Addressable Asset System]]
- [[UI基盤使い方|UI基盤使い方]]

# ツール説明
## Excel
- 仕様書
- 基本的にプランナーが扱う。複数人で編集しない
- Googleドライブへの配置禁止Gitローカルリポジトリのdocフォルダに移動する
- 閲覧だけアカウントに固定額かかるのがもったいないので、表示崩れないエクセル閲覧ソフトを探す
  - [みつけた](https://www.kingsoft.jp/office/spreadsheets)。閲覧だけなら無料

## Googleドライブ
- ゲームに使用せず、バージョン管理しないファイルまたは外部作業者のデータを配置する
  - 例：日浦さんのfbx、夕鬼公式サイト素材、資料、パブテキスト等
  - スプレッドシートは更新頻度が高く、ウェブ上で確認できることが望ましいコンテンツを載せる
   - 現状はトライコア全体スケジュールのみ

## Github
- tricore-名前頭文字-苗字ローマ字（例:tricore-t-yui）でアカウント作る
- ゲーム用リポジトリとwiki用リポジトリを分ける
  - プロジェクト一個かつ最初の運用なので、のちにそのまま全体ルールとなる可能性が高いため
  - [Wiki用リポジトリはここ](https://github.com/tricore-t-yui/tricore-wiki/wiki)
  - [夕鬼用リポジトリはここ](https://github.com/tricore-t-yui/yuoni)
- 全職種git使います
- 仕様書はゲーム用リポジトリdocフォルダ、ゲームプロジェクトはclientフォルダに格納
  - mayaファイルやpsdファイルはデザイナー共用外付けHDDにバックアップします
   - firestorageの利用も検討
- [[wikiをローカルで編集したい|wikiをローカルで編集したい]]

## Redmine
- タスク粒度は運用しながら確定していく
  - モック版で練習がてら使うのはいいですが、プロジェクトを分けたうえで、時間をかけない（締め設定しないとか

## TricoreSlackApp (フリーザ様)
- Webサービスやアドレスが多岐にわたるので、フル活用したい
- プロジェクトのことは基本的にフリーザ様に聞けば何とかなるようにする

## SourceTree
- プログラマーはFork等別のツールを使ってもよい

# 社内インフラ
社内で運用中のサービスと関連するアカウント等の情報は[ここ](https://docs.google.com/spreadsheets/d/1MvagCzarcjsTf_QDVehZxGjmjPgNTbfEheEZCyG3zwg/edit?usp=sharing)を確認する。

## 主要サービス
- [Redmine](https://redmine.tri-core.co.jp/)
- [GitLab](https://gitlab.tri-core.co.jp/users/sign_in)（[使い方など](https://github.com/tricore-t-yui/tricore-wiki/wiki/GitLab%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)）
- [社内のファイル共有](https://github.com/tricore-t-yui/tricore-wiki/wiki/%E8%87%AA%E7%A4%BE%E7%94%A8%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)

社外からサービスにアクセスしたい人は[こちら](https://github.com/tricore-t-yui/tricore-wiki/wiki/VPN%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)  

何か問題があれば三丸まで。

## インフラ管理者向け

- [管理者向けの共有事項まとめ](https://github.com/tricore-t-yui/tricore-wiki/wiki/%E7%A4%BE%E5%86%85%E3%82%A4%E3%83%B3%E3%83%95%E3%83%A9%E7%AE%A1%E7%90%86%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E5%85%B1%E6%9C%89%E4%BA%8B%E9%A0%85%E3%81%BE%E3%81%A8%E3%82%81)
- [共有資料](https://drive.google.com/drive/folders/1H7nxypBY7J3YkXC8AvBX17FjYoK90WLB?usp=sharing)

# 検証系
- [UE4検証](https://github.com/tricore-t-yui/tricore-wiki/wiki/UE4%E6%A4%9C%E8%A8%BC)  
- [Hololens2-VIVE案件の引継ぎ資料](https://github.com/tricore-t-yui/tricore-wiki/wiki/Hololens2-VIVE%E6%A1%88%E4%BB%B6%E3%81%AE%E5%BC%95%E7%B6%99%E3%81%8E%E8%B3%87%E6%96%99)
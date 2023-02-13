# 概要

Unity公式のクラウド上でアセットを管理できるサービスCloud Content Delivery（CCD）についてまとめております。

- [トップページ](https://unity.com/ja/products/cloud-content-delivery)
   - ここからフリートライアルを開始できる（支払い情報登録は必須）
- [Unity公式の解説動画（日本語）](https://www.youtube.com/watch?v=M1rTFTfJMlI)

## 管理画面のメニューについて

<img src="Contents/UGS/admin_sidemenu.PNG" >

|  名前  |  説明  |
| ---- | ---- |
|  Usage Overview  |  使用率を確認する |
|  API Key  |  認証に必要なAPIキーの確認や更新を行います。</br>APIやコマンドラインツールからCCDの操作を行う場合に使用します。<br/>APIキーはユーザーごとに異なり、プロジェクトやEnvironment（環境）ごとのアクセス権が適用されます。（詳細は「[Unity Gaming Serviceの仕様](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity-Gaming-Service)」を参照）  |
|  Download CLI  |  クライアントからCCDの各種操作が行える、コマンドラインツールをダウンロードする</br>TODO：コマンドラインツールについてまとめる。  |
|  Buckets  |  アセットを格納するバケットに関する設定を行います。  |

# 用語について

### Bucket - バケット

アセットがまとまった箱のようなもの。  
iosやandroidなど、プラットフォームごとに分けるイメージ。  
開発用や本番用などの環境ごとの分類は、Unity Gaming Service側のEnvironment（環境）で分けるイメージかと思われる。詳細は「[Unity Gaming Serviceの仕様](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity-Gaming-Service)」を参照）

## Entry - エントリ

アップロードされたアセットのファイルごとの単位のこと。

## Release - リリース

その時点でのバケット内にまとめられたエントリ群（アセット群）の状態を記録したもの。  
アセットをビルド＆アップロードし、バケットが更新されるたびに作成するようなイメージ。  
ゲーム側でアセットのダウンロードを行う場合も、基本的には「このバケットのこのリリースをダウンロードする」といった感じで行う。

## Badge - バッジ

gitのタグのようなイメージ。  
ゲーム側でアセットをダウンロードする際には、基本的にはバケットの最新のリリースをダウンロードするが、作成したこのバッジを任意のリリースに貼り付けることで、「バケットのこのバッジが付いたリリースをダウンロードする」というような指定が可能となる。  
デフォルトで「latest」というバッジが用意されているが、これはバケット内で最後に作られた最新のリリースを指しており、削除や編集はできない。

## Promote - プロモート

バケット内の任意のリリースを別のバケットに移動すること。  
例：v2.0.0の開発が完了したから、開発用バケットでv2.0.0のリリースを作成して、QA検証用バケットにプロモートしよう、といった感じ。

# バケットの新規追加

「Create Bucket」からバケットを追加できます。

<img src="Contents/UGS/backet_create1.PNG" width="500">

- Bucket Name : バケット名
- Description : バケットの説明

## Bucket write conditions

バケットの種類を設定します。

### Open to all

アセットの追加や更新などが自由に行えるバケット。  
ビルドのたびに頻繁にアセットが更新される開発用のバケットはこの設定で良いかと思われる。

### Promotion only

別バケットでリリースをプロモートすることでしか、アセットを更新できないバケット。  
QA検証用や本番用のバケットはこの設定にしておき、開発用のバケットでプロモートした（移動した）リリース（アセット群）のみで更新するようなルールを設けるのが良さそう。

## Bucket Privacy

バケットごとのアクセス権限を詳細に設定できるようだが、詳細は不明。  
TODO : のちほど調べてまとめる。

## Choose which Environments to create in

<img src="Contents/UGS/backet_create2.PNG" width="600">

現在選択中のEnvironment（環境）に加えて、複数の環境に同一のバケットを一度に作ることができる。  
先述のバケットの設定も環境ごとに設定できる。



# 既存バケットの管理

<img src="Contents/UGS/bucket_manage.PNG" width="">

|  名前  |  説明  |
| ---- | ---- |
|  LATEST  |  バケット内のエントリ（アセット）の管理を行います。  |
|  RELEASE  |  バケット内で作成したリリースの管理を行います。  |
|  BADGES  |  アセット内のバッジの管理を行います。  |
|  SETTINGS  |  バケットに関する基本設定を行います。  |

## バケット内のエントリ（アセットの管理）

<img src="Contents/UGS/bucket_manage_entries.PNG" width="">

### CURRENT ENTRIES

現在、バケットに入っているエントリに関する確認や設定を行います。  
「Remove All Entries」でバケット内のすべてのエントリを削除します。

<img src="Contents/UGS/bucket_manage_entries2.PNG" width="">

- Download File : エントリに紐づいているアセットのファイルをダウンロードします。
- Update File : エントリに紐づいているアセットのファイルを更新します。

**エントリ単体を削除することはできない。**

#### エントリの仕様についての補足

<img src="Contents/UGS/bucket_entries_info.PNG" width="400">

エントリには、IDやバージョンなどの情報があり、それにアセットのファイルが紐づいているようなイメージです。　　
そのため、ここでは詳細は省きますが、API経由でアセットをアップロードする場合は、一度アセットの数だけエントリを作成し、そのエントリの情報を使用して、ファイルをアップロードするような流れとなります。

### UPLOAD CONTENT 

アセットのアップロードについては情報量が多いため、こちらのwikiにまとめております。

- [[アセットのアップロード|CCD_アセットのアップロード]]

## バケットのリリースを作成する

ゲーム側でのアセットのダウンロードは、リリース単位で行われるため、アセットをアップロードしたあとは、リリースを作成する必要がある。  
アセットのビルド＆アップロードを自動化するなら、このリリース作成も含めて自動化するのが良いと思われる。

<img src="Contents/UGS/backet_create_release1.PNG" width="400">

アセットをアップロードすると、このような表示がでるので、「Create Release」からリリースを作成する。

<img src="Contents/UGS/backet_create_release2.PNG" width="400">

リリースノートを設定する。

<img src="Contents/UGS/backet_create_release3.PNG" width="400">

リリースに貼り付けるバッジを設定できる。後からでも設定可能。  \
「lasted」は最新のリリースを意味するので、自動的に設定される。

## 作成したリリースを別のバケットにプロモートする（移動する）

<img src="Contents/UGS/bucket_release_promote1.PNG" width="400">

- Target Environment : 移動先のバケットが属するEnvironment（環境）
- Target Bucket : 移動先のバケット
- Release Note : リリースノート

<img src="Contents/UGS/backet_create_release3.PNG" width="400">

移動したリリースに貼り付けるバッジを設定する。  
あとから設定することも可能だが、この段階で設定する場合は、移動先のバケットで事前にバッジを作成しておく必要がある。
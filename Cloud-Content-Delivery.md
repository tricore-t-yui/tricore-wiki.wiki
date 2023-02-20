# 概要

Unity公式のクラウド上でアセットを管理できるサービスCloud Content Delivery（CCD）についてまとめております。
CCDはUnityゲーミングサービス（UGS）の様々なサービスのひとつです。  
そのため、こちらをご確認いただく前に、事前に[[UGS側の設定|Unity Gaming Service]]を設定を完了させておく必要がございます。

- [トップページ](https://unity.com/ja/products/cloud-content-delivery)
   - ここからフリートライアルを開始できる（支払い情報登録は必須）
- [Unity公式の解説動画（日本語）](https://www.youtube.com/watch?v=M1rTFTfJMlI)

## 管理画面のメニューについて

<img src="Contents/UGS/admin_sidemenu.PNG" >

|  名前  |  説明  |
| ---- | ---- |
|  Usage Overview  |  使用率を確認する |
|  API Key  |  認証に必要なAPIキーの確認や更新を行います。</br>APIやコマンドラインツールからCCDの操作を行う場合に使用しますが、それらを使用しないのであれば不要です。  |
|  Download CLI  |  クライアントからCCDの各種操作が行える、コマンドラインツールをダウンロードします。 |
|  Buckets  |  アセットを格納するバケットに関する設定を行います。  |

# 用語について

## Bucket - バケット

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
デフォルトで「latest」というバッジが用意されているが、これはバケット内で最後に作られた最新のリリースを指しており、リリース作成時に自動で付与される。  
つまり、latestのバッジが付いたリリースをダウンロードするような設定にしていれば、常にバケット内の最新のリリースをダウンロードすることになる。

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

別のバケットからリリースをプロモートしてくることでしか更新できないバケット。  
QA検証用や本番用のバケットはこの設定にしておき、開発用のバケットからプロモートしてきたリリースのみで更新するようなルールを設けるのが良さそう。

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
|  RELEASE  |  バケット内で作成したリリースの管理を行います。</br>作成した任意のバッジをリリースに貼り付ける場合も、ここで設定します。  |
|  BADGES  |  バケット内のバッジの管理を行います。</br>バッジを作成する際のの名前に「v2.0.0」のようにバージョンを名前として設定したい場合がありそうですが、「.」が使えないため別の記号に置き換える必要があります。（例：v2_0_0）  |
|  SETTINGS  |  バケットに関する基本設定を行います。  |

## バケット内のエントリ（アセットの管理）

### 新規アセットの追加

「Uploading Instructions」からアセットの追加が行えます。  
追加方法は主に三種類です。

- Upload using the dashboard
   - この管理画面から直接アセットをアップロードします。
- Upload to this bucket using the Command Line Interface (CLI) tool
   - 専用のコマンドラインツールを使用してアップロードします。
- Upload content using the API
   - 公式が公開している[SwaggerのAPI](https://content-api.cloud.unity3d.com/doc?_ga=2.22235832.208525310.1676857642-1479095699.1675140826&_gac=1.161138511.1676427395.CjwKCAiA_6yfBhBNEiwAkmXy51RHnHRaw5kmWlKuV7dT4MARsMIq4STeMSC1OcUfVtYt-ZsbNMav-xoCTa0QAvD_BwE)を使用してアップロードします。

詳細については、[[こちら|CCD_アセットのアップロード]]のwikiをご確認ください。

### 既存アセットの管理

<img src="Contents/UGS/bucket_manage_entries.PNG" width="">

「CURRENT ENTRIES」からバケットに入っているエントリに関する確認や設定を行います。  
「Remove All Entries」でバケット内のすべてのエントリを削除します。

<img src="Contents/UGS/bucket_manage_entries2.PNG" width="">

- Download File : エントリに紐づいているアセットのファイルをダウンロードします。
- Update File : エントリに紐づいているアセットのファイルを更新します。

※管理画面から直接アセットを更新する場合、CCDの仕様上エントリ単体を削除することはできないので、アセットの入れ替えを行う場合は、「Update File」からアセット単体を更新するか、「Remove All Entries」から一度全て削除する場合がございます。

#### エントリの仕様についての補足

<img src="Contents/UGS/bucket_entries_info.PNG" width="400">

エントリには、IDやバージョンなどの情報があり、それにアセットのファイルが紐づいているようなイメージです。そのため、ここでは詳細は省きますが、API経由でアセットをアップロードする場合は、一度アセットの数だけエントリを作成し、そのエントリの情報を使用して、ファイルをアップロードして紐づけるような流れとなります。

## バケットのリリースを作成する

ゲーム側でのアセットのダウンロードは、リリース単位で行われるため、アセットをアップロードしたあとは、リリースを作成する必要がある。  
アセットのビルド＆アップロードを自動化するなら、このリリース作成も含めて自動化するのが良いと思われる。  
（Addressablesを使用していれば、リリースの作成まで自動で行ってくれます）

<img src="Contents/UGS/backet_create_release1.PNG" width="400">

アセットをアップロードすると、このような表示がでるので、「Create Release」からリリースを作成する。

<img src="Contents/UGS/backet_create_release2.PNG" width="400">

リリースノートを設定する。

<img src="Contents/UGS/backet_create_release3.PNG" width="400">

リリースに貼り付けるバッジを設定できる。後からでも設定可能。  \
「lasted」は最新のリリースを意味するので、自動的に設定される。

## 作成したリリースを別のバケットにプロモートする（移動する）

開発がひと段落つき、開発環境のアセットを本番に反映させたい場合は、このプロモートの仕組みを使うとよいです。  
バケット内の特定のリリースを別のバケットに移動することができます。

<img src="Contents/UGS/bucket_release_promote1.PNG" width="400">

- Target Environment : 移動先のバケットが属するEnvironment（環境）
- Target Bucket : 移動先のバケット
- Release Note : リリースノート

<img src="Contents/UGS/backet_create_release3.PNG" width="400">

移動したリリースに貼り付けるバッジを設定する。  
あとから設定することも可能だが、この段階で設定する場合は、移動先のバケットで事前にバッジを作成しておく必要がある。
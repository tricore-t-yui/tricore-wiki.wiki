# 概要

Cloud Content Delivery(CCD)のアセットのアップロードについて、まとめております。  
CCDのその他の内容については、[[こちら|Cloud Content Delivery]]をご確認ください。


# 管理画面から

<img src="Contents/UGS/upload_admin.PNG" width="">

ブラウザからエクスプローラーを開いてアセット単体を選択するか、もしくはアセットが入っているフォルダをドラッグ＆ドロップすることでまとめて追加できます。

## それぞれのチェック項目について

### Delete entries which are currently in your bucket, but not part of this upload.

既にバケット内にあるアセットのうち、今回アップロードするアセットに含まれていないものは自動的に削除してくれます。  

つまり、今後アップロードする際も、このチェックをオンにして、アセットが入ったフォルダごとアップロードするようにルールづけてしまえば、フォルダとバケットの内容を完全に同期することができます。

### Automatically create release after the upload.

アップロード後に自動でリリースを作成してくれます。基本オンで問題ないと思います。

# コマンドラインから

※コマンドラインツールのダウンロードとAPIキーの確認については[[概要|Cloud Content Delivery]]を参照

コマンドラインに関する公式リファレンスは[こちら](https://docs.unity.com/ccd/UnityCCDCLIWalkthrough.html?_ga=2.86747675.208525310.1676857642-1479095699.1675140826&_gac=1.79874661.1676427395.CjwKCAiA_6yfBhBNEiwAkmXy51RHnHRaw5kmWlKuV7dT4MARsMIq4STeMSC1OcUfVtYt-ZsbNMav-xoCTa0QAvD_BwE)

### 1. コマンドラインでAPIキーで認証してCCDへのアクセスを可能にする

```
auth login <APIキー>
```
`Login successful.`とでたら成功

### 2. バケットがあるEnvironment（環境）を選択する

```
config set environment <環境のID> --project=<プロジェクトのID>
```

### 2. アップロードするバケットに切り替える

```
config set bucket <バケットのID>
```
`Successfully switched to bucket <バケットのID>`とでたら成功

### 3. バケットにアセットをアップロードする

```
entries sync <アセットのパス（フォルダ可）>
```
`Complete!`とでたら成功  
パスにフォルダを指定して、まとめてアップロードすることも可能

### 4. リリースを作成する

```
releases create
```

### 5. 終わったらログアウトする

```
auth logout <APIキー>
```

#### 挙動についての補足

この方法でアップロードした場合、アップロードしたアセットと同名のものが既にバケット内にある場合は置き換えられます。  
また、今回アップロードに含まれなかったアセットがバケットのほうにある場合は、削除されずに残り続けます。

# SwaggerのAPIから

https://content-api.cloud.unity3d.com/doc/

少し複雑なので、詳細についてはひとまず割愛（TODO : APIでの対応が必要そうならまとめる）
# 管理画面から

<img src="Contents/UGS/upload_admin.PNG" width="500">

# コマンドラインから

※コマンドラインツールのダウンロードとAPIキーの確認については[[概要|Cloud Content Delivery]]を参照

### 1. コマンドラインでAPIキーで認証してCCDへのアクセスを可能にする

```
auth login <APIキー>
```
`Login successful.`とでたら成功

### 2. アップロードするバケットに切り替える

```
config set bucket <バケットのID>
```
`Successfully switched to bucket <バケットのID>`とでたら成功

### 3. バケットにアセットをアップロードする

```
entries sync <アセットのパス>
```
`Complete!`とでたら成功  
パスにフォルダを指定して、まとめてアップロードすることも可能

# APIから

少し複雑なので、詳細についてはひとまず割愛（TODO : APIでの対応が必要そうならまとめる）

簡単にまとめると
1. アップロードに必要な情報をまとめたHTTPリクエストを投げる（POSTする）
2. 帰ってきたレスポンスをもとに、再度HTTPリクエストを投げて、アップロードする

というような流れになるとのこと。  
一部省略していますが、対応する場合は、恐らく以下のようなリクエスト用の関数を作って投げることになるかと思います。
```cs
public async Task<HttpResponseMessage> HttpRequest(string api, object postData = null)
{
    HttpContent content = null;
    if (postData != null)
        content = new ByteArrayContent(MessagePack.MessagePackSerializer.Serialize(postData));

    var request = new HttpRequestMessage(HttpMethod.Post, api);
    request.Content = content;

    using (var client = new HttpClient())
    {
        var response = await client.SendAsync(request);
        return response;
    }
}
```
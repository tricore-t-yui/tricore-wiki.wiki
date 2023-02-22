# 概要

Unityでアセットを管理できる**Addressable Asset System（以下Addressables）** についてまとめております。

Addressablesを**Cloud Content Delivery（以下CCD）** と合わせて使用する場合は、事前に下記wikiをご確認いただき、設定を済ませておく必要がございます。

- [[Unity Gaming Service|Unity Gaming Service]]
- [[Cloud Content Delivery|Cloud Content Delivery]]

## CCDと合わせて使う場合のAddressablesのバージョンについて

Addressables単体であれば、Package Managerの最新バージョンを扱う形で問題ありませんが、CCDと合わせて使うのであれば注意が必要です。

その場合、Addressablesの追加パッケージとして、CCD Managementというパッケージをインポートする必要がございますが、互いに連動するような仕組みになっているため、互いが問題なく動作する最適なバージョンでないと、予期せぬ不具合が発生する恐れがございます。（特にUnityからアセットをアップロードする場合）

[こちら](https://docs.unity.com/ccd/en/manual/UnityCCDManagementSDK#Installation_with_Addressables)の公式ドキュメントにも記載の下記バージョンの組み合わせで、正しく動作することを確認いたしました。

- **Addressables : ver 1.20.3**
- **CCD Management : ver 2.1.0**

## バージョン指定でパッケージをインポートする

### Addressables
- Package Managerを開き、左上の＋ボタンから「Add package by Name...」を選択します。
- Nameに「com.unity.addressables」、Versionにバージョンをそれぞれ指定してAddを押します。

インポートが完了したら、Window/Asset Management/Addresaables/Groupからウィンドウを開き、「Create Addressables Settings」を押すと、Addressablesに関するファイルが自動生成されて初期設定が完了します。

### CCD Management

- Window/Asset Management/Addresaables/Settingsから、Addressablesの設定画面を開きます。
- インスペクタの一番下のほうの「Enable Experimental CCD Features」を押して、追加パッケージのCCD Managementをインポートします。
- インポートが完了すると、Package ManagerにCCD Managementを確認できますが、バージョンがv2.1.0でなければ、Addressablesと同様の方法でインポートしなおします。

## Addressablesの各機能について

<img src="Contents/Addressables/addressables_menu.png" width="">

|  名前  |  説明  |
| ---- | ---- |
| Group | バンドルのグループの設定やアセットのグループへの追加を行います |
| Settings | Addressables全体の共通設定を行います。 |
| Profiles | ビルドの保存先やアップロード先のパスの設定を行います。 |
| Event Viewer | Addressablesを通してロードしたアセットの参照カウントの状態を確認できる</br>TODO：詳細について調べてまとめる |
| Analyze | アセットの依存関係を確認できる</br>TODO：詳細について調べてまとめる |
| Hosting | ローカル上にサーバーを構築し、あたかもサーバーからアセットをダウンロードしているかのようにシミュレートすることが可能</br>TODO：詳細について調べてまとめる |

# グループを設定する

<img src="Contents/Addressables/addressables_group1.PNG" width="">

バンドル化するアセットのグループの設定を行います。  
「New」からグループを作成でき、そこにアセットをドラッグ＆ドロップで追加できます。  
フォルダごとまとめて追加することも可能です。  
ビルドを行うと、このグループごとにバンドルのファイルを生成されます。  
各グループをクリックすると、インスペクタからアセットに関する設定がグループごとに行えます。

また、グループ内のアセット一覧に「Labels」の項目がありますが、アセットに任意のラベルを指定することができます。  
アセットのダウンロードを行う際に、任意のラベルが付いたアセットを一括でダウンロードすることができます。

# プロファイルを設定する

アセットのビルドの保存先やアップロード先のURLを設定します。

<img src="Contents/Addressables/addressables_profiles1.png" width="">

## Profile

新しくプロファイルを追加します。  
「Default」というプロファイルが用意されており、その設定をもとに新しく追加されます。

## Variable

上記画像の「BuildTarget」にあたる部分のパラメータを新しく追加することが可能です。  
URLやパスの文字列を動的に切り替えるために使用します。

たとえば、ProjectIDという名のVariableを作成し、保存先のパスを
```
ServerData/AssetBundle/[ProjectID]
```
のように設定したとして、作成したVariableに「12345」という値を設定した場合は
```
ServerData/AssetBundle/12345
```
と解釈されます。

また、作成したVariableをカッコで囲み
```
[UnityEditor.EditorUserBuildSettings.activeBuildTarget]
```
というように、変数名を指定することができ、変数の中の値に置き換えられます。

さらに、カッコには『 [ ] 』と『 { } 』の２種類を指定できますが、これらは実際に中の値に置き換えられるタイミングに違いがあり、前者はアセットのビルドを行うとき、後者はゲーム実行時に置き換わります。

当然、置き換わるタイミングで指定された変数に値が入っていることが保証されている必要があります。

[参考](https://docs.unity3d.com/Packages/com.unity.addressables@1.6/manual/AddressableAssetsProfiles.html)
 
## Build and Load Path Variables

上記画像の「Remote」にあたる部分のパラメータを追加します。

- xxx.BuildPath
   - ビルドしたときの保存先のパス
- xxx.LoadPath
   - バンドルをダウンロードするときのURLを設定します。

<img src="Contents/Addressables/addressables_profile2.png" width="">

### Built-In

BuildPathとLoadPathともに、ローカル上の決まったパスが指定されます。

- xxx.BuildPath
   - [UnityEngine.AddressableAssets.Addressables.BuildPath]/[BuildTarget]
- xxx.LoadPath
   - {UnityEngine.AddressableAssets.Addressables.RuntimePath}/[BuildTarget]

### Editor Hosted

ローカルサーバーでアセットバンドルの挙動をシミュレートする際の設定です。  
TODO : 詳細をまとめて記載する

### Cloud Content Delivery

CCD側で追加したバケットを指定できます。  
こちらのオプションを使用するには、先述の「CCD Management」をインポートしておく必要がございます。

<img src="Contents/Addressables/addressables_profiles3.png" width="">

#### Automatic

対象のEnvironment（環境）のみを指定することで、現在スイッチされているプラットフォームに応じて、環境内のバケットを自動で切り替えてくれます。  
（アセットのビルド時にプラットフォームの名前と同じバケットを自動で作ってくれます）

#### Specify the Environment, Bucket, and Badge

Environment（環境）、バケット、バッジそれぞれを手動で指定します。

### Custom

BuildPathとLoadPathそれぞれを直接編集して指定します。

### 追加したパラメータのリネームor削除を行う

<img src="Contents/Addressables/addressables_profiles5.png" width="">

分かりにくいですが、追加したパラメータの名前部分を右クリックするとリネームと削除を行えます。

### 追加したプロファイルをグループに設定する

<img src="Contents/Addressables/addressables_profiles4.png" width="">

インスペクタのグループの設定から、追加してプロファイルを指定できます。

# アセットをビルドする

<img src="Contents/Addressables/addressables_build1.png" width="">

「Profile:xxx」から作成したプロファイルを指定します。  
アセットをアップロードorダウンロードする場合は、ここで指定したプロファイルが適用されます。

CCDを使っていなければ「Build -> NewBuild -> Default Build Script」を選択します。  
CCDを使っていれば「Build & Release」を選択します。

CCDを使っていれば、指定したバケットにアセットがアップロードされていれば成功です。

# ゲーム開始時のプレイモード設定

<img src="Contents/Addressables/addressables_download.png" width="">

ゲーム実行前に、こちらの設定から、アセットをどのようにロードするかの設定を変えられます。

## Use Asset Datebase

アセットバンドルの仕組みを使わずに、AssetDatabaseから直接アセットをロードする

## Simulate Groups

こちらも、「Use Asset Datebase」と同様にAssetDatabaseから直接アセットをロードするが、アセットの依存関係を解析してくれるので、あたかも作成したアセットバンドルから読み込んでいるかのように振舞ってくれる。

（少しだけアセットバンドルに近い挙動でシミュレートしてくれる）

## Use Existing Build

事前にビルドしたアセットバンドルからロードする。（実際の挙動と同じ）  
CCDをLoadPathに設定していれば、指定したバケットからダウンロードしてくれる。

# スクリプトからアセットをロードする

スクリプト内で` Addressables `クラスの各種関数を使用して、アセットのダウンロードを行います。

## 単体のアセットをロードする

```
// アセットのアドレスを指定して、ロードする
var characterLoadTask = Addressables.LoadAssetAsync<GameObject>("Assets/AddressablesAssets/Characters/Prefabs/Character1.prefab");

// Task型を受け取って、非同期待ちも可能
await characterLoadTask.Task;

// あとは、通常のInstantiateで生成する
Instantiate(characterLoadTask.Result);
```
<img src="Contents/Addressables/addressables_load.png" width="">

「アドレス」とは、インスペクタ上部のこの部分のことです。

## 単体のアセットをロードする（インスペクタ指定）

```
[SerializeField]
private AssetReference assetReference = default;

// ロードする
var loadTask = assetReference.LoadAssetAsync<GameObject>();
await loadTask.Task;

// 生成も可能
var instantiaTask = assetReference.InstantiateAsync();
await instantiaTask.Task;
```
<img src="Contents/Addressables/addressables_load2.png" width="">

このように、インスペクタから指定することができる。

## 複数のアセットを一括でロードする

```
// 引数にラベルを指定して、該当するアセットのIResourceLocationと呼ばれるアセットの情報をロードする
var locationLoadTask = Addressables.LoadResourceLocationsAsync("PlayOnDownloadAssets");
await locationLoadTask.Task;

// ロードしたアセットの情報を使用して、生成が可能
// NOTE:配列内のGameObject型のアセットをひとつ生成してみる
var instantiateTask = Addressables.InstantiateAsync(locationLoadTask.Result.First(x => x.ResourceType == typeof(GameObject)));
await instantiateTask.Task;
```

## 複数のアセットを事前にダウンロードする

```
// 引数にラベルを指定して、該当するアセットを一括でダウンロードする
var downloadTask = Addressables.DownloadDependenciesAsync("PlayOnDownloadAssets");
await downloadTask.Task;
```

<img src="Contents/Addressables/addressables_load3.png" width="">

ダウンロードしたアセットは、下記のパスに保存されています。

**AppData/LocalLow/Unity/カンパニー名_プロジェクト名**  
例：AppData/LocalLow/Unity/DefaultCompany_UnityCCDTest

## ダウンロードのサイズを取得する

```
// 引数にラベルを指定して、該当するアセットのダウンロードサイズを取得する
var getTask = Addressables.GetDownloadSizeAsync("PlayOnDownloadAssets");
await getTask.Task;
```


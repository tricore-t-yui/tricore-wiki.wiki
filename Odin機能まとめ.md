# Odinの機能まとめ
Unityを触ってて気付いたOdinの機能についてまとめています。  
下記の機能を使用する場合は`using Sirenix.OdinInspector`が必要です。

<br />

- [値が変更されたときに呼ばれる関数を設定する](#値が変更されたときに呼ばれる関数を設定する)   
- [アタッチされていなければエラーを表示する](#アタッチされていなければエラーを表示する)  
- [条件が不一致だった場合にエラーを表示する](#条件が不一致だった場合にエラーを表示する)  
- [表示できるメッセージの種類について](#表示できるメッセージの種類について)  
- [ファイルパスを取得する](#ファイルパスを取得する)  
- [手軽にボタンを実装する](#手軽にボタンを実装する)  
- [クラスに説明文を追加する](#クラスに説明文を追加する)  
- [Enumメンバーをトグル形式で表示する](#Enumメンバーをトグル形式で表示する)  
- [パラメータの表示と非表示を切り替える](#パラメータの表示と非表示を切り替える)  
- [パラメータの折り畳み表示を行う](#パラメータの折り畳み表示を行う)  
- [Dictionaryをシリアライズする](#Dictionaryをシリアライズする)  
- [リストや配列の動作をカスタマイズする](#リストや配列の動作をカスタマイズする)  

<br />

# 値が変更されたときに呼ばれる関数を設定する
 > ## `OnValueChanged`  
intやfloatの値が変わったり、オブジェクトの状態が変わったときに呼ばれる関数を設定することが出来ます。  
``` cs
// 呼びたいメソッド名を指定する
[OnValueChanged("OnChanged")]
int counter;

void OnChanged()
{
    Debug.Log("変わったよ！");
}
```

odinドキュメント：  
https://odininspector.com/documentation/sirenix.odininspector.onvaluechangedattribute

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ) </div>

# アタッチされていなければエラーを表示する
 > ## `Required` 
オブジェクトがアタッチされていなかったり、Missingになっていた場合にエラーを表示することができます。
``` cs
[Required("何もねえけど！？")]
GameObject obj = defalt;
```
``` cs
// 表示したいメッセージ文
ErrorMessage : string
// メッセージの種類
MessageType : InfoMessageType
```

<img src="images/OdinWork/OdinWork_04.png" width="400px">

メッセージの種類についてはこれをみてね：
[表示できるメッセージの種類について](#表示できるメッセージの種類について)

Odinドキュメント：  
https://odininspector.com/documentation/sirenix.odininspector.requiredattribute

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ) </div>

# 条件が不一致だった場合にエラーを表示する
設定されている値が条件に一致していなければメッセージを表示することができる。 
 > ## `ValidateInput`  
``` cs
// メソッド名を指定する
[ValidateInput("IsEvenNumber","偶数じゃないよ！")]
int number;

// 関数内で判定を行う
bool IsEvenNumber(int num)
{
    // 値が偶数かどうか
    return num % 2 == 0;
}
```
``` cs
// 呼びたいメソッド名
MemberName : string 
// 表示するメッセージ文
DefaultMessage : string
// メッセージの種類
MessageType : InfoMessageType
```

メッセージの種類についてはこれをみてね：
[表示できるメッセージの種類について](#表示できるメッセージの種類について)

Odinドキュメント：   
https://odininspector.com/documentation/sirenix.odininspector.validateinputattribute

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ) </div>

# 表示できるメッセージの種類について
インスペクタ上にメッセージを表示できるAttributeではメッセージの種類を変更することが出来る。  
以下の４種類から選ぶことが出来ます。

<img src="images/OdinWork/OdinWork_06.png"> 
<img src="images/OdinWork/OdinWork_05.png">

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ) </div>

# ファイルパスを取得する
 > ## `FilePath`  
エクスプローラーからファイルを選択することで、そのファイルのパスを文字列で取得することが出来ます。  

``` cs
[FilePath(Extensions = ".unity")]
public string path;
```
``` cs
// ドライブからの絶対パスを取得するかどうか
AbsolutePath : bool
// ファイルの拡張子を指定する
Extensions : string
// 親フォルダを指定する（Assets/より外側のフォルダは指定できない）
ParentFolder : string
// 指定されたパスが無効だった場合にエラーを出すかどうか
RequireExistingPath : bool
// パスの区切りにバックスラッシュを使うかどうか（デフォルトはスラッシュ）
UseBackslashes : bool
```

odinドキュメント：  
https://odininspector.com/documentation/sirenix.odininspector.buttonattribute  

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ) </div>


# 手軽にボタンを実装する
 > ## `Button` 
インスペクター上に簡単にボタンを実装することができます。  
ボタンが押されたときに下の関数が実行されます。   
関数に引数を設定することで、パラメータとしてインスペクター上で設定できます。

``` cs
[Button(Name = "Say Hello")]
public void OnButton(string name)
{
    Debug.Log("Hello" + name);
}
```
``` cs
// ボタンの高さを設定します。０以下はデフォルトサイズ
ButtonHeight : int
// 関数に引数がある場合にそのパラメータの折り畳みを無効にするかどうか
Expanded : bool
// ボタンの名前を設定します。ボタンに表示されます。
Name : string
// ボタンのスタイルを設定します。
Style : enum ButtonStyle
```
こんな感じにボタンのスタイルを変更することが出来る

<img src="images/OdinWork/work_000.png" width="400px">

odinドキュメント：  
https://odininspector.com/documentation/sirenix.odininspector.buttonattribute  
参考：  
http://baba-s.hatenablog.com/entry/2018/08/16/232100  

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ)  
</div>

# クラスに説明文を追加する  
 > ## `TypeInfoBox`
クラスごとに説明文を追加することが出来ます。  
インスペクター上のスクリプトの一番上に表示されます。  
``` cs
[TypeInfoBox("ここでは各パラメータを設定できます。")]
public class ExampleScript : MonoBehaviour
{ 
    public string name;
    public float hp;
    public float power;
}
```
``` cs
// 追加する説明文です
Message : string
```
<img src="images/OdinWork/work_001.png" width="450px">

Odinドキュメント：https://odininspector.com/documentation/sirenix.odininspector.typeinfoboxattribute  
<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ)  </div>

# Enumメンバーをトグル形式で表示する
 > ## `EnumToggleButtons`
Enumメンバーをプルダウンではなく、トグル形式で表示します。  
直観的に選択できるため便利です。
``` cs
public enum MyEnum
{
    Menber1,
    Menber2,
    Menber3,
}

[EnumToggleButtons]
MyEnum myEnum;
```
<img src="images/OdinWork/work_002.png">

Odinドキュメント：  
https://odininspector.com/documentation/sirenix.odininspector.enumtogglebuttonsattribute  

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ)  </div>

# パラメータの表示と非表示を切り替える
 > ## `ShowIf`
フラグでパラメーターの表示と非表示を切り替えることが出来る。  
メソッド名を指定する。
``` cs
public bool isActive = false;

// trueで表示、falseで非表示
[ShowIf("isActive")]
public float value = 0;
```
<img src="images/OdinWork/work_003.gif">

``` cs
public enum State
{
    Show,
    Hide,
}

// 開いているかどうかの状態
public State state = State.Show;

// "state"が"Show"だったらtrue
bool IsShow()
{
    return (state == State.Show);
}

// 関数名を渡す
[ShowIf("IsShow")]
public float value = 0;
```

<img src="images/OdinWork/work_004.gif">

<br />
<br />

> ## `HideIf`
こちらは上の奴とは逆でtrueで非表示にできる  
[ShowIf]と併用すると表示する変数を切り替えることもできる。
``` cs
public enum State
{
    Show,
    Hide,
}

// 開いているかどうかの状態
public State state = State.Show;

// "state"が"Show"だったらtrue
bool IsShow()
{
    return (state == State.Show);
}

// trueで表示
[ShowIf("IsShow")]
public float value = 0;

// trueで非表示
[HideIf("IsShow")]
public string str = "表示しないよ";
```

<img src="images/OdinWork/work_005.gif">

Odinドキュメント(ShowIf)：  
https://odininspector.com/documentation/sirenix.odininspector.showifattribute  
Odinドキュメント(HideIf)：  
https://odininspector.com/documentation/sirenix.odininspector.hideifattribute  

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ)  </div>

# パラメータの折り畳み表示を行う
> ## `FoldoutGroup`
複数のパラメータをグループ化して折り畳みが出来るようにする。  
影人間のように大量のパラメータが存在する場合は種類ごとにグループ化することで見やすくできる。
``` cs
// グループ化したいパラメータに追加する

[FoldoutGroup("通常状態", GroupID = "Normal")]
public float moveSpeed = 1;

[FoldoutGroup("警戒状態", GroupID = "Caution")]
public float cautionMoveSpeed = 2;

[FoldoutGroup("戦闘状態", GroupID = "Fighting")]
public float fightingMoveSpeed = 3;

[FoldoutGroup("戦闘状態", GroupID = "Fighting")]
public float attackPower = 30;
```

<img src="images/OdinWork/work_006.png">

```cs
// インスペクターに表示されるグループ名を指定します。
GroupName : string
// グループのIDを指定します。IDが同じパラメータを同じグループとして扱われます。
// IDを省略した場合はグループ名で判別されます。
GroupID : string
// デフォルトで展開された状態にするかどうかを設定します...が...
// 試してみたがtrueとfalseで大した違いが見受けれなかった...
Expanded : bool
```
<br />
グループ名を動的に指定することもできる。  

``` cs
[FoldoutGroup("$groupName", GroupID = "Normal")]
public float moveSpeed = 1;

public string groupName = "通常状態";
```

<img src="images/OdinWork/work_007.gif">

Odinドキュメント：  
https://odininspector.com/documentation/sirenix.odininspector.foldoutgroupattribute  
参考：  
http://baba-s.hatenablog.com/entry/2017/07/22/220000

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ)  </div>

# Dictionaryをシリアライズする
> ## `SerializedMonoBehaviour`
OdinではDictionaryのシリアライズ化に対応している。
``` cs
using Sirenix.OdinInspector;

// Dictionaryをシリアライズ化するときはSerializedMonoBehaviourを継承する
public class ExampleScript : SerializedMonoBehaviour
{
    [SerializeField]
    Dictionary<string, GameObject> enemyTable = default;
}
```

<img src="images/OdinWork/work_008.gif">

DictionaryをシリアライズするときはSerializedMonoBehaviourを継承させる必要がある。  
当然、SerializedMonoBehaviourはMonoBehaviourを継承しているためGameObjectなどの通常のシリアライズも可能である。

Odinドキュメント(SerializedMonoBehaviour)：  
https://odininspector.com/documentation/sirenix.odininspector.serializedmonobehaviour  
参考：  
http://baba-s.hatenablog.com/entry/2017/07/20/140000

<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ)  </div>

# リストや配列の動作をカスタマイズする
> ## `ListDrawerSettings`
リストや配列を操作したときの動作やインスペクター上の操作に制限をかけたりなど、様々な設定ができる。  
例えば、固定配列で要素数を弄られたくないときに要素の追加と削除のボタンを非表示にしたりとか。  
なるべく弄って欲しいパラメータのみを表示しコールバックを使って自動化することで調整を行うデザイナー側の負担を減らせる。  
にしてもパラメータ多し...
``` cs
[ListDrawerSettings]
List<GameObject> prefabs = default;
```
``` cs
// 要素の追加ボタンを非表示にするかどうか（trueで非表示）
HideAddButton : bool
// 要素の削除ボタンを非表示にするかどうか（trueで非表示）
HideRemoveButton : bool
//ドラッグによる要素の順番の入れ替えを許可するかどうか
DraggableItems : bool
// インスペクター上での折り畳みを許可するかどうか（trueで禁止）
Expanded : bool
// 読み取り専用にするかどうか。
// 追加や削除、変更などの要素に対する操作が出来なくなる。ただし、D&Dによる要素の追加は可能
IsReadOnly : bool
// 展開時に一度に表示される要素の数を指定する。
// この数を超えると要素は次のページへ。デフォルトは１５個
NumberOfItemsPerPage : int
// 指定の文字列やメソッドの呼び出しでGUIを拡張できるらしい。詳細は不明。
OnTitleBarGUI : string
// 要素の左側に要素番号を表示するかどうか。デフォルトはfalse（非表示）
ShowIndexLabels : bool
// 右上に要素のカウント数を表示するかどうか。デフォルトはtrue（表示）
ShowItemCount : bool
// 要素のページ分けを行うかどうか
// falseでページ分けがされなくなり全要素が一度に表示される。デフォルトはtrue（行う）
ShowPaging : bool
// 要素追加のボタンを押したときに最後の要素の内容をコピーするかどうか（デフォルトはfalse）
AddCopiesLastElement : bool
// 要素追加のボタンを押したときにオブジェクトの選択ウィンドウを表示するかどうか（trueで非表示）
AlwaysAddDefaultValue : bool
```
``` cs
// 要素の左側に表示される要素名を設定する。
// 要素のメソッドを呼び出して指定する。
ListElementLabelName : string

// 例えばnameを指定することで、オブジェクト名をそのまま要素名にしている。
[ListDrawerSettings(ListElementLabelName = "name")]
List<GameObject> objects = default;

// このようにすれば、タグ名を要素名にすることも可能
[ListDrawerSettings(ListElementLabelName = "tag")]
List<GameObject> objects = default;

// オブジェクトがアクティブかどうかを示すTrue or Falseを表示することもできる。
[ListDrawerSettings(ListElementLabelName = "activeSelf")]
List<GameObject> objects = default;
```
``` cs
// 要素追加のボタンを押したときに実行するメソッドを設定する。名前で指定する。
CustomAddFunction : string

[ListDrawerSettings(CustomAddFunction = "OnAdded")]
List<float> values = default;

public float OnAdded()
{
    // 追加された要素にランダム値を格納する
    return Random.Range(0, 100);
}
```
``` cs
// 要素削除のボタンを押したときに実行するメソッドを設定する。名前で指定する。
CustomRemoveIndexFunction : string

[ListDrawerSettings(CustomRemoveIndexFunction = "OnRemoved")]
List<float> values = default;

public void OnRemoved(int index)
{
    // 削除された要素の番号をログ表示
    Debug.Log("Removed " + index + " Element.");
}
```
Odinドキュメント：  
https://odininspector.com/documentation/sirenix.odininspector.listdrawersettingsattribute  
参考：  
http://baba-s.hatenablog.com/entry/2017/07/31/100000
<div style="text-align: right;">  

[一番上へ](#Odinの機能まとめ)  </div>


## はじめに
nmetaファイルの中にグラフィックスファームウェアメモリのサイズとあるが、ここにはこのゲームでグラフィックファームウェアが
使用するであろうメモリのサイズを事前に用意しておくために必要な設定項目です。
そのため、プレイしている中でこの値を超えないようにゲーム内で最大の負荷をかけた状態での使用メモリサイズから少し余裕を持たせた値を
設定する必要があります。

## 設定する値を調べる前に
[Ounce でグラフィックス機能を利用する際の注意事項](https://developer.nintendo.com/o/online-docs/p67qwg2b/sdk/sdk-document/Pages/Page_1680299092.ja.html)

上記リンクのグラフィックスファームウェアが使用するメモリの項目で記載の`nn::os::GetRemoteMemoryUsage`を使用することでアプリケーション起動時から現在までのリモートメモリの最大消費量を取得することが出来ます。

ただ、GetRemoteMemoryUsageを含む一部の機能がUnity用のNintendoSDKプラグインからの呼び出しに対応していないので、Unityからネイティブプラグインのそれらの機能を呼び出せるように別途対応が必要となります。  
([参考URL(NintendoSDKプラグインとは)](https://developer.nintendo.com/o/online-docs/p67qwg2b/unity/unity-development-manual/Pages/Page_2276306598.ja.html))

### ネイティブプラグインについて
[Ounceネイティブプラグイン参考URL](https://developer.nintendo.com/o/online-docs/p67qwg2b/unity/unity-development-manual/Pages/Page_2289003250.ja.html)

上記のURLで記載の通り、ライブラリー形式で作成する手順とソース形式で作成する手順の2パターンがありますが、ライブラリー形式で作成するにはVisualstudioの有料版が必要になるため、ソース形式での手順を記載しています。


## 最大使用量の調べる手順
### 1. .cppファイルを新規作成し、下記のコードを入力し保存後UnityprojectのAssetより下の階層に追加します。

```cpp
include <nn/os/os_RemoteMemory.h>
extern "C" {

    size_t Os_GetRemoteMemoryUsage()
    {
　　　　// 最大値だけを取得して返り値として返しています
        nn::os::RemoteMemoryUsage remoteMemoryUsage = nn::os::GetRemoteMemoryUsage();
        return remoteMemoryUsage.usageMaxSize;
    }
}
```

### 2.実際に使用する箇所(デバッグ表示のクラスなど)で上記の関数を呼び出すための設定と実際の呼び出しを行います。

ここではテキストとして仮に表示するためのコードを載せています。

```c#
using System.Runtime.InteropServices;
using TMPro;
using UnityEngine;


public class DebugUIView : MonoBehaviour
{
    [SerializeField]
    TextMeshProUGUI text = default;

#if UNITY_SWITCH2 && !UNITY_EDITOR

    // c++側で設定した関数を探し、使用できるように設定（関数名はまったく同じにする必要あり）
    // 戻り値はc#側にsize_tが無いため、c#用のnuintに変更
    [DllImport("__Internal", CallingConvention = CallingConvention.Cdecl)]
    private static extern nuint Os_GetRemoteMemoryUsage();

#endif


    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        text.text = "not text";
    }

    // Update is called once per frame
    void Update()
    {
#if UNITY_SWITCH2 && !UNITY_EDITOR

        // GetRemoteMemoryUsageで返ってくる値はbyteなので、MiBに合わせる計算を下記で行っています
        nuint memorySizenuint = Os_GetRemoteMemoryUsage();
        float memorySize = (float)memorySizenuint / (1024.0f * 1024.0f);
        text.text = memorySize.ToString();

#endif
    }
}
```

## 注意点
上記の機能を使用するにはSwitch2用の環境構築とGetRemoteMemoryUsageが使用できるNintendoSDKがパソコンに導入されている必要があります。


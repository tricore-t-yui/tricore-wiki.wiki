# 概要

Unityの課金システムに **「In-App Purchasing」** というものがありますが、そちらを扱いやすいようにラップしたものを実装しましたので、扱い方を以下にまとめます。

- 機能を扱うための事前準備
- 機能の初期化
- 購入手続きを行う
- 課金状態の確認

# 機能を扱うための事前準備

初期化を行う前に、以下のハンドラを登録する必要があります。

以下のハンドラでは、課金が購入済みであることが確定した段階で、ユーザーが課金に対する対価（アイテムの付与やコンテンツの開放など）を受け取れるようにするための実装を行います。

ハンドラは以下のタイミングで自動で呼ばれます。
- ユーザーがストアでの決済を完了させたあと
- ユーザーがリストア（復元）を行ったあと
- 初期化時に自動でリストアが行われたあと

## 決済完了後の"後処理"のハンドラ登録

**1. 下記インターフェースを任意のクラスに実装**
```cs
public interface IPurchasePaidProductAfterProcessHandler
{
    /// <summary>
    /// 購入済みプロダクトの処理
    /// </summary>
    /// <param name="product">処理を行う対象のプロダクト</param>
    /// <param name="executedTriggerType">処理が実行されるきっかけとなったトリガーの種類</param>
    Task<bool> PaidProductProcess(Product product, PaidProductAfterProcessExecutedTriggerType executedTriggerType);
}
```
#### 引数
- product : 決済が完了している課金に関する情報
- executedTriggerType : この後処理を行うきっかけとなったトリガーのタイプ
   - StorePayment : ユーザーがストアで決済を行った
   - ManualRestore : ボタンから手動で購入状態を復元を行った
   - AutoRestore : 初期化時や定期購読の更新時など、システムにより自動で復元が行われた

#### 戻り値

関数内の後処理を終えたあとは、処理が正常に行われたかどうかを戻り値で返します。
- true : 正常に完了した
- false : 何かしらの異常が発生し、購入に対する対価を与えられなかった  
※この場合、ストアで決済を行った課金については「保留中」となります。

---

**2. 実装したものを下記関数に渡して登録**
```cs
UnityIAPWrapper.SetPaidProductAfterProcessHandler(string productId, IPurchasePaidProductAfterProcessHandler handler)
```
#### 引数

- productId : 後処理を行う課金アイテムのProductID
- handler : 後処理を行うハンドラ

※引数のproductIdは以下の手順で確認できます。
- エディタの左上のメニューから **「Window/General/Services」** を選択
- ウィンドウ内の複数の項目のうち、一番上の「ID」に記載されている文字列

# 機能の初期化

```cs
// 初期化
await UnityIAPWrapper.InitializeAsync();

// 投げっぱなしも可能
UnityIAPWrapper.InitializeAsync().Forget();
```

# 購入手続きを行う

以下の関数で手続きを開始できます。

```CS
UnityIAPWrapper.Instance.RequestPurchase(string productId);
```

# 課金の購入状態を確認
```cs
// 状態を確認したい課金情報を取得
Product product = UnityIAPWrapper.Instance.GetStoreProductById(string productId);
// 購入状態の取得
ProductStorePaymentState state = product.GetCurrentStorePaymentState();
```
#### 戻り値
- state : 購入状態
   - Unpaid : 未購入
   - Paid : 購入済み
   - Pending : 購入保留中
   - Cancelled : 購入キャンセル済み
   - Refunded : 返金済み
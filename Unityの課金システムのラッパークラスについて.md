# 概要

Unityの課金システムに **「In-App Purchasing」** というものがありますが、そちらを扱いやすいようにラップしたものを実装しましたので、扱い方を以下にまとめます。

別資料の[1_Unityの課金システムについて（セットアップ編）](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity%E3%81%AE%E8%AA%B2%E9%87%91%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%EF%BC%88%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%EF%BC%89)の各種設定が済んでいる前提です。

# 初期化前の準備

関数を呼んで手動で初期化を行いますが、事前に下記2種類のハンドラを登録しておく必要があります。
- 課金の決済完了後の"後処理"を行うハンドラ
- 課金の一連のフローで発生するイベントハンドラ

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
- product : 決済済みの課金に関する情報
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

### PaidProductProcessに実装する処理について

アプリ内でユーザーが購入ボタンを押し、ストアでの決済を完了させた場合、アイテムの配布やコンテンツの解放など、ユーザーが購入に対する対価を受け取れるように、"決済後の後処理"を行う必要があります。その後処理を当該関数に実装します。

「戻り値」にも記載している通り、この後処理に失敗した課金は「保留中」となります。  
保留中の課金は、ユーザー自身が復元を試みた場合や次回初期化を行った際に、再度この関数が呼ばれ、後処理を試みます。  
初期化の前に登録しているのもそれが理由です。

また、保留中の状態が長時間続く場合、PlayStoreの場合は[こちら](https://tobi-taka.com/cancel-order)の記事に記載のようにユーザー自身でキャンセルを行えるようです。iOSのAppStoreの場合は、ユーザー自身でAppleに問い合わせる必要があるそうです。  
ただ、テスト環境での課金フローの確認には限界があり、実際の課金処理でどういった挙動になるのかは現状不明です。

## 購入時の一連のフローで発生するイベントハンドラ登録

**1. 受け取りたいイベントのインターフェースを任意のクラスに実装**

```cs
/// <summary>
/// 購入の決済に関するイベントハンドラ
/// </summary>
public interface IPurchasePaymentEventHandler : IPurchaseEventHandler
{
    /// <summary>
    /// ストアの決済に成功した
    /// </summary>
    /// <param name="product">成功したプロダクト</param>
    void OnStorePaymentSuccess(Product product);

    // ... 中略 ...

}
```

**2. 実装したものを以下のいずれかの関数を使用して登録**

```cs
// どのProductId（課金種別）に関わらず、問答無用で呼んでほしい場合は、Addを使用する
UnityIAPWrapper.Instance.RestoreEventHandlers.Add(IPurchasePaymentEventHandler handler);

// 特定のProductIdの場合にのみ呼んでほしい場合は、AddByProductIdを使用する
// 初期化の成功/失敗など、UnityIAPWrapper全体に関わるイベントの場合は使えません
UnityIAPWrapper.Instance.RequestEventHandlers.AddByProductId(string productId, IPurchasePaymentEventHandler handler);
```

### 登録できるイベントの種類

※ [ ]で囲っているハンドラは、 **AddByProductId** による課金種別ごとの個別のイベント登録が可能なもの。  
※引数から受け取れる情報については、実際のコードをご確認ください。

#### IPurchaseInitializeEventHandler（初期化関連）

- OnPurchaseInitializeSuccess : 初期化成功時
- OnPurchaseInitializeFailed : 初期化失敗時

#### IPurchaseRestoreEventHandler（購入の復元関連）

- OnPurchaseRestoreStart : 復元処理の開始
- OnPurchaseRestoreSuccess : 復元に成功
- OnPurchaseRestoreFailed : 復元に失敗

#### [ IPurchaseRequestEventHandler ] （購入のリクエスト関連）

- OnPurchaseRequestSuccess : リクエスト成功
- OnPurchaseRequestFailed : リクエスト失敗

#### [ IPurchasePaymentEventHandler ]（購入関連）

- OnStorePaymentSuccess : 決済に成功した
- OnStorePaymentFailed : 決済に失敗した
- OnPurchaseSuccessAll : 購入の全ての処理に成功した
- OnPaidProductProcessFailed : 決済は成功したが、その後の後処理に失敗した

# 課金システムの初期化

下記の非同期関数で初期化できます。  
UnityIAPWrapperの一部の機能は、初期化が完了しないと使えません。

```cs
// 初期化
await UnityIAPWrapper.InitializeAsync();

// 投げっぱなしも可能
UnityIAPWrapper.InitializeAsync().Forget();
```

# 課金システムのその他の機能

## 課金リクエスト
```CS
UnityIAPWrapper.Instance.RequestPurchase(string productId);
```
#### 引数
- productId : 購入する課金のProductID
## リストア（復元）のリクエスト
```cs
UnityIAPWrapper.Instance.RequestRestore();
```

## 指定の課金種別の情報取得
```cs
// 取得する
Product product = UnityIAPWrapper.Instance.GetStoreProductById(string productId);
```
#### 引数
- productId : 取得する課金のProductID

#### 戻り値
- product : 取得した課金に関する情報

## 課金の購入状態を確認
```cs
// 購入状態の取得
ProductStorePaymentState state =  product.GetCurrentStorePaymentState();
```
#### 戻り値
- state : 購入状態
   - Unpaid : 未購入
   - Paid : 購入済み
   - Pending : 購入保留中
   - Cancelled : 購入キャンセル済み
   - Refunded : 返金済み

## UnityIAPWrapperの現在のステートを取得
```cs
UnityIAPWrapper.State state = UnityIAPWrapper.Instance.CurrentState;
```

#### ステート種別
1. Uninitialized : 未初期化
2. Ready : 準備完了
3. StorePayment : ストア決済処理
4. RestoreRequest : リストア（復元）のリクエスト直後
5. PaidProductAfterProcess : ストア決済後の"後処理"
6. ProcessingState:購入処理中（３～５のいずれか）

# 課金システム用の用意している独自の例外

### UnityIAPUninitializedException

UnityIAPWrapperの初期化が完了していないのに、機能にアクセスしようとしたとき。

### ProductNotFoundException

指定のProductIDの課金種別がUnityエディタ側の設定に存在しなかったとき。

### StoreProductNotFoundException

指定のProductIDの課金種別がストア側の設定に存在しなかったとき。

### ProductAfterProcessHandlerUnregisteredException

設定されているProductIDの中で、IPurchasePaidProductAfterProcessHandlerが設定されていないものがあったとき。  
初期化の直前に呼ばれます。
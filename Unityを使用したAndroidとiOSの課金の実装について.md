# 概要

Unityを使用したAndroidとiOSの月額課金の実装についてまとめます。     
それぞれのプラットフォームのネイティブは使用せず、Unityの仕組みを利用する。

### 調査用のテストプロジェクト

https://github.com/tricore-as03/SubscriptionTest

※Unityバージョン：2021 3.9f1  
※リポジトリはPublicで作成しておりますが、当然ロリポップ案件の情報については伏せてます。

### 参考

- [公式リファレンス１](https://docs.unity3d.com/Packages/com.unity.purchasing@4.6/manual/DefiningProductsOverview.html)
- [公式リファレンス２](http://speace.chenjianqiu.ltd/unity2019_3/Manual/UnityIAPDefiningProducts.html)

# 初期設定

## Unity Gaming Service（UGS）でプロジェクト設定

UGSの管理画面で組織とプロジェクトの設定を行い、Unity側で設定を読み込む必要がある。  
詳細については、[[こちら|Unity Gaming Service]]を参照して設定する。  

## Unityの課金機能の有効化

Unityの **「In-App Purchasing (IAP)」** という機能を使用する。  
有効化のための設定手順については以下の通り。

1. File、Edit等の左上のメニューから **「Window/General/Services」** を選択
2. 表示されたServiceウィンドウで **「In-App Purchasing」** を選択
3. 表示されたProjectSettingsで右上の **「OFF」** を選択して機能を有効化
   - PackageManagerにIAPがインポートされる。
   - このとき検証を行った環境では、何やらGCに関するエラーが表示されたが一旦無視する。問題があれば調べる。  
   `Release of invalid GC handle. The handle is from a previous domain. The release operation is skipped.`

# 商品に関する設定

File、Edit等の左上のメニューから **「Services/In-App Purchasing/IAP Catalog...」** を選択する。  
**「Add Product」** を選択して、課金に関する設定のひとまとまりを追加して設定を行う。  
アプリ内に表示する課金種別ごとに追加して、それぞれ設定する。  
設定項目については以下の通り。

### 基本設定

- ID：その課金を識別する固有ID（Product ID）を任意の文字列で設定。
   - 文字列には「小文字」「数字」「アンダーバー」「ピリオド」のみ使用可能。
- Type：課金タイプを設定。
   - Consumable：ソシャゲのアイテムのように何度でも購入可能。  
   Non-Consumable：広告非表示のように一度だけ購入可能。  
   Subscription：月額等の定期的に支払う。
- Locale：課金を利用できる地域を設定。
- Title：課金のタイトルを設定。
- Description：課金についての説明を設定。
- Translations：対象の地域を追加できる。タイトルと説明を同様に設定。

### 商品とその価格を設定

- Payouts：購入時に得られる商品を設定。**「Add Payout」** から複数設定可能。
   - Type：商品のカテゴリーを設定。（[こちら](https://docs.unity.cn/Packages/com.unity.purchasing@4.3//api/UnityEngine.Purchasing.ProductCatalogPayout.ProductCatalogPayoutType.html)を参考）
      - Currency：恐らくゲーム内通貨。
      - Item：通貨以外のアイテム。
      - Resource：何かを得るために必要な「素材」にあたるアイテムは恐らくこれ。
      - Other：上記以外のもの。
   - SubType：商品のカテゴリーをさらに細かく設定できる。  
   例：ソシャゲの「通貨」というカテゴリーの「銀貨」と「金貨」のような感じ。
   - Quantity：購入時に受け取れる商品の個数を設定。
   - Data：任意の文字列を自由に設定できる。スクリプトで参照できるので必要に応じて設定。

### ストア関連の設定

- Store ID Overrides：ストアごとに異なるProductIDを設定できる。（一番上で設定したProductIDを上書き）
   - 基本的には、どのストアでも一番上で設定したProductIDを使いまわすようUnityで推奨されているが、ストアの規約などでそれが難しい場合に設定する。

#### Google Playストア

- Google Configuration：Google Playストアに関する設定。  
※ここで設定した内容をGoogle Playストア向けにエクスポートする際に必要  
※以下の価格に関する設定は、どちらかひとつのみ設定。
   - Price：Google Playストアでの販売価格を設定する。
   - Pricing Template：ストア側で設定した価格テンプレートを設定。  
   ※TODO：ストアの情報を使用した検証の際に、詳しく調べる。

#### App Store

- Apple Configuration：Apple Storeに関する設定。
   - Price Tier：ストア側で定められている価格帯を設定する。  
   ※日本円の価格表記とTierは[こちら](https://k-tai.watch.impress.co.jp/docs/column/value/1465359.html)で確認できる。
   - Screenshot path：App Storeでは、アプリの課金画面のスクリーンショットを設定する必要があるとのこと。  
   ※ひとまず、検証時には仮で設定して、あとで差し替える。

### その他の設定
- Automatically initialize UnityPurchasing（以下AIU）：課金処理の初期化を自動で行ってくれる（Unity推奨）
   - 調査したところ、UnityPurchasing.Initializeを自動で呼び出してくれるが、初期化の成功/失敗などの課金に関するイベントを呼んでほしい場合は、指定のインターフェースをこのInitializeに渡す仕組みになっている都合上、そういった場合は、手動で初期化を呼ぶ必要がありそう。
- Automatically initialize Unity Gaming Service：UGSの初期化を自動で行ってくれる
   - ただし、このオプションを使用するには、上記のAIUもオンにする必要があるため「UnityPurchasing.Initialize」を手動で呼ぶ（AIUをオフにする）場合は、こちらも手動で呼ぶ必要がある。
- Catalog Export：
- Apple SKU：
- Apple Team ID：

# 課金対応時に気を付けるポイント
- App Storeでは購入状態を復元する「復元ボタン」の設置が必須で、逆にGoogle Playストアでは不要。
   - Google Playストアの場合は、アプリ起動時に自動で復元処理が行われる。
- 「復元ボタン」と「購入ボタン」と同じ画面に配置する必要がある。
- 「復元ボタン」を押すと、購入完了時にも呼ばれるIAPButton.OnPurchaseCompleteが購入済み商品の数だけ呼ばれるらしく、その関数内にゲーム固有の処理を実装している場合は、当然その処理が連続で発生することになるので、それらを考慮して実装する。
# 概要

Unityの課金システムを利用したAndroidとiOSの課金処理についてまとめます。  
Unityの **「In-App Purchasing (以下IAP)」** というライブラリを利用します。

### 参考

- [公式リファレンス１](https://docs.unity3d.com/Packages/com.unity.purchasing@4.6/manual/DefiningProductsOverview.html)
- [公式リファレンス２](http://speace.chenjianqiu.ltd/unity2019_3/Manual/UnityIAPDefiningProducts.html)

# 初期設定

## Unity Gaming Service（UGS）でプロジェクト設定

UGSの管理画面で組織とプロジェクトの設定を行い、Unity側で設定を読み込む必要がある。  
詳細については、別資料の[1_Unity Gaming Service](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity-Gaming-Service)を参照して設定する。  

## Unityの課金機能の有効化

Unityの **「In-App Purchasing (IAP)」** という機能を使用する。  
有効化のための設定手順については以下の通り。

1. エディタの左上のメニューから **「Window/General/Services」** を選択
2. 表示されたServiceウィンドウで **「In-App Purchasing」** を選択
3. 表示されたProjectSettingsで右上の **「OFF」** を選択して機能を有効化
   - PackageManager経由でIAPがインポートされる。

# アプリ内に配置する課金種別の設定

エディタの左上のメニューから **「Services/In-App Purchasing/IAP Catalog...」** を選択する。  
**「Add Product」** を選択し、課金の種別を新規追加して設定を行う。  
買い切りの有料アイテムや定期購読など、複数種類の課金が存在する場合は、その数だけ追加してそれぞれ設定する必要がある。

### 項目の記載についての補足

**`HogeHoge`のように強調表示している項目のみ設定必須で、他は未設定でも課金は可能です。**  
購入時に付与するアイテムや価格設定を行う項目もございますが、これらはあくまで画面に表示する文言のための項目で、ストアで設定する実際に適用される内容とは別です。  
また、ストアごとの設定項目もございますが、これらの課金に関する設定をそのままストアにインポートできる仕組みが備わっており、そのインポートファイルを生成する際に設定が必要な項目です。

## 設定不要の項目

- Automatically initialize UnityPurchasing
- Automatically initialize Unity Gaming Service

設定ウィンドウ下部のこれらのチェックボックスですが、今回はオフのままで問題ないです。  
Unityの課金システムを自動で初期化するかどうかの設定ですが、私のほうでご用意した課金システムの実装都合により、手動での初期化を前提としています。  
※詳細については別資料の[2_Unityの課金システムのラッパークラスについて](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity%E3%81%AE%E8%AA%B2%E9%87%91%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%AE%E3%83%A9%E3%83%83%E3%83%91%E3%83%BC%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参照。

## 基本設定

- `ID`：その課金を識別する固有ID（Product ID）を任意の文字列で設定。
   - ここで設定したIDをストアの管理画面で追加したアプリ内課金の識別IDとしてそのまま使用します。
   - 文字列には「小文字」「数字」「アンダーバー」「ピリオド」のみ使用可能。
- `Type`：課金タイプを設定。
   - Consumable：ソシャゲの石のように消費可能なタイプ。（何度でも購入可）
   - Non-Consumable：広告非表示のように買い切りタイプのもので一度だけ購入可能。  
   - Subscription：月額等の定期的に支払うタイプ。
- Descriptions : 課金のタイトルと説明文を設定。
   - `Locale`：次に設定するタイトルと説明を表示する地域を設定。
   - `Title`：課金のタイトルを設定。
   - `Description`：課金についての説明を設定。
   - Translations：[+]からタイトルと説明の文言を複数の地域ごとに設定できる。

## 商品とその価格を設定

- Payouts：購入時に得られる商品を設定。**「Add Payout」** から複数設定可能。
   - Type：商品のカテゴリーを設定。（[こちら](https://docs.unity.cn/Packages/com.unity.purchasing@4.3//api/UnityEngine.Purchasing.ProductCatalogPayout.ProductCatalogPayoutType.html)を参考）  
   ※TODO：カテゴリー分けについて調査が足りていない気がするので、改めて調べて記載する。
      - Currency：恐らくゲーム内通貨。
      - Item：通貨以外のアイテム。
      - Resource：何かを得るために必要な「素材」にあたるアイテムは恐らくこれ。
      - Other：上記以外のもの。
   - SubType：商品のカテゴリーをさらに細かく設定できる。  
   例：ソシャゲの「通貨」というカテゴリー内で「銀貨」と「金貨」のように、さらに分けたい場合など。
   - Quantity：購入時に受け取れる商品の個数を設定。
   - Data：任意の文字列を自由に設定できる。スクリプトから参照できるので必要に応じて設定。

## ストア関連の設定

- Store ID Overrides：ストアごとに異なるProductIDを設定できる。（基本設定のProductIDを上書き）
   - どのストアでも、基本的には「基本設定」のProductIDを使いまわすようUnityで推奨されているが、ストアの規約などでそれが難しい場合に設定する。

### Google Playストア

- Google Configuration：Google Playストアに関する設定。  
※ここで設定した内容をGoogle Playストア向けにエクスポートする際に必要  
※以下の価格に関する設定は、どちらかひとつのみ設定。
   - Price：Google Playストアでの販売価格を設定する。
   - Pricing Template：ストア側で設定した価格テンプレートを設定。  
   ※TODO：ストアの情報を使用した検証の際に、詳しく調べる。

### App Store

- Apple Configuration：Apple Storeに関する設定。
   - Price Tier：ストア側で定められている価格帯を設定する。  
   ※日本円の価格表記とTierは[こちら](https://k-tai.watch.impress.co.jp/docs/column/value/1465359.html)で確認できる。
   - Screenshot path：アプリの課金確認画面のスクショを設定する（AppStoreのみ）  
   ※後述する「Catalog Export」を行わないのであれば不要。

## その他の設定
- Catalog Export：設定内容をストア側でインポートできるファイルに出力する
- Apple SKU："com.tricore.lolipoboys"のようなアプリのIDを設定
- Apple Team ID：Apple Store ConnectチームIDを設定

# ストアの公開鍵をプロジェクトに設定

課金システムを通して、課金アイテムの購入状態を調べる際に、ストアから事前に発行されているレシート情報をもとに検証を行う必要がありますが、その検証の際に公開鍵を必要とするため、その設定を行います。


1. Unityエディタの上部メニューから **「Services/In-App Purchasing/Receipt Validation Obfuscator...」** を選択
2. GooglePlayStoreの[管理画面](https://accounts.google.com/ServiceLogin?service=androiddeveloper&passive=true&continue=https%3A%2F%2Fplay.google.com%2Fconsole%2Fdeveloper%2F)にアクセスして対象のアプリを選択
3. 左のメニューから下の「収益化のセットアップ」を選択し 「ライセンス」の欄の公開鍵をコピー
5. 上記１で表示したウィンドウの「--Paste Public Key Here--」の欄にコピーした公開鍵を貼り付けてその下のボタンを押す

**「Assets/Scripts/UnityPurchasing/generated」** にスクリプトが自動生成されます。  
このファイルはGitの管理から除外しているため、各々の環境で同様の手順を行う必要があります。

# IAPを利用したコードの実装

Unity課金システムのIAPを扱いやすいようにラップしたものをご用意しております。  
※詳細は別資料の[2_Unityの課金システムのラッパークラスについて](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity%E3%81%AE%E8%AA%B2%E9%87%91%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%AE%E3%83%A9%E3%83%83%E3%83%91%E3%83%BC%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参照。



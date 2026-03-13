# セットアップ
VPNという仕組みを用いることで、社外から社内のサービスにアクセスできるようになります。  
VPN = 自宅などから遠く離れたネットワーク（社内）と通信する仕組みのこと

1. [ここ](https://www.openvpn.jp/)から「OpenVPN-x.x.x-xxxx-amd64.msi)」を選択して、接続用のソフトをダウンロード＆インストール
2. 接続用の[設定ファイル](https://drive.google.com/file/d/1UGNl4pWR9NNlKasyVfg1KMWVaXTICqHg/view?usp=sharing)をダウンロード
3. インストールした「OpenVPN GUI」というソフトを起動
4. タスクバーのOpenVPNのアイコンから「Import → ファイルのインポート」を選択し、ダウンロードした設定ファイルを選択する
<img width="486" height="239" alt="openvpn-import" src="https://github.com/user-attachments/assets/ba394ced-9e9a-4f84-8e0c-268e565861c9" />

5. アイコンから「接続」を選択
6. パスワードを求められるので入力（[ここ](https://docs.google.com/spreadsheets/d/1MvagCzarcjsTf_QDVehZxGjmjPgNTbfEheEZCyG3zwg/edit?usp=sharing)のOpenVPN → パスワード）
7. 以降、PC起動時に自動的に接続される

# ルーターVPN
## Windows
1. 「設定」→「ネットワークとインターネット」→「VPN」へ移動
2. 「VPNを追加」を選択
3. 各種項目を入力して「保存」を選択
   - VPNプロバイダー：Windows（ビルドイン）
   - 接続名：好きな名前
   - サーバー名またはアドレス：[ここ](https://docs.google.com/spreadsheets/d/1MvagCzarcjsTf_QDVehZxGjmjPgNTbfEheEZCyG3zwg/edit?usp=sharing)の「ルーターVPN → 接続先アドレス」
   - VPNの種類：事前共有キーを使ったL2TP/IPsec
   - 事前共有キー：[ここ](https://docs.google.com/spreadsheets/d/1MvagCzarcjsTf_QDVehZxGjmjPgNTbfEheEZCyG3zwg/edit?usp=sharing)の「ルーターVPN  → 備考 → 事前共有キー」
   - サインイン情報の種類：ユーザー名とパスワード
      - ユーザー名：[ここ](https://docs.google.com/spreadsheets/d/1MvagCzarcjsTf_QDVehZxGjmjPgNTbfEheEZCyG3zwg/edit?usp=sharing)の「ルーターVPN」の「ユーザー名」
      - パスワード：[ここ](https://docs.google.com/spreadsheets/d/1MvagCzarcjsTf_QDVehZxGjmjPgNTbfEheEZCyG3zwg/edit?usp=sharing)の「ルーターVPN」の「パスワード」
4. 追加したVPN設定の「接続」を選択
5. 以降は「タスクバー」→「ネットワークアイコン」→「VPN」からも接続/切断できる。

## Mac

TODO: あとで書く

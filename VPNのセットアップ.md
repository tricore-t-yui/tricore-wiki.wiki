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

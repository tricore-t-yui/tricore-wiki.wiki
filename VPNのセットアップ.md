# セットアップ
VPNという仕組みを用いることで、社外から社内のサービスにアクセスできるようになります。  
VPN = 自宅などから遠く離れたネットワーク（社内）と通信する仕組みのこと

1. [ここ](https://www.wireguard.com/install/)から「Download Windows Installer」を選択して、接続用のソフトをダウンロード＆インストール（Macでも可）
2. [ここ](https://drive.google.com/drive/folders/1EUAHumlNf2tkXOTo8k6ypWHrmY-vx2YH?usp=sharing)から自身の名前と同じ、接続用の設定ファイルをダウンロード（見当たらない場合は三丸まで）
3. インストールした「WireGuard」というソフトを起動
4. ソフトの「ファイルからトンネルをインポート」を選択し、ダウンロードした設定ファイルを選択
5. 「有効化」を選択することで、社内ネットワークと接続される
6. 以降、PC起動時に自動的に接続される

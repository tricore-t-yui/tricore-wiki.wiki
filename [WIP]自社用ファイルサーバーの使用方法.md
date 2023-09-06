# ローカル(社内のTricoreWifi)で使用する場合
### 1.エクスプローラーを開いて左側のPCをクリック  
![コメント 2023-09-06 153710](https://github.com/tricore-t-yui/tricore-wiki/assets/67255932/9a167a0b-aeea-4a72-acb3-6a78bc1c13d6)  
### 2.上部のネットワーク ドライブの割り当てをクリック  
![コメント 2023-09-06 153842](https://github.com/tricore-t-yui/tricore-wiki/assets/67255932/f3c194b7-080e-4dba-98f6-35398c910298)  
### 3.フォルダーの欄に「\\\192.168.0.100\share」を入力して完了  
![コメント 2023-09-06 154415](https://github.com/tricore-t-yui/tricore-wiki/assets/67255932/0d1b6296-2091-418f-85e5-3891382cb44d)
### 4.エクスプローラーに戻るとshareというドライブが追加されているので、その中に用途に応じてフォルダを作成して使用してください  
![コメント 2023-09-06 154035](https://github.com/tricore-t-yui/tricore-wiki/assets/67255932/d7101184-e9ed-4865-9137-c8904facf52c)


# ローカル以外の外部からアクセスして使用する場合
### 1.[OpenVPNダウンロードサイト](https://openvpn.net/community-downloads/)にアクセスして、使用PCに応じたインストーラーをダウンロード
　　※おおよそWindows 64-bit MSI installerを選んでいただければ問題ないです
### 2.ダウンロードしたインストーラーからOpenVPNをインストール
　　※特に設定等は変更せずにインストーラーをダブルクリックで開いた後にInstall Nowを押してください
![スクリーンショット 2023-09-06 162018](https://github.com/tricore-t-yui/tricore-wiki/assets/67255932/d696d688-886a-4eee-b1ab-1321d42b84c5)
### 3.[設定ファイルダウンロード場所](https://drive.google.com/file/d/1E8Wjx08e_sCpslyKzkPcJJ4Ajm29LB9b/view?usp=sharing)にアクセスしてダウンロード
　　※アクセス権が無い場合は居本まで連絡をお願いします
### 4.OpenVPNを起動し、画面右下のインジケーターからOpenVPNのアイコンを右クリック→「Import」→「ファイルのインポート」
![スクリーンショット 2023-09-06 161155](https://github.com/tricore-t-yui/tricore-wiki/assets/67255932/7cb3609d-a058-4cd3-8347-3611da3f3263)
![スクリーンショット 2023-09-06 161313](https://github.com/tricore-t-yui/tricore-wiki/assets/67255932/58019e7e-e989-4e77-b129-150bca9b19d5)
### 5.先ほどダウンロードした.ovpnという拡張子のファイルを選択してインポートする
### 6.もう一度画面右下のインジケーターからOpenVPNのアイコンを右クリックし、接続を選択
### 7.接続に成功するとインジケーターのOpenVPNアイコンが緑色になるのでその後に「ローカル(社内のTricoreWifi)で使用する場合」と同じ手順を行う
# 概要

Unity公式のクラウドサービスのUnity Gaming Service（以下UGS）ついてまとめております。  
ここでは、全サービス共通の項目についてまとめております。

- [Unityゲーミングサービスのダッシュボード](https://dashboard.unity3d.com/)

それぞれのサービスについては以下を参照
- [[Cloud Content Delivery (CCD)|Cloud Content Delivery]]

# サービスの構成

<img src="Contents/UGS/ugs_composition.png" width="550">

UGSは上記の図のように、プロジェクトごとにEnvironment（環境）を作成することができ、環境ごとに各種サービスを管理するような構成になっています。

# プロジェクトの管理

<img src="Contents/UGS/project_settings.PNG" width="350">

|  名前  |  説明  |
| ---- | ---- |
| General  |  プロジェクト名やアイコンなどの基本設定が行えます。</br>プロジェクトのIDもここから確認できます。  |
|  Environment  |  プロジェクトに属するEnvironment（環境）の設定が行えます。（後述）  |
|  Project Members  |  プロジェクトのメンバーの設定が行えます。（後述）  |

## Environment（環境）の管理

### Environment details

名前などの基本設定が行えます。  
環境固有のIDもここから確認できます。

### Manage access

プロジェクトメンバーの環境へのアクセス権を設定できます。

<img src="Contents/UGS/environment_role.PNG" width="350"> <img src="Contents/UGS/unityid_role.PNG" width="400">

「Environment Role Editor」はUnityID側のロール設定がそのまま適用されます。  
それぞれの権限についての詳細は「プロジェクトメンバーの管理」を参照

TODO：その他の設定については未確認

## プロジェクトメンバーの管理

### Add people or groups to this project

<img src="Contents/UGS/project_member_add.PNG">

- Invite user by email：特定のユーザーをプロジェクトに追加できます。
- Add Org user or group：組織やグループのメンバーをまとめてプロジェクトに追加できます。

### Members of this project

<img src="Contents/UGS/project_member_access.PNG">

「Based on organizational role.」はUnityID側の組織設定が適用されていることを意味します。  
「Access Level」でこのプロジェクトでのアクセス権を設定できます。（組織設定を上書き）

それぞれの権限の詳細は以下（公式の内容を翻訳）

|  権限  |  説明  |
| ---- | ---- |
| Owner  |  プロジェクト オーナーは最高レベルの権限を持ちますが、このプロジェクトに対してのみです。 サービス データを表示および編集できます。 プロジェクトの名前を変更したり、管理または所有する別の組織にプロジェクトを譲渡したりできます。 また、特定のユーザーの権限レベルを追加および編集することもできます (ただし、このプロジェクトのみ)。  |
|  Manager  |  プロジェクト マネージャーには多くの権限がありますが、このプロジェクトに対してのみです。 プロジェクトの名前を変更したり、管理または所有する別の組織にプロジェクトを譲渡したりできます。 また、特定のユーザーのアクセス許可レベルを追加および編集することもできます (ただし、このプロジェクトのみ)。メンバーを所有者に昇格させることはできません。  |
|  User  |  プロジェクト ユーザーはデータを表示および編集できますが、ユーザー ロールを編集することはできません (自分自身を削除する場合を除く)。  |

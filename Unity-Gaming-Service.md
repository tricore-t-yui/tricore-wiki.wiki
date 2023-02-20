# 概要

Unity公式のクラウドサービスのUnity Gaming Service（以下UGS）ついてまとめております。  
UGSには、様々なサービスが存在しますが、ここでは全サービス共通の項目についてまとめております。

- [Unityゲーミングサービスのダッシュボード](https://dashboard.unity3d.com/)

## サービスの構成

<img src="Contents/UGS/ugs_composition.png" width="550">

UGSは上記の図のように、プロジェクトごとにEnvironment（環境）を作成することができ、環境ごとに各種サービスを管理するような構成になっています。  
そのため、初期設定のフローとしては

1. 組織の設定
2. プロジェクトの設定
3. Environment（環境）の設定
4. UGSで扱うサービスごとの設定
5. Unity側でUGSで追加したプロジェクトにアクセスできるようにする設定

となっております。

# 組織の設定

<img src="Contents/UGS/organizations_settings1.png">

|  名前  |  説明  |
| ---- | ---- |
| Organization Settings |  組織に関する基本設定を行います。  |
| Organization Members |  組織に属するメンバーの設定を行います。</br> プロジェクトのメンバー設定とは別です。 |

組織に関する設定は[UnityID](https://id.unity.com/organizations/15668174963577?_ga=2.85557786.208525310.1676857642-1479095699.1675140826&_gac=1.158425672.1676427395.CjwKCAiA_6yfBhBNEiwAkmXy51RHnHRaw5kmWlKuV7dT4MARsMIq4STeMSC1OcUfVtYt-ZsbNMav-xoCTa0QAvD_BwE)で行い、その設定内容がUGS側の画面に反映されます。

# プロジェクトの設定

## プロジェクトの追加と基本設定

<img src="Contents/UGS/project_settings1.png" width="">

ここから、プロジェクトの追加や基本設定が行えます。  
追加したあとに「▼」で選択したプロジェクトが以下で設定する内容と対象となります。

<img src="Contents/UGS/project_settings2.png" width="">

|  名前  |  説明  |
| ---- | ---- |
| General  |  現在選択中のプロジェクトの基本設定を行います。</br>プロジェクトのIDもここから確認できます。  |
|  Environment  |  プロジェクトに属するEnvironment（環境）の設定が行えます。</br>（[Environment（環境）の管理](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity-Gaming-Service#environment%E7%92%B0%E5%A2%83%E3%81%AE%E7%AE%A1%E7%90%86)）  |
|  Project Members  |  プロジェクトのメンバーの設定が行えます。</br>（[プロジェクトメンバーの管理](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity-Gaming-Service#%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%83%A1%E3%83%B3%E3%83%90%E3%83%BC%E3%81%AE%E7%AE%A1%E7%90%86)）  |

## プロジェクトメンバーの管理

### Add people or groups to this project

<img src="Contents/UGS/project_member_add.PNG">

プロジェクトへメンバーを追加できます。  
組織設定側で「Manager」以上のメンバーは自動で追加されるため、「User」となっているメンバーを追加するための設定です。

- Invite user by email：特定のユーザーをプロジェクトに追加できます。
- Add Org user or group：組織やグループのメンバーをまとめてプロジェクトに追加できます。

### Members of this project

追加した「User」メンバーアクセス権限を設定できます。  
自動で追加されている「Manager」メンバーの権限も設定できます。

<img src="Contents/UGS/project_member_access.PNG">

- Based on organizational role.
   - UnityID側の組織設定が適用されていることを意味します。
- Access Level
   - そのプロジェクト内でのアクセス権を設定できます。
   - 追加直後は組織設定側の権限が設定されますが、変更も可能です。  
   （例：組織は「User」だけど、プロジェクトでは「Manager」）
   - メンバーの追加を行う際に、メンバー個別に追加した場合は、それぞれに権限を設定できますが「All Org User」から組織内のメンバーをまとめて追加した場合は、個別に権限を変更することはできない。  
   （「Manager」に変えた場合、組織内の全ての「User」メンバーに付与されることになる）

### それぞれの権限のアクセス範囲について

「Owner」と「Manager」のアクセス範囲はほとんど変わらず、サービス全体の確認や編集などが行えます。
「User」はサービス全体の設定内容の確認はできるものの、編集は一切できません。

以下はアクセス範囲に関する公式の内容を翻訳

|  権限  |  説明  |
| ---- | ---- |
| Owner  |  プロジェクト オーナーは最高レベルの権限を持ちますが、このプロジェクトに対してのみです。 サービス データを表示および編集できます。 プロジェクトの名前を変更したり、管理または所有する別の組織にプロジェクトを譲渡したりできます。 また、特定のユーザーの権限レベルを追加および編集することもできます (ただし、このプロジェクトのみ)。  |
|  Manager  |  プロジェクト マネージャーには多くの権限がありますが、このプロジェクトに対してのみです。 プロジェクトの名前を変更したり、管理または所有する別の組織にプロジェクトを譲渡したりできます。 また、特定のユーザーのアクセス許可レベルを追加および編集することもできます (ただし、このプロジェクトのみ)。メンバーをオーナーに昇格させることはできません。  |
|  User  |  プロジェクト ユーザーはデータを表示および編集できますが、ユーザー ロールを編集することはできません (自分自身を削除する場合を除く)。  |

## Environment（環境）の管理

「Add environment」から追加を行えます。  
追加した環境は「Your Environments」の欄に表示されるので、そこから環境ごとの設定を行います。（以下参照）

### Environment details

名前などの基本設定が行えます。  
環境固有のIDもここから確認できます。

### Manage access

プロジェクトメンバーの環境へのアクセス権を設定できます。

<img src="Contents/UGS/environment_manage_access1.png" width="">

「Edit all resource」は編集や確認、「View all resource」は確認のみが行える、という意味となります。  
それぞれの権限についての詳細は「[プロジェクトメンバーの管理](https://github.com/tricore-t-yui/tricore-wiki/wiki/Unity-Gaming-Service#%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%83%A1%E3%83%B3%E3%83%90%E3%83%BC%E3%81%AE%E7%AE%A1%E7%90%86)」を参照

<img src="Contents/UGS/environment_role.PNG" width="">

こちらの「Environment role Editor」については、調べてみても詳細は分からなかったため、引き続き調査いたします。
ひとまず、権限に関わらずチェックを外しておいて問題ないかと思います。  
「「User」メンバーでも、このチェックが付いていれば権限の変更が行える」ということかとも思いましたが、設定を変えてみても特に変化はありませんでした。  
その他のチェック項目についても、必要があれば調査いたします。

# UGSで扱うサービスごとの設定

それぞれのサービスのwikiをご確認ください。

- [[Cloud Content Delivery (CCD)|Cloud Content Delivery]]

# Unity側でUGSで追加したプロジェクトにアクセスできるようにする設定

例えば、CCDに追加したアセットにアクセスする場合もそうですが、Unity側からUGSの各種サービスにアクセスする場合は、以下の設定が必要です。

<img src="Contents/UGS/unity_ugs_settings1.png" width="">

**ProjectSettings**の**Service**から、UGSで設定した組織とプロジェクトを登録します。  
事前に**UnityHub**でログインしていれば、赤枠からそれぞれ登録できます。

**Link project ID**を押して、プロジェクト名やプロジェクトIDなどが表示されていれば成功です。
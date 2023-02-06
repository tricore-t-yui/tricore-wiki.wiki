# 命名規則
- 基本的にはUpperCamelCase(=PascalCase), camelCaseを使用する  
　※DEFINE_MACROのみUPPER_SNAKE_CASEを使用する
- snake_caseや m_ 、 m 、 _ のようなプリフィックスは使わない
- 定義のないものに関しては.NETの[命名ガイドライン](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)を基準とする

### UpperCamelCaseに該当するもの
- ファイル
- 名前空間(namespace)
- クラス
- enum
- 定数
- public メンバ変数
- プロパティ
- 関数(メソッド)
- region
- 構造体
- タプルの返り値の名称

### lowerCamelCaseに該当するもの
- ローカル変数
- シリアライズフィールド
- 引数
- プライベートメンバ変数

### UPPER_SNAKE_CASEに該当するもの
- DEFINE_MACRO

### 省略表記に関いて
- 省略表記は基本使用しない
  ※例外としてスコープが数行で用途が明確な変数の場合のみ省略可能(例: t = transform)
- 広く使われている省略は使用可能(例: id = identifier, i = iterator)


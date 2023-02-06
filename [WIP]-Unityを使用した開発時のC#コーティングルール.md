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

### 定数
- UpperCamelCase
- 基本的にはstatic readonlyで定義する
- constを使用すべき場面は定数の値が将来的に変わる可能性が限りなく0に近い場合(例:Pi = 3.14)  
外部のDLLから参照されることがなく、パフォーマンスのチューニングが必要な場合

### 省略表記に関いて
- 省略表記は基本使用しない
  ※例外としてスコープが数行で用途が明確な変数の場合のみ省略可能(例: t = transform)
- 広く使われている省略は使用可能(例: id = identifier, i = iterator)

# コーディングスタイル
### インデント
- タブの使用は禁止。タブの代わりに半角4文字分のスペースを使用する

### #region
- 原則使用禁止

### 修飾子とキーワード
- 基本的に記述を省略できる場合は省略(例:private, this, base)

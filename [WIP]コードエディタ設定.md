### VS Code環境構築手順
1. VS Codeをインストール
    - https://code.visualstudio.com/download
2.  下記に記載している必須の拡張機能を追加
3.  [エディタのフォーマッタファイル](https://drive.google.com/file/d/18EsN4WPHtawYj0D9Hz4UkcU6T04wMj_P/view?usp=sharing)、[VSCode設定ファイル](https://drive.google.com/file/d/13zT4qwvjw9wJ9w2OhzN7IWvfPxuz132n/view?usp=sharing)を適応

### 拡張機能
- 必須
    - C#
        - C#コードを書く上で必須
    - C# XML Documentation Comments
        - 「///」と打つと自動でドキュメントコメントのテンプレートを生成してくれる
    - EditorConfig for VS Code
        - 保存時に自動でコードフォーマットを実行させるための拡張機能
    - Code Spell Checker
        - スペルミスを指摘してくれる拡張機能
        - プロジェクト固有の英単語を使う場合はVSCode設定ファイルに追記する必要がある(例：Gacha)
    - Gitlens - Git supercharged
        - 行単位で誰が変更を行ったかなどを見れるようになる

- 推奨
    - Auto-Using for C#
        - クラス名等を書くと自動でusingを追記してくれる
    - Debugger for Unity
        - VSCodeとUnityでブレークポイントなどを置いたデバッグを可能にする
    - Japanese Language Pack for Visual Studio Code
        - 日本語化
    - Trailing Spaces
        - 不要なスペースを強調表示してくれる
    - TODO Highlight
        - TODOコメントを強調表示してくれるため対応漏れ防止に
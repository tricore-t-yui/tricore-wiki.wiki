# 基本的な考え方
- 明確で簡潔な名前をつける
- 名前から役割や型が推測できるようにする
- 一貫性のある命名規則にする

## ～可能という意味合いの変数や関数
- can 動詞
    - 例：CanMovePlayer、CanLoadSaveData
- is 動詞+able（トライコアでは主にこっちを使う）
    - 例：IsMovablePlayer,IsLoadableSaveData

## データクラス関連
- Data
    - 色々な値をまとめたデータ群を表すときに使う
    - 例：PlayerData(体力やスタミナなど)
- Settings
    - 設定項目などゲーム中に変動しない値をまとめたデータ群を表すときに使う  
    - 例：PlayerSettings(初期の体力や経験値テーブルなど）
- Model
    - MVCやMVPなどを使った設計をする際のモデルクラスのに使う  
意味合いはDataとあまり変わらないが明示的にMVCやMVPのモデルクラスということを指す
    - 例：PlayerData(体力やスタミナなど)
# Bot思考仕様書 ― 評価値方式・実装者向け

> **本資料内の型名・変数名・関数名は、実装イメージを共有するための仮称である。**  
> 実際の命名、Blueprintの分割、クラスの配置は実装者に委ねる。  
> 一方で、候補生成・予測・評価・選択という処理の責務と順序は、本資料を基準とする。

---

<a id="toc"></a>

## 目次

### A. 基本設計

1. [資料の目的と対象範囲](#purpose)
2. [Bot AIの基本思想](#principles)
3. [評価値方式の全体像](#utility-overview)
4. [1ターンで決定する行動プラン](#action-plan)

### B. データと処理

5. [準備する列挙型・データ構造の例](#types)
6. [Bot思考の処理フロー](#process-flow)
7. [行動プラン候補の生成](#candidate-generation)
8. [候補の除外と枝刈り](#candidate-pruning)
9. [行動後状態の予測](#prediction)

### C. 評価値

10. [評価値の設計原則](#score-principles)
11. [初期点数表](#score-table)
12. [共通評価処理](#common-scoring)
13. [アイテム別評価](#item-scoring)
14. [宣言・コール・ユビ数の評価](#action-scoring)

### D. 強さと性格

15. [強さパラメータ](#strength)
16. [先読み段階の詳細](#planning)
17. [性格パラメータ](#personality)
18. [Chaosの詳細](#chaos)
19. [宣言頻度と宣言方針](#declaration)

### E. 実装・検証

20. [最終候補の選択](#selection)
21. [疑似コード](#pseudocode)
22. [完全な計算例](#worked-example)
23. [デバッグ仕様](#debug)
24. [実装手順](#implementation)
25. [テストケース](#tests)
26. [初期実装の完了条件](#completion)

---

<a id="purpose"></a>

# A. 基本設計

## 1. 資料の目的と対象範囲

本資料は、インゲーム中のBotが、現在の公開情報から1ターン分の行動を決定する方法を定義する。

Botが決定するものは以下。

- 親の場合のコール数
- ユビの上げ下げ宣言を行うか
- 宣言する場合の内容
- 使用するアイテム
- アイテムの対象
- 最終的な上げユビ数
- 必要に応じたTaunt

本資料では、これらを別々に決めず、**整合した1つの行動プランとして生成・評価・選択する**。

ゲームルール、各アイテムの効果、解決順、上がり裁定そのものは別資料を正とする。

[目次へ戻る](#toc)

---

<a id="principles"></a>

## 2. Bot AIの基本思想

### 2.1 Botの目的

Botの目的は、自分のライフを0にして上がることである。

このゲームでは、ライフを守ることが常に正解ではない。  
特に、**FreezeCrashを確実なタイミングで使い、自分のライフを減らすこと**が、最も確実に勝率を高める主要戦略となる。

Botは、概ね以下の順で行動価値を判断する。

1. 自分が確実に上がれる
2. 相手の確実な上がりを阻止できる
3. 自分のライフを確実に減らせる
4. 次のFreezeCrashへつながる準備ができる
5. 相手のFreezeCrash準備を崩せる
6. アイテム所持枠の溢れを防げる
7. 親のコール成立、または親のコール妨害に寄与できる
8. 性格に合った行動である

### 2.2 強さと性格を分離する

#### 強さ

強さは、Botがどこまで状況を理解し、どの程度正しい候補を選べるかを表す。

- 判断精度
- 先読み段階

#### 性格

性格は、合理性が近い複数候補のうち何を好むかを表す。

- アイテム積極性
- 大胆さ
- 妨害志向
- Chaos
- 宣言頻度
- 宣言方針
- Taunt傾向

性格は明確な確定上がりを覆さない。  
性格補正は、主に**同程度の合理的候補を差別化するため**に使う。

### 2.3 パラメータ数を抑える

アイテムごとの使用率は持たせない。

例えば、以下のような個別パラメータは原則として用意しない。

```text
FreezeCrashUseRate
FreezeUseRate
StealUseRate
GravityUseRate
ProtectUseRate
```

各アイテムの合理性は共通評価項目で決まり、性格差は少数の共通パラメータで表現する。

[目次へ戻る](#toc)

---

<a id="utility-overview"></a>

## 3. 評価値方式の全体像

評価値方式とは、アイテムや行動へ感覚的に点数を付ける仕組みではない。

**各行動プランを実行した後の状態を予測し、その予測結果を共通の評価項目で採点する仕組み**である。

```text
現在の公開状態
    ↓
実行可能な行動プラン候補を生成
    ↓
各候補を実行した後の状態を仮計算
    ↓
共通の点数表で採点
    ↓
性格補正を加算
    ↓
候補を点数順に並べる
    ↓
判断精度に応じて上位候補から選択
    ↓
選択した行動プランを実行
```

評価対象は「FreezeCrashを使う」といった単独行動ではない。

以下をまとめた1セットを評価する。

```text
コール数
＋ 宣言有無
＋ 宣言内容
＋ 使用アイテム
＋ アイテム対象
＋ 最終上げユビ数
```

これにより、宣言・アイテム・ユビ数・コール数の矛盾を防ぐ。

[目次へ戻る](#toc)

---

<a id="action-plan"></a>

## 4. 1ターンで決定する行動プラン

### 4.1 親の場合

```text
コール数
宣言するか
宣言内容
使用アイテム
アイテム対象
最終上げユビ数
```

### 4.2 親以外の場合

```text
宣言するか
宣言内容
使用アイテム
アイテム対象
最終上げユビ数
```

### 4.3 行動プラン単位で評価する理由

各項目を別処理で決めると、以下の矛盾が起きやすい。

- Truth型がAllUpを宣言したのに中間本数を選ぶ
- Lie型の宣言と最終状態が完全反転していない
- FreezeCrash準備としてAllDownしたいのに、別処理で上げユビが選ばれる
- Gravity使用後の合計を前提としないコール数を選ぶ
- 「アイテムを使用しない前提」と「アイテム使用後のユビ数」が混在する

行動プランをセットで作ることで、1候補内の整合性を保証する。

[目次へ戻る](#toc)

---

<a id="types"></a>

# B. データと処理

## 5. 準備する列挙型・データ構造の例

以下は仮称であり、Blueprint Enum、Structure、Data Assetなど実装形式は問わない。

## 5.1 宣言内容

```text
EDeclarationType

None
AllUp
AllDown
```

## 5.2 宣言頻度

```text
EDeclarationFrequency

Never
Sometimes
Always
```

## 5.3 宣言方針

```text
EDeclarationBehavior

Truth
Lie
Random
```

## 5.4 先読み段階

```text
EPlanningLevel

Immediate
NextSelfAction
OpponentNextAction
```

## 5.5 行動候補

```text
FBotActionCandidate

CallNumber                 : int
DeclarationType            : EDeclarationType
ItemType                    : EItemType
ItemTargetPlayerIndex       : int
FinalRaisedFingerCount      : int

PredictedResult             : FBotPredictedResult
ScoreBreakdown              : FBotScoreBreakdown
TotalScore                  : float

IsValid                     : bool
InvalidReason               : string
SelectionReason             : string
```

補足：

- 親以外では`CallNumber`を未使用値にする
- 対象不要アイテムでは`ItemTargetPlayerIndex`を未使用値にする
- アイテムを使用しない場合は`ItemType=None`とする

## 5.6 状況スナップショット

```text
FBotDecisionContext

SelfPlayerIndex             : int
CallerPlayerIndex           : int
CurrentCallNumber            : int
IsSelfCaller                 : bool

PlayerLives                 : int array
RaisedFingerCounts          : int array
FrozenFingerCounts          : int array
VisibleItems                : item array per player

SelfUsableFingerCount       : int
CanUseItemThisTurn          : bool
RemainingInputTime          : float

BotParameters               : FBotParameters
RandomSeed                  : int
```

## 5.7 行動後の予測結果

```text
FBotPredictedResult

SelfLifeAfter                       : int
PlayerLivesAfter                    : int array
FrozenFingerCountsAfter             : int array

PredictedTotalRaisedFingerCount     : int
CallDifference                      : int

PredictedOfficialFinisherIndex      : int
SelfFinishes                        : bool
OpponentFinishes                    : bool

SelfCanUseFreezeCrashNext           : bool
OpponentCanFinishWithFreezeCrashNext: bool
DangerousOpponentIndex              : int

SelfItemCountAfter                  : int
SelfKeepsStrongItemCombo            : bool
```

## 5.8 評価内訳

```text
FBotScoreBreakdown

SelfFinishScore                     : float
OpponentFinishPenalty               : float
OpponentFinishBlockScore            : float

SelfLifeReductionScore              : float
FreezeCrashPreparationScore         : float
OpponentPreparationBlockScore       : float

CallControlScore                    : float
ItemCapacityScore                   : float
ItemPreservationScore               : float
UselessActionPenalty                : float

ItemAggressionScore                 : float
RiskTakingScore                     : float
InterferenceScore                   : float
ChaosScore                          : float
DeclarationScore                    : float
TauntScore                          : float
```

## 5.9 Botパラメータ

```text
FBotParameters

// 強さ
DecisionAccuracy            : float  // 0.0～1.0
PlanningLevel               : EPlanningLevel

// 性格
ItemAggression              : float  // 0.0～1.0
RiskTaking                  : float  // 0.0～1.0
InterferenceBias            : float  // 0.0～1.0
Chaos                       : float  // 0.0～1.0

DeclarationFrequency        : EDeclarationFrequency
DeclarationBehavior         : EDeclarationBehavior

TauntRate                   : float  // 0.0～1.0
```

`Sometimes`の宣言率は初期実装では固定50%とし、必要になった時だけ別パラメータ化する。

[目次へ戻る](#toc)

---

<a id="process-flow"></a>

## 6. Bot思考の処理フロー

```text
1. 現在の公開情報から判断コンテキストを作る

2. コール数候補を作る
   ※親の場合のみ

3. アイテム候補を作る
   ・所持アイテム
   ・対象別候補
   ・使用しない

4. 最終上げユビ数候補を作る

5. 宣言候補を作る

6. 各候補の組み合わせから行動プラン候補を作る

7. ルール違反・性格設定違反・明確な自滅候補を除外する

8. 各候補を実行した後の状態を予測する

9. 共通点数表で基本点を計算する

10. 先読み段階に応じた将来評価を追加する

11. 性格補正を追加する

12. 合計点で候補を順位付けする

13. 判断精度に応じて上位候補から選ぶ

14. 選択した行動プランを保存する

15. ゲーム進行の各タイミングで内容を実行する

16. 候補一覧、点数内訳、選択理由をデバッグ表示する
```

[目次へ戻る](#toc)

---

<a id="candidate-generation"></a>

## 7. 行動プラン候補の生成

## 7.1 コール数候補

親の場合のみ生成する。

候補を全数値から作る必要はない。  
成立可能性がある範囲を中心に3～5個程度へ絞る。

候補例：

- 他プレイヤーの予測合計
- 他プレイヤーの予測合計＋自分が出せる本数
- 現在合計付近
- ~公開宣言から推定した合計付近~ ※候補生成時点だと自身以外の宣言を知れないので無し
- 判断精度が低い場合のみ、近傍の誤差候補

例：

```text
他プレイヤー予測合計：4
自分の操作可能本数：0～2

主候補：
4、5、6

低判断精度用の誤差候補：
3、7
```

## 7.2 アイテム候補

```text
所持アイテムA
所持アイテムB
アイテムを使用しない
```

対象指定アイテムは、対象ごとに別候補とする。

```text
Steal → Player 0
Steal → Player 1
Steal → Player 2
```

## 7.3 最終上げユビ数候補

操作可能範囲をすべて候補化する。

```text
操作可能数3
→ 0、1、2、3
```

## 7.4 宣言候補

```text
宣言しない
AllUp
AllDown
```

宣言頻度と宣言方針による制限は、候補生成時または除外時に適用する。

## 7.5 組み合わせ例

親で以下の場合：

```text
コール候補：4、5、6
アイテム候補：FreezeCrash、Gravity、使用なし
ユビ候補：0、1、2
宣言候補：なし、AllUp、AllDown
```

単純組み合わせ数：

```text
3 × 3 × 3 × 3 = 81候補
```

ここから不正候補を除外する。

1ターンに一度の計算であり、数十～数百候補程度なら実装上許容しやすい。  
候補数が増えすぎる場合は、次節の枝刈りを使う。

[目次へ戻る](#toc)

---

<a id="candidate-pruning"></a>

## 8. 候補の除外と枝刈り

## 8.1 ルール上不可能な候補

- 所持していないアイテム
- 無効な対象
- 操作可能範囲外のユビ数
- アイテム使用不可時の使用候補
- 既に無効なプレイヤーを対象とする候補

## 8.2 宣言設定に反する候補

### Never

```text
宣言あり候補を除外
```

### Always

```text
宣言なし候補を除外
```

### Truth

```text
AllUp宣言＋全上げ以外を除外
AllDown宣言＋全下げ以外を除外
```

### Lie

```text
AllUp宣言＋全下げ以外を除外
AllDown宣言＋全上げ以外を除外
```

Lieは分かりやすさを優先し、必ず完全反転する。  
中間本数は選択しない。

### Random

宣言内容と最終状態を関連付けず、合法な組み合わせを残す。

## 8.3 明確な自滅候補

原則として以下を除外する。

- 自分は上がらず、相手だけが正式上がりになるFreezeCrash
- 効果対象が存在しないSteal
- 自分の確定勝利準備だけを壊すProtect
- 親以外で、親の成立を確実に助けるGravity
- 自分が親で、成立を確実に遠ざけるGravity

低難易度を表現する場合も、完全に無意味な候補を残すのではなく、**先読み不足や判断精度によって評価できない**形を推奨する。

## 8.4 候補数削減の実装順

候補数が多い場合は、以下の順で枝刈りする。

1. ルール上不可能
2. 宣言設定に不一致
3. 無効対象
4. 明確な相手確定上がり
5. 同一結果になる重複候補
6. コール数の遠すぎる候補

[目次へ戻る](#toc)

---

<a id="prediction"></a>

## 9. 行動後状態の予測

各候補について、実際のゲーム状態を変更せずに結果を仮計算する。

### 9.1 予測する内容

- 各プレイヤーのライフ
- Freeze状態
- 最終上げユビ合計
- コール数との差
- 正式上がり予定者
- 自分の残りアイテム
- 強いアイテム組み合わせの維持
- 次回、自分がFreezeCrashを使える状態か
- 次回、相手がFreezeCrashで上がれる状態か

### 9.2 共通ゲーム処理を利用する

可能ならゲーム本体と同じ以下の処理を、仮状態へ適用できるようにする。

- アイテム効果計算
- FreezeCrash対象計算
- 上がり候補計算
- 正式上がり裁定
- 最終上げユビ合計計算

Bot専用に効果処理を複製すると、ゲーム本体との仕様差が生じる。

### 9.3 予測は完全な未来シミュレーションではない

他プレイヤーの数ターン先まで全分岐を探索しない。

本仕様の先読みは、現在候補を実行した後に、

- 次の自分の行動機会
- 相手の次の確定上がり機会

だけを簡易判定する。

[目次へ戻る](#toc)

---

<a id="score-principles"></a>

# C. 評価値

## 10. 評価値の設計原則

### 10.1 点数帯を分ける

重要度の違う評価は、点数の桁を分ける。

```text
確定上がり：10000
性格補正：最大200程度
```

これにより、性格が確定勝利を逆転しない。

### 10.2 点数は行動ではなく結果へ付ける

悪い例：

```text
FreezeCrashだから+500
Gravityだから+100
```

良い例：

```text
FreezeCrashで自分が上がるから+10000
Gravityでコール差が1改善するから+200
```

同じアイテムでも状況によって点数は変わる。

### 10.3 「使用しない」も候補にする

アイテムを温存する行動にも評価値を付ける。

これにより、無駄撃ちせず、所持枠が満杯の時だけ使用しやすくできる。

### 10.4 性格補正は小さくする

性格補正は基本点の10%以下を目安とし、合理的な大差を覆さない。

[目次へ戻る](#toc)

---

<a id="score-table"></a>

## 11. 初期点数表

以下を初期実装値とする。  
ゲームプレイ確認後に調整するが、実装開始時はこの値を基準にする。

| 評価項目 | 初期点 |
|---|---:|
| 自分が正式上がり | +10,000 |
| 相手だけが正式上がり | 候補除外 |
| 相手の次回確定上がりを阻止 | +3,000 |
| 自分のLifeを確実に1減らす | +2,000 |
| FreezeCrash準備完成 | +800 |
| FreezeCrash準備進行 | +300 |
| 相手のFreezeCrash準備を崩す | +600 |
| 親のコール完全一致予測 | +400 |
| ~親以外がコール一致を確実に崩す~<br>※親以外はコール数を把握しないので無し | ~+400~ |
| コール差を1改善 | +200 |
| コール差を2以上改善 | +300 |
| アイテム2個所持時に1個使用 | +150 |
| 強いアイテム組み合わせを維持 | +200 |
| 実質効果なし | -300 |
| 自分の強い準備を壊す | -600 |
| 性格補正合計 | 原則 -200～+200 |

### 11.1 コール差の定義

```text
CallDifference =
abs（予測最終上げユビ合計 - コール数）
```

親の場合は差が小さいほど高評価。  
親以外の場合は一致を避けられるほど高評価とする。

### 11.2 ライフ減少点

自分のLifeを1減らすごとに+2,000。

即時上がり時は、

```text
自己正式上がり +10,000
自己Life減少 +2,000
```

の両方を加算してよい。

[目次へ戻る](#toc)

---

<a id="common-scoring"></a>

## 12. 共通評価処理

各候補について以下の順で採点する。

### 12.1 勝敗評価

```text
自分が正式上がり
→ +10,000

相手だけが正式上がり
→ 候補除外

現在存在する相手の次回確定上がりを消す
→ +3,000
```

### 12.2 自己ライフ評価

```text
自分のLifeが1減る
→ +2,000
```

### 12.3 準備評価

先読み段階が対応している場合のみ計算する。

```text
次の自分の行動でFreezeCrash可能
→ +800

準備は進むが未完成
→ +300

相手の次回FreezeCrash勝利を崩す
→ +600
```

### 12.4 コール評価

親：

```text
差0      → +400
差1改善  → +200
差2以上改善 → +300
```

親以外：

```text
一致を確実に崩す → +400
一致確率を下げる → +200
一致を助ける     → マイナスまたは候補除外
```

### 12.5 所持枠評価

```text
アイテム2個所持
かつ
1個使用する
→ +150
```

### 12.6 温存評価

```text
Freeze＋FreezeCrashセット維持
→ +200

次回確定上がりに必要なFreezeCrashを維持
→ +200
```

### 12.7 無駄・悪化評価

```text
実質効果なし
→ -300

自分の確定準備を壊す
→ -600
```

### 12.8 性格補正

最後に性格補正を加える。  
合計は原則±200以内とする。

[目次へ戻る](#toc)

---

<a id="item-scoring"></a>

## 13. アイテム別評価

## 13.1 FreezeCrash

評価する結果：

- 自分が正式上がりするか
- 自分のLifeが減るか
- 他人だけが正式上がりしないか
- 対象人数
- 次回まで温存する価値
- 所持枠が満杯か

基本判断：

```text
自分が正式上がり
→ 最優先

自分のLifeが減り、他人が上がらない
→ 高評価

自分は上がらず、他人だけが上がる
→ 除外
```

性格補正：

- 大胆さ：巻き込みリスクを許容
- Chaos：対象人数が多いほど加点
- アイテム積極性：即時使用を加点

## 13.2 Freeze

評価する結果：

- 自分がFreezeCrash対象になるか
- FreezeCrash準備が完成するか
- 相手の確定勝利準備を作らないか
- Freeze対象ユビ総数
- 所持枠が満杯か

基本判断：

```text
自分がFreezeCrash所持
かつ
Freeze後に自己対象になる
→ 高評価

相手の次回確定勝利を準備
→ 大幅減点または除外
```

性格補正：

- Chaos：対象ユビ総数が多いほど加点
- 大胆さ：多人数巻き込みを加点
- アイテム積極性：使用を加点

## 13.3 Steal

対象ごとに別候補とする。

優先評価：

1. 次回確定上がり可能な相手
2. Life1でFreezeCrash所持の相手
3. Freeze＋FreezeCrash所持の相手
4. FreezeCrash所持の相手
5. アイテム2個所持の相手
6. 直前に自分を妨害した相手

性格補正：

- 妨害志向：脅威の高い対象へ加点
- Chaos：戦況が大きく変わる対象へ加点

## 13.4 Gravity

自分が親：

```text
使用後にコール数へ近づく
→ 加点
```

自分が親以外：

```text
使用後にコール一致を崩す
→ 加点

使用後にコール一致へ近づく
→ 減点
```

性格補正：

- Chaos：結果の振れ幅が大きいほど加点
- 妨害志向：親妨害時に加点
- アイテム積極性：枠消化時に加点

## 13.5 Protect

評価する結果：

- 自分の重要アイテムを守れるか
- 自分の確定勝利準備を維持できるか
- 実際に防ぐ対象が存在するか

単にLifeを守るだけでは高評価にしない。

性格補正：

- Chaos：高いほど減点
- 大胆さ：高いほど減点
- アイテム積極性：有効な防御時のみ加点

[目次へ戻る](#toc)

---

<a id="action-scoring"></a>

## 14. 宣言・コール・ユビ数の評価

## 14.1 コール数

コール数だけを単独選択しない。

以下を含む行動プラン全体で評価する。

- コール数
- アイテム使用後の予測合計
- 最終上げユビ数
- 他プレイヤーの公開宣言

強い候補は、予測最終合計とコール数の差が小さい。

## 14.2 最終上げユビ数

全合法本数を候補とする。

評価項目：

- 親ならコール成立へ近づくか
- 親以外ならコール成立を崩すか
- AllDownでFreezeCrash準備ができるか
- 宣言方針と整合するか
- Chaos的に極端な状態か

## 14.3 宣言

宣言は行動プランの候補制約と性格表現に使う。

### Truth

```text
AllUp宣言＋全上げ
AllDown宣言＋全下げ
```

だけが有効。

### Lie

```text
AllUp宣言＋全下げ
AllDown宣言＋全上げ
```

だけが有効。

### Random

宣言と実行を関連付けない。

### Sometimes

候補生成時に、

```text
宣言あり候補
宣言なし候補
```

の両方を残し、宣言あり候補へ固定確率または小さな性格補正を適用する。

初期実装では50%を使用する。

[目次へ戻る](#toc)

---

<a id="strength"></a>

# D. 強さと性格

## 15. 強さパラメータ

## 15.1 判断精度

```text
DecisionAccuracy : float
0.0～1.0
```

評価点そのものを歪めるのではなく、評価後の順位からどの候補を選ぶかへ反映する。

初期目安：

| 判断精度 | 選択方式 |
|---:|---|
| 0.0～0.39 | 上位3候補から重み付き抽選 |
| 0.4～0.69 | 上位2候補から重み付き抽選 |
| 0.7～0.94 | 1位中心、低確率で2位 |
| 0.95～1.0 | ほぼ常に1位 |

ルール違反や候補除外済み行動は、判断精度が低くても選ばない。

## 15.2 先読み段階

```text
PlanningLevel : EPlanningLevel
```

先読みは、未来を何ターンも完全シミュレーションする機能ではない。

**どの将来評価項目まで有効にするか**を表す。

詳細は次節で定義する。

[目次へ戻る](#toc)

---

<a id="planning"></a>

## 16. 先読み段階の詳細

## 16.1 基本思想

先読み段階ごとに別の高度なAIを作る必要はない。

同じ候補生成・同じ基本評価を使用し、段階に応じて計算する評価項目を増やす。

```text
Immediate
→ 即時結果だけ

NextSelfAction
→ 次の自分のアイテム使用機会まで追加

OpponentNextAction
→ 相手の次の確定上がりまで追加
```

## 16.2 Level 0：Immediate

現在の候補を実行した直後だけを見る。

評価する：

- 今すぐ自分が上がるか
- 今すぐ自分のLifeが減るか
- 今すぐ相手が上がるか
- 今ターンのコールへ近づくか
- アイテム枠が空くか

評価しない：

- Freezeから次回FreezeCrashへつながるか
- アイテムセットを温存する価値
- 相手が次回FreezeCrashで上がれるか
- 相手の準備を崩す価値

実装上は以下を0点にする。

```text
FreezeCrashPreparationScore
OpponentPreparationBlockScore
ItemPreservationScore
```

## 16.3 Level 1：NextSelfAction

現在候補を実行した後、**次の自分のアイテム使用機会に何ができるか**を簡易判定する。

追加評価：

- Freeze後、自分がFreezeCrash対象になるか
- Steal後、Freeze＋FreezeCrashが揃うか
- FreezeCrashを温存すれば次回確定上がりできるか
- 2個のアイテムの組み合わせ価値
- AllDownによってFreeze準備が進むか

### 評価方法

他プレイヤーの未来行動を完全にはシミュレーションしない。

```text
現在候補を実行した後の仮状態を作る
↓
他プレイヤーの状態は、その時点から大きく変化しないと仮定
↓
次回自分が所持アイテムを使った場合の可否だけ判定
```

判定例：

```text
自分がFreezeCrashを所持
かつ
候補実行後にFrozenFingerCount > 0
→ SelfCanUseFreezeCrashNext = true
```

```text
FreezeCrash使用時に自分のLifeが0になる
→ 次回確定上がり準備として高評価
```

### 点数

```text
次回FreezeCrashで自己Life減少可能
→ +800

準備は進むが未完成
→ +300

強いアイテムセット維持
→ +200
```

## 16.4 Level 2：OpponentNextAction

Level 1に加え、**相手の次の行動機会に確定上がりが存在するか**を簡易判定する。

追加評価：

- Life1かつFreeze中でFreezeCrash所持の相手がいるか
- 今Stealしないと、その相手が次回確定上がりするか
- 今Freezeを使うことで、相手の確定上がり準備を作るか
- 候補実行後に最も危険な相手は誰か
- 相手のFreezeCrashセットを崩せるか

### 評価方法

相手の全行動候補は生成しない。

各相手について、次の単純判定だけを行う。

```text
次のアイテム使用機会に
公開所持アイテムと現在状態だけで
確定上がり可能か
```

判定例：

```text
Opponent.Life == 1
and Opponent.FrozenFingerCount > 0
and Opponent.HasFreezeCrash
→ OpponentCanFinishWithFreezeCrashNext = true
```

### 点数

```text
相手の次回確定上がりを阻止
→ +3,000

相手の準備を崩す
→ +600

相手の次回確定上がりを新たに作る
→ 大幅減点または除外
```

## 16.5 先読みレベルと有効評価の対応

| 評価項目 | Immediate | NextSelfAction | OpponentNextAction |
|---|:---:|:---:|:---:|
| 自己即時上がり | ○ | ○ | ○ |
| 自己即時Life減少 | ○ | ○ | ○ |
| 今ターンのコール評価 | ○ | ○ | ○ |
| アイテム枠消化 | ○ | ○ | ○ |
| 自己FreezeCrash準備 | × | ○ | ○ |
| アイテム温存価値 | × | ○ | ○ |
| 相手の次回確定上がり | × | × | ○ |
| 相手準備阻止 | × | × | ○ |

## 16.6 先読みは候補数を増やさない

先読み段階が上がっても、原則として行動候補の種類は同じ。

変わるのは、**候補を採点する時に参照する予測結果と評価項目**である。

これにより実装工数と処理負荷を抑える。

[目次へ戻る](#toc)

---

<a id="personality"></a>

## 17. 性格パラメータ

すべて`float 0.0～1.0`とする。

## 17.1 アイテム積極性

```text
ItemAggression
```

高い：

- 使用候補を加点
- 小さな効果でも使う
- 所持枠を早めに空ける

低い：

- 使用しない候補を好む
- 明確な勝ち筋まで温存

補正例：

```text
使用候補：
(ItemAggression - 0.5) × 100
```

範囲は約-50～+50。

## 17.2 大胆さ

```text
RiskTaking
```

高い：

- 他人を巻き込む自己Life減少を許容
- 今すぐのLife減少を優先
- 安全な温存より実行

低い：

- 相手を利する可能性を嫌う
- 安全な準備を優先

補正例：

```text
リスクを含む自己Life減少候補：
(RiskTaking - 0.5) × 120
```

## 17.3 妨害志向

```text
InterferenceBias
```

高い：

- Steal
- 親妨害Gravity
- 相手準備阻止

を加点する。

補正例：

```text
相手を妨害する候補：
InterferenceBias × 100
```

## 17.4 Chaos

```text
Chaos
```

詳細は次節。

## 17.5 Taunt傾向

```text
TauntRate
```

Tauntは主要行動プラン決定後に別判定してもよい。

重要操作を失う場合は候補から除外する。

[目次へ戻る](#toc)

---

<a id="chaos"></a>

## 18. Chaosの詳細

### 18.1 定義

Chaosは、**場全体の状態が大きく変化する行動を好む度合い**。

Chaosが高いことは、判断精度が低いことを意味しない。

### 18.2 高Chaosが好むもの

- 多人数対象のFreeze
- 多人数対象のFreezeCrash
- Gravity
- AllUpまたはAllDown
- 状況維持より即時変化
- 結果の振れ幅が大きい行動

### 18.3 低Chaosが好むもの

- 対象人数が少ない行動
- 中間ユビ数
- 状況維持
- Protect
- 温存

### 18.4 Chaos補正の計算例

行動ごとに`ChaosImpact`を0.0～1.0で仮計算する。

例：

```text
Protect                         0.0
Steal                           0.3
Gravity                         0.7
Freeze                          対象ユビ数に応じて0.4～1.0
FreezeCrash                     対象人数に応じて0.5～1.0
AllUp / AllDown                 0.5
中間ユビ数                      0.0
```

補正：

```text
ChaosScore =
(Chaos - 0.5) × ChaosImpact × 200
```

最大で約-100～+100。

### 18.5 Chaosが覆してはいけないもの

- 自分の確定上がり
- 相手だけの確定上がり回避
- 大幅な自己Life減少価値
- 相手の次回確定上がり阻止

Chaosは、基本評価が近い候補を差別化する。

[目次へ戻る](#toc)

---

<a id="declaration"></a>

## 19. 宣言頻度と宣言方針

## 19.1 宣言頻度

```text
Never
Sometimes
Always
```

### Never

宣言なし候補のみ。

### Sometimes

宣言あり・なしの両方を残す。

初期実装では50%を基準とする。

### Always

AllUpまたはAllDown宣言候補のみ。

## 19.2 宣言方針

### Truth

```text
AllUp宣言 → 全上げ
AllDown宣言 → 全下げ
```

### Lie

```text
AllUp宣言 → 全下げ
AllDown宣言 → 全上げ
```

必ず正反対の状態にし、分かりやすい読み合いを作る。

### Random

宣言内容と実際のユビ数を関連付けない。

## 19.3 宣言は候補制約として実装する

選択後にユビ数を上書きしない。

候補生成または除外時に、宣言方針と整合する組み合わせだけを残す。

これにより、最終選択後の矛盾を防ぐ。

[目次へ戻る](#toc)

---

<a id="selection"></a>

# E. 実装・検証

## 20. 最終候補の選択

### 20.1 候補を合計点順に並べる

```text
Candidate.TotalScore =
ScoreBreakdown内の全項目合計
```

### 20.2 判断精度を反映する

例：

```text
DecisionAccuracy >= 0.95
→ 1位を選ぶ

0.70～0.94
→ 1位90%、2位10%

0.40～0.69
→ 1位70%、2位30%

0.00～0.39
→ 上位3候補を 60%、30%、10%
```

値は初期例。  
候補間の点差を抽選重みに反映してもよい。

### 20.3 大差候補は誤選択しにくくする

確定上がり候補と通常候補のように点差が大きい場合、低判断精度でも確定上がりを選びやすくする。

推奨：

```text
1位と2位の点差が5,000以上
→ 判断精度に関係なく1位
```

これにより弱いBotでも露骨な確定勝利を頻繁に逃さない。

[目次へ戻る](#toc)

---

<a id="pseudocode"></a>

## 21. 疑似コード

```text
DecideTurnAction(Context):

    Candidates = GenerateActionCandidates(Context)

    for Candidate in Candidates:

        ValidateCandidate(Context, Candidate)

        if Candidate.IsValid == false:
            continue

        Candidate.PredictedResult =
            PredictResult(Context, Candidate)

        ValidatePredictedResult(Candidate)

        if Candidate.IsValid == false:
            continue

        Candidate.ScoreBreakdown =
            EvaluateImmediateResult(
                Context,
                Candidate
            )

        if PlanningLevel >= NextSelfAction:
            AddNextSelfActionScores(
                Context,
                Candidate
            )

        if PlanningLevel >= OpponentNextAction:
            AddOpponentNextActionScores(
                Context,
                Candidate
            )

        AddItemCapacityScore(
            Context,
            Candidate
        )

        AddPersonalityScores(
            Context,
            Candidate
        )

        Candidate.TotalScore =
            Sum(Candidate.ScoreBreakdown)

    ValidCandidates =
        Candidates where IsValid == true

    SortDescendingByTotalScore(
        ValidCandidates
    )

    SelectedCandidate =
        SelectByDecisionAccuracy(
            ValidCandidates,
            DecisionAccuracy
        )

    SaveDebugInformation(
        Context,
        Candidates,
        SelectedCandidate
    )

    return SelectedCandidate
```

### 21.1 評価関数のイメージ

```text
EvaluateImmediateResult(Context, Candidate):

    Score = new ScoreBreakdown

    if Candidate.PredictedResult.SelfFinishes:
        Score.SelfFinishScore += 10000

    if Candidate.PredictedResult.OpponentFinishes
       and not Candidate.PredictedResult.SelfFinishes:
        Candidate.IsValid = false
        Candidate.InvalidReason =
            "Opponent alone finishes"
        return Score

    LifeReduction =
        Context.SelfLife
        - Candidate.PredictedResult.SelfLifeAfter

    Score.SelfLifeReductionScore +=
        LifeReduction * 2000

    Score.CallControlScore +=
        EvaluateCallControl(
            Context,
            Candidate
        )

    return Score
```

[目次へ戻る](#toc)

---

<a id="worked-example"></a>

## 22. 完全な計算例

### 22.1 状況

```text
自分：
Life 2
Freeze対象
親ではない
FreezeCrashとGravityを所持
アイテム所持数2
操作可能ユビ数2

親：
コール数5

予測現在合計：
5

他プレイヤー：
Life1のFreeze対象者なし

強さ：
DecisionAccuracy 0.85
PlanningLevel NextSelfAction

性格：
ItemAggression 0.8
RiskTaking 0.6
InterferenceBias 0.5
Chaos 0.9
DeclarationFrequency Always
DeclarationBehavior Lie
```

### 22.2 有効候補例

#### 候補A

```text
宣言：AllUp
最終上げユビ数：0
アイテム：FreezeCrash
```

Lie型なので有効。

#### 候補B

```text
宣言：AllDown
最終上げユビ数：2
アイテム：Gravity
```

Lie型なので有効。

#### 候補C

```text
宣言：AllUp
最終上げユビ数：0
アイテム：使用しない
```

Lie型なので有効。

### 22.3 行動後予測

#### 候補A

```text
自分Life：2 → 1
相手正式上がり：なし
アイテム数：2 → 1
親コール一致：状況変化なし
```

#### 候補B

```text
自分Life：変化なし
親コール一致：Gravityで崩せる見込み
アイテム数：2 → 1
```

#### 候補C

```text
自分Life：変化なし
親コール一致：AllDownで崩せる
アイテム数：2のまま
```

### 22.4 評価内訳

#### 候補A

| 評価項目 | 点 |
|---|---:|
| 自己Life1減少 | +2,000 |
| アイテム2個から使用 | +150 |
| 積極性補正 | +30 |
| 大胆さ補正 | +12 |
| Chaos補正 | +80 |
| 合計 | **2,272** |

#### 候補B

| 評価項目 | 点 |
|---|---:|
| 親コール一致を崩す | +400 |
| アイテム2個から使用 | +150 |
| 積極性補正 | +30 |
| 妨害志向補正 | +50 |
| Chaos補正 | +70 |
| 合計 | **700** |

#### 候補C

| 評価項目 | 点 |
|---|---:|
| 親コール一致を崩す | +400 |
| アイテム温存 | +200 |
| 2個のまま保持 | 0 |
| Chaos補正 | +50 |
| 合計 | **650** |

### 22.5 選択結果

順位：

```text
1位 候補A：2272
2位 候補B：700
3位 候補C：650
```

`DecisionAccuracy 0.85`なので、通常は候補Aを選ぶ。

理由：

```text
FreezeCrashで自分のLifeを確実に1減らす価値が、
親妨害やアイテム温存より大きいため。
```

高ChaosでもGravityが自己Life減少を逆転しない。

[目次へ戻る](#toc)

---

<a id="debug"></a>

## 23. デバッグ仕様

評価値方式では、デバッグ表示を初期実装から必須とする。

### 23.1 表示項目

- Bot名
- 強さパラメータ
- 性格パラメータ
- 判断コンテキスト
- 生成候補数
- 有効候補数
- 各候補の内容
- 各候補の予測結果
- 点数内訳
- 合計点
- 除外理由
- 候補順位
- 判断精度による抽選対象
- 使用した乱数
- 最終選択
- 選択理由

### 23.2 表示例

```text
[Rank 1] Total 2272

Call:
None

Declaration:
AllUp

FinalFinger:
0

Item:
FreezeCrash

Predicted:
SelfLife 2 -> 1
OfficialFinisher None

Scores:
SelfLifeReduction +2000
ItemCapacity +150
ItemAggression +30
RiskTaking +12
Chaos +80

Reason:
FreezeCrashで自己Lifeを確実に1減らせる
```

### 23.3 除外候補も表示する

```text
FreezeCrash / Finger 2 / Declare AllDown

INVALID:
自分は上がらず、相手だけが正式上がりになる
```

### 23.4 再現性

同じ以下の情報で同じ判断を再現できることが望ましい。

- 判断コンテキスト
- Botパラメータ
- 候補一覧
- 乱数シード

[目次へ戻る](#toc)

---

<a id="implementation"></a>

## 24. 実装手順

### ステップ1：型と行動プランを作る

- Enum
- 行動候補
- 予測結果
- 評価内訳
- Botパラメータ

### ステップ2：候補生成だけを実装する

まだ点数は付けない。

確認：

- コール候補
- アイテム候補
- 対象候補
- ユビ数候補
- 宣言候補
- 使用しない候補

が生成される。

### ステップ3：候補除外を実装する

- ルール違反
- Truth / Lie制約
- 無効対象
- 明確な相手だけの上がり

### ステップ4：行動後予測を実装する

まずImmediateのみ。

- Life
- 正式上がり
- 合計ユビ数
- コール差
- 残りアイテム

### ステップ5：即時評価を実装する

- 自己上がり
- 相手上がり
- 自己Life減少
- コール評価
- アイテム枠

### ステップ6：Level 1先読みを実装する

- 自己FreezeCrash準備
- アイテムセット
- 温存価値

### ステップ7：Level 2先読みを実装する

- 相手次回確定上がり
- 相手準備阻止

### ステップ8：性格補正を実装する

- 積極性
- 大胆さ
- 妨害志向
- Chaos

### ステップ9：判断精度を実装する

上位候補からの抽選。

### ステップ10：デバッグ表示を実装する

全候補と内訳を確認できる状態にする。

### ステップ11：Tauntを追加する

主要行動判断が完成してから追加する。

[目次へ戻る](#toc)

---

<a id="tests"></a>

## 25. テストケース

### 候補生成

1. 親の場合にコール数を含む候補が生成される
2. 親以外ではコール数を使用しない
3. 対象別Stealが別候補になる
4. 使用しない候補が必ず存在する
5. 全合法ユビ数が候補になる

### 宣言

6. Neverは宣言しない
7. Alwaysは必ず宣言する
8. Truthは宣言と完全一致する
9. Lieは宣言と完全反転する
10. Randomは宣言とユビ数が独立する

### 即時評価

11. FreezeCrashで自分が上がる候補が最上位になる
12. 相手だけが上がるFreezeCrashが除外される
13. 自己Life減少が親妨害より高く評価される
14. アイテム2個時に使用候補へ+150される

### 先読み

15. ImmediateはFreeze準備を評価しない
16. NextSelfActionはFreezeからFreezeCrashを評価する
17. NextSelfActionはアイテムセット温存を評価する
18. OpponentNextActionは相手の次回確定上がりを検出する
19. OpponentNextActionはStealによる阻止を評価する
20. 先読み段階が上がっても候補数自体は原則増えない

### 性格

21. 高Chaosが近い候補から大きく場が変わる方を選ぶ
22. 低Chaosが近い候補から安定行動を選ぶ
23. 高妨害志向が近い候補からStealを選ぶ
24. 高積極性が近い候補からアイテム使用を選ぶ
25. 性格が確定上がりを逆転しない

### 強さ

26. 高判断精度は最高点候補を選ぶ
27. 低判断精度は上位候補内でミスする
28. ルール違反候補は低判断精度でも選ばない
29. 点差5000以上では確定上がりを優先する

### デバッグ

30. 全候補の点数内訳が表示される
31. 除外理由が表示される
32. 乱数シードから判断を再現できる

[目次へ戻る](#toc)

---

<a id="completion"></a>

## 26. 初期実装の完了条件

- コール、宣言、アイテム、対象、ユビ数を1つの行動プランとして生成できる
- 仮のEnum・Structureを用いて候補内容を保持できる
- 候補を実行した後の状態を予測できる
- 初期点数表に従って全候補を採点できる
- 自分の確定上がりを最優先できる
- 相手だけを上げるFreezeCrashを除外できる
- 自分の確実なLife減少を高く評価できる
- アイテム2個時に使用しやすくなる
- コール成立・妨害を評価できる
- Truth、Lie、Randomを候補制約として反映できる
- Immediate、NextSelfAction、OpponentNextActionの評価差が出る
- 判断精度と性格を別々に反映できる
- Chaosが判断ミスではなく場変化への嗜好として機能する
- 候補の点数内訳、除外理由、選択理由をデバッグ表示できる

[目次へ戻る](#toc)

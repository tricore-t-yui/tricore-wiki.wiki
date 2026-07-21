# Bot AI仕様書：インゲーム思考・行動・アイテム判断

## 0. 対象範囲

本仕様書は、4人対戦のインゲーム中におけるCPU Botの思考と行動を定義する。

対象に含めるもの：

- Botの勝利目的
- 親の宣言数決定
- ユビの上げ下げ判断
- ユビ方針宣言
- アイテム使用判断
- アイテム対象選択
- Freeze / FreezeCrashを利用した自己ライフ減少戦略
- FreezeCrashによる同時上がりの考慮
- Taunt判断
- Botの性格・難易度差
- UE5 Blueprintでの実装方針
- デバッグ表示と調整項目

---

## 1. Bot AIの目的

Botは、人間プレイヤーと同じルールの中で、自分が早く上がることを目指す。

本ゲームでは、一般的なHP制とは逆に、ライフが減るほど勝利に近づく。

```text
ライフが減る = 勝ちに近づく
ライフが0になる = 上がり
最後までライフが残る = 敗者
```

そのため、Botは単純に自分を守るのではなく、以下を状況に応じて使い分ける。

- 親番で宣言を当て、自分のLifeを減らす
- FreezeとFreezeCrashを利用し、自分のLifeを確実に減らす
- 他プレイヤーの上がりを防ぐ
- 自分が正式上がりになれる状況では、複数人を巻き込んででもFreezeCrashを使う
- 自分が上がれず他人だけが上がる状況では、FreezeCrashを避ける
- 性格によって、合理性・危険行動・挑発頻度に差を出す

Botの最重要設計思想は次の通り。

> Botが「自分のライフを減らすことが勝利につながる」と理解しているように見せる。

---

## 2. Botが理解するインゲームルール

### 2.1 ライフとユビ

```text
Life = 現在残っているユビ本数
操作可能ユビ数 = Life - FrozenFingerCount
```

常に以下を満たす。

```text
0 <= FrozenFingerCount <= Life
0 <= RaisedFingerCount <= Life - FrozenFingerCount
```

Lifeが0以下になったプレイヤーは上がり候補になる。

### 2.2 親の通常成功

親の宣言数と場の上げユビ合計が一致した場合、親のLifeを1減らす。

```text
DeclaredCallNumber == CurrentTotalRaisedFingerCount
→ Caller.Life -= 1
```

### 2.3 勝敗

```text
Life <= 0:
    上がり候補

ActivePlayerCount == 1:
    最後に残ったプレイヤーが敗者
```

### 2.4 アイテム

現行アイテムは以下。

| アイテム | 効果の要点 |
|---|---|
| Protect | 一定の妨害を防ぐ。ただしFreezeCrashは防げない |
| Steal | 対象プレイヤーからアイテムを1つ奪う |
| Freeze | 自分を含む全員の下げユビをFreezeする |
| Gravity | 上がっているユビをランダムに1つ下げる |
| FreezeCrash | FrozenFingerCountが1以上の全員のLifeを1減らす |

共通ルール：

```text
最大所持数 = 2個
1ターンに使用できるアイテム = 1個
アイテム配布 = 1サイクル終了時
```

アイテム解決順：

```text
1. Protect
2. Steal
3. Freeze
4. Gravity
5. FreezeCrash
```

---

## 3. FreezeCrashによる上がり裁定の理解

FreezeCrashは、自分を含む複数人のLifeを同時に0へ到達させる可能性がある。

同一のFreezeCrashで複数人が上がり候補になった場合、正式上がりは最大1人とする。

優先順位：

1. FreezeCrash使用者が候補なら、使用者が正式上がり
2. 使用者が候補でなければ、使用者から手番順に最も近い候補が正式上がり
3. 正式上がり以外の候補はLifeを1に戻して継続

```text
if Candidate != OfficialFinisher:
    Candidate.Life = 1
```

Botは、この優先順位をアイテム判断に利用する。

### 3.1 Botにとっての重要な意味

自分がFreezeCrash使用者であり、自分のLifeが0になる場合：

```text
他人も同時にLife 0になってよい
→ 自分が正式上がりになる
```

自分が上がり候補にならず、他人だけがLife 0になる場合：

```text
他人を正式上がりさせる可能性が高い
→ 原則としてFreezeCrashを使わない
```

---

## 4. 実装方針

### 4.1 基本方式

Botの判断処理は、`BP_BotController`のフェーズイベントから呼び出す。

StateTreeは細かな思考処理の本体にせず、必要な場合のみフェーズの可視化に使う。

```text
BP_BotController
  ├ OnTurnPlayStart()
  ├ OnTurnPlayEnd()
  ├ OnResolveItems()
  ├ OnRevealCall()
  ├ OnTurnEnd()
  ├ OnCycleEnd()
  ├ DecideCallNumber()
  ├ DecideFingerPlan()
  ├ DecideFingerIntent()
  ├ DecideItemReservation()
  ├ DecideTaunt()
  └ SelectItemTarget()
```

### 4.2 StateTreeを使用する場合

```text
Root
└ Active
   ├ TurnPlay
   │  └ BotController.OnTurnPlayStart()
   ├ ResolveItems
   │  └ BotController.OnResolveItems()
   ├ RevealCall
   │  └ BotController.OnRevealCall()
   └ TurnEnd
      └ BotController.OnTurnEnd()
```

StateTree Taskは単発処理とし、継続的な思考や共有変数の管理はBotController側へ寄せる。

---

## 5. Botが使用できる情報

Botは、原則として人間プレイヤーが確認できる情報だけを利用する。

使用可能な情報：

- 各プレイヤーのLife
- RaisedFingerCount
- FrozenFingerCount
- 現在の親
- 宣言数
- 公開されたFingerIntent
- 公開情報として表示されているアイテム
- アイテム使用予約のうち、ゲーム上公開される情報
- 残り操作時間
- 手番順

使用禁止：

- 非公開アイテムの内容
- 人間プレイヤーの入力途中の内部値
- 未確定の乱数結果
- UI上見えない内部予約情報

アイテム所持情報が公開仕様の場合のみ、`AnyOtherHasItem()`などを判断に使用する。  
非公開仕様の場合は、所持アイテムを断定せず、性格パラメータと推定値で判断する。

---

## 6. Bot性格パラメータ

`DA_BotPersonality`などのDataAssetに保持する。

### 6.1 基本パラメータ

| パラメータ | 範囲 | 意味 |
|---|---:|---|
| CallAccuracy | 0.0〜1.0 | 親の宣言数の正確さ |
| FingerSkill | 0.0〜1.0 | 自分のユビ操作で宣言一致・不一致を作る能力 |
| ItemUseRate | 0.0〜1.0 | アイテムを使用したがる度合い |
| FreezeBias | 0.0〜1.0 | Freezeを使用したがる度合い |
| FreezeCrashBias | 0.0〜1.0 | FreezeCrashを使用したがる度合い |
| StealBias | 0.0〜1.0 | Stealを使用したがる度合い |
| ProtectBias | 0.0〜1.0 | Protectを使用したがる度合い |
| GravityBias | 0.0〜1.0 | Gravityを使用したがる度合い |
| SelfLifeReductionBias | 0.0〜1.0 | 自分のLifeを減らす戦略を優先する度合い |
| MistakeRate | 0.0〜1.0 | 不合理・危険な行動を選ぶ確率 |
| FingerIntentRate | 0.0〜1.0 | AllUp / AllDownを宣言する頻度 |
| AllUpBias | 0.0〜1.0 | FingerIntentでAllUpを選びやすい度合い |
| Honesty | 0.0〜1.0 | FingerIntentどおりに操作する度合い |
| TauntPreference | 0.0〜1.0 | Tauntを行いたがる度合い |
| SafeTauntBias | 0.0〜1.0 | 安全な時間帯だけTauntする度合い |

### 6.2 任意パラメータ

| パラメータ | 意味 |
|---|---|
| ReactionDelayMin | 行動開始までの最短待ち時間 |
| ReactionDelayMax | 行動開始までの最長待ち時間 |
| DeceptionRate | 嘘のFingerIntentを行う確率 |
| RetaliationBias | 直前に妨害した相手を狙う度合い |
| ChaosBias | 勝率より場の混乱を優先する度合い |

---

## 7. 難易度プリセットの初期値

以下は調整開始用の推奨値であり、確定値ではない。

| 項目 | Beginner | Standard | Advanced |
|---|---:|---:|---:|
| CallAccuracy | 0.35 | 0.60 | 0.85 |
| FingerSkill | 0.35 | 0.65 | 0.90 |
| ItemUseRate | 0.35 | 0.60 | 0.80 |
| SelfLifeReductionBias | 0.40 | 0.70 | 0.90 |
| MistakeRate | 0.25 | 0.10 | 0.03 |
| FingerIntentRate | 0.60 | 0.35 | 0.15 |
| Honesty | 0.90 | 0.75 | 0.55 |
| TauntPreference | 0.25 | 0.15 | 0.08 |

弱いBotは読みやすく、宣言を多く行い、判断ミスが目立つ。  
強いBotは宣言を減らし、公開情報から合理的に判断する。

---

## 8. 1ターンの判断フロー

```text
OnTurnPlayStart():

    ResetTurnFlags()
    UpdatePublicGameSnapshot()

    if Self.Life <= 0:
        return

    if Self is Caller:
        DecideCallNumber()

    DecideItemReservation()
    DecideFingerIntent()
    DecideFingerPlan()

    ScheduleFingerAction()
    StartTauntTimer()
```

判断順の意図：

1. 親なら宣言数を決定する
2. アイテム戦略を決定する
3. アイテム戦略を考慮してFingerIntentを決める
4. 最終的なユビ操作を決める
5. 操作時間中に自然な遅延を入れて実行する

---

## 9. 親の宣言数判断

### 9.1 基本値

```text
MaxTotalFingers =
    Sum(ActivePlayer.Life - ActivePlayer.FrozenFingerCount)

CurrentTotalRaised =
    Sum(ActivePlayer.RaisedFingerCount)
```

### 9.2 他プレイヤーのFingerIntentを反映

```text
PredictedTotal = CurrentTotalRaised

for each ActivePlayer:
    if Player.CurrentFingerIntent == AllUp:
        PredictedTotal +=
            (Player.Life - Player.FrozenFingerCount)
            - Player.RaisedFingerCount

    if Player.CurrentFingerIntent == AllDown:
        PredictedTotal -= Player.RaisedFingerCount
```

公開宣言だけを反映し、非公開の操作予定は読まない。

### 9.3 宣言値決定

```text
if RandomFloat() <= CallAccuracy:
    BaseCall = PredictedTotal
else:
    BaseCall = CurrentTotalRaised

NoiseRange = RoundToInt(Lerp(2.0, 0.0, CallAccuracy))
Noise = RandomInteger(-NoiseRange, NoiseRange)

DeclaredCallNumber =
    Clamp(BaseCall + Noise, 0, MaxTotalFingers)
```

### 9.4 自分の操作可能範囲を考慮

親は、自分のユビ操作によって宣言を成立させられる範囲を優先する。

```text
OtherPredictedTotal =
    PredictedTotal - Self.RaisedFingerCount

SelfMaxRaised =
    Self.Life - Self.FrozenFingerCount

ValidMinCall = OtherPredictedTotal
ValidMaxCall = OtherPredictedTotal + SelfMaxRaised
```

高精度Botは、可能なら`ValidMinCall〜ValidMaxCall`の範囲から宣言する。

---

## 10. ユビ操作判断

### 10.1 親Bot

親Botは、自分の宣言と場の合計を一致させることを目指す。

```text
DesiredSelfRaised =
    DeclaredCallNumber - PredictedOtherRaised

DesiredSelfRaised =
    Clamp(DesiredSelfRaised, 0, SelfMaxRaised)
```

`FingerSkill`に成功した場合は`DesiredSelfRaised`を選ぶ。  
失敗した場合は、合法範囲から近い値またはランダム値を選ぶ。

### 10.2 親以外のBot

親以外は、親の宣言成立を妨害することを基本とする。

```text
ExactCount =
    DeclaredCallNumber - PredictedOtherPlayersRaised
```

合法な候補の中から、`ExactCount`を避ける値を優先する。

ただし、以下の戦略を優先する場合は例外とする。

- Freeze準備のためにAllDownする
- 公開したFingerIntentを守る
- Gravity使用後の場を考慮する
- MistakeRateによる判断ミス
- 性格上の混乱行動

### 10.3 Freeze準備の優先

自分がFreezeCrashを持ち、自分がまだFreezeされていない場合は、下げユビを作る価値が高い。

```text
if HasItem(Self, FreezeCrash)
and Self.FrozenFingerCount == 0
and Self.Life > 0:

    AllDownScore =
        SelfLifeReductionBias
        + FreezeBias * 0.25
```

特に自分のLifeが1の場合、Freeze準備を最優先候補にする。

---

## 11. FingerIntent

### 11.1 種類

```text
E_FingerIntent
  - None
  - AllUp
  - AllDown
```

### 11.2 意図

FingerIntentは、Botの性格と読みやすさを表現する。

- Beginnerは高頻度で宣言し、ほぼ宣言どおりに動く
- Standardは状況に応じて宣言する
- Advancedは低頻度で、必要に応じて嘘を混ぜる
- FreezeCrashを持つBotはAllDownを宣言しやすい

### 11.3 判断

```text
if RandomFloat() > FingerIntentRate:
    CurrentFingerIntent = None
    return

if HasItem(Self, FreezeCrash)
and Self.FrozenFingerCount == 0:

    AllDownChance =
        Clamp(
            SelfLifeReductionBias
            + FreezeBias * 0.25,
            0.0,
            1.0
        )

    if RandomFloat() <= AllDownChance:
        CurrentFingerIntent = AllDown
        return

if RandomFloat() <= AllUpBias:
    CurrentFingerIntent = AllUp
else:
    CurrentFingerIntent = AllDown
```

### 11.4 宣言どおりに動くか

```text
if RandomFloat() <= Honesty:
    ApplyIntentExactly()
else:
    DecideFingerPlanNormally()
```

---

## 12. アイテム使用の共通判断

### 12.1 共通条件

```text
if Self.Life <= 0:
    return

if bReservedItemThisTurn:
    return

if Items.IsEmpty():
    return

if RandomFloat() > ItemUseRate:
    return
```

### 12.2 基本優先順位

```text
1. FreezeCrashによる自分の即時上がり
2. FreezeCrashによる自分のLife減少
3. Stealによる相手の即時上がり阻止
4. FreezeによるFreezeCrash準備
5. Protectによる重要戦略の保護
6. Gravityによる宣言妨害・補助
```

固定順で必ず使用するのではなく、各アイテムの評価値を計算し、最も高いものを予約する方式を推奨する。

```text
BestItem = Item with highest UseScore

if BestScore >= MinimumUseThreshold:
    ReserveItem(BestItem)
```

単純実装では、上記優先順位で早期Returnしてもよい。

---

## 13. FreezeCrash判断

FreezeCrashは最重要アイテムとして扱う。

### 13.1 自分がLife 1かつFreeze中

```text
Self.Life == 1
and Self.FrozenFingerCount > 0
```

この場合、FreezeCrashで自分がLife 0になる。  
使用者優先により、自分が正式上がりになる。

```text
UseScore = 1.0
```

他人も同時に上がり候補になっても使用してよい。

### 13.2 自分がLife 2以上かつFreeze中

自分のLifeを確実に1減らせるため、基本的に高評価とする。

ただし、自分が上がらない一方でLife 1の他プレイヤーが正式上がりになる場合は危険。

```text
OpponentFinishCandidates =
    Frozen opponents with Life == 1
```

判断：

```text
if Self.Life == 1:
    use

else if OpponentFinishCandidates is empty:
    use according to FreezeCrashBias

else:
    avoid unless RandomFloat() <= MistakeRate
```

### 13.3 自分がFreezeされていない

自分のLifeは減らない。  
他人だけを勝ちに近づけるため、原則として使用しない。

```text
if Self.FrozenFingerCount == 0:
    UseScore = 0
```

例外：

- MistakeRateによるミス
- ChaosBiasの高い性格
- 特殊演出用Bot

### 13.4 同時上がりの予測

使用前に候補を予測する。

```text
PredictedCandidates =
    Players where
        FrozenFingerCount > 0
        and Life == 1
```

自分が候補に含まれる場合、自分が正式上がりになる。  
自分が候補でない場合、手番順で正式上がりになる他人を予測し、使用を避ける。

---

## 14. Freeze判断

FreezeはFreezeCrashの準備アイテムとして扱う。

### 14.1 自分がFreezeCrashを持っている

自分に下げユビがあり、FreezeCrashを今後使えるなら高評価。

```text
SelfDownUnfrozen =
    Self.Life
    - Self.RaisedFingerCount
    - Self.FrozenFingerCount
```

```text
if HasItem(Self, FreezeCrash)
and SelfDownUnfrozen > 0:

    UseScore += FreezeBias
    UseScore += SelfLifeReductionBias * 0.5
```

### 14.2 他人がFreezeCrashを持っている

アイテム情報が公開されている場合、相手の即時上がりを助ける危険を評価する。

```text
DangerousOpponent =
    opponent has FreezeCrash
    and opponent Life == 1
    and opponent has down unfrozen finger
```

自分もLife 1でFreezeCrashを持つなら、使用者優先を利用できるためFreezeを使ってよい。  
自分が上がれず相手だけが上がれる場合は避ける。

### 14.3 Freeze単体

FreezeCrashを持っていない場合、Freeze単体は将来の場作りになる。

使用率は低めにし、次の条件で評価する。

- 他プレイヤーより自分の下げユビが多い
- 次回以降にFreezeCrashを得る可能性へ賭ける性格
- ChaosBiasが高い
- MistakeRateによる危険行動

---

## 15. Steal判断

Stealは、相手の上がり阻止と自分の戦略獲得に使う。

### 15.1 対象優先順位

1. Life 1かつFreeze中でFreezeCrashを持つ相手
2. FreezeCrashを持つ相手
3. FreezeとFreezeCrashの両方を持つ相手
4. アイテムを2個持つ相手
5. 自分を直前に妨害した相手
6. ランダムな有効対象

### 15.2 対象スコア例

```text
TargetScore = 0

if Target.Life == 1
and Target.FrozenFingerCount > 0
and Target.HasItem(FreezeCrash):
    TargetScore += 100

if Target.HasItem(FreezeCrash):
    TargetScore += 50

if Target.HasItem(Freeze):
    TargetScore += 20

TargetScore += Target.ItemCount * 10

if Target.SlotIndex == LastThreatSourceSlot:
    TargetScore += RetaliationBias * 20
```

予約済みアイテムを盗めない仕様の場合、予約済みアイテムは対象候補から除外する。

---

## 16. Protect判断

Protectは防御用だが、本ゲームではLifeを守りすぎることが必ずしも有利ではない。

そのため、他アイテムより低い優先度にする。

使用候補：

- 自分の重要アイテムをStealから守れる
- FreezeCrash準備が完成しており、他の妨害だけを防ぎたい
- 次の親番まで戦略を維持したい
- 慎重型Bot
- 相手の妨害アイテム使用が公開されている

使用を避ける状況：

- 自分がFreezeされることを狙っている
- ProtectがFreezeを防ぎ、FreezeCrash準備を邪魔する
- 自分のLifeが高く、守るよりLife減少準備を優先すべき

FreezeCrashはProtectで防げないため、FreezeCrash対策としては使用しない。

---

## 17. Gravity判断

Gravityは場の上げユビをランダムに1つ下げる。

### 17.1 親Bot

現在合計が宣言数より1多い場合、Gravityで一致へ近づく可能性がある。

```text
if CurrentTotalRaised == DeclaredCallNumber + 1:
    UseScore += GravityBias
```

ただし対象がランダムであり、必ず成功するわけではない。

### 17.2 親以外

現在合計が親の宣言と一致している場合、Gravityで一致を崩す価値が高い。

```text
if CurrentTotalRaised == DeclaredCallNumber:
    UseScore += GravityBias
```

現在合計が宣言数より1少ない場合、Gravityはさらに遠ざけるため妨害として使える。  
現在合計が宣言数より1多い場合は、一致させてしまう可能性があるため避ける。

### 17.3 カオス型

ChaosBiasが高いBotは、合理性が低い状況でも使用する。

---

## 18. Taunt判断

Tauntはアイテムではなく、性格表現用の別行動とする。

効果：

```text
TauntDuration = 3.0秒
Taunt中はユビ操作不可
TauntLockはFreezeではない
```

### 18.1 基本条件

```text
if bTauntedThisTurn:
    return

if Self.Life <= 0:
    return

if Self.TauntLockRemaining > 0:
    return

if TimeToFingerLock < 1.0:
    return
```

### 18.2 安全判定

```text
SafeTaunt =
    TimeToFingerLock
    > TauntDuration + SafetyMargin
```

推奨値：

```text
SafetyMargin = 0.5秒
```

安全時：

```text
TauntChance =
    TauntPreference * SafeTauntBias
```

危険時：

```text
TauntChance =
    TauntPreference * MistakeRate
```

### 18.3 実装方式

TurnPlay中のみ、1.0〜2.0秒間隔のTimerで判定する。

```text
OnTurnPlayStart:
    StartTauntTimer()

OnTurnPlayEnd:
    StopTauntTimer()
```

1ターン中のTauntは最大1回とする。

---

## 19. BotControllerの主要変数

```text
PersonalityData
SelfPlayerState
GameStateRef

DeclaredCallNumber
PlannedRaisedFingerCount
CurrentFingerIntent

ReservedItemType
ReservedTargetSlot

bReservedItemThisTurn
bUsedItemThisTurn
bTauntedThisTurn
bDeclaredFingerIntentThisTurn

TauntsThisCycle
LastTargetSlot
LastThreatSourceSlot
```

---

## 20. PlayerStateの参照変数

```text
SlotIndex
Life
RaisedFingerCount
FrozenFingerCount
ProtectedTurnsRemaining
TauntLockRemaining

Items[2]
CurrentFingerIntent

bIsActive
```

```text
bIsActive = Life > 0
```

---

## 21. GameStateに必要な関数

```text
GetActivePlayerStates()
GetCurrentRaisedFingerTotal()
GetMaxTotalFingers()
GetTimeToFingerLock()

GetFrozenPlayers()
GetFrozenPlayerCount()

GetPlayersWithItem(ItemType)
AnyOtherHasItem(SourceSlot, ItemType)

CanReserveItem(SourceSlot)
ReserveItem(SourceSlot, ItemType, OptionalTargetSlot)
ApplyItemReservations()

PredictFreezeCrashCandidates(SourceSlot)
ResolveFinishCandidates(SourceEffectSource)

DistributeItems()
```

アイテム情報が非公開の場合、`GetPlayersWithItem()`と`AnyOtherHasItem()`をBot判断から使用しない。

---

## 22. フェーズ別処理

### 22.1 OnTurnPlayStart

```text
ResetTurnFlags()
UpdatePublicGameSnapshot()

if Self is Caller:
    DecideCallNumber()

DecideItemReservation()
DecideFingerIntent()
DecideFingerPlan()

ScheduleFingerAction()
StartTauntTimer()
```

### 22.2 OnTurnPlayEnd

```text
StopTauntTimer()
LockFingerOperation()
```

### 22.3 OnResolveItems

Botは新規判断を行わない。  
予約済みアイテムをゲーム共通ルールで解決する。

```text
ApplyItemReservations()
```

### 22.4 OnRevealCall

宣言と現在合計を表示し、通常成功判定を行う。  
Bot固有処理は不要。

### 22.5 OnTurnEnd

```text
ClearTurnPlan()
UpdateLastThreatSource()
```

### 22.6 OnCycleEnd

```text
TauntsThisCycle = 0
DistributeItems()
```

---

## 23. 全体疑似コード

```text
function ThinkTurn():

    if Self.Life <= 0:
        return

    Snapshot = BuildPublicSnapshot()

    if Self.IsCaller:
        DeclaredCallNumber =
            DecideCallNumber(Snapshot)

    ItemPlan =
        DecideBestItem(Snapshot, PersonalityData)

    FingerIntent =
        DecideFingerIntent(
            Snapshot,
            ItemPlan,
            PersonalityData
        )

    PlannedRaisedFingerCount =
        DecideFingerPlan(
            Snapshot,
            DeclaredCallNumber,
            FingerIntent,
            ItemPlan,
            PersonalityData
        )

    ExecuteAfterReactionDelay(
        PlannedRaisedFingerCount
    )

    if ItemPlan.IsValid:
        ReserveItem(
            ItemPlan.ItemType,
            ItemPlan.TargetSlot
        )
```

FreezeCrash判断：

```text
function EvaluateFreezeCrash():

    if Self.FrozenFingerCount <= 0:
        return MistakeOnlyScore

    Candidates =
        PredictFreezeCrashCandidates(Self.SlotIndex)

    if Self.Life == 1:
        // 使用者優先で自分が正式上がり
        return MaximumScore

    if Candidates contains opponent
       and Self not in Candidates:
        return MistakeOnlyScore

    return FreezeCrashBias
         + SelfLifeReductionBias
```

---

## 24. デバッグ表示

Botの判断確認用に、開発時のみ以下を表示できるようにする。

```text
BotName
Difficulty / Personality
Life / Raised / Frozen
DeclaredCallNumber
PredictedTotal
PlannedRaisedFingerCount
CurrentFingerIntent
ReservedItemType
ReservedTargetSlot
SelectedUseScore
FreezeCrashPredictedCandidates
DecisionReason
```

`DecisionReason`の例：

```text
"FreezeCrash: Self can finish"
"FreezeCrash: Avoid helping opponent finish"
"Freeze: Preparing self for FreezeCrash"
"Steal: Target has immediate FreezeCrash finish"
"Gravity: Breaking caller match"
"Finger: Avoid caller exact total"
"Finger: Follow honest AllDown intent"
```

Blueprintデバッグが難しい場合でも、画面上またはログで判断理由を追えるようにする。

---

## 25. 実装優先順位

### 優先度A

- BotControllerイベント駆動
- 親の宣言数決定
- 親・親以外のユビ操作判断
- FreezeCrashの自己上がり判断
- Freezeによる自己準備
- 1ターン1アイテム制限
- アイテム予約
- FreezeCrash同時上がり予測
- 基本デバッグ表示

### 優先度B

- Steal対象スコア
- Gravityの場面判断
- FingerIntent
- Taunt
- 難易度別性格プリセット

### 優先度C

- 嘘のFingerIntent
- 復讐対象
- 行動履歴からの学習
- アイテム所持確率の推定
- 高度な対人読み

---

## 26. 完了条件

以下を満たした状態をBot AIの初期完成とする。

- 親Botが合法な範囲で宣言する
- 親Botが自分のユビで宣言一致を狙う
- 親以外のBotが親の成功を妨害する
- Botが自分のLifeを減らすことを有利と認識している
- FreezeCrash使用者が自分で上がれる時、積極的に使用する
- 自分が上がれず相手だけが上がるFreezeCrashを原則避ける
- FreezeCrashを持つBotがFreeze準備を行う
- 1ターン1アイテム制限を守る
- Life 0のBotは行動しない
- TauntLockとFreezeを混同しない
- 同じ入力条件でも性格によって行動差が出る
- デバッグ表示から判断理由を確認できる

---

## 27. 仕様の要点

- Botの目的は自分のLifeを0にして早く上がること
- Lifeを守るだけのAIにはしない
- FreezeとFreezeCrashを自己Life減少戦略として理解させる
- FreezeCrashで自分が上がれる場合は最優先で使う
- 使用者優先の同時上がり裁定を判断に利用する
- 自分が上がれず他人だけを上げるFreezeCrashは避ける
- 親は宣言一致、親以外は宣言不一致を狙う
- 弱いBotは読みやすく、強いBotは合理的にする
- StateTreeはフェーズ表示に留め、判断本体はBotControllerへ置く

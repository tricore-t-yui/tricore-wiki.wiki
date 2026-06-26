# Bot AI 実装仕様書  
UE5 Blueprint / BotControllerイベント駆動版

作成日: 2026-06-26  
対象: UE5.5 / Blueprint中心  
目的: 4人対戦パーティゲームにおけるCPU Botの思考・行動・アイテム予約・挑発・宣言処理を、短期実装可能な形で整理する。

---

## 1. この仕様書の目的

本仕様書は、4人対戦パーティゲームにおけるCPU Botの実装方針をまとめたものである。

本ゲームは、通常の対戦ゲームとは異なり、

- ライフが0になったプレイヤーが勝ち抜ける
- 最後までライフが残った1人が負ける
- ライフ数が、そのまま上げ下げできるユビ/旗の本数になる

という逆転型のルールを持つ。

そのため、Botは単に「自分を守る」「相手を攻撃する」だけではなく、  
**自分のライフを減らして勝ちに近づく行動**を取る必要がある。

特に、Freeze と FreezePunish の組み合わせは、ゲームを短時間で進行させるための中心ギミックである。  
Botもこの構造を理解しているように振る舞う必要がある。

---

## 2. 実装方針の結論

### 2.1 採用する実装方式

明日中の実装を優先し、StateTreeに処理を細かく分割するのではなく、  
**BotControllerのフェーズイベント駆動**で実装する。

すでにBotControllerにフェーズごとのイベントが準備されている前提で、  
各イベント内にBotの判断処理を実装する。

```text
BP_BotController
  ├ OnTurnPlayStart()
  ├ OnTurnPlayEnd()
  ├ OnResolveItems()
  ├ OnRevealCall()
  ├ OnTurnEnd()
  ├ OnCycleEnd()
  ├ DecideCallNumber()
  ├ DecideFingerIntent()
  ├ DecideItemReservation()
  ├ DecideTaunt()
```

### 2.2 StateTreeについて

StateTreeは現時点では必須ではない。

将来的に整理したい場合は、StateTreeを「フェーズの見える化」として使い、  
各StateのEnterでBotControllerの関数を呼ぶ程度に留める。

```text
StateTree
Root
 └ Active
    ├ Turn_Play      → BotController.OnTurnPlayStart()
    ├ ResolveItems   → BotController.OnResolveItems()
    ├ RevealCall     → BotController.OnRevealCall()
    └ Turn_End       → BotController.OnTurnEnd()
```

明日実装の範囲では、BotController直書きでよい。

---

## 3. ゲーム用語

| 用語 | 意味 |
|---|---|
| ターン | 1人の親番が開始して終了するまで |
| サイクル | 全員の親番が1周するまで |
| 親 | そのターンにコール/宣言を行うプレイヤー |
| ユビ/旗 | プレイヤーが上げ下げする数値。ライフ数に応じて最大数が変わる |
| ライフ | プレイヤーの残りライフ。0になったら勝ち抜け |
| Freeze | 下げているユビをFreeze状態にするアイテム |
| FreezePunish | Freeze状態のユビを持つプレイヤーのライフを減らすアイテム |
| TauntLock | 挑発による一時的なユビ操作不能状態。FreezePunish対象外 |

---

## 4. 基本勝敗ルール

### 4.1 勝利条件

```text
Life == 0 になったプレイヤーは勝ち抜け
```

### 4.2 敗北条件

```text
最後まで Life > 0 のまま残った1人が負け
```

### 4.3 重要な設計思想

本ゲームでは、

```text
ライフが減る = 勝ちに近づく
```

通常のゲームとは逆である。

したがってBotは、単純にライフを守るだけではなく、  
状況に応じて自分のライフを減らすための行動を取る必要がある。

---

## 5. ライフとユビ/旗の関係

### 5.1 基本関係

```text
Life = 操作可能なユビ/旗の本数
```

例:

| Life | 上げ下げ可能なユビ数 |
|---:|---:|
| 2 | 0〜2本 |
| 1 | 0〜1本 |
| 0 | 操作不可 / 勝ち抜け |

### 5.2 Freezeされたユビを考慮した最大上げ数

Freezeされたユビは下げ状態で固定され、上げることができない。

そのため、実際に上げられる最大数は以下になる。

```text
MaxRaisedFingerCount = Life - FrozenFingerCount
```

常に以下を満たすこと。

```text
0 <= RaisedFingerCount <= Life - FrozenFingerCount
0 <= FrozenFingerCount <= Life
```

### 5.3 AllUp / AllDown の処理

Botがユビ方針宣言を行う場合、以下のように処理する。

```text
AllUp:
  RaisedFingerCount = Life - FrozenFingerCount

AllDown:
  RaisedFingerCount = 0
```

Lifeが1ならAllUpでも1本しか上がらない。  
Lifeが0なら何もできない。

---

## 6. アイテム仕様

アイテムは5種に縮小する。

| アイテム | 効果 | 主な役割 |
|---|---|---|
| Freeze | 全員対象。各プレイヤーの下げている未FreezeユビをすべてFreeze状態にする | FreezePunishの導火線 |
| Protect | 妨害を防ぐ。効果2ターン | 防御 |
| FreezePunish | Freeze状態のユビを持つ全員のLifeを1減らす。Protectでは防げない | ゲーム進行の中心 |
| Steal | 対象プレイヤーからアイテムを1つ盗む | FreezePunish奪取 / 手札干渉 |
| Gravity | 自分を含むランダムな対象1人の旗/ユビを1つ下げる | カオス枠 |

### 6.1 アイテム所持数

```text
アイテム最大所持数 = 2個
```

### 6.2 アイテム配布

```text
全員の行動が終了したら、条件に応じて1個配布
```

所持数がすでに2個の場合は、新規アイテムを受け取れない仕様を推奨する。

理由:

- アイテムを使う圧力が生まれる
- 手札管理が生まれる
- 所持したまま待ち続ける停滞を防げる

### 6.3 1ターンのアイテム使用数

```text
1ターン中、1人が予約できるアイテムは1個まで
```

2個同時使用は現時点では採用しない。

理由:

- Self Freeze → FreezePunish が同一ターンで自己完結してしまう
- 読み合いが薄くなる
- 解決順が複雑になる
- 明日実装のリスクが高い
- アイテム最大2個の手札管理の意味が薄れる

### 6.4 2個同時使用について

将来的なサブルールとしては検討可能。

例:

```text
サブルール: 暴走モード
1ターンに2個までアイテム予約可能。
ただし2個使用した場合、次のアイテム配布を受けられない。
```

ただし通常ルールには入れない。

---

## 7. Freeze仕様

### 7.1 Freezeの効果

Freezeは全プレイヤーを対象とする。

```text
各プレイヤーの「下げている未Freezeユビ」をすべてFreeze状態にする
```

例:

| Life | RaisedFingerCount | FrozenFingerCount | 下げている未Freezeユビ | Freeze後 |
|---:|---:|---:|---:|---:|
| 2 | 0 | 0 | 2 | FrozenFingerCount = 2 |
| 2 | 1 | 0 | 1 | FrozenFingerCount = 1 |
| 1 | 0 | 0 | 1 | FrozenFingerCount = 1 |
| 1 | 1 | 0 | 0 | 変化なし |
| 2 | 0 | 1 | 1 | FrozenFingerCount = 2 |

計算式:

```text
DownUnfrozenCount = Life - RaisedFingerCount - FrozenFingerCount
FrozenFingerCount += DownUnfrozenCount
RaisedFingerCount = Clamp(RaisedFingerCount, 0, Life - FrozenFingerCount)
```

### 7.2 Protectとの関係

Protect中のプレイヤーをFreeze対象から除外するかどうかは、実装済み仕様に合わせる。  
本仕様では以下を推奨する。

```text
Protect中のプレイヤーはFreezeの影響を受けない
```

ただし、FreezePunishはProtectで防げない。

---

## 8. FreezePunish仕様

### 8.1 効果

```text
FrozenFingerCount > 0 のプレイヤー全員に対して Life -1
```

FreezePunishはProtectでは防げない。

### 8.2 挑発との関係

挑発によるTauntLockはFreezePunish対象外。

```text
FrozenFingerCount > 0 → FreezePunish対象
TauntLockRemaining > 0 → FreezePunish対象外
```

### 8.3 処理方針

FreezePunish処理は実装済みとのことなので、既存実装を正とする。

推奨処理例:

```text
if Player.FrozenFingerCount > 0:
    Player.Life -= 1
    Player.FrozenFingerCount = Clamp(Player.FrozenFingerCount - 1, 0, Player.Life)
    Player.RaisedFingerCount = Clamp(Player.RaisedFingerCount, 0, Player.Life - Player.FrozenFingerCount)
```

注意:

- Lifeが0になったら勝ち抜け
- Life減少後、FrozenFingerCountやRaisedFingerCountがLifeを超えないようにClampする
- 同じFreeze状態から無限にLifeが減り続ける挙動を避けたい場合は、FreezePunish時にFrozenFingerCountを減らす

---

## 9. 挑発仕様

### 9.1 挑発の位置づけ

挑発はコメントとは別の行動である。

```text
デメリットのみの煽り行動
```

ゲーム上は直接有利ではないが、Botの性格表現やミス行動として使う。

### 9.2 効果

```text
3秒間、ユビ/旗の上げ下げができなくなる
```

この状態を `TauntLock` と呼ぶ。

### 9.3 Freezeとの違い

挑発によるロックはFreezeではない。

```text
FrozenFingerCount: FreezePunish対象
TauntLockRemaining: FreezePunish対象外
```

必ず別管理にする。

---

## 10. 親の宣言数仕様

### 10.1 宣言数の範囲

親が宣言できる数は、現在操作可能なユビ最大数の合計に制限する。

```text
MaxTotalFlags = Sum(Player.Life - Player.FrozenFingerCount)
```

宣言数は必ず以下にClampする。

```text
DeclaredCallNumber = Clamp(DeclaredCallNumber, 0, MaxTotalFlags)
```

### 10.2 現在の旗数

```text
CurrentTotalFlags = Sum(Player.RaisedFingerCount)
```

### 10.3 FingerIntentを反映した予測

他プレイヤーがAllUp / AllDownを宣言している場合、親Botはそれを予測に反映する。

```text
PredictedTotal = CurrentTotalFlags

for each Player:
    if Player.FingerIntent == AllUp:
        PredictedTotal += (Player.Life - Player.FrozenFingerCount) - Player.RaisedFingerCount

    if Player.FingerIntent == AllDown:
        PredictedTotal -= Player.RaisedFingerCount
```

### 10.4 Botの宣言数決定

```text
if Random <= CallAccuracy:
    Base = PredictedTotal
else:
    Base = CurrentTotalFlags

Noise = RandomInteger(-2, +2)  // Botの弱さや性格で調整
DeclaredCallNumber = Clamp(Base + Noise, 0, MaxTotalFlags)
```

弱いBotはNoiseを大きくしてよい。  
強いBotはNoiseを小さくする。

---

## 11. ユビ方針宣言 / FingerIntent

### 11.1 目的

ユビ方針宣言は、Botの弱さや性格を分かりやすく見せるための行動である。

特に、

- 素直なBotは宣言通りに動く
- 弱いBotは読みやすい
- 強いBotはあまり宣言しない
- FreezePunish持ちBotはAllDownしやすい

という差を出せる。

### 11.2 Enum

```text
E_FingerIntent
  - None
  - AllUp
  - AllDown
```

### 11.3 処理

```text
AllUp:
    RaisedFingerCount = Life - FrozenFingerCount

AllDown:
    RaisedFingerCount = 0

None:
    変更なし
```

### 11.4 FreezePunishとの関係

FreezePunishを持っているBotは、  
自分のユビをFreezeさせる準備としてAllDownしやすくする。

```text
Has FreezePunish
and Self.FrozenFingerCount == 0
and Self.Life > 0
→ AllDownしやすい
```

これは、Botが「ライフを減らすことが勝ちに向かう行動である」と理解しているように見せるために重要である。

---

## 12. Bot性格パラメータ

### 12.1 優先度A: 明日実装

`DA_BotPersonality` などのDataAssetに持たせることを推奨する。

| パラメータ | 範囲 | 意味 |
|---|---:|---|
| CallAccuracy | 0.0〜1.0 | 親の宣言数の正確さ |
| ItemUseRate | 0.0〜1.0 | アイテムを使いたがる度合い |
| FreezeBias | 0.0〜1.0 | Freezeを使いたがる度合い |
| ProtectBias | 0.0〜1.0 | Protectを使いたがる度合い |
| PunishBias | 0.0〜1.0 | FreezePunishを使いたがる度合い |
| StealBias | 0.0〜1.0 | Stealを使いたがる度合い |
| GravityBias | 0.0〜1.0 | Gravityを使いたがる度合い |
| TauntPreference | 0.0〜1.0 | 挑発を好む度合い |
| MistakeRate | 0.0〜1.0 | 危険行動や雑な判断をする度合い |
| FingerIntentRate | 0.0〜1.0 | AllUp / AllDown宣言をする頻度 |
| AllUpBias | 0.0〜1.0 | AllUpを選びやすい度合い |
| Honesty | 0.0〜1.0 | 宣言通りに動く度合い |

### 12.2 AllUpBiasの意味

今回の仕様では、AllUpBiasの意味は重要である。

```text
AllUpBias 高い:
  Freezeを避けやすい
  守り寄り
  親に読まれるが、FreezePunish被弾リスクは下がる

AllUpBias 低い:
  AllDownしやすい
  Freezeされやすい
  FreezePunishによる自分のLife減少を狙いやすい
  弱Bot/自傷Bot/ギャンブルBot向き
```

### 12.3 優先度B: 後日追加

以下は後日追加でよい。

| パラメータ | 意味 |
|---|---|
| SelfSacrificeBias | 自分のLifeを減らす行動を好む |
| RiskyFreezeRate | 他人がFreezePunishを持っていてもFreezeを使う危険行動率 |
| TrustFingerIntentRate | 他人のFingerIntentを信じる度合い |
| DeceptionRate | 嘘のFingerIntentを行う確率 |
| RevengeRate | 自分を狙った相手に仕返しする確率 |

明日実装では増やしすぎないこと。  
以下で代用可能。

```text
SelfSacrificeBias = PunishBias
RiskyFreezeRate = MistakeRate
TrustFingerIntentRate = CallAccuracy
```

---

## 13. BotControllerで持つ変数

```text
PersonalityData
SelfPlayerState
GameStateRef

DeclaredCallNumber

bReservedItemThisTurn
bTauntedThisTurn
bDeclaredFingerIntentThisTurn

TauntsThisCycle
CurrentFingerIntent
LastTargetSlot
```

必要に応じて簡略化してよい。

---

## 14. PlayerStateで持つ変数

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

`bIsActive` は以下のように扱う。

```text
bIsActive = Life > 0
```

Lifeが0のプレイヤーは勝ち抜け済みであり、行動しない。

---

## 15. GameStateで必要な関数

```text
GetActivePlayerStates()
GetCurrentRaisedFlagTotal()
GetMaxTotalFlags()
GetTimeToFlagLock()

GetFrozenPlayers()
GetFrozenPlayerCount()

AnyOtherHasItem(SourceSlot, ItemType)
AnyPlayerHasItem(ItemType)
GetPlayersWithItem(ItemType)

CanReserveItem(SourceSlot)
ReserveItem(SourceSlot, ItemType, OptionalTargetSlot)

ApplyItemReservations()
DistributeItems()
```

---

## 16. アイテム解決順

推奨解決順:

```text
1. Protect
2. Steal
3. Freeze
4. Gravity
5. FreezePunish
```

### 16.1 解決順の理由

#### Protect
先に付与しないと防御として機能しない。

#### Steal
FreezePunish持ちを奪う動きがゲーム上重要。  
予約済みアイテムを盗めるかは仕様を簡単にするため、当面は盗めない扱いを推奨する。

#### Freeze
下げているユビをFreeze状態にする。

#### Gravity
旗をランダムに下げる。  
Freeze後に実行することで、Gravityで下がったユビが同ターンFreezeされる事故を避ける。

#### FreezePunish
最後に清算する。  
Protectでは防げない。

---

## 17. Bot思考: 全体フロー

### 17.1 OnTurnPlayStart

```text
ResetTurnFlags()

if Self is Parent:
    DecideCallNumber()

DecideFingerIntent()
DecideItemReservation()
StartTauntTimer()
```

### 17.2 OnTurnPlayEnd

```text
StopTauntTimer()
```

### 17.3 OnTurnEnd

```text
Clear current turn state if needed
```

### 17.4 OnCycleEnd

```text
Reset cycle taunt count
DistributeItems()
```

---

## 18. Bot思考: DecideFingerIntent

### 18.1 目的

- 弱Botを読みやすくする
- FreezePunish持ちBotがAllDownしやすくなるようにする
- Life = ユビ数の仕様をAI行動に反映する

### 18.2 疑似ロジック

```text
function DecideFingerIntent():
    if Self.Life <= 0:
        return None

    if Self.TauntLockRemaining > 0:
        return None

    if Random > FingerIntentRate:
        return None

    // FreezePunish持ちは、自分をFreezeさせる準備としてAllDownしやすい
    if HasItem(Self, FreezePunish)
       and Self.FrozenFingerCount == 0
       and Self.Life > 0:

        Chance = PunishBias

        if AnyOtherHasItem(Self, Freeze):
            Chance += 0.25

        Chance = Clamp(Chance, 0.0, 1.0)

        if Random <= Chance:
            SetFingerIntent(AllDown)
            ApplyFingerIntent()
            return

    // その他は性格に応じる
    if Random <= AllUpBias:
        SetFingerIntent(AllUp)
    else:
        SetFingerIntent(AllDown)

    ApplyFingerIntent()
```

### 18.3 ApplyFingerIntent

```text
if CurrentFingerIntent == AllUp:
    RaisedFingerCount = Life - FrozenFingerCount

if CurrentFingerIntent == AllDown:
    RaisedFingerCount = 0
```

---

## 19. Bot思考: DecideItemReservation

### 19.1 基本方針

1ターンに1個だけ予約する。  
以下の優先順位でチェックする。

```text
1. FreezePunish
2. Freeze
3. Steal
4. Protect
5. Gravity
```

### 19.2 共通条件

```text
if bReservedItemThisTurn:
    return

if Random > ItemUseRate:
    return
```

---

### 19.3 FreezePunish判断

最優先。

```text
if HasItem(Self, FreezePunish):

    // 自分がFreezeされているなら勝ちに向かう行動
    if Self.FrozenFingerCount > 0:
        Reserve FreezePunish
        return

    // すでに誰かがFreezeされているなら使用候補
    if GetFrozenPlayerCount() > 0:
        if Random <= PunishBias:
            Reserve FreezePunish
            return

    // まだ誰もFreezeされていないが、他人がFreezeを持っているなら読み撃ち
    if AnyOtherHasItem(Self, Freeze):
        if Random <= PunishBias * 0.5:
            Reserve FreezePunish
            return
```

### 19.4 Freeze判断

Freezeは全体トラップである。  
自分に有利かどうかを `SelfDown` と `OthersDown` で判断する。

```text
SelfDown = Self.Life - Self.RaisedFingerCount - Self.FrozenFingerCount

OthersDown = Sum(
    Other.Life - Other.RaisedFingerCount - Other.FrozenFingerCount
)
```

疑似ロジック:

```text
if HasItem(Self, Freeze):

    // 自分がFreezePunishを持っていて、自分の下げユビがあるなら勝ち準備
    if HasItem(Self, FreezePunish)
       and SelfDown > 0:
        if Random <= FreezeBias:
            Reserve Freeze
            return

    // 他人がFreezePunishを持っていて、自分の下げユビが多いなら危険
    if AnyOtherHasItem(Self, FreezePunish)
       and SelfDown > 0:
        if Random > MistakeRate:
            skip Freeze

    // 他人の下げユビが自分より多いなら使う価値あり
    if OthersDown > SelfDown:
        if Random <= FreezeBias:
            Reserve Freeze
            return
```

### 19.5 Steal判断

StealはFreezePunish持ちを最優先で狙う。

```text
if HasItem(Self, Steal):

    if OtherPlayerHasItem(FreezePunish):
        Target = FreezePunish持ち
        Reserve Steal(Target)
        return

    Target = アイテム所持数が最も多い相手

    if Target valid and Random <= StealBias:
        Reserve Steal(Target)
        return
```

### 19.6 Protect判断

Protectは防御だが、使いすぎると勝ちに向かいにくい。  
慎重型Bot向け。

```text
if HasItem(Self, Protect):

    if Self.ProtectedTurnsRemaining <= 0:
        Score = ProtectBias

        if HasItem(Self, FreezePunish):
            Score += 0.2

        if Self.Life >= 2:
            Score -= 0.2

        Score = Clamp(Score, 0.0, 1.0)

        if Random <= Score:
            Reserve Protect
            return
```

### 19.7 Gravity判断

Gravityはカオス枠。  
深く考えない。

```text
if HasItem(Self, Gravity):

    if Random <= GravityBias:
        Reserve Gravity
        return
```

---

## 20. Bot思考: DecideTaunt

### 20.1 目的

挑発は直接有利ではない。  
性格表現、弱さ表現、場のにぎやかしとして扱う。

### 20.2 実装方式

Turn_Play中だけTimerで低頻度に判定する。

```text
OnTurnPlayStart:
    StartTauntTimer()

OnTurnPlayEnd:
    StopTauntTimer()
```

Timer間隔:

```text
1.0〜2.0秒
```

### 20.3 条件

```text
if bTauntedThisTurn:
    return

if Self.Life <= 0:
    return

if Self.TauntLockRemaining > 0:
    return
```

### 20.4 安全判定

```text
SafeTaunt = TimeToFlagLock > TauntDuration + SafetyMargin
```

推奨値:

```text
TauntDuration = 3.0
SafetyMargin = 0.5
```

### 20.5 確率

安全時:

```text
TauntChance = TauntPreference
```

危険時:

```text
TauntChance = TauntPreference * MistakeRate
```

ただし、完全にギリギリでは行わない。

```text
if TimeToFlagLock < 1.0:
    return
```

---

## 21. Bot思考: DecideCallNumber

### 21.1 目的

親Botが宣言数を決める。

### 21.2 重要

LifeとFrozenFingerCountを必ず反映する。

```text
MaxTotalFlags = Sum(Player.Life - Player.FrozenFingerCount)
CurrentTotalFlags = Sum(Player.RaisedFingerCount)
```

### 21.3 FingerIntent反映

```text
PredictedTotal = CurrentTotalFlags

for each Player:
    if Player.CurrentFingerIntent == AllUp:
        PredictedTotal += (Player.Life - Player.FrozenFingerCount) - Player.RaisedFingerCount

    if Player.CurrentFingerIntent == AllDown:
        PredictedTotal -= Player.RaisedFingerCount
```

### 21.4 宣言数決定

```text
if Random <= CallAccuracy:
    Base = PredictedTotal
else:
    Base = CurrentTotalFlags

NoiseRange = Lerp(2, 0, CallAccuracy)
Noise = RandomInteger(-NoiseRange, +NoiseRange)

DeclaredCallNumber = Clamp(Base + Noise, 0, MaxTotalFlags)
```

---

## 22. 優先度A: 明日実装

以下は明日実装対象。

| 機能 | 内容 | 理由 |
|---|---|---|
| BotControllerイベント駆動 | フェーズイベント内でBot処理を呼ぶ | 既に土台あり |
| Life = 最大ユビ数 | `RaisedFingerCount <= Life - FrozenFingerCount` | ゲームの根幹 |
| FrozenFingerCount | Freezeされたユビ数を管理 | Freeze仕様に必須 |
| TauntLock分離 | 挑発ロックとFreezeを別管理 | FreezePunish誤爆防止 |
| 親の宣言数決定 | Life/Frozen込みで宣言 | ゲーム進行に必須 |
| FingerIntent | AllUp / AllDown / None | 弱さ・読みやすさ表現 |
| FreezePunish持ちAllDown傾向 | Freeze誘発待ち | Botが勝ちを理解して見える |
| アイテム予約1個制限 | 1ターン1個 | 読み合い維持 |
| Freeze | 全員の下げユビをFreeze | 中心ギミック |
| FreezePunish | Frozen持ちのLife減少 | ゲーム短縮の心臓 |
| Freeze判断 | SelfDown / OthersDownで判断 | 利敵防止 |
| Steal判断 | FreezePunish持ちを優先 | 重要な対抗策 |
| Protect判断 | 慎重型向け | 防御枠 |
| Gravity判断 | ランダム対象の旗下げ | カオス枠 |
| 挑発 | 3秒TauntLock | 性格/ミス表現 |
| アイテム配布 | 最大2個、全員行動後に1個配布 | ゲーム循環 |

---

## 23. 優先度B: 後日実装

| 機能 | 内容 | 理由 |
|---|---|---|
| StateTree整理 | BotController関数をStateTreeへ移行 | 後で見通し向上 |
| 嘘のFingerIntent | AllUpと言ってAllDownなど | 強Bot/道化Bot表現 |
| SelfSacrificeBias | 自傷志向の専用パラメータ | 調整精度向上 |
| RiskyFreezeRate | 他人Punish持ちでもFreezeする危険行動率 | 弱さ/カオス表現 |
| TrustFingerIntentRate | 他者宣言を信じる度合い | 親AIの個性 |
| ターゲット記憶 | StealやFreezeの仕返し | キャラ性向上 |
| コメント | 性格付け台詞 | ゲーム成立後でよい |
| 高度なFreeze誘発AI | 他人のFreezeを読んでFreezePunish予約 | 実装が重い |
| 2個同時アイテム使用 | サブルール化 | 通常ルールには不要 |
| 難易度体系 | Easy/Normal/Hardのプリセット整備 | バランス調整後 |

---

## 24. 最小性格プリセット

### 24.1 標準Bot

```text
CallAccuracy      0.6
ItemUseRate       0.7
FreezeBias        0.6
ProtectBias       0.3
PunishBias        0.7
StealBias         0.4
GravityBias       0.4
TauntPreference   0.2
MistakeRate       0.05
FingerIntentRate  0.5
AllUpBias         0.5
Honesty           1.0
```

### 24.2 攻撃 / 自傷Bot

```text
CallAccuracy      0.5
ItemUseRate       0.9
FreezeBias        0.8
ProtectBias       0.1
PunishBias        0.9
StealBias         0.3
GravityBias       0.5
TauntPreference   0.4
MistakeRate       0.1
FingerIntentRate  0.8
AllUpBias         0.2
Honesty           1.0
```

特徴:

- AllDownしやすい
- FreezePunishで自分のLifeを減らしに行く
- 勝ちに向かう動きが見えやすい

### 24.3 慎重Bot

```text
CallAccuracy      0.8
ItemUseRate       0.6
FreezeBias        0.3
ProtectBias       0.8
PunishBias        0.4
StealBias         0.5
GravityBias       0.2
TauntPreference   0.1
MistakeRate       0.0
FingerIntentRate  0.3
AllUpBias         0.8
Honesty           1.0
```

特徴:

- AllUpしやすい
- Freezeを避けやすい
- Protectを使う

### 24.4 道化Bot

```text
CallAccuracy      0.3
ItemUseRate       0.8
FreezeBias        0.5
ProtectBias       0.1
PunishBias        0.6
StealBias         0.6
GravityBias       0.9
TauntPreference   0.8
MistakeRate       0.3
FingerIntentRate  0.8
AllUpBias         0.5
Honesty           1.0
```

特徴:

- Gravityや挑発が多い
- 宣言も行動も読みにくい
- 失敗もする

---

## 25. 実装時の注意点

### 25.1 FreezeとTauntLockを混同しない

```text
FrozenFingerCount > 0:
  FreezePunish対象

TauntLockRemaining > 0:
  ユビ操作不能だがFreezePunish対象外
```

### 25.2 Life変更時は必ずClampする

```text
Life = Clamp(Life, 0, MaxLife)
FrozenFingerCount = Clamp(FrozenFingerCount, 0, Life)
RaisedFingerCount = Clamp(RaisedFingerCount, 0, Life - FrozenFingerCount)
```

### 25.3 Life 0のプレイヤーは以後行動しない

```text
if Life <= 0:
    bIsActive = false
```

### 25.4 Botが賢すぎる必要はない

本ゲームは戦略ゲームではなく、  
気軽に遊ぶギャンブルコミュニケーションゲームである。

Botは完璧な最適化をする必要はない。  
むしろ、多少の失敗・読みやすさ・偏りがあった方がよい。

重要なのは、以下の3点である。

```text
1. Botがゲームを進める
2. Botが勝ち条件を理解しているように見える
3. Botごとの性格差が見える
```

---

## 26. 最終実装優先順位

明日実装するなら、以下の順に進める。

```text
1. Life / RaisedFingerCount / FrozenFingerCount の整合性
2. 親Botの宣言数決定
3. FingerIntent / AllUp / AllDown
4. Freeze
5. FreezePunish
6. BotのFreezePunish持ちAllDown傾向
7. BotのFreeze判断(SelfDown/OthersDown)
8. StealでFreezePunish持ちを優先
9. Protect
10. Gravity
11. 挑発
12. アイテム配布
```

---

## 27. まとめ

このゲームのBot実装で最も重要なのは、  
**ライフが減ることが勝ちに近づく**という逆転構造をBotの行動に反映することである。

そのため、Botは以下のように動くべきである。

```text
FreezePunishを持っている
↓
ユビを下げがちになる
↓
Freezeされる機会を待つ、またはFreezeを使う
↓
FrozenFingerCountがあればFreezePunishで自分のLifeを減らす
↓
勝ちに近づく
```

同時に、他人がFreezePunishを持っている時は、  
自分の下げユビが多い状態でFreezeを使うことを避ける。

```text
他人がFreezePunishを持っている
かつ
自分の下げユビが多い
↓
Freeze使用を控える
```

この2つが入っていれば、Botは最低限、  
本ゲームのルールを理解しているように見える。

明日実装では、完璧なAIではなく、  
**破綻せず、ゲームを前に進め、性格差が見えるBot**を目指す。

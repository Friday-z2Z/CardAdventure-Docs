# 奖励系统详设

> 补全章节。定义奖励的来源、结构、结算时机与重复发放防护。数值区间见 09_BalanceBaseline.md 第 5 节。

## 1. 奖励来源分类

| 来源 | 触发事件 | 结算位置 |
|---|---|---|
| 击杀敌人 | `enemy_died` | RewardSystem 监听 → 构造发奖 Action |
| 资源卡/事件 | 卡牌效果内 resource 类型效果 | EffectResolver priority 30 |
| 连击达成 | `combo_updated`（tier 变化） | 连击奖励 Action（priority 最低，不再触发连击） |
| 关卡通关 | `level_completed` | 结算面板：固定奖励（rewardConfig）+ 表现结算 |
| 精英/首领 | 同击杀，奖励配置在敌人定义 | 倍率见 14_EliteBoss.md |
| 永久成长加成 | 任意发奖动作 | 计算在 RewardSystem 内，不改来源配置 |

## 2. rewardConfig 结构

```ts
interface RewardConfig {
  gold?: { min: number; max: number };      // 区间内按种子随机（可复现）
  food?: { min: number; max: number };
  items?: { itemId: string; quantity: number; chance: number }[];  // chance 0~1
  fixed?: boolean;                           // true = 必发全部；false = 按 chance 掷
}
```

- 区间随机必须走统一随机模块（种子驱动），同种子同结果（06_DataBalance.md 第 4 节）。
- 道具奖励 chance 与稀有度约束由 ItemValidator / LevelValidator 检查（06_DataBalance.md 第 2 节）。

**倍率与取整口径（V1，避免各系统各自实现）**：

| 项 | 口径 |
|---|---|
| gold_magnet（+25%） | 只作用于局内金币来源（击杀/资源卡/连击/通关），每笔**向下取整、最小 +1**；本关内持续 |
| luck_charm（+50%） | 只作用于**下一次** reward Action（含道具掉落，chance 不变），向下取整最小 +1；消耗即失效 |
| 广告双倍（结算） | 作用于**转存金额**：`walletGold += floor(gold × 双倍系数)`，系数默认 2；与 gold_magnet 的顺序为"先加成、后双倍"；幂等键加独立后缀 `:ad_double`，重复回调只发一次 |
| 重玩转存 | `walletGold += floor(gold × replayTransferRatio)`，系数存 Balance，基线 **1.0**；监测触发后下调（16_Shop.md §5），不改规则 |

## 3. 结算时机与幂等（重复发放防护）

1. 奖励永远是**一个 Action**，在 ActionQueue 内执行，不在监听器里直接改资源（04_EventCatalog.md 规则 2）。
2. **幂等键**：每个发奖 Action 携带逻辑来源键 `rewardKey = sourceId + turn + 触发实例 ID`，与物理 `actionId` 解耦（`actionSeq` 单调递增不随快照回退，D-204）；RewardSystem 维护本局已发集合，重复 key 直接丢弃——覆盖"恢复存档后重复发奖"边界用例（11_Testing.md 用例 17）。
3. 关卡通关奖励只发一次：以 `level_completed` 事件为准，结算面板确认后才写入存档（SaveSystem），写档失败不重复弹奖（02_StateMachine.md LevelResult 异常处理）。**幂等豁免**：钻石矿点关（tags 含 `diamond_mine`，04_MetaProgression.md §2）的钻石产出为**故意可刷**——每次通关都发、同次通关只发一次，不走本条首通幂等；受**每日刷矿次数上限**约束（超次零产出，04_MetaProgression.md §2）。
4. **幂等集合随快照持久化**：RewardSystem 维护的本局已发集合（rewardedKeys）必须纳入 GameState 快照与断点续玩存档——恢复存档时一并恢复，否则"写档失败重试"路径会绕过幂等防线重复发奖（11_Testing.md 用例 17 的实现前提）。

## 4. 防通胀约束

- 全部奖励区间集中于 Balance 表（09_BalanceBaseline.md 第 5 节），禁止散落。
- 每关金币净收入（奖励 − 消耗）由 LevelValidator 模拟核查，不超出 09_BalanceBaseline.md §5「每关局内金币净收入带」的 ±30%。
- 稀有道具掉率之和每关 ≤ 配置上限（LevelValidator 检查）。

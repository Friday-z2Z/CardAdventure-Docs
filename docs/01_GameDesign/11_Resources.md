# 资源系统详设

> 补全章节。集中定义 HP / Food / Gold / Shield / Turn / Combo 六个数值的获取、消耗、上限与溢出规则。初始值与区间见 09_BalanceBaseline.md。

## 1. 四资源规则表

| 资源 | 获取途径 | 消耗途径 | 上限 | 溢出处理 | 归零后果 |
|---|---|---|---|---|---|
| HP | 恢复卡、治疗道具、regeneration 状态、事件 | 敌人攻击、陷阱、食物不足惩罚、状态 tick（毒/灼烧） | MaxHP（Balance `player.maxHp`，基准 30） | 超出部分**不保留**（03_Cards.md C 节） | =0 立即失败（01_CoreLoop.md 第 5 节） |
| Food | 资源卡、敌人掉落、ration 道具、事件 | 每次有效卡牌操作 -1、陷阱、事件献祭 | Balance `limits.foodCap`（基线 99，显示上限） | 截断 | **不禁止操作**：首次额外 −2 HP、之后每次 −1 HP（01_CoreLoop.md §4）；走独立通道，不可被治疗/regeneration 抵消；结算顺序：扣食物 → 持续状态 → 饥饿惩罚 → 判死（D-220） |
| Gold | 资源卡、敌人奖励、连击、通关、事件 | 商店购买、evt_shrine 类献祭、扣金币陷阱 | Balance `limits.goldCap`（基线 99999） | 截断 | 无法支付 → 错误码 `NOT_ENOUGH_GOLD`，禁止负数 |
| Shield | shield_scroll 道具、恢复卡 OptionalShield、部分装备 | 抵消敌方伤害（10_Battle.md 第 4 节顺序） | Balance `limits.shieldCap`（基线 30，硬上限） | 截断 | 无后果（无护盾即无抵消） |

通用约束：四资源结算全部走资源系统（ResourceSystem），任何系统不得绕过；每次变更后发布对应 `*_changed` 事件（04_EventCatalog.md）并复核状态不变式（02_Player.md 第 1 节）。

**Shield 生命周期**：不随回合衰减，只在抵消伤害时消耗，**关卡结束清零**（不跨关）；上限取 Balance `limits.shieldCap`（基线 30），防止单卡叠满免疫整关。

## 2. Turn 与 Combo

| 字段 | 定义 |
|---|---|
| Turn | 每次玩家有效行动完成后 +1；驱动状态 duration 递减与限时触发；不跨关（10_Battle.md 第 3 节） |
| Combo | 连击计数与奖励见 05_Combo.md；道具不触发、受伤中断、跨关清零 |

## 3. 跨关规则（金币双层制，2026-10 修订）

> 本节为已登记的用户决策修订：金币改为**双层制**——局内金币是临时资源，钱包金币（walletGold）是跨局货币。

| 层 | 归属 | 规则 |
|---|---|---|
| 局内金币 | 本关临时资源 | 进关从 LevelStartingState 重建（**不携带**钱包金币入局）；用于 evt_merchant 购买、pay 型出口；失败重试全部重置（没收） |
| 装备（武器/护甲/饰品） | 武器护甲为局内临时资源，饰品跨关 | 翻卡即入装备槽（**不入背包**，03_Cards.md D 节）；武器/护甲关末消失；**饰品跨关保留 1 件**（`ProgressData.equippedTrinket`），通关与失败都不丢；断点存档保存装备 ID |
| 钱包金币（walletGold） | ProgressData 永久货币 | 胜利结算时按 `replayTransferRatio`（Balance，基线 1.0 = 全额）转存钱包；在主界面商店购买道具（准备档口即主界面）；道具入 Inventory（跨关保留），带入后续局 |

- 关卡胜利结束时：HP/Food/Shield 等**其余**临时资源不带入下一关，下一关从 LevelStartingState 重建（关卡可配置携带例外，见 06_Levels.md 第 3 节）。
- 道具库存（Inventory）、钱包金币与永久成长**跨局保留**，区别于局内临时资源。
- 失败重试：局内临时资源全部重置（含本局赚取的金币，01_CoreLoop.md 第 5 节）——风险自负，强化胜利价值。
- 经济隔离红线：钱包金币只买消耗品（药水/护盾/口粮类），钻石只买永久成长（04_MetaProgression.md §2），两条货币线不得互换或越界。

## 4. UI 呈现约定

- 顶部经济组显示**局内 Gold + 钻石（只读）+ 关卡进度 + Turn**；底部生存组显示 **HP / Food / Shield + 装备槽**（布局以 01_CoreLoop.md 第 2 节与 03_UI/03_Screens.md 2.1 为准）。
- 每次变更必须有 FloatingNumber 或数字滚动反馈，禁止静默变化。
- Food = 0 时生存组 Food 图标转 ColorDanger 并常驻提示"探索将损耗生命"。

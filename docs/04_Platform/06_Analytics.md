# 埋点事件字典（Analytics）

> 补全 06_Levels.md 第 6 节"埋点规范待补"。事件由 AnalyticsSystem 监听 EventBus（04_EventCatalog.md）自动生成，业务代码零埋点成本；UI/交互类事件手动打点。全部经 IAnalyticsService 上报。

## 1. 公共参数（基础字段每条必带；`walletGold`/`diamond` 仅经济类事件）

| 字段 | 说明 |
|---|---|
| ts | 客户端时间戳 |
| v | 工程版本（06_DataBalance.md 版本规范） |
| lv | 当前关卡 id（对局外事件为 0） |
| seed | 关卡种子 |
| turn | 当前行动次数 |
| hp / food / gold | 事件瞬间局内资源快照 | 
| walletGold / diamond | **仅经济类事件携带**（`wallet_changed` / `diamond_changed` / `shop_buy` / `shop_refresh` / `tree_buy` / `combo_buy` 等）；非经济类事件裁剪掉，避免形成玩家经济画像（16_Shop.md §5 / 04_MetaProgression.md §2，D-15） |

## 2. 事件字典（V1）

| 事件 | 触发（来源） | 专有字段 | 用途 |
|---|---|---|---|
| app_launch | Boot 完成 | cold | 启动量、冷/热启动比 |
| level_start | LevelInit 完成 | stage | 关卡漏斗起点 |
| level_complete | level_completed | turnsUsed, itemsUsed, hpLeft, foodLeft, goldEarned | 通关率、平均剩余资源 |
| level_fail | level_failed | cause(enemy/food/status/quit), enemyId | 失败原因分布、放弃率 |
| card_played | card_resolved | cardId, stackId | 卡牌选择分布 |
| item_used | item_used | itemId, target | 道具使用频率 |
| combo_reached | combo_updated | tier | 连击达成分布 |
| boss_phase | boss_phase_changed | bossId, phase | 首领阶段卡点 |
| shop_buy / shop_refresh | 16_Shop 支付/刷新 | itemId, price | 经济回收率 |
| sign_open / sign_claim | 17_SignIn 打开/领取 | day | 签到留存与漏斗 |
| wallet_changed | wallet_gold_changed（结算转存/商店/签到/分享） | delta, reason | 钱包存量曲线（16_Shop.md §5 通胀监控） |
| diamond_changed | diamond_changed（矿点产出/成就/成长树/背包组合购买） | delta, reason | 钻石经济监控（04_MetaProgression.md §2） |
| tree_buy / combo_buy | 成长树购买 / 背包组合购买 | key, level | 钻石消费漏斗 |
| ad_watched | 01_Monetization 点位 | placement, completed | 广告转化率 |
| share_sent / share_opened | 05_Share | scene | 裂变漏斗 |
| tutorial_step | 15_Tutorial 步骤推进 | stepId, skipped | 引导流失点 |
| error_caught | error-handler 捕获 | code, module | 线上质量监控（07_Ops_Release.md） |
| perf_checkpoint | 性能采样 | key, ms | 性能预算监控（05_Performance.md） |

用途列对应 06_Levels.md 第 6 节八项难度指标。

**采集方式**：`app_launch`、`level_start`（LevelInit 完成）、`tutorial_step`、`perf_checkpoint`、`error_caught`、`share_sent` / `share_opened` 为**手动打点**；其余事件由 AnalyticsSystem 监听对应 EventBus 事件自动生成。新增手动点必须在本段登记，避免"以为会自动上报"的漏点。

## 3. 上报规则

1. **隐私前置**：首次启动即告知；**未询问**窗口内的事件入本地队列、同意后带原 `ts` 补报；**用户明确拒绝后停止入队并丢弃缓存**（不再采集），且 `cloudSyncEnabled=false`、不发同步；补报仅限未询问窗口；记录授权状态与时间戳（询问/同意/拒绝）供审计（D-211）。上报另受 `analytics_report_on` 远程开关门控（D-229）。
2. 批量上报：本地队列满 20 条或切后台时 flush；失败静默丢弃（统计允许有损）。
3. 不上报个人信息：无昵称、无头像、无 openid 明文（服务端聚合时由云函数侧匿名化）。
4. 新增事件必须先登记本表（与 04_EventCatalog.md 维护规则同款），AI 生成关卡/活动时同步补埋点。
5. 本字典字段与 00_Compliance.md §2 的"收集项-用途-声明文案"对照表逐项对应，验收逐项核对（D-215）。

## 4. 消费侧

- 每日自动出 06_Levels.md 第 6 节八项难度指标报表（云开发定时任务聚合）。
- level_fail.cause 与 boss_phase 是平衡复审的触发器（09_BalanceBaseline.md 第 7 节第 3 条）。

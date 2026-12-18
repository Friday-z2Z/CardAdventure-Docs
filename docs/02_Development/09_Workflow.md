# 开发工作流与 AI 协作规范

> 来源：总规格书第十章。本文是开发流程、Git 与 AI 协作的执行依据。

## 1. 每个开发任务的标准流程

1. 明确需求。2. 明确输入与输出。3. 确认影响的模块。4. 编写或更新类型。5. 实现核心逻辑。6. 编写测试。7. 检查异常情况。8. 验证 UI 或数据表现。9. 运行回归测试。10. 更新文档。11. 提交代码。12. 记录变更。

禁止在没有明确需求的情况下直接大范围修改代码。

## 2. Git 规范

分支：`main`（稳定）/ `develop`（集成）/ `feature/xxx` / `fix/xxx` / `release/xxx`。

提交信息示例：

```text
feat: add item usage system
fix: prevent duplicate enemy damage
refactor: separate card effect resolver
test: add level validation cases
docs: update level generation rules
```

每次提交围绕单一目标。

## 3. 代码审查清单

合并前至少检查：符合现有架构；未重复实现已有逻辑；未引入未经验证的常量；不会导致状态不一致；无异步重复操作；有相应测试；文档已更新；不影响存档兼容；不增加资源/包体负担（对照性能预算 05_Performance.md）；事件已登记（04_EventCatalog.md）；文档交叉引用校验通过（`node scripts/check-doc-refs.mjs`）；`npm run lint` 通过（D-230）。

## 4. AI 全程编码规范（默认开发模式）

**默认由 AI 编写全部代码与执行编辑器操作**，包括：`assets/scripts/**` 全部代码（core / game / systems / ui / services）、`tests/**`、`scripts/**` 工具脚本、云函数、构建/校验脚本、场景/节点/Prefab/资源操作（经 MCP）、配置 JSON 的批量生成、文档登记与测试。人工不手工编写业务代码。

AI 未经确认不得：更换技术栈、重构整个项目、删除已有系统、修改核心游戏规则、擅自更改存档结构、创建未经审核的大量关卡、修改 UI 设计令牌、引入未知依赖。

**人工保留职责**：① 确认需求与冻结设计；② 审批任务边界（允许/禁止修改的文件）；③ 审查 `git diff` 与关键决策；④ 跑真机验收、素材/合规/发布；⑤ 合并与提交。AI 完成 ≠ 可发布，必须经人工验收。

**每个 AI 编码任务**：先填 §4.1 模板（含 MCP 工具、允许/禁止路径、git 基线），实现后跑 `npm run lint` + `npm run validate` + `npm test` + `node scripts/check-doc-refs.mjs`，再输出“改动说明 + 影响 / 风险 / 回滚 + 新增测试”（D-230）。

**Cocos MCP 编辑器操作**：AI 可经 `cocos-creator` MCP 查询/修改场景、节点、Prefab 与资源，但**不得改文档真源**（Balance、CopyDeck、07 卡牌表、`assets/resources/data/**` 导出物、云函数配置）。每个 MCP 任务先 `git status` 留基线，只读探查 → 写操作 → `npm run lint` + `npm run validate` + `npm test` + `node scripts/check-doc-refs.mjs` → 人工 `git diff` 审查（D-230）；插件安装、版本、允许/禁止清单见 `13_CocosMcp.md`。

### 4.1 AI 任务模板（全程编码默认模板）

```text
任务名称：
任务目标：
所属模块：
现有代码：
允许修改的文件：
禁止修改的文件：
输入数据：
输出结果：
必须遵守的规则：
MCP 工具（如使用）：
允许操作的场景 / Prefab / 节点路径：
禁止触碰的资源路径：
git 基线（写前状态）：
边界条件：
验收标准：
需要新增的测试：
影响系统：
风险：
回滚方案：
```

（后三项为采纳评审建议十四新增，AI 每次任务必须输出。）

CodeBuddy 等助手的**项目上下文入口**：仓库根的 `AGENTS.md`（先读文档索引、关键约束、常用命令）。修改 AI 约束时须同步更新该文件。

AI 完成后必须人工检查并运行测试。**不能因为代码能够编译，就认为功能已经正确。**

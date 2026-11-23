# Cocos Creator 3.x MCP 工具链（开发期）

> 2026-11-23 增补。项目默认**全程由 AI 编写代码并执行编辑器操作**，MCP 是 AI 操作 Cocos Creator 的通道，只用于**编辑器自动化**（场景 / 节点 / Prefab / 资源 / 预览 / 日志），不参与数值与文案真源，不替代人工验收。

## 1. 选型

| 项 | 默认方案 | 备选 |
|---|---|---|
| 插件 | **`ectype43/cocos-mcp-server` v1.5.4**（开源） | Cocos Store「Cocos Creator AI MCP 助手」v0.25.1（¥9，21 工具，支持 dry-run / 事务 / 回滚） |
| 来源 | `https://github.com/ectype43/cocos-mcp-server` | `https://store.cocos.com/app/detail/9469` |
| 要求 | Creator **3.8.6+**（本项目钉 **3.8.8**）、Node ≥20 | Creator **3.8.8** |
| 能力 | 50 个合并工具，覆盖 scene / node / component / prefab / asset / project / debug 等 | 21 工具，写前预演与失败回滚更适合大批量场景改动 |
| 理由 | 免费、配置透明、与项目已有 Node ≥20 一致 | 仅在默认方案无法满足“写前 dry-run”时再引入 |

> 默认不付费、不引入第二个 MCP 服务。两个插件不要同时启用，避免工具重名与端口冲突。

## 2. 安装与连接（B1 执行）

1. 用 **Cocos Creator 3.8.8** 打开工程，创建 `extensions/cocos-mcp-server/`。
2. 将插件 v1.5.4 放入该目录。**首次安装或升级前**删除（若存在）：
   - `settings/mcp-server.json`
   - `settings/tool-manager.json`

   > 这是插件官方要求的工具列表刷新步骤；执行前确认工作区干净，删除后重新打开插件面板即可恢复。
3. 在插件目录执行 `npm install && npm run build`。
4. 重启 Creator（或 Ctrl+R 刷新扩展）→ 菜单 `Extensions > Cocos MCP Server` → 设置端口 **3000**、开启 Auto-Start，点 **Start Server**。
5. 服务端点：`http://127.0.0.1:3000/mcp`。项目根 `.mcp.json` 已登记：

```json
{
  "mcpServers": {
    "cocos-creator": {
      "type": "http",
      "url": "http://127.0.0.1:3000/mcp"
    }
  }
}
```

> 若某个 AI 客户端拒绝 `type` 字段，按客户端要求只保留 `url`。IDE 用户也可在 CodeBuddy Settings → MCP 里用同一端点新增 HTTP Server。

6. 连通性验证（只读）：调用 `server_info` 与 `scene_get_tree`，确认返回当前工程与场景；不做任何写操作。

## 3. 允许 / 禁止

| 允许 AI 通过 MCP 做 | 禁止 |
|---|---|
| 查询场景、节点层级、组件与资源状态 | 修改 `docs/**` 的任何规则、数值、文案（真源仍是文档 + Balance） |
| 按 `00_UiSpec.md` / `03_Screens.md` 创建 UI 节点、Prefab、布局 | 直接编辑 `assets/resources/data/**` 导出产物 |
| 批量调整节点属性、SpriteFrame、文本挂载点 | 改 `CardDefinition` / `EffectDefinition` 的结构语义（先改文档） |
| `asset_*` 的导入、依赖检查、刷新 | 未经登记引入新素材或 npm 依赖（00_Compliance、00_Architecture §7） |
| `project_*` 的预览 / 构建 / 运行日志读取 | 把插件写进玩家包（`extensions/` 必须留在 `assets/` 外） |
| `debug_*` 的场景校验与日志读取 | 直接提交代码、跳过人工 diff 审查 |

**硬规则**：MCP 只改编辑器状态与代码文件，不能改“真源”。Balance 数值改 `balance.xlsx` 后走 `export:balance`；玩家可见文案只来自 CopyDeck / 07 卡牌表后走 `export:copy`。

## 4. 与开发流程集成

每个使用 MCP 的 AI 任务，在 `09_Workflow.md` §4 的任务模板里必须额外写清：

```text
MCP 工具：
允许操作的场景 / Prefab / 节点路径：
禁止触碰的资源路径：
写前 diff 基线（git status / 分支）：
写后验证：npm run validate + npm test + node scripts/check-doc-refs.mjs + 人工 diff
```

执行顺序：

1. 先读对应设计文档与 `AGENTS.md`，明确允许范围；
2. 只读探查（`server_info` / `scene_get_tree` / `asset_query`）；
3. 写操作前确认 git 工作区干净或已记录基线；能用官方插件 dry-run 时先预演；
4. 写后立即跑校验三件套，再人工检查 `git diff`；
5. 任务输出仍按“改动说明 + 影响 / 风险 / 回滚 + 新增测试”交付。

## 5. 安全与降级

- MCP 服务只监听 **127.0.0.1**，禁止改 `0.0.0.0` 或暴露到局域网；
- 插件目录不进 `assets/`，不参与微信小游戏打包；`node_modules/` 不入库；
- 端口 3000 被占用时可改端口，但必须同步 `.mcp.json`；多个 Creator 工程同时开启需各用不同端口；
- 插件不可用时，退回手工编辑器操作，所有文档流程与脚本不受影响；
- 升级插件前备份 `settings/` 与当前场景 Prefab，记录插件版本与来源 URL。

## 6. 验收

- Creator 3.8.8 中能启动服务，CodeBuddy 通过 `.mcp.json` 连接成功；
- 只读工具能返回当前场景树与项目信息；
- 一次 UI 节点创建后，`git diff` 只包含预期 scene/prefab 变更；`npm run validate`、`npm test`、`node scripts/check-doc-refs.mjs` 全绿；
- 构建包内不含 `extensions/cocos-mcp-server` 与 MCP 服务代码。

# Open Design MCP 使用规则

状态：active  
用途：规定设计相关子 Agent 什么时候调用 Open Design MCP，以及调用前后的交接、质检和回退方式。

## 1. MCP 定位

Open Design 是本地设计守护进程 `od` 暴露的设计能力，适合用于：

- 读取本地 Open Design Skills 和 Design Systems。
- 生成或刷新设计项目、HTML 原型、Deck 原型和视觉方案。
- 调用设计系统、插件、Atoms、媒体生成和预览渲染能力。
- 让设计子 Agent 不只靠手写 HTML/CSS 或静态描述完成视觉探索。

本项目将 Open Design MCP 作为“设计探索与视觉原型辅助层”，不是最终质检替代品。它生成的内容进入交付前仍需项目内质检。

## 2. 当前安装状态

Codex MCP 配置已写入：

```toml
[mcp_servers.open-design]
command = "od"
args = ["mcp", "--daemon-url", "od://app"]

[mcp_servers.open-design.env]
OD_DATA_DIR = "/Users/liujie/.open-design"
```

当前桌面版已接入：

- Open Design app：`/Applications/Open Design.app`
- CLI 包装脚本：`/Users/liujie/.local/bin/od`
- 当前 daemon API：`http://127.0.0.1:51216`
- 当前 Open Design 版本：`0.9.0`
- 当前 Skills 数量：137

说明：桌面版实际端口可能随启动变化。MCP 配置使用桌面版提供的 sidecar IPC，不依赖固定端口。

## 3. 调用前检查

设计子 Agent 或项目总控 Agent 调用 Open Design 前，必须先确认：

```bash
od doctor
od status --json
curl -s http://127.0.0.1:<current-port>/api/health
curl -s http://127.0.0.1:<current-port>/api/mcp/install-info
```

如果以上检查失败：

- 不强行调用 MCP。
- 记录为“Open Design 未就绪”。
- 继续用项目内 `expression_guides`、PPT/HTML/文档/浏览器能力完成低保真方案。
- 提醒用户打开 Open Design app 或安装正确的 `od` CLI。

## 4. 谁可以调用

| Agent | 调用权限 | 典型用途 |
| --- | --- | --- |
| 项目总控 Agent | 可调用 | 查询可用 Skill/Design System，判断是否启用 Open Design 流程 |
| 课程设计架构 Agent | 可调用 | 生成 Deck Map 后，探索课程页面结构、信息架构和表达变体 |
| 内容与案例选择 Agent | 按需调用 | 把案例、任务卡、练习转成可视化模块或原型输入 |
| 素材更新与品牌适配 Agent | 必须优先考虑 | 视觉风格、品牌适配、HTML/PPT 原型、图片/版式预览 |
| 质检 Agent | 可调用 | 读取 Open Design 生成物、预览截图、检查资源完整性 |
| 最终汇总 Agent | 不直接设计 | 只接收通过质检的 Open Design 产物并组包 |

## 5. 何时必须考虑调用

出现以下任务信号时，项目总控 Agent 必须判断是否调用 Open Design MCP：

- 用户要求“设计感”“视觉升级”“页面不单一”“多种表达方案”。
- 要做 PPT、HTML、互动页、图文长图、课程宣传页或短视频视觉分镜。
- 需要基于 Design System 生成统一视觉风格。
- 需要快速生成多个页面表达变体。
- 需要把 Deck Map / Slide Brief 转成可预览设计原型。
- 需要读取 Open Design 本地 Skills、Design Systems 或插件示例。

## 6. 不应调用的情况

- 只做文字需求分析、材料清单或客户差异表。
- 只做事实核查、合规审查或旧客户残留检查。
- Open Design daemon 未运行，且本轮任务可以用低保真方案推进。
- 用户只要求轻量修改，不需要视觉探索。
- 生成物会直接对外发布但尚未通过项目质检。

## 7. 推荐工作流

### PPT / Deck 设计

```text
项目总控
  -> 课程设计架构 Agent 生成 Deck Map
  -> 内容与案例选择 Agent 补案例和练习
  -> 素材更新与品牌适配 Agent 调用 Open Design MCP 生成视觉方案或原型
  -> 质检 Agent 检查图表、品牌、资源和旧客户残留
  -> 最终汇总 Agent 组包
```

### HTML / 互动页设计

```text
项目总控
  -> 课程设计架构 Agent 定义页面任务流
  -> 素材更新与品牌适配 Agent 调用 Open Design MCP 生成/刷新 HTML 原型
  -> 浏览器或 Playwright 检查本地可打开性和资源路径
  -> 质检 Agent 出报告
```

### 多方案视觉探索

```text
项目总控
  -> 读取 expression guide
  -> 明确 2-3 个片子类型或图表方向
  -> Open Design MCP 生成变体
  -> 项目总控选择候选
  -> 子 Agent 继续细化
```

## 8. 输入要求

调用 Open Design 前，设计子 Agent 必须准备：

- 运行编号。
- Deck Map 或页面/片子结构。
- Slide Brief 或单页目标。
- 品牌素材路径。
- 输入来源和基线来源。
- 禁止事项：旧客户信息、不能使用的 Logo、合规/价格/承诺边界。
- 期望输出：HTML / deck / image / prototype / design-system variant。

## 9. 输出要求

Open Design 产物回到项目后，必须登记：

- 使用的 Open Design Skill / Design System / Plugin。
- 输入 prompt 或配置摘要。
- 生成项目 ID 或文件路径。
- 预览路径或截图。
- 采用/放弃理由。
- 需要项目内继续修改的点。
- 进入质检前的资源清单。

## 10. 质检要求

Open Design 生成物不能直接进入最终交付。必须检查：

- HTML 本地资源是否完整。
- PPT/Deck 是否能打开或导出。
- 设计系统是否符合客户/无境品牌。
- 是否残留 Open Design 示例文案、默认 Logo 或假数据。
- 是否违反 `video_type_and_chart_design_guide.md` 的表达规则。
- 是否有旧客户信息、未经确认的数据、价格或合规承诺。

## 11. 回退方案

如果 MCP 不可用：

- 继续用 `video_type_and_chart_design_guide.md` 做设计方案。
- 用 `deck_map_template.md` 和 `slide_brief_template.md` 输出低保真结构。
- 用现有 PPT/HTML/文档/浏览器能力手动生产和检查。
- 在任务记录中标注“Open Design MCP 未就绪，未调用”。

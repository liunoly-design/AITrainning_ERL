# Agent Skill Inventory

状态：active  
用途：项目总控 Agent 判断各子 Agent 工作时应加载哪些 Skill 或工具能力。

## 已预装或当前可用的通用 Skill

| Skill / 能力 | 状态 | 适用任务 |
| --- | --- | --- |
| `pdf` | 已可用 | PDF 阅读、拆页、渲染检查、PDF 交付质检 |
| `playwright` | 已可用 | HTML 本地打开、交互检查、截图、资源断链检查 |
| `screenshot` | 已安装，重启 Codex 后可用 | 页面、PPT 预览、网页视觉检查 |
| `transcribe` | 已安装，重启 Codex 后可用 | 视频/音频材料转写、旧课录屏内容抽取 |
| `speech` | 已安装，重启 Codex 后可用 | 音频生成、语音稿检查、口播素材 |
| `jupyter-notebook` | 已安装，重启 Codex 后可用 | 数据分析、图表推演、课程数据素材处理 |
| `openai-docs` | 已安装，重启 Codex 后可用；当前也有系统版 | OpenAI/API/AI 工具事实核对 |
| `presentations` 插件 | 当前可用 | PPTX 生成、渲染、检查、导出 |
| `documents` 插件 | 当前可用 | DOCX/讲师手册/学员手册创建和检查 |
| `spreadsheets` 插件 | 当前可用 | Excel/CSV/调研表/评分表处理 |
| `browser` / `chrome` | 当前可用 | 本地页面、线上参考、用户浏览器状态相关检查 |
| `lark-*` 系列 Skill | 当前可用 | 飞书文档、表格、云空间、日历、会议纪要等协作交付 |
| Open Design MCP | 已接入桌面版；CLI 为 `/Users/liujie/.local/bin/od`，MCP 配置使用 sidecar IPC | 设计系统、页面原型、Deck 原型、视觉方案、多表达变体 |
| `training_material_html_ppt_design_spec` | 项目内规范 | 用户说“培训材料的 html 的 ppt”“HTML PPT”“网页形式培训 PPT”时，设计师子智能体必须读取并遵守 |
| `training_material_pptx_design_spec` | 项目内规范 | 用户说“培训材料的 ppt 格式的 ppt”“PPTX”“可编辑 PPT”时，按 PPTX/PPT 设计规范执行 |

安装说明：2026-06-07 已通过 `skill-installer` 安装 `openai-docs`、`screenshot`、`transcribe`、`speech`、`jupyter-notebook`。新安装的 Skill 需要重启 Codex 后才会进入技能列表。

## 子 Agent 推荐 Skill 映射

| Agent | 默认 Skill | 按需 Skill | 说明 |
| --- | --- | --- | --- |
| 项目总控 Agent | 文件检索、任务编排、`agent_skill_framework` | `lark-drive`、`lark-doc`、`presentations`、`documents`、Open Design MCP | 只在交付、上传、生成文档/PPT，或需要设计探索时加载外部能力 |
| 客户需求分析 Agent | 需求抽取、客户差异分析 | `documents`、`transcribe`、`lark-minutes` | 访谈、会议纪要、音视频材料可转写后再分析 |
| 基线课程库 Agent | 材料解析、索引、复用评级 | `pdf`、`presentations`、`documents`、`spreadsheets`、`playwright`、`transcribe` | 按材料类型加载，不一次性全开 |
| 课程设计架构 Agent | 学习路径、模块取舍、Deck Map | `presentations`、`jupyter-notebook`、Open Design MCP | 做课件页序、数据图表推演、Deck 原型探索时加载 |
| 内容与案例选择 Agent | 案例选择、练习设计、脚本改写 | `openai-docs`、`lark-doc`、`transcribe` | AI/API 课程需要官方文档核对；旧视频案例可转写 |
| 素材更新与品牌适配 Agent | 品牌替换、路径维护、页面风格 | `playwright`、`screenshot`、`presentations`、`documents`、Open Design MCP | HTML/PPT/DOCX 资源检查、视觉预览、设计系统和原型生成 |
| 质检 Agent | 可打开性、事实、合规、旧信息残留 | `pdf`、`playwright`、`screenshot`、`presentations`、`documents`、`spreadsheets` | 进入最终交付前必须按文件类型检查 |
| 最终汇总 Agent | 组包、命名、索引、状态管理 | `lark-drive`、`lark-doc`、`presentations`、`documents`、`spreadsheets` | 用户确认后才执行外部上传或在线文档生成 |

## Skill 加载原则

- 先判断任务和文件类型，再加载 Skill。
- 子 Agent 只加载自己任务需要的 Skill。
- 外部系统写操作必须有明确用户意图。
- 高时效或事实敏感内容需要联网或官方来源核对。
- 生成客户可见材料后，必须用对应文件类型 Skill 做打开性或渲染检查。
- Open Design MCP 只在设计探索、视觉原型、Design System、Deck/HTML 变体生成时调用；具体规则见 `00_project_control/agent_skills/open_design_mcp_usage.md`。

## 后续可选安装

以下 Skill 不是当前必需，但若工作流扩展可考虑：

| Skill | 适用场景 |
| --- | --- |
| `figma` / `figma-use` | 需要接入 Figma 设计稿、组件库或品牌视觉系统 |
| `cloudflare-deploy` / `netlify-deploy` / `vercel-deploy` | 需要把 HTML 课程页部署成公网链接 |
| `security-best-practices` | 需要系统化审查客户数据、权限、合规和安全边界 |

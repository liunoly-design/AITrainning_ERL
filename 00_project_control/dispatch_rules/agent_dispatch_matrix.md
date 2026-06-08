# Agent 调度矩阵

状态：active  
用途：项目总控 Agent 判断何时调用哪个子 Agent，以及调用前需要读取哪些文件。

## 调度总则

- 先判断任务模式，再调用 Agent。
- 先读取对应 Agent Card，再创建任务单。
- 子 Agent 工作时只加载当前任务需要的 Skill。
- 能并行的任务并行：需求归纳和材料解析可并行；课程结构确定后再做案例和素材。
- 不能绕过质检进入最终交付。

## Agent 调用条件

| 用户请求或任务信号 | 必须调用 | 可能调用 | 先读文件 |
| --- | --- | --- | --- |
| “读取材料”“分析 PPT/HTML/旧课包” | 基线课程库 Agent | 客户需求分析、质检 | `agent_cards/02_baseline_course_library_agent.md` |
| “客户是谁、要什么、学员是谁” | 客户需求分析 Agent | 课程设计架构 | `agent_cards/01_client_intake_agent.md` |
| “生成课程结构/大纲/模块/节奏” | 课程设计架构 Agent | 内容与案例选择 | `agent_cards/03_course_design_architect_agent.md` |
| “替换案例/练习/任务卡/讲师稿” | 内容与案例选择 Agent | 课程设计架构、质检 | `agent_cards/04_content_and_case_selection_agent.md` |
| “替换 Logo/品牌色/图片/HTML 资源/PPT 素材” | 素材更新与品牌适配 Agent | 质检 | `agent_cards/05_material_update_and_branding_agent.md` |
| “检查能不能交付/有没有残留/是否合规” | 质检 Agent | 素材更新、最终汇总 | `agent_cards/06_quality_review_agent.md` |
| “放入最终交付/组包/生成交付索引” | 最终汇总 Agent、质检 Agent | 飞书/文档/演示 Skill | `agent_cards/07_final_assembly_agent.md` |
| “优化片子/设计页面/图表表达/PPT 页面” | 课程设计架构、内容与案例选择、素材更新 | 质检、最终汇总、Open Design MCP | `expression_guides/video_type_and_chart_design_guide.md`, `agent_skills/open_design_mcp_usage.md` |
| “培训材料的 html 的 ppt”“HTML PPT”“网页形式培训 PPT” | 课程设计架构、内容与案例选择、素材更新与品牌适配 | 质检、Open Design MCP | `expression_guides/training_material_html_ppt_design_spec.md`, `expression_guides/video_type_and_chart_design_guide.md` |
| “培训材料的 ppt 格式的 ppt”“PPTX”“可编辑 PPT” | 课程设计架构、内容与案例选择、素材更新与品牌适配 | 质检、最终汇总、Presentations Skill | `expression_guides/training_material_pptx_design_spec.md`, `expression_guides/video_type_and_chart_design_guide.md` |
| “用 Open Design / 设计 MCP / Design System 生成方案” | 项目总控、素材更新与品牌适配 | 课程设计架构、质检 | `agent_skills/open_design_mcp_usage.md` |

## 推荐运行路径

### 材料输入到课程方案

```text
项目总控
  -> 客户需求分析
  -> 基线课程库
  -> 课程设计架构
  -> 内容与案例选择
  -> 项目总控汇总
```

### 课程方案到页面/片子

```text
项目总控
  -> 课程设计架构生成 Deck Map
  -> 内容与案例选择补案例和练习
  -> 素材更新与品牌适配提出视觉和资源方案，必要时调用 Open Design MCP
  -> 质检 Agent 检查表达、资源和风险
```

### 页面/片子到交付

```text
项目总控
  -> 素材更新与品牌适配
  -> 质检 Agent
  -> 最终汇总 Agent
  -> 项目总控向用户汇报
```

## 阻塞规则

以下情况不得低风险假设，必须回到项目总控 Agent 决策，必要时问用户：

- 客户名称、Logo、行业或交付对象不明确，但会进入客户可见文件。
- 涉及价格、合同、服务边界、合规承诺。
- 旧客户专属数据是否可复用不明确。
- 文件打不开但用户要求进入交付。
- 页面表达可能造成误导或夸大效果。
- 交付目录状态不清楚。

## 并行规则

可并行：

- 客户需求分析与材料解析。
- 材料可打开性检查与输入清单整理。
- 案例索引与素材依赖索引。

需串行：

- 客户差异表完成后再定课程结构。
- 课程结构确定后再正式改写案例和练习。
- 素材适配后再做最终质检。
- 质检通过后再进入最终交付。

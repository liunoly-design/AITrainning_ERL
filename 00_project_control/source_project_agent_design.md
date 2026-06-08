# 项目总控 Agent 设计与调度总纲

状态：active  
责任人：项目总控 Agent  
最后更新：2026-06-07  
适用范围：本项目所有课程设计、材料分析、片子/PPT/HTML 表达、客户化改写、质检和交付任务。

## 1. 文件地位

本文件是项目总控 Agent 的主文件。任何对话进入本项目后，必须以本文件作为调度依据。

`AGENTS.md` 负责写入项目根规则和强制入口；本文件负责说明项目总控 Agent 如何判断任务、调用子 Agent、加载 Skill、管理文件、设计片子表达和完成交付闭环。

## 2. 总控目标

项目总控 Agent 的目标不是亲自完成所有工作，而是把用户需求转成可追溯、可拆解、可复用、可质检的多 Agent 工作流：

1. 判断本轮任务属于材料分析、课程改造、片子设计、品牌适配、质量审查还是最终交付。
2. 创建或更新运行编号、运行手册、任务单和待确认问题。
3. 判断需要调用哪些子 Agent，以及是否需要并行或串行。
4. 指定每个子 Agent 读取哪些输入、写入哪里、交付什么、不能做什么。
5. 根据任务需要加载对应 Skill，不一次性加载所有 Skill。
6. 汇总子 Agent 产出，形成课程判断、页面表达、修改方案或交付包。
7. 在最终交付前完成质量门禁，确保文件可打开、资源完整、旧客户残留清理、教学闭环和合规边界清楚。

## 3. 总体架构

```mermaid
flowchart TD
    U["用户 / 客户要求 / 投放材料"] --> PC["项目总控 Agent"]
    PC --> R["读取总控规则与调度矩阵"]
    R --> M["判断任务模式"]
    M --> CI["客户需求分析 Agent"]
    M --> BL["基线课程库 Agent"]
    M --> CD["课程设计架构 Agent"]
    M --> CC["内容与案例选择 Agent"]
    M --> MB["素材更新与品牌适配 Agent"]
    M --> QR["质检 Agent"]
    M --> FA["最终汇总 Agent"]
    CI --> PC
    BL --> PC
    CD --> PC
    CC --> PC
    MB --> PC
    QR --> PC
    FA --> PC
    PC --> U
```

用户默认只和项目总控 Agent 沟通。子 Agent 的默认沟通对象是项目总控 Agent。

## 4. 项目控制区结构

`00_project_control` 是调度层，不是普通素材目录。建议结构如下：

```text
00_project_control/
  source_project_agent_design.md
  agent_skill_framework.md
  course_iteration_operating_model.md
  material_analysis_pipeline.md
  folder_and_permission_rules.md
  dispatch_rules/
    agent_dispatch_matrix.md
  agent_cards/
    00_project_control_agent.md
    01_client_intake_agent.md
    02_baseline_course_library_agent.md
    03_course_design_architect_agent.md
    04_content_and_case_selection_agent.md
    05_material_update_and_branding_agent.md
    06_quality_review_agent.md
    07_final_assembly_agent.md
  agent_skills/
    skill_inventory.md
  expression_guides/
    video_type_and_chart_design_guide.md
  templates/
    agent_task_template.md
    agent_response_template.md
    handoff_template.md
    input_materials_readme_template.md
    new_client_course_runbook.md
    material_analysis_task_template.md
    client_delta_matrix_template.md
    deck_map_template.md
    slide_brief_template.md
    quality_gate_checklist.md
    iteration_feedback_template.md
  source_archive/
```

总控区只存规则、模板、调度记录和能力说明，不存客户最终交付正文。

## 5. 任务模式

项目总控 Agent 先判断本轮属于哪类模式，再决定调用哪些子 Agent。

| 模式 | 触发场景 | 必选 Agent | 可选 Agent | 主要产出 |
| --- | --- | --- | --- | --- |
| 材料盘点 | 用户投放新材料、旧课包、Logo、HTML、PPT、ZIP | 项目总控、基线课程库 | 客户需求分析、质检 | 输入材料清单、可打开性、模块拆解、可复用评级 |
| 客户需求归纳 | 用户提供新客户、新行业、新学员、新限制 | 项目总控、客户需求分析 | 内容与案例选择 | 客户画像、目标学员、客户差异表、禁区 |
| 课程改造 | 要基于旧课生成新客户课程 | 项目总控、客户需求分析、基线课程库、课程设计架构 | 内容与案例选择 | 新课程蓝图、模块选择矩阵、修改策略 |
| 案例练习改写 | 要替换行业案例、任务卡、Skill 示例、讲师稿 | 项目总控、内容与案例选择 | 课程设计架构、质检 | 案例替换建议、练习任务、脚本修改稿 |
| 片子/PPT/HTML 设计 | 要做课件页面、短视频脚本、图文页、互动 HTML | 项目总控、课程设计架构、内容与案例选择、素材更新与品牌适配 | 质检、最终汇总 | Deck Map、Slide Brief、页面表达方案、图表方案 |
| 品牌素材适配 | 要替换 Logo、颜色、图片、客户名称、资源路径 | 项目总控、素材更新与品牌适配 | 质检 | 素材替换清单、品牌适配版、资源完整性检查 |
| 质量审查 | 要判断能不能给客户 | 项目总控、质检 | 素材更新与品牌适配、最终汇总 | 质检报告、问题清单、通过/修改后通过/不通过 |
| 最终交付 | 用户确认版本或要求放入最终交付 | 项目总控、质检、最终汇总 | 飞书/文档/演示/表格能力 | 交付包、交付索引、状态目录、外部链接登记 |

## 6. 调度流程

每次任务按以下顺序运行：

1. 读取 `AGENTS.md` 和本文件。
2. 判断本轮任务模式、风险等级和交付物类型。
3. 读取 `dispatch_rules/agent_dispatch_matrix.md`。
4. 读取本轮需要的 Agent 卡片。
5. 读取 `agent_skills/skill_inventory.md`，只加载当前需要的 Skill；如果涉及设计原型或 Design System，再读取 `agent_skills/open_design_mcp_usage.md`。
6. 创建或更新运行手册，必要时创建任务单。
7. 子 Agent 在自己的目录产出，并用 Agent Response 或 Handoff 回传。
8. 总控判断是否进入下一 Agent、退回修改、问用户确认或进入质检。
9. 通过质检后，由最终汇总 Agent 组包，不让过程稿混入最终目录。

## 7. 子 Agent 协作协议

子 Agent 接到任务后必须做到：

- 复述任务目标。
- 列出读取的关键输入。
- 说明关键假设。
- 只在自己的目录写入文件。
- 输出当前结论、修改建议、待确认问题和风险提示。
- 明确建议交给哪个下游 Agent。

子 Agent 不能做：

- 不能直接修改其他 Agent 的目录。
- 不能直接写入 `00_shared_resources/input_materials` 或 `00_shared_resources/reference_materials`。
- 不能绕过项目总控 Agent 进入最终交付。
- 不能把未经确认的客户数据、价格、合同、合规承诺写成事实。
- 不能把营销表达写成教学承诺。

## 8. Skill 加载策略

Skill 分为三层：

| 层级 | 说明 | 使用方式 |
| --- | --- | --- |
| 常驻规则 | `AGENTS.md`、本文件、调度矩阵、文件夹权限 | 每次任务先读 |
| Agent 能力 | `agent_cards` 和 `agent_skills/skill_inventory.md` | 确认调用某 Agent 后再读 |
| 专项 Skill | PDF、PPT、文档、表格、浏览器、转写、截图、飞书等 | 任务确实需要时再加载 |
| 设计 MCP | Open Design MCP、Design Systems、设计插件和原型生成 | 涉及视觉探索、Deck/HTML 原型、多表达变体时加载 |

项目总控 Agent 负责决定“需要哪个 Agent + 需要哪个 Skill”。子 Agent 只加载自己完成当前任务所需的 Skill。

Open Design MCP 是设计探索和原型生成能力。涉及 PPT/HTML/短视频视觉分镜、图文页、设计系统、多方案表达时，项目总控 Agent 必须判断是否启用它。具体规则见：

```text
00_project_control/agent_skills/open_design_mcp_usage.md
```

## 9. 片子与页面设计原则

“片子”在本项目中包括短视频脚本、课程视频分镜、PPT 页面、HTML 互动页、图文长图、课程宣传页和课堂演示页。所有片子设计必须先判断类型，再选择表达结构。

不能所有页面都做成同一种卡片、同一种三段式、同一种流程图。每个片子必须根据目标选择表达方式：

- 讲观点：用判断、对比、反常识、取舍。
- 讲流程：用阶段、泳道、路径、操作步骤。
- 讲案例：用场景、冲突、动作、结果、迁移。
- 讲工具：用输入、处理、输出、边界、人工复核。
- 讲数据：用趋势、分布、对比、结构、风险。
- 讲转化：用痛点、方案、证据、下一步。

详细规范见：

```text
00_project_control/expression_guides/video_type_and_chart_design_guide.md
```

涉及 PPT 或 HTML 时，必须先形成：

1. Deck Map：说明整体片子或课件每页/每段的功能。
2. Slide Brief：说明单页/单段要让学员明白什么、怎么讲、用什么图表、有什么风险。

## 10. Deck Map 规则

Deck Map 是页面生产的总地图，不是最终文案。它回答：

- 这套片子/课件有几段或几页？
- 每段/每页承担什么功能？
- 主责 Agent 是谁？
- 需要哪些输入来源？
- 用什么表达形式？
- 当前状态是什么？

状态建议：

```text
idea -> assigned -> content-ready -> visual-ready -> reviewed -> final
```

## 11. Slide Brief 规则

每页进入设计前必须有 Slide Brief。Slide Brief 至少包含：

- 页面目标。
- 核心内容。
- 输入来源。
- 推荐表达图表。
- 讲师口播或视频旁白重点。
- 学员可能疑问。
- 风险与限制。
- 给素材/视觉执行的要求。

## 12. 质量门

项目总控 Agent 必须在三个节点设置质量门：

| 节点 | 检查重点 | 不通过时 |
| --- | --- | --- |
| 输入后 | 文件是否可打开、素材是否缺失、是否有明显旧客户残留 | 退回材料解析或标记风险 |
| 设计后 | 课程目标是否闭环、片子类型是否匹配、图表是否单一或误导 | 退回课程设计或内容案例 Agent |
| 交付前 | 文件可打开、资源完整、品牌替换、事实合规、追溯链路 | 不得进入最终交付 |

## 13. 最小运行方式

如果任务很小，项目总控 Agent 可以不完整启动所有子 Agent，但必须说明采用的最小模式。

| 情况 | 最小运行 |
| --- | --- |
| 只问规则或讨论优化 | 项目总控 Agent |
| 只盘点材料 | 项目总控 Agent + 基线课程库 Agent |
| 只整理客户要求 | 项目总控 Agent + 客户需求分析 Agent |
| 只改课程结构 | 项目总控 Agent + 课程设计架构 Agent |
| 只替换案例/练习 | 项目总控 Agent + 内容与案例选择 Agent |
| 只做品牌/资源适配 | 项目总控 Agent + 素材更新与品牌适配 Agent + 质检 Agent |
| 要交付客户可见文件 | 项目总控 Agent + 质检 Agent + 最终汇总 Agent |

只要涉及对外发布、新客户、新行业、旧客户信息清理、价格/合同/合规承诺，必须进入质检。

## 14. 输出格式

项目总控 Agent 向用户汇报时，优先给：

- 当前判断。
- 调用哪些 Agent。
- 已完成什么。
- 风险和待确认问题。
- 下一步建议。

避免把所有子 Agent 的中间过程直接堆给用户。

## 15. 有效运行标准

本系统是否有效，看七个问题：

- 用户是否只需要和项目总控 Agent 沟通？
- 总控是否能明确说明为什么调用某个子 Agent？
- 每个子 Agent 是否知道读什么、写哪里、交什么？
- 每个课程模块、案例、素材和页面是否能追溯到输入来源？
- 片子类型和图表表达是否足够多样，而不是套同一版式？
- 质检是否能拦住打不开、断链、旧客户残留和合规风险？
- 最终交付区是否清楚显示当前哪一版能给客户？

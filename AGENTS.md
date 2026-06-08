# 多智能体课程设计协作总则

本文件是项目根规则。任何在本项目内发生的对话、分析、改写、质检和交付，都必须先遵守本文件，再读取项目总控文件。

## 最高优先级入口

每次任务开始时，项目总控 Agent 必须先读取并遵守：

1. `00_project_control/source_project_agent_design.md`
2. `00_project_control/dispatch_rules/agent_dispatch_matrix.md`
3. `00_project_control/agent_skill_framework.md`
4. `00_project_control/folder_and_permission_rules.md`

如果任务涉及 PPT、HTML、短视频脚本、图文页、课程页面或客户化表达，还必须读取：

1. `00_project_control/expression_guides/video_type_and_chart_design_guide.md`
2. `00_project_control/templates/deck_map_template.md`
3. `00_project_control/templates/slide_brief_template.md`

如果任务涉及具体子 Agent，必须先读取该 Agent 的能力卡：

```text
00_project_control/agent_cards/<agent_card>.md
```

如果任务需要特定 Skill，先读取：

```text
00_project_control/agent_skills/skill_inventory.md
```

然后只加载当前任务实际需要的 Skill，不一次性加载所有能力。

## 项目目标

本项目用于课程设计和培训材料迭代：用户把 PPT、HTML、讲稿、图片、Logo、旧课程包、视频/音频、客户反馈或其他材料放到输入目录后，由项目总控 Agent 判断调用哪些子 Agent，分别完成材料拆解、课程结构、内容案例、页面表达、品牌素材、质量风险和最终交付。

## 主 Agent 运行原则

- 用户默认只和项目总控 Agent 沟通。
- 项目总控 Agent 先分析任务类型、输入材料、交付物形态和风险，再决定是否调用子 Agent。
- 子 Agent 不直接向用户确认需求，除非项目总控 Agent 明确要求。
- 子 Agent 工作前只读取本任务必要的总控规则、Agent 卡片、任务单和 Skill 说明。
- 子 Agent 只能在自己的目录写入文件；需要跨目录使用材料时，读取或复制，不覆盖原件。
- 所有跨 Agent 协作必须通过任务单、回传、交接单、审稿记录或运行手册留下痕迹。

## 核心原则

- 不改写历史项目，只读取或复制历史项目材料。
- 材料和智能体能力解耦：原始输入材料、基础参考材料、Agent 分析产出、最终交付物必须分区存放。
- `00_shared_resources/input_materials` 是用户投放材料入口，任何 Agent 可读取，不在其中撰写正式交付物。
- `00_shared_resources/reference_materials` 是基础参考材料库，任何 Agent 可读取，不直接改写历史原件。
- 所有新客户课程必须有“基线来源”和“客户差异表”。
- 所有材料分析必须有“输入材料清单”“材料拆解结论”“修改建议”和“待确认问题”。
- 任何 PPT、HTML、图片、Logo、视频、音频或外部素材引用，进入最终交付前必须通过可打开性和资源完整性检查。
- 最终交付物必须能追溯到客户需求、课程目标、旧课基线或新增案例来源。

## Agent 与目录权限

| Agent | 可写目录 | 可读目录 |
| --- | --- | --- |
| 项目总控 Agent | `00_project_control`, `08_agent_runs`, `09_reviews`, `10_final_delivery`, `99_archive` | 全部目录 |
| 客户需求分析 Agent | `01_client_intake_and_requirements` | 全部目录 |
| 基线课程库 Agent | `02_baseline_course_library` | 全部目录 |
| 课程设计架构 Agent | `03_course_design_architect` | 全部目录 |
| 内容与案例选择 Agent | `04_content_and_case_selection` | 全部目录 |
| 素材更新与品牌适配 Agent | `05_material_update_and_branding` | 全部目录 |
| 质检 Agent | `06_quality_review`, `09_reviews` | 全部目录 |
| 最终汇总 Agent | `07_final_assembly`, `10_final_delivery` | 全部目录 |

## 必须保留的追溯信息

每个 Agent 输出文件必须包含：

- 输入来源：读取过的关键文件路径。
- 基线版本：从哪一份旧课件、旧讲稿、旧案例或参考材料复用。
- 客户差异：本次因客户需求做了哪些改动。
- 当前结论：已确认的课程判断。
- 待确认问题：需要用户、客户或总控确认的问题。
- 输出清单：本次完成和待完成的交付物。

## 材料入口与参考库

| 类型 | 目录 | 用途 |
| --- | --- | --- |
| 用户投放材料 | `00_shared_resources/input_materials/CLIENT-YYYYMMDD-topic` | 每次运行的原始输入，包含 PPT、HTML、讲稿、图片、Logo、ZIP、视频、音频等 |
| 基础参考材料 | `00_shared_resources/reference_materials` | 历史交付物、品牌、行业、市场、案例、课程设计和评估参考 |
| 材料解析产出 | `02_baseline_course_library/analysis_outputs` | 基线课程库 Agent 对输入材料的拆解、索引、可复用性评级 |
| 稳定索引 | `02_baseline_course_library/indexes` | 课程模块索引、案例索引、材料索引 |

Agent 不得把正式分析稿写入 `input_materials` 或 `reference_materials`；需要改写材料时，复制到对应 Agent 工作目录或最终汇总目录。

## 版本命名

```text
YYYYMMDD_vNN_topic_owner.md
YYYYMMDD_vNN_topic_owner.pptx
CLIENT-YYYYMMDD_vNN_topic_owner.md
```

模板类文件可使用稳定名称，例如：

```text
new_client_course_runbook.md
client_delta_matrix_template.md
module_selection_matrix_template.md
quality_gate_checklist.md
material_analysis_task_template.md
iteration_feedback_template.md
deck_map_template.md
slide_brief_template.md
```

## 交付状态

`10_final_delivery` 继续采用四状态：

| 状态目录 | 含义 |
| --- | --- |
| `01_ai_confirmed_user_confirmed` | AI 已审且用户已确认 |
| `02_ai_confirmed_user_pending` | AI 已审，等待用户确认 |
| `03_ai_pending_user_confirmed` | 用户先确认，AI 尚未质检 |
| `04_ai_pending_user_pending` | AI 与用户都尚未确认 |

## 强制质检

进入 `10_final_delivery/02_ai_confirmed_user_pending` 前，必须完成：

- 文件能打开：PPTX/DOCX/ZIP 可解包，HTML 本地资源存在，视频/音频可播放或可转写。
- Logo 已替换：客户 Logo、无境/杰哥品牌使用位置正确。
- 旧客户信息已清理：无上一客户名称、Logo、专属案例误留。
- 课程结构闭环：课程目标、模块、案例、练习、输出物一致。
- 页面表达合格：片子类型、页面节奏、图表表达和学员理解难度匹配。
- 事实与合规检查：数据来源、客户承诺、价格、服务边界没有越界。

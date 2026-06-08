# Course Design Multi-Agent System

用途：把任意一批培训材料沉淀成可分析、可改写、可质检、可交付的课程设计工作流。用户只需把一个或多个 PPT、HTML、讲稿、图片、案例、调研材料或旧交付包放入指定输入目录，多智能体即可分别分析风格、结构、内容、案例、素材和质量风险，再根据新要求迭代修改。

## 核心工作方式

本项目只做“培训材料分析与课程定制系统”，不直接改写历史项目。所有历史交付物、案例、品牌、行业和市场参考材料集中放在 `00_shared_resources/reference_materials`；未来新投入的待分析材料放在 `00_shared_resources/input_materials`。各 Agent 只在自己的工作目录输出分析结论、改写方案和交付候选，材料库本身保持只读参考属性。

每次课程迭代都按六步运行：

1. 用户把一个或多个 PPT/HTML/DOCX/MD/图片/ZIP/课程包放入 `00_shared_resources/input_materials/CLIENT-YYYYMMDD-topic`。
2. 项目总控 Agent 创建运行编号，指定输入材料、客户要求、目标输出和分析深度。
3. 各 Agent 分别分析材料的课程结构、页面风格、内容主线、案例练习、品牌素材、文件完整性和可复用性。
4. 课程设计架构 Agent 汇总为修改策略：保留、删减、重排、改写、替换、新增。
5. 素材更新与品牌适配 Agent 基于修改策略生成客户化版本或修改清单。
6. 质检通过后，最终汇总 Agent 组装到 `10_final_delivery`，用户可继续给修改意见进入下一轮。

## 关键目录

| 目录 | 用途 |
| --- | --- |
| `00_project_control` | 总控规则、流程、任务模板、Agent 能力卡 |
| `00_shared_resources/input_materials` | 用户投放的新材料入口，一次运行一个子文件夹 |
| `00_shared_resources/reference_materials` | 历史交付物、课程案例、品牌、行业、市场等基础参考库 |
| `01_client_intake_and_requirements` | 新客户需求、Logo、行业背景、限制条件 |
| `02_baseline_course_library` | 对输入材料和参考材料的模块拆解、索引和可复用性分析输出 |
| `03_course_design_architect` | 新课程结构、模块取舍、学习路径 |
| `04_content_and_case_selection` | 课程内容、案例、练习、行业替换建议 |
| `05_material_update_and_branding` | Logo/VI 替换、客户化素材更新、链接与图片检查 |
| `06_quality_review` | 教学、事实、合规、可打开性、品牌一致性质检 |
| `07_final_assembly` | 最终汇总、文件命名、交付包组装 |
| `08_agent_runs` | 每次多 Agent 运行的任务单和交接单 |
| `09_reviews` | 审稿记录、学生视角挑战、质检报告 |
| `10_final_delivery` | 最终候选与确认交付物 |

## 推荐入口文件

- `00_project_control/current_project_review.md`
- `00_project_control/course_iteration_operating_model.md`
- `00_project_control/material_analysis_pipeline.md`
- `00_project_control/agent_skill_framework.md`
- `00_project_control/folder_and_permission_rules.md`
- `00_project_control/templates/new_client_course_runbook.md`

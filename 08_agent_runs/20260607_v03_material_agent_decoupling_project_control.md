# 材料与智能体能力解耦升级记录

日期：2026-06-07  
执行角色：项目总控 Agent  
目标：把基础参考材料集中到统一文件夹，并更新多智能体工作模式，使系统支持用户投放任意培训材料后进行分析、修改、迭代和质检。

## 输入来源

- `AGENTS.md`
- `README.md`
- `00_project_control/course_iteration_operating_model.md`
- `00_project_control/folder_and_permission_rules.md`
- `00_project_control/agent_cards/*.md`
- `00_project_control/templates/*.md`
- 原 `00_shared_resources` 下品牌、市场、行业、历史交付物材料
- 原 `02_baseline_course_library` 下课程设计、案例、评估参考材料

## 目录调整

| 原位置 | 新位置 |
| --- | --- |
| `00_shared_resources/baseline_final_deliverables` | `00_shared_resources/reference_materials/baseline_final_deliverables` |
| `00_shared_resources/brand_assets` | `00_shared_resources/reference_materials/brand_assets` |
| `00_shared_resources/industry_references` | `00_shared_resources/reference_materials/industry_references` |
| `00_shared_resources/market_materials` | `00_shared_resources/reference_materials/market_materials` |
| `02_baseline_course_library/source_ai_application_cases` | `00_shared_resources/reference_materials/source_ai_application_cases` |
| `02_baseline_course_library/source_curriculum_architect_reference` | `00_shared_resources/reference_materials/source_curriculum_architect_reference` |
| `02_baseline_course_library/source_learning_assessment_reference` | `00_shared_resources/reference_materials/source_learning_assessment_reference` |
| `02_baseline_course_library/baseline_module_index.md` | `02_baseline_course_library/indexes/baseline_module_index.md` |

## 新增目录

- `00_shared_resources/input_materials`：用户投放新材料入口。
- `00_shared_resources/reference_materials`：基础参考材料集中库。
- `02_baseline_course_library/analysis_outputs`：材料解析报告输出区。
- `02_baseline_course_library/indexes`：稳定索引区。

## 新增或更新的框架文件

- `00_project_control/material_analysis_pipeline.md`
- `00_project_control/agent_skill_framework.md`
- `00_project_control/templates/material_analysis_task_template.md`
- `00_project_control/templates/iteration_feedback_template.md`
- `00_shared_resources/input_materials/README.md`
- `00_shared_resources/reference_materials/README.md`
- `02_baseline_course_library/README.md`

## Agent 工作模式更新

- 项目总控 Agent：从用户材料和客户需求创建运行编号、输入范围和任务分派。
- 客户需求分析 Agent：从用户说明和材料中提取目标、受众、限制和验收标准。
- 基线课程库 Agent：只做材料解析、模块拆解、索引和可复用评级。
- 课程设计架构 Agent：基于解析结论设计课程主线、模块顺序和取舍策略。
- 内容与案例选择 Agent：负责案例、练习、讲师稿和 Skill 示例的替换或新增。
- 素材更新与品牌适配 Agent：负责 Logo、VI、页面风格、PPT/HTML 资源和路径完整性。
- 质检 Agent：负责可打开性、资源完整性、旧客户残留、事实合规和追溯链路。
- 最终汇总 Agent：只组装通过质检的交付包和交付索引。

## 校验结果

- 活文档旧参考路径残留：0。
- HTML/CSS 本地资源断链：0。
- macOS 伴生文件残留：0。

## 下一步使用方式

1. 用户在 `00_shared_resources/input_materials/CLIENT-YYYYMMDD-topic` 放入 PPT、HTML、讲稿、图片、Logo、ZIP 或客户反馈。
2. 项目总控 Agent 使用 `material_analysis_task_template.md` 创建任务。
3. 多 Agent 依次输出材料解析、客户差异、课程蓝图、内容修改、素材适配、质检和交付结果。
4. 用户继续补充修改意见时，用 `iteration_feedback_template.md` 建立下一轮迭代。


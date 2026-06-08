# 培训课件设计规范与 OpenDesign 风格讨论记录

运行编号：AGENTTUTORIAL-20260607-v01  
记录日期：2026-06-07  
项目总控：Codex  

## 输入来源

- `00_project_control/source_project_agent_design.md`
- `00_project_control/dispatch_rules/agent_dispatch_matrix.md`
- `00_project_control/agent_skill_framework.md`
- `00_project_control/folder_and_permission_rules.md`
- `00_project_control/expression_guides/video_type_and_chart_design_guide.md`
- `00_project_control/templates/deck_map_template.md`
- `00_project_control/templates/slide_brief_template.md`
- `00_project_control/agent_skills/open_design_mcp_usage.md`
- `03_course_design_architect/AGENTTUTORIAL-20260607-v01/deck_map.md`
- `05_material_update_and_branding/AGENTTUTORIAL-20260607-v01/open_design_review_v02.md`
- `05_material_update_and_branding/AGENTTUTORIAL-20260607-v01/Agent_Course_Design_Audit_and_Redesign_open_design.md`
- `06_quality_review/AGENTTUTORIAL-20260607-v01/quality_review_report.md`
- `07_final_assembly/AGENTTUTORIAL-20260607-v01/20260607_v02_agent_xiaobai_digital_employee_project_control.pptx`

## 材料基线

当前基线为 v02 PPT：无境创新蓝白灰为主，杰哥 AI 实验室橙色强调，采用浅色网格、终端卡片、节点连线、`agent.run` 状态条和 source capture 区。该版本已经通过可打开性、资源完整性、品牌一致性、旧客户残留和教学闭环质检。

## 用户要求

用户反馈当前设计比较单调，不太适合培训讲解；每页内容有点多；不适合学员跟着操作。用户要求输出目前设计规范，并与 OpenDesign 讨论更适合培训的风格方向。

## 当前结论

v02 是可展示的专业科技课件，但还不是最适合上课带练的培训课件。下一版主方向应从“Tech Utility 展示型课件”转为“Classroom Workspace / 亲和教学工作坊”。

推荐保留现有品牌基因，但重构页面语法：

- 每页显式标注课堂状态：听讲、跟做、练习。
- 实操页使用左侧步骤、右侧操作区的分屏工作台。
- 练习页必须包含任务目标、材料、步骤、成功标准和卡壳提示。
- 单页只承担一个理解任务或一个操作动作。
- 将 28 页扩展为约 34-40 页，允许用拆页换取课堂可跟做性。

## OpenDesign 讨论结果

OpenDesign 项目：`agenttutorial-training-style-discussion-20260607-0dcf`  
OpenDesign Run：`7b6a0ff2-cf94-4c70-8007-17a45cfc0234`  
生成文件：

- `TRAINING_DESIGN_SPEC.md`
- `index.html`

OpenDesign 推荐主方向：亲和教学工作坊 / 教学工作台。

核心设计建议：

- 放弃纯科技工具风作为主风格，避免非技术学员产生代码恐惧。
- 不采用杂志叙事风作为主风格，因为不适合承载多步骤实操。
- 采用教学工作台：浅冷白背景、纯白操作面板、状态标签、分屏步骤、终端卡片、成功标准框。

## 修改建议

1. 保留 v02 的品牌色和专业感，但降低“终端/节点/科技感”在全套中的占比。
2. 增加三类页型母版：
   - 听讲模式：大标题、一句话定义、少量辅助说明。
   - 跟做模式：左 30% 步骤清单，右 70% 终端/截图/操作区。
   - 练习模式：任务目标、输入材料、操作步骤、成功标准、卡壳提示。
3. 将高密度页拆成讲解页与操作页：
   - P02 课程地图拆成课程路线 + 今日产出。
   - P07 工具形态拆成选择判断页 + 场景练习页。
   - P13 Claude Code 选择拆成工具选择理由 + 上手准备页。
   - P15 第一条任务改成提示词跟做页。
   - P21 说明书练习改成任务卡页。
   - P24 Subagent 改成总控/子 Agent 分工示范页。
   - P27 行动画布改成最终 8-10 分钟课堂产出页。

## 待确认问题

- 下一版是否允许从 28 页扩展到约 34-40 页。
- 是否需要同时产出讲师版 PPT 与学员跟做版 PDF/HTML。
- 是否需要把当前 PPT 继续改成 PPTX，还是先做 HTML 互动课件原型。

## 质量风险

- 如果继续压缩在 28 页内，实操跟做性会不足。
- 如果过度使用终端卡片，非技术学员可能降低参与感。
- 如果练习页没有成功标准，课堂现场难以验收。
- 若使用外部截图或 clipping 来源，对外分发前仍需确认版权/授权边界。

## 输出清单

- 已完成：当前设计规范整理、OpenDesign 风格讨论、下一版设计方向建议。
- 待完成：更新 Deck Map、逐页 Slide Brief、生成 v03 PPT/HTML 原型、做浏览器/可打开性质检。

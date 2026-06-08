# HTML-PPT 页型扩展运行记录

状态：done  
执行日期：2026-06-08  
执行 Agent：项目总控 Agent

## 输入来源

- `00_project_control/source_project_agent_design.md`
- `00_project_control/dispatch_rules/agent_dispatch_matrix.md`
- `00_project_control/agent_skill_framework.md`
- `00_project_control/folder_and_permission_rules.md`
- `00_project_control/expression_guides/video_type_and_chart_design_guide.md`
- `00_project_control/expression_guides/training_material_html_ppt_design_spec.md`
- OpenDesign 项目：`agenttutorial-training-style-discussion-20260607-0dcf`
- OpenDesign 文件：`TRAINING_DESIGN_SPEC.md`
- Demo 文件：`07_final_assembly/WORKSHOPMODE-20260607-v01/training_html_ppt_page_type_demos.html`

## 基线版本

- 基线视觉：OpenDesign 推荐的“亲和教学工作坊 / Human & Workshop”方向。
- 基线 HTML：`training_html_ppt_page_type_demos.html` 原 9 类页型。
- 基线规范：`training_material_html_ppt_design_spec.md` 原 HTML-PPT 设计师子智能体要求。

## 客户差异

本次不是具体客户化交付，而是对培训材料 HTML-PPT 的通用页型规范进行扩展。新增页型围绕课程设计流程，而不是单纯做视觉样式展示。

## 当前结论

已新增 8 类课程设计相关页型，并为每类提供无图和含图片 demo：

- 章节过渡页
- 课程目标页
- 学员场景诊断页
- 方法框架页
- 操作截图标注页
- 小组共创画布页
- Rubric 评分 / 验收页
- 行动计划页

页面类型已写回 HTML-PPT 设计规范，并按课程开场、理论讲解、现场跟做、课堂练习、模块收束五个阶段给出选择建议。

## 浏览器检查

- 桌面检查：17 个页型、34 张小样、无横向溢出。
- 窄屏检查：390px 宽度下无横向溢出。
- 当前预览地址：`http://127.0.0.1:8767/training_html_ppt_page_type_demos.html`

## 待确认问题

- 是否需要把这些页型进一步做成可复制的 HTML 组件模板。
- 是否需要为每种页型增加真实课程内容示例，而不是占位内容。

## 输出清单

- 已更新：`00_project_control/expression_guides/training_material_html_ppt_design_spec.md`
- 已更新：`07_final_assembly/WORKSHOPMODE-20260607-v01/training_html_ppt_page_type_demos.html`
- 已新增：`08_agent_runs/20260608_v01_html_ppt_page_type_extension_project_control.md`

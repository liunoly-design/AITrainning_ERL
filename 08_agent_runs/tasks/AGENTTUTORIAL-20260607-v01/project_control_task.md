# 多 Agent 任务单

运行编号：AGENTTUTORIAL-20260607-v01  
创建日期：2026-06-07  
项目总控：Codex  
任务模式：片子/PPT 设计 -> 品牌素材适配 -> 质量审查 -> 最终交付  

## 用户要求

- 将 `/Volumes/PS2005/Personal/Obsidian Vault/000_Intake/020_Browser_Clipper/Agent 小白完整教程(搭建你的数字员工).md` 制作为 PPT。
- 使用多 Agent 模式。
- 符合无境创新和杰哥 AI 实验室 VI。
- 保留原文内部图片和参考。

## 调用 Agent

| Agent | 任务 | 写入目录 |
| --- | --- | --- |
| 基线课程库 Agent | 解析 Markdown 章节、截图、代码块与可复用内容 | `02_baseline_course_library/analysis_outputs/AGENTTUTORIAL-20260607-v01` |
| 课程设计架构 Agent | 设计教学课件主线、Deck Map 与页序 | `03_course_design_architect/AGENTTUTORIAL-20260607-v01` |
| 内容与案例选择 Agent | 把长文改成课堂可讲案例、练习和任务卡 | `04_content_and_case_selection/AGENTTUTORIAL-20260607-v01` |
| 素材更新与品牌适配 Agent | 处理无境创新/杰哥 AI 实验室 VI、Logo 与截图排版 | `05_material_update_and_branding/AGENTTUTORIAL-20260607-v01` |
| 质检 Agent | 检查 PPTX 可打开性、资源完整、旧客户残留、教学闭环 | `06_quality_review/AGENTTUTORIAL-20260607-v01` |
| 最终汇总 Agent | 组装交付包、生成 README、放入用户待确认区 | `07_final_assembly/AGENTTUTORIAL-20260607-v01`, `10_final_delivery/02_ai_confirmed_user_pending/AGENTTUTORIAL-20260607-v01` |

## 输入来源

- 源 Markdown：`/Volumes/PS2005/Personal/Obsidian Vault/000_Intake/020_Browser_Clipper/Agent 小白完整教程(搭建你的数字员工).md`
- Obsidian 截图附件：`/Volumes/PS2005/Personal/Obsidian Vault/*_MD5.jpg` 中被源文档引用的 24 张图片
- 无境创新 VI：`00_shared_resources/reference_materials/brand_assets/20260509_brand_wujing_infynova_vi_v2_0_extracted.md`
- 杰哥 AI 实验室 VI：`00_shared_resources/reference_materials/brand_assets/20260509_brand_jege_ai_lab_vi_v1_0.md`
- Logo/头像素材：`wujing_logo_text.png`, `jege_lab_ip_blue.png`
- 参考基线：`00_shared_resources/reference_materials/baseline_final_deliverables/chuanghui_202605_confirmed_final/newer_candidate_courseware/20260529_v01_agent_tutorial_project_control.pptx`

## 关键决策

- PPT 定位为内部教学课件版，不逐字搬运长文。
- 保留 15 个章节的知识路径，压缩为 28 页左右的可讲解页面。
- 原文截图作为证据/参考图穿插使用，避免全页堆截图。
- 正文页以无境创新蓝白灰为主，强调色使用杰哥 AI 实验室生命橙；封面与封底同时露出两个品牌。

## 待确认问题

- 是否需要后续再拆成讲师稿/学员手册。
- 是否需要生成适合飞书/线上分享的 PDF 版本。


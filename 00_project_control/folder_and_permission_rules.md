# 文件夹结构与权限规则

## 目录结构

```text
Course Design Multi-Agent System/
  00_project_control/
    agent_cards/
    agent_skills/
    dispatch_rules/
    expression_guides/
    templates/
    source_archive/
  00_shared_resources/
    input_materials/
      CLIENT-YYYYMMDD-topic/
    reference_materials/
      baseline_final_deliverables/
      brand_assets/
      industry_references/
      market_materials/
      source_ai_application_cases/
      source_curriculum_architect_reference/
      source_learning_assessment_reference/
  01_client_intake_and_requirements/
  02_baseline_course_library/
    indexes/
    analysis_outputs/
  03_course_design_architect/
  04_content_and_case_selection/
  05_material_update_and_branding/
  06_quality_review/
  07_final_assembly/
  08_agent_runs/
    tasks/
    handoffs/
  09_reviews/
  10_final_delivery/
    00_delivery_control/
    01_ai_confirmed_user_confirmed/
    02_ai_confirmed_user_pending/
    03_ai_pending_user_confirmed/
    04_ai_pending_user_pending/
  99_archive/
```

## 写入边界

- Agent 只能写自己的目录。
- 项目总控 Agent 可写项目控制、任务运行、审稿、最终交付和归档目录。
- `00_project_control` 只存调度规则、Agent 能力卡、Skill 清单、表达规范和模板，不存客户最终正文。
- 最终汇总 Agent 只在通过质检后写入 `10_final_delivery`。
- `00_shared_resources/input_materials` 只存用户投放的原始输入材料。
- `00_shared_resources/reference_materials` 只存基础参考材料和历史材料，不直接改写原件。
- `02_baseline_course_library` 只存材料解析、模块拆解、索引和可复用性评级，不再存放原始基础材料。
- 共享资料区不写正式交付物。

## 新客户建议目录

每个新客户可在相关目录下使用同一个客户编号：

```text
CLIENT-YYYYMMDD-short-name
```

示例：

```text
01_client_intake_and_requirements/CLIENT-20260607-demo/
03_course_design_architect/CLIENT-20260607-demo/
07_final_assembly/CLIENT-20260607-demo/
10_final_delivery/04_ai_pending_user_pending/CLIENT-20260607-demo/
```

## 不得进入最终交付区的内容

- 任务单、交接单、运行日志。
- 低版本备份。
- 生成脚本、manifest、contact sheet，除非用户明确要求。
- 临时锁文件、macOS 伴随文件、`.DS_Store`。
- AppleDouble 伴随文件，例如 `._*`。
- 未质检的 HTML，尤其是依赖相对路径图片的 HTML。
- 包含旧客户 Logo 或名称残留的材料。

## 材料投放规则

用户每次投放材料时，新建：

```text
00_shared_resources/input_materials/CLIENT-YYYYMMDD-topic/
```

材料箱内可以放 PPT、HTML、图片、讲稿、PDF、DOCX、ZIP、视频、音频和客户反馈。Agent 读取后在自己的目录输出分析，不覆盖输入原件。

每个输入材料文件夹建议复制并填写：

```text
00_project_control/templates/input_materials_readme_template.md
```

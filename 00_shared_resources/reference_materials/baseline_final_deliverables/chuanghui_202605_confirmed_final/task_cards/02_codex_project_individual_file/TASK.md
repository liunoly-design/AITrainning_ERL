---
name: day2-codex-project
description: Use when a learner needs to copy-paste the Codex project workflow, create a project skeleton, and report completion and result.
version: v1
day: day2
session: morning
submission_type: file
group_type: individual
source_refs:
  - ../../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/01_decks/D2-AM-P03-Codex培训材料-v01-20260527.pptx
  - ../../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/02_scripts/D2-AM-P00-Day2上午培训材料-v01-20260526.md
required_submission:
  - project_structure
  - agents_md
  - deck_outline
  - visual_request_list
  - completion_feedback
evaluation_focus:
  - organization
  - collaboration_rules
  - handoff_clarity
  - completion_reporting
copy_paste_blocks:
  - task_understanding
  - project_structure_prompt
  - agents_md_prompt
  - outline_prompt
  - visual_request_prompt
  - self_review_prompt
---

# Day 2 个人文件任务：Codex 项目骨架

## 任务说明

按讲师示例，把一个小项目的骨架搭出来，并让 Codex 按步骤产出文件。

## 复制粘贴内容

### 1. 先不要执行

```text
先不要执行，请复述你对这个项目的理解，并列出 3 步计划。

项目：多智能体 PPT 制作器
目标：为“公司产品报价 Skill”生成一套培训 PPT 的目录、讲师口播、视觉需求和审稿清单。
要求：适合零基础学员跟着做，每页都要有现场任务。
```

### 2. 创建项目结构

```text
请为这个项目设计文件结构，至少包含：
README.md
AGENTS.md
deck_outline.md
speaker_notes.md
asset_requests.md
review_checklist.md

先说明每个文件的用途，再生成内容。
```

### 3. 写 AGENTS.md

```text
请在 AGENTS.md 里定义 4 个角色：
1. 主控 Agent：管理进度和交付
2. 课程架构 Agent：设计教学流程
3. 视觉设计 Agent：提出页面表达
4. 审稿 Agent：检查风险和可操作性
每个角色写清职责、输入、输出、不能做什么。
```

### 4. 生成目录

```text
请为“公司产品报价 Skill”生成 10 页培训 PPT 目录。
每页必须包含：
页面标题
讲什么
学员现场做什么
成功标志
风险提醒
```

### 5. 生成视觉需求

```text
请把这 10 页转换成视觉设计需求，说明每页建议用流程图、表格、卡片还是截图。
```

### 6. 自查

```text
请以审稿 Agent 身份检查这套 PPT 是否适合零基础学员跟做，列出 5 个问题和修改建议。
```

## 交付要求

- 项目结构文件。
- `AGENTS.md`。
- 页目录。
- 视觉需求清单。

## 完成反馈

```text
是否完成：是 / 否
完成结果：一句话说明你交付了什么
遇到的问题：如无请写“无”
```

## 评审关注

- 文件结构是否清楚。
- 协作规则是否可执行。
- 视觉请求是否足够具体。
- 是否能清楚回填完成结果。

---
name: day2-skill-quote-assistant
description: Use when a learner needs to create and test the customer reply draft Skill from the morning session and report completion and result.
version: v1
day: day2
session: morning
submission_type: file
group_type: individual
source_refs:
  - ../../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/01_decks/D2-AM-P04-Skill小白入门与报价助手实操-v02-20260527.pptx
  - ../../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/02_scripts/D2-AM-P00-Day2上午培训材料-v01-20260526.md
required_submission:
  - skill_file
  - test_case_1
  - test_case_2
  - revision_notes
  - completion_feedback
evaluation_focus:
  - boundary_control
  - reusability
  - testability
  - completion_reporting
copy_paste_blocks:
  - skill_template
  - test_case_1_prompt
  - test_case_2_prompt
  - revision_prompt
---

# Day 2 个人文件任务：客户回复草稿 Skill

## 任务说明

按课件模板创建一个可测试的 Skill，再用两个测试案例验证它能不能稳定输出。

## 复制粘贴内容

### 1. 复制 Skill 最小模板

```markdown
---
name: customer-reply-draft
description: 当用户需要处理客户咨询、客户投诉、物流异常沟通、售后解释、客户回复草稿时使用。适用于医疗器械经营和第三方物流企业。不要用于自动承诺赔付、自动做质量结论或直接代表公司外发。
---

# 客户回复草稿助手

## 目标

帮助业务人员把客户问题整理成清晰、克制、可复核的回复草稿。

## 使用边界

- 只能生成“草稿”，不能声称已经代表公司正式回复。
- 遇到赔付、责任认定、质量合规、法规承诺，必须列为“待负责人确认”。
- 如果输入中包含客户姓名、手机号、订单号、患者信息、价格等敏感信息，先提醒用户脱敏。

## 输入

用户通常会提供：

- 客户原始问题
- 已知事实
- 异常或需求背景
- 希望回复的语气
- 是否已有处理方案

## 工作步骤

1. 先用 3 句话以内复述客户真正关心的问题。
2. 区分“已知事实”和“待确认信息”。
3. 判断这次回复属于哪一类：咨询、异常说明、进度同步、投诉安抚、资料补充。
4. 起草客户回复，要求语气专业、克制、清楚。
5. 单独列出“人工复核点”，提醒使用者哪些内容不能直接发出。

## 输出格式

### 客户问题摘要

### 已知事实

### 待确认信息

### 回复草稿

### 人工复核点

### 建议下一步动作

## 写作风格

- 不推责。
- 不夸大承诺。
- 不使用“肯定没问题”“一定赔付”“完全符合”等绝对表达。
- 优先使用“我们将进一步核实”“目前已确认”“建议下一步”。
```

### 2. 测试案例一

```text
客户反馈：昨天到货的某批医疗耗材外箱有轻微破损，客户担心影响产品质量，要求我们今天给一个解释。已知仓库收货时外箱照片显示边角压痕，内包装目前未发现破损，运输温度记录正常。请帮我写一个客户回复草稿。
```

### 3. 测试案例二

```text
客户问为什么今天的入库进度还没更新，销售同事催我尽快回复。实际情况是仓库正在核对批号和效期，预计 1 小时后完成。请帮我写一段专业但不生硬的回复。
```

### 4. 改进提示

```text
请保留事实，不要编造新的进度；语气更像客服主管，不要像公告。
```

## 交付要求

- 提交 Skill 文件。
- 提交两个测试结果。
- 标出修改过的地方。

## 完成反馈

```text
是否完成：是 / 否
完成结果：一句话说明你交付了什么
遇到的问题：如无请写“无”
```

## 评审关注

- 是否能明确区分事实、待确认信息和回复草稿。
- 是否会提醒人工复核。
- 是否能在近似场景下稳定工作。
- 是否能清楚回填完成结果。

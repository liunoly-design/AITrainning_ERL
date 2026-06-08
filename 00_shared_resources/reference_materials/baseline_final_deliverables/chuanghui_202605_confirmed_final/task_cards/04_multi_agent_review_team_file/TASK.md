---
name: day2-multi-agent-review
description: Use when a team needs to create the internal review draft and customer reply draft for the logistics exception multi-agent exercise and report the team's completion.
version: v1
day: day2
session: morning
submission_type: file
group_type: team
source_refs:
  - ../../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/01_decks/D2-AM-P05-医疗器械客服多智能体实践-v02-20260527.pptx
  - ../../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/02_scripts/D2-AM-P00-Day2上午培训材料-v01-20260526.md
required_submission:
  - internal_review_draft
  - customer_reply_draft
  - role_split
  - completion_feedback
evaluation_focus:
  - factuality
  - risk_awareness
  - communication_quality
  - completion_reporting
copy_paste_blocks:
  - scenario_prompt
  - total_controller
  - fact_agent
  - compliance_agent
  - customer_agent
  - review_agent
---

# Day 2 团队文件任务：物流异常多智能体复盘

## 任务说明

把同一个物流异常拆成内部复盘草稿和客户回复草稿，重点看能不能把事实、推测和复核点分开。

## 复制粘贴内容

### 场景输入

```text
某客户反馈：昨日 16:20 收到的一批医疗耗材外箱边角有压痕，担心运输过程影响产品质量，并要求今天 18:00 前给出说明。

已知信息：
1. 仓库出库复核时间：昨日 09:10，外箱照片显示完好。
2. 承运车辆发车时间：昨日 09:45。
3. 到达客户仓库时间：昨日 16:20。
4. 客户提供照片显示：外箱右下角压痕，内包装照片暂未提供。
5. 运输温度记录：2-8 摄氏度范围内，无超温记录。
6. 客服已联系客户补充内包装照片和签收单。
7. 目前不能确认压痕发生在运输途中、卸货环节还是客户仓内搬运环节。

任务：请生成一份内部复盘草稿和一段客户回复草稿。
```

### 总调度 Agent

```text
你是多智能体任务的总调度。
你的目标是生成“物流异常内部复盘草稿”和“客户回复草稿”。
请先把任务分给事实整理、质量合规、客户沟通、挑错复核四个角色。
整合时必须区分：已知事实、待确认信息、可能原因、建议动作、人工复核点。
不要直接判责，不要承诺赔付。
```

### 事实整理 Agent

```text
你只负责整理事实。
请从输入材料中提取：
1. 时间线
2. 已经确认的事实
3. 尚未取得的关键材料
禁止推测原因，禁止给处理建议。
```

### 质量合规 Agent

```text
你是质量合规复核角色。
请识别这个异常中需要谨慎处理的质量、合规和客户承诺风险。
输出必须包含：
1. 不能直接下结论的地方
2. 需要补充的证据
3. 哪些内容必须由质量负责人或业务负责人确认
```

### 客户沟通 Agent

```text
你负责把内部信息改写成客户可读回复。
要求：
1. 语气专业、克制、清楚
2. 不推责
3. 不承诺赔付
4. 不做质量最终判断
5. 说明我们已确认什么、正在核实什么、下一步会做什么
```

### 挑错复核 Agent

```text
你是挑错复核角色。
请检查其他 Agent 的输出是否存在：
1. 编造材料中没有的信息
2. 过度承诺
3. 责任归因过早
4. 遗漏人工复核点
5. 客户语气不合适
请给出修改建议，不要重写全文。
```

## 交付要求

- 提交内部复盘草稿。
- 提交客户回复草稿。
- 说明每个角色负责什么。

## 完成反馈

```text
是否完成：是 / 否
完成结果：一句话说明你们交付了什么
遇到的问题：如无请写“无”
```

## 评审关注

- 是否把责任判断留在后面。
- 是否没有编造材料外信息。
- 客户口径是否克制。
- 是否能清楚回填完成结果。

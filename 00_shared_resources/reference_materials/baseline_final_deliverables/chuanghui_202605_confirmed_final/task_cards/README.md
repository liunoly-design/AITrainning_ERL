# Day 2 任务卡总目录

## 输入来源

- `../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/01_decks/D2-AM-P01-开场破冰与回顾昨天-v01-20260527.pptx`
- `../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/01_decks/D2-AM-P02-LobsterAI与Openclaw使用流程-v03-20260527.pptx`
- `../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/01_decks/D2-AM-P03-Codex培训材料-v01-20260527.pptx`
- `../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/01_decks/D2-AM-P04-Skill小白入门与报价助手实操-v02-20260527.pptx`
- `../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/01_decks/D2-AM-P05-医疗器械客服多智能体实践-v02-20260527.pptx`
- `../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/01_decks/D2-AM-P06-下午项目安排-v02-20260527.pptx`
- `../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/02_scripts/D2-AM-P00-Day2上午培训材料-v01-20260526.md`
- `../../01_ai_confirmed_user_confirmed/latest_deck_and_scripts_20260529/02_scripts/D2-AM-P00-Day2上午课程整体结构-v01-20260527.md`

## 当前结论

- 这版只保留 Day 2 的任务卡，不再混入 Day 1。
- 任务卡按学员实际执行方式拆成 5 个可复制粘贴的任务包。
- 每张卡都包含：任务说明、可直接复制的输入、交付要求、完成反馈、结果回填。
- 字段按 `SKILL.md` 风格组织，方便后续导入培训管理系统。

## 任务卡清单

| 编号 | 文件夹 | 任务名称 | 任务类型 | 提交类型 | 适用时段 |
| --- | --- | --- | --- | --- | --- |
| 01 | `01_lobsterai_workbench_individual_file` | LobsterAI 工作台练习 | 个人 | 文件 | 上午 |
| 02 | `02_codex_project_individual_file` | Codex 项目骨架 | 个人 | 文件 | 上午 |
| 03 | `03_skill_quote_assistant_individual_file` | 客户回复草稿 Skill | 个人 | 文件 | 上午 |
| 04 | `04_multi_agent_review_team_file` | 物流异常多智能体复盘 | 团队 | 文件 | 上午 |
| 05 | `05_afternoon_project_team_explanation` | 下午项目选题与试点说明 | 团队 | 说明 | 下午 |

## 字段标准

| 字段 | 用途 |
| --- | --- |
| `name` | 任务唯一标识 |
| `description` | 这张卡何时用 |
| `day` | 固定为 `day2` |
| `session` | `morning` / `afternoon` |
| `submission_type` | `file` / `explanation` |
| `group_type` | `individual` / `team` |
| `copy_paste_blocks` | 学员可直接复制的提示词 |
| `required_submission` | 必交内容 |
| `completion_check` | 是否完成 / 完成结果 / 反馈 |
| `evaluation_focus` | 评审关注点 |
| `source_refs` | 来源课件 |

## 待确认问题

- 是否要把 `01_lobsterai_workbench_individual_file` 再拆成“查询 / 表格 / 简报 / 配置”四张更细的卡。
- 是否要把 `04_multi_agent_review_team_file` 再拆成“角色提示词”和“团队输出”两张卡。
- 是否需要导出成 CSV / JSON 便于系统导入。

## 输出清单

- `01_lobsterai_workbench_individual_file/TASK.md`
- `02_codex_project_individual_file/TASK.md`
- `03_skill_quote_assistant_individual_file/TASK.md`
- `04_multi_agent_review_team_file/TASK.md`
- `05_afternoon_project_team_explanation/TASK.md`

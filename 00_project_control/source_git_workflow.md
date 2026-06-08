# Git 提交与同步规范

日期：2026-05-24  
维护方：主 Agent / 项目总控 Agent  
适用范围：本项目所有文件调整、交付物状态变更和多 Agent 协作记录

## 当前仓库

| 项目 | 配置 |
| --- | --- |
| GitHub 仓库 | `liunoly-design/AITrainning_ERL` |
| 远程地址 | `git@github.com:liunoly-design/AITrainning_ERL.git` |
| 默认分支 | `main` |
| 工作分支前缀 | `codex/` |

## 提交原则

- 每次完成一个清晰任务后提交，不把多个无关主题混在一个提交里。
- 提交前确认 `git status`，避免误提交临时文件、缓存文件和本地大包。
- 每次完成文件修改后，应立即将本次明确修改的文件加入暂存区；用户明确确认版本后，必须及时提交一个对应版本，避免确认版停留在未暂存或未提交状态。
- 涉及交付物状态变化时，必须同步更新 `10_final_delivery/00_delivery_control/delivery_index.md`。
- 涉及目录规则、Agent 分工或流程变化时，必须同步更新 `README.md`、`AGENTS.md` 或 `00_project_control` 中的对应文档。
- 合同、协议、客户资料等敏感材料提交前必须确认是否适合进入 Git。

## 提交信息格式

使用以下格式：

```text
<type>: <short summary>
```

当前项目默认前缀为 `course:`，但可按任务类型细分。

| type | 使用场景 | 示例 |
| --- | --- | --- |
| `course` | 课程内容、课程结构、教学材料 | `course: update day1 course outline` |
| `delivery` | 交付物整理、状态移动、最终交付区更新 | `delivery: organize candidate posters and surveys` |
| `agent` | Agent 分工、任务单、协作流程 | `agent: add delivery confirmation workflow` |
| `docs` | README、规范、索引、说明文档 | `docs: add git workflow rules` |
| `assets` | 品牌图、海报、PPT、图片等素材 | `assets: add course promo previews` |
| `config` | 配置文件、GitHub 参数、路径参数 | `config: update github repository settings` |
| `archive` | 归档区、历史版本、旧输出整理 | `archive: move legacy outputs to archive` |

## 提交前检查

提交前至少检查：

```text
git status --short
git diff --stat
```

如果涉及大文件，再检查：

```text
git ls-files -z | xargs -0 du -h | sort -hr | head
```

## 推送规则

- `main` 分支保持可用状态。
- 小型整理和明确的文档更新可以直接提交到 `main`。
- 大型改动、批量交付物审稿、重大目录调整，优先使用 `codex/<topic>` 分支，再合并。
- 每次成功提交后，应推送到 GitHub，除非用户明确要求只保留本地。

## 大文件规则

普通 Git 不适合长期承载大量历史构建物、外部下载包和重复二进制文件。

用户确认后的大体积交付物应上传到飞书指定文件夹，Git 中保留索引、来源、确认状态和飞书链接。

默认排除：

- `outputs/`
- `node_modules/`
- `.DS_Store`
- Office 临时锁文件
- `04_course_marketing/downloaded_course_sources/`
- `04_course_marketing/downloaded_course_sources_*.zip`
- `04_course_marketing/jege_ai_lab_website.zip`
- `99_archive/20260524_legacy_outputs/`

如需纳入大文件，应先决定使用普通 Git、Git LFS、云盘链接或单独资料包。

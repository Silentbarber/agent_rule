# Codex AI Rules and Agent Playbook

一套可按需选用的中文 AI 对话规则、Agent 协作指南和科研工作模板。

## 快速开始

| 目标 | 使用方法 |
| --- | --- |
| 让 AI 回答更直接 | 复制[自定义指令](templates/custom-instructions.md)中的四段文字到对话偏好设置 |
| 在项目中使用 Codex | 先读[通用规则](RULES.md)，把[协作规则](AGENTS.md)中适用的部分合并到项目已有的 `AGENTS.md` |
| 分配并行任务 | 从[角色提示词](agent_prompts/)选择所需角色，明确输入、文件范围和验收条件 |
| 让新对话接着上次的科研工作 | 按[科研交接模板](templates/research-handoff.md)整理项目记录，新对话使用模板末尾的启动语 |

## 按任务选模板

- [代码开发](templates/coding-task.md) · [文档制作](templates/document-task.md) · [文献调研](templates/research-task.md) · [审稿回复](templates/reviewer-response.md)
- [工具与技能选择](SKILLS.md)涵盖文档、演示、表格、研究和工程等场景。

模板中的角色名可按运行环境调整。请遵循项目规则、用户授权范围和适用的安全策略。

## 分享前检查

本仓库只收录通用规则和可复用模板。填写后的项目记录请留在对应项目内。提交前按[安全清单](SECURITY.md)检查差异，排除原始聊天、个人信息、认证材料和未公开数据。

## 其他指南

- [并行 Agent 实战手册](PARALLEL_AGENTS.md)
- [文档与内容创作规范](DOCUMENTS.md)
- [本地 Skill 路由索引](SKILL_INDEX.md)

Skill 可用性和具体步骤会变化，执行时必须核对当前安装版本。

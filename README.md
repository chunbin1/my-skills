# my-skills

个人通用 Agent Skills 仓库，通过软链接挂载到 `~/.gemini/config/skills/`（或其他 Agent 工具的 skills 目录）。

## Skills 列表

| Skill | 说明 |
| --- | --- |
| [`publish`](./publish/SKILL.md) | 自动化完成代码提交、推送 GitHub、创建/更新 PR、等待 AI Code Review 并修复、合并 PR、同步主分支及重启本地受影响服务 |
| [`subagent-cr`](./subagent-cr/SKILL.md) | 用单个只读 Subagent（默认 `pro`）完成轻量级代码审阅、主代理核实修复、测试验证与循环复核闭环 |
| [`swarm-cr`](./swarm-cr/SKILL.md) | 用蜂群（Swarm）多模型完成代码审阅（CR）、修复与复核闭环、免 PR 本地合并、重启受影响服务并推送 GitHub |
| [`daily-knowledge`](./daily-knowledge/SKILL.md) | 将对话中有价值的讨论提炼为结构化知识点卡片与自测题，沉淀到本地 Obsidian 知识库 |
| [`frontend-english-interview`](./frontend-english-interview/SKILL.md) | 英语技术面试练习与模拟面试教练（Day 1-14 口语训练与表达打磨） |
| [`worktree-cleaner`](./worktree-cleaner/SKILL.md) | 盘点当前仓库的 Git Worktree，按风险分类取证并在用户确认后安全清理与校验 |

## 使用方式

克隆仓库后，将需要的 skill 软链接到全局 skills 目录即可：

```bash
git clone https://github.com/chunbin1/my-skills.git ~/code/my-skills
ln -s ~/code/my-skills/<skill-name> ~/.gemini/config/skills/<skill-name>
```

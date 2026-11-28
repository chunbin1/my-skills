# my-skills

个人通用 Agent Skills 仓库，通过软链接挂载到 `~/.gemini/config/skills/`（或其他 Agent 工具的 skills 目录）。

## Skills 列表

| Skill | 说明 |
| --- | --- |
| [`publish`](./publish/SKILL.md) | 自动化完成代码提交、推送 GitHub、创建/更新 PR、等待 AI Code Review 并修复、合并 PR、同步主分支及重启本地受影响服务 |

## 使用方式

克隆仓库后，将需要的 skill 软链接到全局 skills 目录即可：

```bash
git clone https://github.com/chunbin1/my-skills.git ~/Code/my-skills
ln -s ~/Code/my-skills/publish ~/.gemini/config/skills/publish
```

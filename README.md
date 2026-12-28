# agent-skills

可复用的 Agent Skills 集合，适用于支持 `SKILL.md` 的开发 Agent。

## Skills

| Skill | 用途 |
| --- | --- |
| [`intentional-frontend-design`](skills/intentional-frontend-design/SKILL.md) | 产品导向的前端设计与实现：先确认设计方案，再开发；截图、自审、复验并沉淀 `DESIGN.md`。 |

## 在 Codex 中使用

下载或克隆仓库：

```bash
git clone https://github.com/Yuuu0109/agent-skills.git
```

将 `skills/intentional-frontend-design` 整个目录复制到 Codex 的 `skills` 目录（默认 `~/.codex/skills`；如配置 `CODEX_HOME`，则是 `$CODEX_HOME/skills`）。重启或刷新 Skill 列表后，可在对话中调用：

```text
$intentional-frontend-design 为我的简历管理系统重新设计首页，先给方案，确认后再实现。
```

也可以直接让 Agent 阅读仓库中的 `SKILL.md` 并按其中步骤工作。该 Skill 不需要额外运行脚本或安装前端依赖；具体实现沿用目标项目的技术栈。

## 设计流程

产品定义与文案 → 视觉方案确认 → 代表页面实现 → 桌面与移动端截图、自检及修正 → 首屏效果确认 → 扩展页面 → 记录最终 `DESIGN.md`。

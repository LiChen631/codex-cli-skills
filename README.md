# AI CLI 调用技能包

让 AI 编码助手直接驱动 Codex / Grok / Kimi / Hermes 四个 CLI 的技能包（非交互执行、脚本化、结构化输出）。

## 内容

共 **4** 个技能：

| 技能 | 说明 |
|---|---|
| `codex-cli-calling` | Use when the user wants to invoke Codex directly from a terminal without opening the interactive TUI, including one-shot tasks, repository edits, shell scripts, |
| `grok-cli-calling` | Use when the user wants to invoke the Grok CLI from the command line without entering the interactive TUI — one-shot quick queries, scripting/piping, non-intera |
| `kimi-cli-calling` | Use when the user wants to invoke Kimi Code CLI from the command line without entering the interactive TUI — one-shot queries, scripting/piping, non-interactive |
| `hermes-cli-calling` | Use when the user wants to invoke Hermes Agent from the command line without entering the interactive TUI — one-shot queries, scripting/piping, non-interactive  |

## 安装

技能是纯 Markdown + 脚本的目录（`SKILL.md` + 可选 `scripts/`），任何支持 Agent Skills 的客户端都能用。

### Codex

```bash
# 用户级（所有项目可用）
git clone https://github.com/<your-org>/codex-cli-skills.git /tmp/codex-cli-skills
cp -r /tmp/codex-cli-skills/skills/* ~/.agents/skills/

# Windows PowerShell
git clone https://github.com/<your-org>/codex-cli-skills.git $env:TEMP\codex-cli-skills
Copy-Item $env:TEMP\codex-cli-skills\skills\* $env:USERPROFILE\.agents\skills\ -Recurse
```

### Claude Code

把 `skills/<name>/` 复制到 `~/.claude/skills/`（或项目的 `.claude/skills/`）。

## 技能之间如何协作

技能通过 `SKILL.md` 里的 description 自动匹配触发；也可以显式点名（如 `$paper-workflow-orchestrator`）。
编排型技能（`*-orchestrator`）会调用其它技能，建议整包安装，不要只装单个。

## 许可

MIT，见 `LICENSE`。

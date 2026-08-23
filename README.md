# Preserve Original Intent

适用于 Codex 的技能：在任务澄清、修改实现、代码审查和撰写 PR 时，避免把用户对“助手擅自加入内容”的纠正，误写成一条新的正式需求。

## 解决的问题

助手有时会在原任务之外加入未被要求的内容。用户随后问“为什么加 X？”或“X 有必要吗？”，通常是在纠正这次越界，而不是要求把“无 X”定义为产品的新特性。

本技能要求把以下三者分开处理：

1. 原始目标：用户最初要交付的内容。
2. 擅自引入的内容：助手额外作出的选择或改动。
3. 纠错反馈：用户对该额外内容的质疑、否定或撤回。

正确处理是移除未经授权的扩展，并让结果回到原始目标；而不是把错误的反面写进功能名、PR 标题、验收项、测试或大段解释中。

## 适用场景

- 用户说“为什么加/改 X？”、“X 有必要吗？”或“我没有让你改 X”。
- 实现、PR 或说明中出现了助手自行扩展的范围。
- 需要判断“不要 X”是一次纠错，还是可复用的持续性约束。

它不会忽略用户明确提出的负向约束，例如“必须无 X”“以后不要 X”，或由安全、兼容性、法律、过敏等条件决定的限制。

## 使用方式

在 Codex 中显式调用：

```text
$preserve-original-intent
```

技能默认也可在与其描述匹配的任务中自动发现。

## 安装

将此仓库克隆到 Codex 的个人 skills 目录：

```powershell
git clone https://github.com/N0shiro/preserve-original-intent.git "$env:USERPROFILE\.codex\skills\preserve-original-intent"
```

如果已设置 `CODEX_HOME`，请改为克隆到 `$CODEX_HOME/skills/preserve-original-intent`。重启或开启新的 Codex 任务后，可通过 `$preserve-original-intent` 使用它。

## 文件结构

```text
preserve-original-intent/
├── SKILL.md            # 技能指令
├── README.md           # 本说明
└── agents/
    └── openai.yaml     # Codex 界面元数据
```

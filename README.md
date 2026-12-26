# 第一份实习简历陪练

一个给大学生用的中文 **Agent Skill**。说说你在社团、课程或兼职里做过什么，它会帮你写成能放进简历的经历，还能扮演面试官，陪你练习怎么讲清楚这段经历。

[下载 ZIP](https://github.com/yun6668374/first-internship-resume/archive/refs/heads/main.zip) · [单文件版 SKILL.md](https://raw.githubusercontent.com/yun6668374/first-internship-resume/main/SKILL.md) · [安装方法](#安装) · [使用示例](#开始使用)

适用于 Claude Code、Cursor、Gemini CLI、OpenCode、Codex 等支持 [Agent Skills](https://agentskills.io/specification) 的工具。普通 AI 聊天也能通过上传或粘贴指令使用。

**你说**

> 我想投活动运营。只是普通社员，帮忙招过新，两次活动都是我统计报名、现场签到。

**它写**

> **校园经历｜社团成员**<br>
> 参与两场社团活动的组织工作，负责报名统计和现场签到，另协助社团招新。

有细节值得补充时，它一次只问一个问题。说 **“直接出稿”** 就能跳过追问。没提供的头衔、工具和增长数字不会被当成事实写进简历。

## 免安装试用

1. 打开 [SKILL.md](./SKILL.md)，下载文件并上传到对话。若不支持附件，复制从「第一份实习简历陪练」标题开始的全部正文，粘贴到对话里。
2. 附上这句话，把其中的经历换成自己的。

```text
请按这份简历陪练指令工作。我想找第一份运营实习，只在学校做过活动签到。
先写一条能放进简历的经历，需要补充时一次只问一件事。
```

这种方式只给当前对话提供指令。新对话想继续用，可以重新发送，或按下面的方法安装。

## 安装

### 用一条命令选择 Agent

已安装 Node.js 和 npx 时，在目标项目目录运行 [Skills CLI](https://github.com/vercel-labs/skills)，根据提示选择要安装到的 Agent。

```sh
npx skills add yun6668374/first-internship-resume
```

### 手动安装，无需 Node.js

[下载 ZIP](https://github.com/yun6668374/first-internship-resume/archive/refs/heads/main.zip) 并解压。将直接包含 `SKILL.md` 的文件夹改名为 `first-internship-resume`，放进下表对应目录。没有目录时自行新建。只选一个位置即可。

| Agent 与官方文档 | 个人目录 | 项目根目录下 |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` |
| [Cursor](https://cursor.com/docs/context/skills) | `~/.cursor/skills/` | `.cursor/skills/` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `~/.gemini/skills/` | `.gemini/skills/` |
| [OpenCode](https://opencode.ai/docs/skills/) | `~/.agents/skills/` | `.opencode/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `.agents/skills/` |

`~` 代表用户主目录。Windows 可在资源管理器地址栏输入 `%USERPROFILE%` 进入。其他支持 Agent Skills 的工具，请使用各自的技能目录。

例如，安装到 Claude Code 个人目录后，文件路径应为 `~/.claude/skills/first-internship-resume/SKILL.md`。如果只想下载一个文件，也可以在技能目录下新建 `first-internship-resume` 文件夹，把 [SKILL.md 原文](https://raw.githubusercontent.com/yun6668374/first-internship-resume/main/SKILL.md) 保存为 `SKILL.md` 放进去。所有陪练规则都在这个文件中。`agents/openai.yaml` 仅供 Codex 展示名称和快捷提示，其他工具可以忽略。

## 开始使用

安装后新开对话，直接用下面的自然语言示例。若工具需要手动选择技能，在技能列表中选择 `first-internship-resume`。Claude Code 可输入 `/first-internship-resume`，Codex 可输入 `$first-internship-resume`。

### 从零开始

```text
我是大三学生，想投互联网运营。
我没实习过，只在社团帮过忙。请一次问我一个问题，帮我写第一份简历。
```

### 按岗位改简历

```text
我要投内容运营，岗位要求写推文和整理读者反馈。
我给校刊写过两篇书评，做过一次读者问卷。请直接出稿，不追问。
```

也可以贴入真实的岗位描述和脱敏简历。它会优先选取相关经历，把尚缺的能力单独列出。分享材料前请去掉电话、学号、同学名单等私人信息。

### 练习面试

写完后，在同一对话里继续说：

```text
从刚才的简历里挑一句，像面试官一样追问我。一次一题，
等我回答后，再帮我把那句话改得更准确。
```

## 常见问题

**没有岗位描述能用吗？**<br>
可以。先给一个方向，例如活动运营。拿到招聘原文后，在同一对话里贴上就能再改。

**装完找不到技能？**<br>
检查路径是否多了一层 `-main` 文件夹，确认文件名是 `SKILL.md`。选择项目级安装时，从对应项目打开 Agent。重新加载技能或重启客户端。仍无法识别时可用[免安装试用](#免安装试用)。

**会自动投递简历吗？**<br>
不会。这个 Skill 只包含文字指令，没有投递脚本，也不要求额外的 API 密钥。对话和附件由你选择的 AI 工具处理。

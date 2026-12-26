# 第一份实习简历陪练

一个给大学生用的中文 **Codex Skill**。说说你在社团、课程或兼职里做过什么，它会帮你写成能放进简历的经历，还能扮演面试官，陪你练习怎么讲清楚这段经历。

**你说**

> 我想投活动运营。只是普通社员，帮忙招过新，两次活动都是我统计报名、现场签到。

**它写**

> **校园经历｜社团成员**<br>
> 参与两场社团活动的组织工作，负责报名统计和现场签到，另协助社团招新。

有细节值得补充时，它一次只问一个问题。说 **“直接出稿”** 就能跳过追问。没提供的头衔、工具和增长数字不会被当成事实写进简历。

[安装](#安装) · [开始使用](#开始使用) · [常见问题](#常见问题)

## 安装

需要已能正常使用的 [Codex](https://developers.openai.com/codex/)。这个 Skill 只包含文本指令和界面配置，无需额外安装 Python 或 Node.js。

### 方法一 · 下载 ZIP

1. 点击本页绿色 **Code → Download ZIP**，解压。
2. 找到直接包含 `SKILL.md` 的文件夹，通常叫 `first-internship-resume-main`。把它改名为 `first-internship-resume`。
3. 把整个文件夹放到下面任一位置。没有对应目录就新建，只需选一种。

| 使用范围 | 目标目录 |
| --- | --- |
| Windows 当前用户 | 在资源管理器地址栏输入 `%USERPROFILE%\.agents\skills` |
| macOS 或 Linux 当前用户 | `~/.agents/skills/` |
| 仅当前项目 | 项目根目录下的 `.agents/skills/` |

检查文件层级，避免多套一层解压目录。

```text
.agents/skills/first-internship-resume/
├── SKILL.md
└── agents/
    └── openai.yaml
```

### 方法二 · 用 Git 安装

已安装 Git 的用户可在 **PowerShell、macOS 终端或 Linux 终端**直接运行下面的命令。

```sh
git clone https://github.com/yun6668374/first-internship-resume.git "$HOME/.agents/skills/first-internship-resume"
```

## 开始使用

在 Codex 新对话中输入 `$first-internship-resume`，选中技能后描述你的情况。下面三种用法任选一种。

### 从零开始

```text
$first-internship-resume 我是大三学生，想投互联网运营。
我没实习过，只在社团帮过忙。请一次问我一个问题，帮我写第一份简历。
```

### 按岗位改简历

```text
$first-internship-resume 我要投内容运营，岗位要求写推文和整理读者反馈。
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

**装完找不到，或者出现两个同名技能？**<br>
检查 `SKILL.md` 的层级，重启 Codex。仅在项目内安装时，请从该项目打开对话。已有同名技能时，先确认使用哪一份，避免重复安装。详见 [Codex Skills 官方说明](https://developers.openai.com/codex/skills/)。

**怎么更新？**<br>
Git 安装可运行 `git -C "$HOME/.agents/skills/first-internship-resume" pull --ff-only`。ZIP 安装可重新下载，备份自己的改动后替换原文件夹。

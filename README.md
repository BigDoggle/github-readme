# GitHub README 写作

一个用于新建和改版 GitHub 仓库首页的 Agent Skill。动笔前先和你讨论读者是谁、希望读者点开哪个入口，以及要不要做 Logo、采用什么风格。方向确定后，再整理正文、徽章和配图。

## 安装

使用 Git 将这个仓库克隆到个人 Skills 目录。以下命令适用于 PowerShell、Bash 和 Zsh。

```sh
git clone https://github.com/BigDoggle/github-readme.git "$HOME/.agents/skills/github-readme"
```

## 使用

在项目目录打开一个新的 Codex 对话，输入：

> 用 $github-readme 帮我改这个仓库的首页。先聊风格，我希望读者第一眼就能找到在线体验。

新项目可以从一句简介和最小使用示例开始；改版已有项目时，会保留已定稿的表述和仍然有效的入口。徽章取自实际工作流、版本或项目配置。Logo 可以沿用原图，也可以根据确认的方向生成。

## 更新

通过上面的 Git 命令安装后，可在任意目录运行：

```sh
git -C "$HOME/.agents/skills/github-readme" pull --ff-only
```

维护写作流程时编辑 [SKILL.md](SKILL.md)。Codex 中显示的名称、说明和默认提示词位于 [agents/openai.yaml](agents/openai.yaml)。

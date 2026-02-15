# Day 1：环境搭建

> 🎯 **学习目标**：安装 Claude Code 并完成首次使用

## 安装 Claude Code

选择适合你系统的安装方式：

### macOS / Linux / WSL（推荐）

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### Windows PowerShell

```powershell
irm https://claude.ai/install.ps1 | iex
```

### Windows CMD

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

### Homebrew (macOS)

```bash
brew install --cask claude-code
```

### WinGet (Windows)

```powershell
winget install Anthropic.ClaudeCode
```

## 首次登录

安装完成后，进入任意项目目录：

```bash
cd your-project
claude
```

首次运行会提示你登录。你可以使用：

- **Claude Pro/Max/Teams/Enterprise** 订阅（推荐）
- **Claude Console** 账户（API 预付费）
- **第三方提供商**（Amazon Bedrock、Google Vertex AI 等）

## 熟悉界面

启动后你会看到欢迎界面，包含：

- 会话信息
- 最近对话
- 最新更新

### 常用命令

| 命令 | 说明 |
|-----|------|
| `/help` | 显示帮助信息 |
| `/clear` | 清除对话历史 |
| `exit` 或 `Ctrl+C` | 退出 Claude Code |

## 其他使用方式

除了终端，Claude Code 还支持：

- **VS Code 扩展**：在扩展商店搜索 "Claude Code"
- **桌面应用**：[下载地址](https://claude.ai/api/desktop)
- **Web 版**：[claude.ai/code](https://claude.ai/code)
- **JetBrains 插件**：支持 IntelliJ IDEA、PyCharm、WebStorm 等

## ✅ 今日练习

- [ ] 安装 Claude Code
- [ ] 在一个现有项目中启动 Claude Code
- [ ] 提问："这个项目是做什么的？"
- [ ] 提问："这个项目使用了什么技术栈？"
- [ ] 尝试 `/help` 和 `exit` 命令

## 📚 延伸阅读

- [Claude Code 官方 Quickstart](https://code.claude.com/docs/en/quickstart)
- [支持的账户类型](https://code.claude.com/docs/en/quickstart#step-2-log-in-to-your-account)

---

[下一天：基础命令 →](day2-commands.md)

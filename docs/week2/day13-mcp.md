# Day 13：MCP 与外部集成

> 🎯 **学习目标**：通过 MCP 连接外部服务

## 什么是 MCP

MCP (Model Context Protocol) 是让 Claude 连接外部工具和服务的协议：

- 类似插件系统
- 支持数据库、API、监控等
- 扩展 Claude 的能力边界

## 使用 gh CLI (GitHub)

最常用的集成是 GitHub CLI：

### 安装

```bash
# macOS
brew install gh

# 登录
gh auth login
```

### Claude 可以做的事

```
create a PR for my changes

check the CI status on PR #123

list open issues with the bug label

create an issue for this bug

review the comments on PR #456
```

## 配置 MCP Server

在 `.claude/settings.json` 中配置：

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```

## 常用 MCP 服务

| 服务 | 用途 |
|-----|------|
| GitHub | Issues、PR、代码审查 |
| Filesystem | 受控的文件访问 |
| Database | 数据库查询 |
| Slack | 工作流自动化 |
| Figma | 设计稿转代码 |

## gh CLI 实战

### 创建 Issue

```
create a GitHub issue titled "Fix login timeout bug" with the description of what we just discussed
```

### 创建 PR

```
push my changes and create a PR
```

### 检查 CI

```
check if the CI passed on this PR
```

### 查看评论

```
what did reviewers say about PR #123?
```

## 权限管理

使用 `/permissions` 管理 MCP 工具的权限：

```
/permissions
```

可以为特定工具设置：
- 总是允许
- 总是拒绝
- 每次询问

## 安全注意事项

1. **最小权限**：只连接需要的服务
2. **凭据管理**：使用环境变量或安全存储
3. **审计日志**：监控 MCP 工具的使用

## ✅ 今日练习

- [ ] 安装并配置 gh CLI
- [ ] 让 Claude 创建一个 GitHub Issue
- [ ] 让 Claude 创建一个 PR
- [ ] 探索其他 MCP 服务

## 📚 延伸阅读

- [MCP 官方文档](https://modelcontextprotocol.io)
- [可用的 MCP Servers](https://github.com/modelcontextprotocol/servers)

---

[← 上一天](day12-best-practices.md) | [下一天：综合项目 →](day14-project.md)

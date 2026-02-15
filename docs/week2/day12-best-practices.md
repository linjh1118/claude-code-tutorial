# Day 12：最佳实践

> 🎯 **学习目标**：掌握 Claude Code 的高效使用模式

## 1. Context 管理

Claude 的 Context Window 是有限资源，需要管理：

### 检查使用情况

```
/status
```

### 清除历史

```
/clear
```

### 技巧

- 复杂任务分多个会话完成
- 定期清理无用的对话历史
- 使用 SubAgent 隔离长任务
- 避免让 Claude 读取过大的文件

## 2. 具体化 Prompt

| ❌ 模糊 | ✅ 具体 |
|--------|--------|
| "给 foo.py 加测试" | "为 foo.py 写测试，覆盖用户登出的边界情况。避免使用 mock。" |
| "为什么 API 这么奇怪？" | "查看 ExecutionFactory 的 git 历史，总结它的 API 是怎么演变的" |
| "加一个日历组件" | "参考 HotDogWidget.php 的实现模式，创建一个日历组件，支持月份选择和年份翻页" |
| "修复登录 bug" | "用户报告 session 超时后登录失败。检查 src/auth/ 的 token 刷新逻辑，写一个复现问题的测试然后修复" |

## 3. 提供丰富内容

### 引用文件

使用 `@` 引用文件：

```
look at @src/auth.ts and explain the login flow
```

### 粘贴图片

直接粘贴截图或设计稿，Claude 可以看懂。

### 提供 URL

```
read the documentation at https://docs.example.com/api
```

### 管道输入

```bash
cat error.log | claude "explain this error"
```

## 4. 使用 Plan Mode

```
/plan
```

适用场景：

- 评估方案可行性
- 理解复杂代码
- 制定重构计划
- 风险评估

## 5. 迭代对话

### 追问更多细节

```
explain more about the token refresh logic
```

### 要求改进

```
this looks good but can you also handle the edge case where...
```

### 请求替代方案

```
what are other ways to implement this?
```

## 6. 安装 CLI 工具

Claude 可以使用命令行工具。推荐安装：

- `gh` - GitHub CLI
- `jq` - JSON 处理
- `ripgrep` - 快速搜索
- 项目相关的 CLI 工具

## 7. 提问代码库问题

像问同事一样问 Claude：

```
how does logging work?
how do I make a new API endpoint?
what's the purpose of this middleware?
```

## 8. 权限配置

减少频繁的权限确认：

### 白名单安全命令

```
/permissions
```

允许 `npm run lint`、`git status` 等安全命令。

### 沙箱模式

对于不信任的代码，使用沙箱隔离。

## ✅ 今日练习

- [ ] 练习编写 3 个"具体化"的 prompt
- [ ] 使用 Plan Mode 分析一个功能的实现方案
- [ ] 用 `@` 引用文件和图片增强 prompt
- [ ] 安装并使用 `gh` CLI

---

[← 上一天](day11-hooks.md) | [下一天：MCP 与外部集成 →](day13-mcp.md)

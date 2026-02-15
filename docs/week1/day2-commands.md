# Day 2：基础命令与代码探索

> 🎯 **学习目标**：掌握日常开发中最常用的命令

## 核心命令速查

| 命令 | 说明 | 示例 |
|-----|------|-----|
| `claude` | 启动交互模式 | `claude` |
| `claude "task"` | 执行一次性任务 | `claude "fix the build error"` |
| `claude -p "query"` | 查询后退出 | `claude -p "explain this function"` |
| `claude -c` | 继续最近对话 | `claude -c` |
| `claude -r` | 恢复之前的对话 | `claude -r` |
| `claude commit` | 生成 Git 提交 | `claude commit` |
| `/clear` | 清除对话历史 | 在对话中输入 |
| `/help` | 显示帮助 | 在对话中输入 |

## 代码探索

Claude Code 非常擅长帮你理解代码。就像问一个熟悉项目的同事：

### 理解项目结构

```
what does this project do?

explain the folder structure

where is the main entry point?

what technologies does this project use?
```

### 理解具体代码

```
what does async move { ... } do on line 134 of foo.rs?

why does this code call foo() instead of bar()?

what edge cases does CustomerOnboardingFlowImpl handle?

how does the authentication flow work?
```

### 理解 Claude Code 本身

```
what can Claude Code do?

how do I create custom skills in Claude Code?

can Claude Code work with Docker?
```

## 一次性任务 vs 交互模式

### 一次性任务

适合快速完成简单任务：

```bash
# 修复构建错误
claude "fix the build error"

# 查询代码
claude -p "explain the main function"
```

### 交互模式

适合复杂任务和持续对话：

```bash
claude
# 然后在对话中交互
```

## 继续之前的对话

```bash
# 继续最近的对话（当前目录）
claude -c

# 从列表中选择恢复
claude -r
```

## ✅ 今日练习

- [ ] 用 `claude -p` 快速查询一段代码的功能
- [ ] 用 `claude "task"` 执行一个简单任务
- [ ] 在交互模式中探索一个陌生项目的结构
- [ ] 让 Claude 解释一段你不理解的代码
- [ ] 使用 `claude -c` 继续之前的对话

## 💡 小技巧

1. **具体化问题**：比起"解释这段代码"，"解释这个函数如何处理空输入"更好
2. **提供上下文**：告诉 Claude 你在做什么，它能给出更准确的回答
3. **迭代对话**：如果回答不够清晰，追问更具体的问题

---

[← 上一天](day1-setup.md) | [下一天：文件编辑与 Git →](day3-git.md)

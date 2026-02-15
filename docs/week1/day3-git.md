# Day 3：文件编辑与 Git 操作

> 🎯 **学习目标**：让 Claude 修改代码并管理版本

## 文件编辑

Claude Code 可以直接编辑你的代码文件。只需用自然语言描述你想要的改动：

### 添加功能

```
add a hello world function to the main file

add input validation to the user registration form

implement a search feature for the product list
```

### 重构代码

```
refactor the authentication module to use async/await instead of callbacks

extract the validation logic into a separate utility function

convert this class component to a functional component with hooks
```

### 修复 Bug

```
there's a bug where users can submit empty forms - fix it

the login fails after session timeout, fix the token refresh logic

fix the race condition in the data fetching
```

## ⚠️ 重要：审查变更

Claude 在修改代码前会：

1. **显示 diff**：展示将要做的改动
2. **请求确认**：等你批准后才执行

**养成习惯**：仔细审查每个 diff，不要盲目接受！

## Git 操作

Claude Code 让 Git 操作变得对话化：

### 查看状态

```
what files have I changed?

show me the last 5 commits

what's the diff between main and this branch?
```

### 提交代码

```
commit my changes with a descriptive message

# 或使用快捷命令
claude commit
```

### 分支操作

```
create a new branch called feature/user-profile

switch to the develop branch

help me resolve merge conflicts
```

### 推送代码

```
push my changes to origin

create a pull request for this branch
```

## claude commit 命令

这是一个特别有用的快捷方式：

```bash
claude commit
```

Claude 会：
1. 分析你的改动
2. 生成有意义的 commit message
3. 显示预览并请求确认
4. 执行 commit

## ✅ 今日练习

- [ ] 让 Claude 在项目中添加一个简单功能
- [ ] 仔细审查 Claude 提出的代码变更
- [ ] 使用 `claude commit` 提交代码
- [ ] 让 Claude 创建一个新分支
- [ ] 查看 Claude 生成的 commit message 质量

## 💡 小技巧

1. **描述清楚范围**：告诉 Claude 改动应该在哪个文件或模块
2. **保持原子性**：一次只做一件事，便于审查和回滚
3. **先理解再改**：如果不确定影响范围，先让 Claude 解释代码

---

[← 上一天](day2-commands.md) | [下一天：CLAUDE.md 入门 →](day4-claude-md.md)

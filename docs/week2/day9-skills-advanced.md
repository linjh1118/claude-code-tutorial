# Day 9：Skills 高级特性

> 🎯 **学习目标**：掌握参数传递、动态上下文、工具限制

## 参数传递

使用 `$ARGUMENTS` 或 `$0`、`$1` 等接收参数：

```markdown
---
name: fix-issue
description: Fix a GitHub issue
disable-model-invocation: true
---

Fix GitHub issue $ARGUMENTS following our coding standards.

1. Use `gh issue view $ARGUMENTS` to get the issue details
2. Understand the problem
3. Implement the fix
4. Write tests
5. Create a commit
```

**调用方式**：
```
/fix-issue 1234
```

### 多参数

```markdown
---
name: migrate-component
description: Migrate a component from one framework to another
---

Migrate the $0 component from $1 to $2.
Preserve all existing behavior and tests.
```

**调用方式**：
```
/migrate-component SearchBar React Vue
# $0 = SearchBar, $1 = React, $2 = Vue
```

## 动态上下文注入

使用 `` `!command` `` 语法在 Skill 加载时执行命令：

```markdown
---
name: recent-changes
description: Review recent changes
---

Recent commits:
`!git log --oneline -10`

Changed files:
`!git diff --name-only HEAD~5`

Please review these changes for potential issues.
```

### 更多示例

```markdown
---
name: project-status
description: Show current project status
---

# Project Status

## Git Status
`!git status --short`

## Dependencies
`!cat package.json | jq '.dependencies'`

## Recent Activity
`!git log --oneline -5`
```

## 工具限制

使用 `allowed-tools` 限制 Skill 可用的工具：

```markdown
---
name: safe-reader
description: Read files without making changes
allowed-tools: Read, Grep, Glob
---

Explore the codebase safely. You can only read, not modify.
```

### 可用工具列表

- `Read` - 读取文件
- `Write` - 写入文件
- `Grep` - 搜索内容
- `Glob` - 匹配文件
- `Bash` - 执行命令
- ...

## 控制调用方式

### 仅手动调用

```markdown
---
name: deploy
description: Deploy to production
disable-model-invocation: true  # Claude 不会自动调用
---
```

### 仅 Claude 调用

```markdown
---
name: legacy-context
description: Context about legacy systems
user-invocable: false  # 不显示在 / 菜单
---
```

## 辅助文件

Skill 可以包含多个文件：

```
my-skill/
├── SKILL.md          # 主文件（必需）
├── reference.md      # 详细文档
├── examples.md       # 示例
└── scripts/
    └── helper.py     # 辅助脚本
```

在 SKILL.md 中引用：

```markdown
## Resources

- For API details, see [reference.md](reference.md)
- For examples, see [examples.md](examples.md)
```

## ✅ 今日练习

- [ ] 创建一个带参数的 Skill
- [ ] 创建一个使用动态上下文 (`!command`) 的 Skill
- [ ] 创建一个只读 Skill（限制工具）
- [ ] 创建一个带辅助文件的 Skill

---

[← 上一天](day8-skills.md) | [下一天：SubAgents →](day10-subagents.md)

# Day 8：Skills 系统

> 🎯 **学习目标**：创建和使用 Skills 扩展 Claude 能力

## 什么是 Skills

Skills 扩展 Claude 的知识和能力。它们：

- 遵循 [AgentSkills](https://agentskills.io) 开放标准
- 按需加载，不污染每次对话
- 可以被 Claude 自动应用，或通过 `/skill-name` 手动调用

## Skill 文件结构

```
.claude/skills/
└── api-conventions/
    └── SKILL.md
```

## 基础 SKILL.md 格式

```markdown
---
name: api-conventions
description: REST API design patterns for this codebase
---

When writing API endpoints:
- Use kebab-case for URL paths
- Use camelCase for JSON properties
- Always include pagination for list endpoints
- Version APIs in the URL path (/v1/, /v2/)
```

## 两种 Skill 类型

### Reference Skill（知识型）

提供知识和规范，Claude 自动判断何时应用：

```markdown
---
name: error-handling
description: Error handling patterns for this project
---

## Error Handling Guidelines

- Always use try-catch for async operations
- Log errors with context (user ID, request ID)
- Return standardized error responses
- Never expose internal errors to clients
```

### Task Skill（任务型）

定义可执行的工作流，通过 `/skill-name` 调用：

```markdown
---
name: deploy
description: Deploy the application to production
disable-model-invocation: true
---

Deploy the application:
1. Run the test suite
2. Build the application
3. Push to the deployment target
4. Verify deployment succeeded
```

## 使用 Skill

### 自动应用

Reference Skill 会被 Claude 自动应用。当你提问相关内容时，Claude 会加载对应的 Skill。

### 手动调用

```
/deploy
/fix-issue 1234
/code-review
```

## Skills 位置

| 位置 | 作用范围 |
|-----|---------|
| `~/.claude/skills/` | 所有项目 |
| `.claude/skills/` | 当前项目 |

## 创建你的第一个 Skill

### Step 1: 创建目录

```bash
mkdir -p .claude/skills/code-style
```

### Step 2: 创建 SKILL.md

```bash
cat > .claude/skills/code-style/SKILL.md << 'EOF'
---
name: code-style
description: Code style guidelines for this project
---

# Code Style

## Naming
- Use camelCase for variables and functions
- Use PascalCase for classes and types
- Use SCREAMING_SNAKE_CASE for constants

## Functions
- Keep functions under 30 lines
- Single responsibility principle
- Use descriptive names

## Comments
- Write why, not what
- Document public APIs
- Update comments when code changes
EOF
```

### Step 3: 测试

```
/code-style
```

或直接问代码风格相关的问题，看 Claude 是否应用了这个 Skill。

## ✅ 今日练习

- [ ] 创建一个 Reference Skill（如代码风格指南）
- [ ] 创建一个 Task Skill（如部署流程）
- [ ] 测试 `/skill-name` 调用
- [ ] 观察 Claude 何时自动应用 Skill

---

[← 第一周项目](../week1/day7-project.md) | [下一天：Skills 高级特性 →](day9-skills-advanced.md)

# Day 10：SubAgents

> 🎯 **学习目标**：使用 SubAgent 处理专门任务

## 什么是 SubAgent

SubAgent 是独立运行的专门代理：

- 独立的上下文（不污染主对话）
- 可以有专门的工具和模型配置
- 适合耗时任务或需要专业知识的审查

## 创建 SubAgent

在 `.claude/agents/` 目录创建 Markdown 文件：

```
.claude/agents/security-reviewer.md
```

```markdown
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob, Bash
model: opus
---

You are a senior security engineer. Review code for:
- Injection vulnerabilities (SQL, XSS, command injection)
- Authentication and authorization flaws
- Secrets or credentials in code
- Insecure data handling

Provide specific line references and suggested fixes.
```

## 使用 SubAgent

告诉 Claude 使用 SubAgent：

```
Use a subagent to review this code for security issues.
```

或直接指定：

```
Have the security-reviewer subagent check src/auth/
```

## SubAgent vs Skill

| 特性 | Skill | SubAgent |
|-----|-------|----------|
| 上下文 | 共享主对话 | 独立上下文 |
| 适用场景 | 知识/短任务 | 长任务/专业审查 |
| 工具 | 可限制 | 可限制 |
| 模型 | 继承主对话 | 可单独指定 |
| Context 污染 | 有 | 无 |

## SubAgent 示例

### 代码审查

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices
tools: Read, Grep, Glob
---

Review the code for:
- Code style consistency
- Performance issues
- Error handling
- Test coverage gaps

Provide actionable feedback with line references.
```

### 文档生成

```markdown
---
name: doc-writer
description: Generates documentation
tools: Read, Grep, Glob, Write
model: sonnet
---

Generate documentation for the specified code:
- Public API documentation
- Function signatures and parameters
- Usage examples
- Edge cases and gotchas
```

### 测试生成

```markdown
---
name: test-writer
description: Writes unit tests
tools: Read, Write, Bash
---

Write comprehensive unit tests:
- Cover happy path and edge cases
- Use the project's testing framework
- Mock external dependencies
- Aim for high coverage
```

## 配置选项

```markdown
---
name: my-agent
description: Description
tools: Read, Grep, Glob, Bash    # 允许的工具
model: opus                       # 使用的模型
---
```

## ✅ 今日练习

- [ ] 创建一个代码审查 SubAgent
- [ ] 创建一个文档生成 SubAgent
- [ ] 使用 SubAgent 审查一段代码
- [ ] 体验 SubAgent 与 Skill 的差异

---

[← 上一天](day9-skills-advanced.md) | [下一天：Hooks 自动化 →](day11-hooks.md)

# Day 4：CLAUDE.md 入门

> 🎯 **学习目标**：创建项目级别的 Claude 配置文件

## 什么是 CLAUDE.md

CLAUDE.md 是一个特殊的文件，Claude 会在每次对话开始时自动读取它。用它来：

- 定义代码风格规范
- 说明项目特定的命令
- 记录工作流规则
- 提供 Claude 无法从代码推断的上下文

## 文件位置

CLAUDE.md 可以放在多个位置，优先级从高到低：

| 位置 | 作用范围 |
|-----|---------|
| `~/.claude/CLAUDE.md` | 全局（所有项目） |
| `./CLAUDE.md` | 当前项目 |
| `./CLAUDE.local.md` | 当前项目（不提交到 Git） |
| 子目录 `./foo/CLAUDE.md` | 该子目录 |

## 基础示例

```markdown
# Code style
- Use ES modules (import/export) syntax, not CommonJS (require)
- Destructure imports when possible (eg. import { foo } from 'bar')
- Use TypeScript strict mode

# Workflow
- Be sure to typecheck when you're done making a series of code changes
- Prefer running single tests, and not the whole test suite, for performance
- Always run `npm run lint` before committing

# Testing
- Use Jest for unit tests
- Put tests in __tests__ folder next to the source file
- Mock external APIs, don't make real network calls in tests

# Project conventions
- Branch naming: feature/xxx, fix/xxx, chore/xxx
- Commit message format: type(scope): description
```

## 使用 /init 快速生成

Claude 可以分析你的项目并自动生成初始配置：

```
/init
```

这会创建一个基础的 CLAUDE.md，你可以在此基础上调整。

## 内容指南

### ✅ 应该包含

- Claude 无法从代码推断的规则
- 项目特定的 bash 命令
- 测试和 lint 指令
- 架构决策和约定
- 常见的坑和注意事项

### ❌ 不要包含

- 标准语言规范（Claude 已经知道）
- 每个文件的详细说明（太长会被忽略）
- 经常变化的信息
- 显而易见的实践（如"写干净的代码"）

## 引用其他文件

可以用 `@` 语法引用其他文件：

```markdown
See @README.md for project overview.
See @package.json for available npm commands.

# Additional Instructions
- Git workflow: @docs/git-instructions.md
```

## 保持简洁

CLAUDE.md 过长会导致指令被忽略。对于每一行，问自己：

> "如果删掉这条，Claude 会犯错吗？"

如果不会，就删掉。

## ✅ 今日练习

- [ ] 为你的项目创建 CLAUDE.md
- [ ] 添加至少 3 条项目规范
- [ ] 使用 `/init` 看看 Claude 建议什么
- [ ] 测试 Claude 是否遵循你的规范
- [ ] 尝试用 `@` 引用其他文件

## 💡 小技巧

1. **提交到 Git**：让团队共享配置
2. **定期更新**：发现问题时补充规则
3. **添加强调**：重要规则用 "IMPORTANT" 或 "YOU MUST" 强调

---

[← 上一天](day3-git.md) | [下一天：验证与调试 →](day5-verification.md)

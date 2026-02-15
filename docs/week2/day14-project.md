# Day 14：综合项目 - 个人项目模板

> 🎯 **学习目标**：综合运用第二周技能完成项目

## 项目目标

创建一个**个人项目模板**，包含完整的 Claude Code 配置。

## 项目要求

### 必须包含

1. **CLAUDE.md**：项目规范
2. **2+ Skills**：
   - 一个 Reference Skill (代码规范)
   - 一个 Task Skill (工作流)
3. **1 SubAgent**：代码审查或文档生成
4. **1+ Hooks**：自动化工作流

### 目录结构

```
my-project-template/
├── CLAUDE.md
├── .claude/
│   ├── settings.json          # Hooks 配置
│   ├── skills/
│   │   ├── code-style/
│   │   │   └── SKILL.md
│   │   └── deploy/
│   │       └── SKILL.md
│   └── agents/
│       └── code-reviewer.md
├── src/
│   └── ...
└── README.md
```

## Step by Step

### Step 1: 创建项目

```bash
mkdir my-project-template && cd my-project-template
git init
```

### Step 2: 创建 CLAUDE.md

```markdown
# My Project Template

## Code Style
- TypeScript strict mode
- ESLint + Prettier
- Functional components for React

## Workflow
- Run `npm run lint` before committing
- Write tests for new features
- Use conventional commits

## Testing
- Jest for unit tests
- React Testing Library for components
```

### Step 3: 创建 Skills

**Reference Skill** (`.claude/skills/code-style/SKILL.md`):

```markdown
---
name: code-style
description: Code style guidelines
---

# Code Style

- Use const by default, let when needed
- Prefer arrow functions
- Destructure props and imports
- Use TypeScript interfaces over types
```

**Task Skill** (`.claude/skills/deploy/SKILL.md`):

```markdown
---
name: deploy
description: Deploy to production
disable-model-invocation: true
---

Deploy to production:

1. Run tests: `npm test`
2. Build: `npm run build`
3. Deploy: `npm run deploy`
4. Verify: check the production URL
```

### Step 4: 创建 SubAgent

`.claude/agents/code-reviewer.md`:

```markdown
---
name: code-reviewer
description: Reviews code for quality
tools: Read, Grep, Glob
---

Review code for:
- Code style consistency
- Performance issues
- Error handling
- Test coverage

Provide actionable feedback.
```

### Step 5: 配置 Hooks

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostFileWrite": {
      "script": "eslint --fix $FILE && prettier --write $FILE"
    }
  }
}
```

### Step 6: 测试配置

```bash
claude
```

测试：
- CLAUDE.md 是否被读取
- `/code-style` 和 `/deploy` 是否可用
- SubAgent 是否正常工作
- Hooks 是否自动执行

## 交付物

1. **完整的配置文件**
2. **演示截图/录屏**
3. **学习总结**（500字）：
   - 遇到的挑战
   - 最有用的特性
   - 对未来项目的建议

## 评分标准

| 项目 | 分值 |
|-----|------|
| CLAUDE.md 质量 | 20% |
| Skills 设计 | 25% |
| SubAgent 功能 | 20% |
| Hooks 配置 | 15% |
| 学习总结 | 20% |

---

🎉 **恭喜完成 Claude Code 学习！**

接下来可以学习 [OpenClaw 教程](../../openclaw-tutorial/README.md) 进一步提升工作流效率。

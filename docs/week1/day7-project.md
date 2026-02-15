# Day 7：周末项目

> 🎯 **学习目标**：巩固第一周知识，完成一个完整任务

## 复习清单

在开始项目之前，确保你已掌握：

- [ ] 能熟练使用 `claude`、`claude -c`、`claude commit`
- [ ] 理解并能编写 CLAUDE.md
- [ ] 掌握"探索-计划-执行-验证"工作流
- [ ] 能提供明确的验证标准

## 选择项目

从以下三个项目中选择一个：

### 项目 A：CLI 工具

用 Claude 辅助创建一个命令行工具：

**示例需求**：
- 文件批量重命名工具
- TODO 列表管理器
- 简单的静态站点生成器

**验收标准**：
- 可以通过命令行调用
- 有 `--help` 选项
- 有基本的错误处理

### 项目 B：API 集成

让 Claude 帮你集成一个外部 API：

**示例需求**：
- 天气查询 API
- GitHub API 数据获取
- 新闻聚合 API

**验收标准**：
- 能成功调用 API
- 正确处理错误响应
- 有基本的数据格式化

### 项目 C：代码重构

用 Claude 重构一段旧代码：

**示例需求**：
- 将回调改为 async/await
- 提取公共逻辑到工具函数
- 改进错误处理

**验收标准**：
- 重构后测试通过
- 代码更清晰易读
- 功能保持不变

## 项目流程

### 1. 准备阶段

```bash
# 创建项目目录
mkdir week1-project && cd week1-project

# 初始化
git init
npm init -y  # 或其他语言的初始化

# 启动 Claude Code
claude
```

### 2. 创建 CLAUDE.md

```markdown
# Week 1 Project

## Project Description
[描述你的项目]

## Tech Stack
[列出技术栈]

## Code Style
- [你的代码规范]

## Testing
- [测试要求]
```

### 3. 四阶段开发

```
# 探索
what's the best approach to build [your project]?

# 计划
/plan
create a development plan for [your project]

# 执行
implement the [specific feature]

# 验证
test the implementation with [test cases]
```

### 4. 提交代码

```bash
claude commit
```

## 交付物

完成后，你应该有：

1. **完整的代码提交**：功能可以运行
2. **CLAUDE.md 文件**：记录项目规范
3. **学习总结**（300字）：
   - 遇到的挑战
   - Claude 帮助最大的地方
   - 改进建议

## 评分标准

| 项目 | 分值 |
|-----|------|
| 功能完整 | 40% |
| 代码质量 | 20% |
| CLAUDE.md 配置 | 20% |
| 学习总结 | 20% |

## 提交方式

将项目推送到你的 GitHub 仓库，并提交：

1. 仓库链接
2. 学习总结文档

---

🎉 **恭喜完成第一周学习！**

[← 上一天](day6-workflow.md) | [第二周：Skills 系统 →](../week2/day8-skills.md)

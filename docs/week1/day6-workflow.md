# Day 6：探索优先工作流

> 🎯 **学习目标**：掌握"先探索、再计划、后执行"的工作模式

## 四阶段工作流

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  1. 探索    │ ──▶ │  2. 计划    │ ──▶ │  3. 执行    │ ──▶ │  4. 验证    │
│  Explore    │     │   Plan      │     │  Implement  │     │   Verify    │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

让 Claude 直接跳到编码可能产出解决错误问题的代码。用这个四阶段流程来提高成功率。

## Phase 1: 探索 (Explore)

让 Claude 先理解现有代码和上下文：

```
analyze the auth module and explain how login works

look at how other widgets are implemented on the home page

examine the database schema for user-related tables

what patterns does this codebase use for error handling?
```

## Phase 2: 计划 (Plan)

使用 Plan Mode 只分析不执行：

```
/plan
```

或在提示中明确：

```
plan how you would implement user profile editing.
don't write code yet, just outline the approach.
```

计划应该包括：
- 需要修改的文件
- 大致的实现步骤
- 潜在的风险和边界情况

## Phase 3: 执行 (Implement)

审查计划后，让 Claude 执行：

```
the plan looks good. implement it.
```

或更具体：

```
implement the user profile editing feature following the plan.
start with the backend API.
```

## Phase 4: 验证 (Verify)

确保代码正确工作：

```
run the tests and fix any failures

verify the feature works by testing these scenarios: ...

check that existing functionality is not broken
```

## Plan Mode 详解

```
/plan
```

进入 Plan Mode 后，Claude 会：

- ✅ 分析代码
- ✅ 提出方案
- ❌ 不修改文件
- ❌ 不执行命令

适用场景：

- 评估方案可行性
- 理解复杂代码
- 制定重构计划
- 风险评估

## 实战示例

### 任务：添加用户头像上传功能

```
# Phase 1: 探索
how does file upload work in this project?
look at existing upload functionality if any.

# Phase 2: 计划 (Plan Mode)
/plan
plan how to add user avatar upload.
consider: file size limits, image formats, storage location.

# Phase 3: 执行
implement the avatar upload feature following the plan.

# Phase 4: 验证
test uploading different file types and sizes.
verify the avatar displays correctly in the user profile.
```

## ✅ 今日练习

- [ ] 选择一个功能需求，完整走一遍四阶段流程
- [ ] 使用 `/plan` 进入 Plan Mode
- [ ] 记录每个阶段 Claude 的输出质量差异
- [ ] 对比直接执行 vs 先规划的效果

---

[← 上一天](day5-verification.md) | [下一天：周末项目 →](day7-project.md)

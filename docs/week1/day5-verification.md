# Day 5：验证与调试工作流

> 🎯 **学习目标**：让 Claude 自我验证代码质量

## 核心原则

> **Claude 在能够验证自己工作时表现显著更好**

没有明确的成功标准，Claude 可能产出"看起来对"但实际不工作的代码。你成为唯一的反馈循环，每个错误都需要你的关注。

## 提供验证标准

| 场景 | ❌ 模糊 | ✅ 明确 |
|-----|--------|--------|
| 函数实现 | "实现一个验证邮箱的函数" | "写一个 validateEmail 函数。测试用例：test@example.com 返回 true，invalid 返回 false。实现后运行测试" |
| UI 修改 | "让 dashboard 更好看" | "[粘贴截图] 实现这个设计。完成后截图对比原图，列出差异并修复" |
| Bug 修复 | "构建失败了" | "构建报错 [粘贴错误]。修复它并验证构建成功。解决根因，不要抑制错误" |

## 调试工作流

### Step 1: 描述问题

```
users report that login fails after session timeout
```

### Step 2: 定位范围

```
check the auth flow in src/auth/, especially token refresh
```

### Step 3: 提供验证方式

```
write a failing test that reproduces the issue, then fix it
```

### 完整示例

```
Users report that login fails after session timeout.
Check the auth flow in src/auth/, especially token refresh.
Write a failing test that reproduces the issue, then fix it.
Run the test suite to verify the fix doesn't break other things.
```

## 可验证的任务类型

### 有测试的功能

```
implement the calculateDiscount function.
test cases:
- calculateDiscount(100, 10) should return 90
- calculateDiscount(50, 100) should return 0 (not negative)
- calculateDiscount(100, 0) should return 100
run the tests after implementing.
```

### UI 变更

```
[paste screenshot of design]
implement this login form design.
take a screenshot when done and compare to the original.
list any differences and fix them.
```

### 代码重构

```
refactor UserService to use async/await.
the existing tests should still pass after refactoring.
run npm test to verify.
```

## 投资验证基础设施

让验证更容易：

- 写好的测试套件
- 配置好的 linter
- 类型检查（TypeScript）
- 可复现的开发环境

## ✅ 今日练习

- [ ] 找一个项目中的 Bug，用"问题+验证"的方式让 Claude 修复
- [ ] 让 Claude 实现一个功能，并提供明确的测试用例
- [ ] 对比有/无验证标准时 Claude 的输出质量
- [ ] 在 CLAUDE.md 中添加验证相关的规则

---

[← 上一天](day4-claude-md.md) | [下一天：探索优先工作流 →](day6-workflow.md)

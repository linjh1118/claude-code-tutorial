# Day 11：Hooks 自动化

> 🎯 **学习目标**：使用 Hooks 在特定时机自动执行脚本

## 什么是 Hooks

Hooks 在 Claude 工作流的特定点自动运行脚本：

- **与 CLAUDE.md 不同**：Hooks 是强制执行的，不是建议
- **类似 Git Hooks**：在特定事件触发时运行

## Hook 类型

| Hook | 触发时机 |
|-----|---------|
| `PostFileWrite` | 文件写入后 |
| `PostBashExec` | 命令执行后 |
| `PreUserPrompt` | 用户输入前 |

## 配置方式

### 方法 1：让 Claude 帮你写

```
Write a hook that runs eslint after every file edit
```

### 方法 2：使用交互式配置

```
/hooks
```

### 方法 3：手动编辑配置

编辑 `.claude/settings.json`：

```json
{
  "hooks": {
    "PostFileWrite": {
      "script": "npm run lint:fix -- $FILE"
    }
  }
}
```

## 实用 Hook 示例

### 自动格式化

```
Write a hook that runs prettier after every file write
```

生成的配置：

```json
{
  "hooks": {
    "PostFileWrite": {
      "script": "prettier --write $FILE"
    }
  }
}
```

### 自动 Lint

```json
{
  "hooks": {
    "PostFileWrite": {
      "script": "eslint --fix $FILE"
    }
  }
}
```

### 阻止特定操作

```
Write a hook that blocks writes to the migrations folder
```

### TypeScript 类型检查

```json
{
  "hooks": {
    "PostFileWrite": {
      "script": "tsc --noEmit"
    }
  }
}
```

## 变量

Hooks 支持的变量：

- `$FILE` - 相关文件路径
- `$COMMAND` - 执行的命令（PostBashExec）

## 条件执行

可以在脚本中添加条件：

```json
{
  "hooks": {
    "PostFileWrite": {
      "script": "if [[ $FILE == *.ts ]]; then tsc --noEmit; fi"
    }
  }
}
```

## Hooks vs CLAUDE.md 指令

| 特性 | Hooks | CLAUDE.md |
|-----|-------|-----------|
| 执行保证 | ✅ 强制 | ❌ 建议 |
| 灵活性 | 固定脚本 | 自然语言 |
| 适用场景 | 必须执行的检查 | 指导性规则 |

## 最佳实践

1. **只 Hook 快速操作**：长时间脚本会影响体验
2. **失败处理**：考虑脚本失败时的行为
3. **与 CLAUDE.md 配合**：Hook 做强制检查，CLAUDE.md 做指导

## ✅ 今日练习

- [ ] 配置一个代码格式化 Hook
- [ ] 配置一个 lint Hook
- [ ] 配置一个阻止特定操作的 Hook
- [ ] 使用 `/hooks` 交互式配置

---

[← 上一天](day10-subagents.md) | [下一天：最佳实践 →](day12-best-practices.md)

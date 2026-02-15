---
name: fix-issue
description: Fix a GitHub issue by number
disable-model-invocation: true
argument-hint: "[issue-number]"
---

# Fix GitHub Issue

Fix issue #$ARGUMENTS following this workflow:

## 1. Understand the Issue

```bash
gh issue view $ARGUMENTS
```

Read the issue description, comments, and any linked resources.

## 2. Locate Relevant Code

Search for files related to the issue:
- Check mentioned file paths
- Search for relevant keywords
- Look at related components

## 3. Implement the Fix

- Follow the project's code style
- Write minimal, focused changes
- Consider edge cases

## 4. Write Tests

- Add tests that would have caught this bug
- Ensure existing tests pass

## 5. Verify

```bash
npm test
npm run lint
```

## 6. Commit and Create PR

```bash
git checkout -b fix/issue-$ARGUMENTS
git add .
git commit -m "fix: [description] (closes #$ARGUMENTS)"
git push -u origin fix/issue-$ARGUMENTS
gh pr create --fill
```

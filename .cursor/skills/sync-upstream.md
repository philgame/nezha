# Skill: 同步上游项目修改

## 触发场景

当用户要求同步上游仓库的最新修改、合并上游更新、或 rebase 到上游最新版本时使用此 skill。

## 前置信息

- 上游仓库地址：`https://github.com/hanshuaikang/nezha.git`
- 上游 remote 名称：`upstream`
- 本仓库默认分支：`main`
- 上游默认分支：`main`

## 操作步骤

### 1. 确认 upstream remote 已配置

```bash
# 查看当前 remote
git remote -v

# 如果没有 upstream，添加它
git remote add upstream https://github.com/hanshuaikang/nezha.git
```

### 2. 拉取上游最新代码

```bash
git fetch upstream main
```

### 3. 查看上游变更概览

在合并之前，先了解上游改了什么：

```bash
# 查看上游有多少新提交
git log --oneline main..upstream/main

# 查看涉及哪些文件
git diff --stat main...upstream/main

# 重点关注可能冲突的文件（本仓库改动过的文件）
git diff --name-only main...upstream/main
```

### 4. 创建同步分支

**不要直接在 main 上操作**，创建专门的同步分支：

```bash
git checkout main
git pull origin main
git checkout -b sync/upstream-YYYY-MM-DD
```

### 5. 合并上游代码

优先使用 merge（而非 rebase），保留完整的 fork 历史：

```bash
git merge upstream/main
```

### 6. 处理冲突

如果出现冲突，按以下优先级处理：

1. **AGENTS.md** — 保留本仓库版本（上游不存在此文件或内容不同）
2. **本仓库新增的独立文件** — 保留本仓库版本
3. **配置文件**（`package.json`、`Cargo.toml`）— 通常接受上游版本，然后在末尾重新追加我们的改动
4. **核心源码文件** — 优先接受上游版本，然后检查我们的改动是否需要重新应用

对于每个冲突文件：

```bash
# 查看冲突详情
git diff --name-only --diff-filter=U

# 如果某个文件应完全接受上游版本
git checkout --theirs <file>

# 如果某个文件应保留本仓库版本
git checkout --ours <file>

# 手动解决后标记为已解决
git add <file>
```

### 7. 验证合并结果

合并完成后，必须验证项目仍能正常工作：

```bash
pnpm install          # 依赖可能有变化
pnpm lint             # 检查代码规范
pnpm test             # 运行测试
pnpm build            # 确认构建成功
cd src-tauri && cargo check  # 确认 Rust 后端编译正常
```

### 8. 提交并推送

```bash
git commit -m "merge: sync upstream $(date +%Y-%m-%d)"  # 如果有冲突解决
git push -u origin sync/upstream-YYYY-MM-DD
```

### 9. 创建 PR 合并到 main

使用 ManagePullRequest 工具创建 PR：
- 标题：`merge: sync upstream YYYY-MM-DD`
- base_branch: `main`
- 在 PR body 中列出上游主要变更和冲突解决说明

## 注意事项

- **绝对不要 force push 到 main 分支**
- 如果上游有大量破坏性变更（重构/重命名），先告知用户评估影响再操作
- 同步完成后检查 `pnpm-lock.yaml` 和 `Cargo.lock` 是否有变化，有的话一并提交
- 如果上游新增了依赖，`pnpm install` 会自动处理；如果删除了依赖，确认我们没有使用它
- 合并后如果我们的自定义改动被覆盖，需要重新应用（参考 git log 中我们的历史提交）

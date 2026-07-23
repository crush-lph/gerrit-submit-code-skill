# 推送前同步当前分支设计

## 目标

在 Gerrit 真实推送前同步当前本地分支对应的远端分支。只有同步成功且仓库不处于冲突状态时，才允许继续 dry-run 和真实 push。

## 流程

1. 完成本地 commit、必需检查和 Change-Id 验证。
2. 确认工作区与暂存区干净；存在未提交改动时停止，不自动 stash。
3. 使用已确认的 Gerrit remote 和当前分支执行：

   ```bash
   git pull --rebase <remote> <current-branch>
   ```

4. rebase 成功后重新检查仓库状态、待上传提交范围、diff 和所有 Change-Id。因为 rebase 可能改变 commit hash，后续风险提示必须使用新的 hash。
5. 仅在没有未合并路径、rebase 已结束且复验通过时，继续 Gerrit push dry-run、release 确认和真实 push。

## 冲突处理

如果 pull/rebase 失败或产生冲突，立即停止，不执行 dry-run 或真实 push。向用户报告失败命令、核心错误和冲突文件：

```bash
git status --short --branch
git diff --name-only --diff-filter=U
```

给出两条明确建议，但不代替用户选择或自动修改冲突：

- 继续：人工解决冲突后执行 `git add -- <resolved-paths>` 和 `git rebase --continue`；重复直到 rebase 完成，再重新运行上传前验证。
- 放弃：执行 `git rebase --abort`，恢复到同步前状态，再与项目研发人员确认处理方案。

如果失败并非内容冲突（例如认证、网络、远端分支不存在），保留原始错误并针对原因给出建议；不得把它描述为冲突，也不得继续推送。

## 验收场景

- 远端无新增提交：rebase 成功，复验后进入现有 push 流程。
- 远端有可自动整合的提交：rebase 成功，使用更新后的 commit hash 和提交范围进入 push 流程。
- 发生内容冲突：停止所有 push 步骤，列出冲突文件并提供继续或中止 rebase 的命令。
- 工作区不干净：同步前停止，不自动 stash。
- 网络、认证或远端分支错误：停止并报告对应错误，不误报为冲突。

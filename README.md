# Gerrit Submit Code Skill

在 Codex 中使用 `$gerrit-submit-code` 提交代码到 Gerrit、更新已有评审，或为功能分支创建合入生产 `release` 的评审。

**分支规则**：默认提交到与当前本地分支同名的远端分支。这里的“强推”指携带 `%submit`，请求 Gerrit 在条件满足时立即提交。技能不会使用 Git 的 `--force` 覆盖远端历史。只有分支名恰好为 `release` 时禁止强推，该分支始终只向 `refs/for/release` 上传普通评审。其他分支（含 `release/*`）默认可强推，也可明确要求只发评审。

## 能做什么

| 场景 | 技能会怎么处理 |
| --- | --- |
| 提交当前改动 | 检查差异、暂存区和待上传提交，只暂存本次要提交的内容。已有本地提交时可直接上传，避免重复创建提交。 |
| 准备 Gerrit 提交 | 检查 `commit-msg` hook，缺失时从当前 Gerrit 实例安装，验证提交中的 `Change-Id`。按项目要求运行检查，上传前同步分支并执行 dry-run。 |
| 新建或更新评审 | 可以只发普通评审、上传 WIP 或标记为 ready，也可指定 reviewer、CC 和 topic。更新已有评审时保留原 `Change-Id`，生成同一评审的新 Patch Set。 |
| 合入生产 `release` | 先把最新 `origin/release` 合入功能分支，遇到冲突时列出文件，由你选择助手处理或手动处理。随后用 `%submit` 更新功能分支并核实远端版本，再从最新 `origin/release` 用 `--no-ff` 合入该版本，上传普通评审。详见[完整合并流程](skills/gerrit-submit-code/references/merge-to-release.md)。 |

上传后会给出评审链接、目标分支、提交哈希和检查结果。合入生产时返回的是 **release 合并提交的评审链接**，该提交仍需评审。

## 常用调用示例

在项目的 Codex 对话框中任选一条输入。分支名、邮箱和 topic 按实际情况替换。

**提交当前分支**（非 `release` 分支默认带 `%submit`）

```text
$gerrit-submit-code 提交当前分支的代码
```

**只发普通评审，并指定评审人**

```text
$gerrit-submit-code 把当前改动上传为普通评审，不带 %submit，请 dev@example.com 评审，topic 设为 canvas-history
```

**上传未完成的工作**

```text
$gerrit-submit-code 把当前改动上传为 WIP 评审
```

**更新已有评审**（在对应提交上修改后调用）

```text
$gerrit-submit-code 把这次修改更新到原评审，保留 Change-Id，上传新的 Patch Set，只评审不带 %submit
```

**把功能分支合入生产**

```text
$gerrit-submit-code 把 feat/lph/1208 合入 release，上传普通评审并返回 release 合并提交的评审链接
```

## 快速安装

在 Codex 中输入以下安装指令。

```text
使用 $skill-installer 从
https://github.com/crush-lph/gerrit-submit-code-skill/tree/main/skills/gerrit-submit-code
安装，下载方式使用 git
```

也可以直接运行 Codex 自带的安装器：

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo crush-lph/gerrit-submit-code-skill \
  --path skills/gerrit-submit-code \
  --method git
```

如果新安装的 Skill 没有出现，请重启 Codex。

## 项目内共享

如果只在单个项目或团队仓库中使用，可把 `skills/gerrit-submit-code` 复制到项目的 `.agents/skills/gerrit-submit-code`，然后随项目代码一起提交。

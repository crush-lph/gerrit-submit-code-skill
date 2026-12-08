# 将功能分支合入 release

以下以 Gerrit remote `origin`、当前功能分支 `feat/lph/1208` 为例。替换为实际 remote 和功能分支。每一步成功后再继续。两次合并的方向不同，只有第一次更新功能分支时使用 `%submit`。

### 1. 在功能分支合入最新 release

记录当前具名功能分支，确认工作区和暂存区干净、没有进行中的 Git 操作，并按主流程检查 Change-Id hook 和项目门禁。先同步同名远端功能分支，再合入生产基线。先同步可避免之后 rebase 改写刚创建的合并提交。

```bash
git switch feat/lph/1208
git pull --rebase origin feat/lph/1208
git fetch origin
git merge --no-edit origin/release
```

任一次同步或合并遇到冲突，立即暂停，运行 `git diff --name-only --diff-filter=U` 并列出文件，让用户选择“由助手自动处理”或“我手动处理”。选择自动处理后，按双方改动意图解决并只暂存已解决的路径。选择手动处理时保留现场，等用户通知。复查解决结果和当前 Git 状态，如操作仍在进行，执行对应的 `git rebase --continue` 或 `git merge --continue`。确认操作结束、未合并路径为空并通过项目检查后再推送。未经选择不得自行解决或中止操作。

### 2. 更新远端功能分支

核对当前分支和推送目标都是同一个功能分支。检查待上传提交、Change-Id 和项目门禁。远端功能分支尚未包含本地结果时，执行：

```bash
git push --dry-run origin 'HEAD:refs/for/feat/lph/1208%submit'
git push origin 'HEAD:refs/for/feat/lph/1208%submit'
```

重新执行 `git fetch origin`。确认远端功能分支已包含要集成的版本，再进入下一步。若 Gerrit 只创建了待审变更，停止并报告状态。若 Gerrit 改写了提交，先核对远端提交内容和树，再以核实过的远端版本作为合并来源。若有意外新增改动，不要一并带入。若 `origin/release` 已前进且功能分支尚未包含新基线，回到第一步合入新基线。功能改动已全部合入生产时，报告无需重复创建评审。

### 3. 从最新 origin/release 创建合并提交

从已核实的 `origin/release` 新建本地临时分支，选用未占用的名称。它只用于生成评审提交，不需要远端同名分支，也不执行普通上传流程的 `pull --rebase`。当本地功能分支仍指向已核实的功能版本时，执行：

```bash
git switch -c review/lph-1208-release origin/release
git merge feat/lph/1208 --no-ff --no-edit
git show -s --format='%H %P%n%B' HEAD
git diff --check HEAD^1 HEAD
git diff --stat HEAD^1 HEAD
```

如使用已核实的远端功能版本，把 merge 的来源换成该版本。核对 HEAD 恰有两个父提交，第一父为此次使用的 `origin/release`，第二父为已核实的功能提交。核对相对第一父的改动、merge commit 自己的 Change-Id 和项目门禁。若出现冲突或基线变动，先处理原因，不要在评审提交中夹带额外修改。

### 4. 上传普通评审并返回链接

明确指定生产目标，预演与真实推送使用相同的 refspec，均不带任何 submit 选项：

```bash
git push --dry-run origin HEAD:refs/for/release
git push origin HEAD:refs/for/release
```

从 Gerrit 输出返回 **release 合并提交的评审链接**。如输出没有链接，按项目、目标分支 `release` 和合并提交的 Change-Id 查询并核实。仅报告实际状态，普通评审上传成功后仍需等待评审。不要返回功能分支的链接代替 release 评审，也不要代为提交评审或改推生产分支。

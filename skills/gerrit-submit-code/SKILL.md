---
name: gerrit-submit-code
description: 当需要提交本地改动，或向 Gerrit Code Review 上传新的变更、更新已有 Patch Set 时使用，尤其适用于涉及 %submit、Change-Id、commit-msg hook、refs/for、topic、reviewer、CC 或 WIP 状态的场景。
---

# Gerrit 代码提交

## 概述

先检查，再保留预期的提交历史，最后只把已确认的改动上传到 Gerrit。每次评审上传都必须携带 `%submit` refspec 后缀。默认把当前分支作为 Gerrit 目标分支；上传到 `release` 或 `release/*` 前必须进行二次确认。

## 工作流程

### 1. 在不改变状态的前提下检查

在暂存、amend、rebase、commit 或 push 之前，先执行只读检查：

```bash
git rev-parse --show-toplevel
git branch --show-current
git status --short --branch
git remote -v
git branch -vv
git diff --check
git diff --stat
git diff --cached --check
git diff --cached --stat
git ls-files --others --exclude-standard
```

阅读仓库说明，确定项目明确要求的格式化、lint 和测试命令。默认不执行完整构建；仅当用户明确要求，或 `AGENTS.md`、`CONTRIBUTING`、项目提交规范等仓库文档明确规定提交或上传前必须构建时才执行。仅仅存在 `build` script、构建配置或常用构建命令，不代表构建是强制步骤。检查 diff 中是否包含密钥、生成文件、无关改动或大型二进制文件。禁止为图方便而使用 `git add .`、自动 stash、`git clean`、破坏性 reset 或强制推送。

先把 `git branch --show-current` 返回的非空原始结果记录为 `<current-branch>`。如果 HEAD 处于 detached 状态且结果为空，立即停止上传流程，并要求用户先创建或检出一个具名本地分支，再重新运行上传检查。仅提供 `<target>` 不能提供 `<current-branch>`，禁止用 `<target>` 替代 `<current-branch>` 后继续同步。

按以下规则确定 Gerrit `<target>`：

1. 如果用户明确指定目标分支，使用该分支作为 `<target>`。
2. 否则，使用已确认的 `<current-branch>` 作为 `<target>`。

不要用当前分支的 upstream 合并分支、仓库默认分支、`main` 或 `master` 替换当前分支。根据仓库配置确定 Gerrit remote；只有在 remote 仍有歧义时才停止并询问。网络访问获准后 fetch 目标分支，然后检查准确的待上传提交范围：

```bash
git log --oneline --decorate <remote>/<target>..HEAD
git diff --stat <remote>/<target>...HEAD
git log --format='%h %s%n%(trailers:key=Change-Id)' <remote>/<target>..HEAD
```

如果提交范围为空但工作区存在改动，说明需要创建新提交。如果已经存在本地提交，则应上传它们或更新 Patch Set；除非用户明确需要，否则不要额外创建提交。

### 2. 检测并安装 Change-Id hook

在执行任何 `git commit` 或 `git commit --amend` 前，先解析 Git 实际使用的 hook 路径；该命令会遵循 `core.hooksPath`：

```bash
hook_path="$(git rev-parse --git-path hooks/commit-msg)"
git config --get core.hooksPath
printf '%s\n' "$hook_path"
test -s "$hook_path" && test -x "$hook_path"
```

只有当最后一条检测成功时，才能把 hook 视为已安装。文件存在但不可执行时，先检查其来源和内容；确认它是当前 Gerrit 实例提供的 `commit-msg` hook 后执行 `chmod u+x "$hook_path"`。文件缺失、为空或来源不可信时，从当前仓库配置的 Gerrit 实例重新安装。

先运行 `git remote get-url <remote>`，从已确认的 Gerrit remote 获取服务器信息。禁止从搜索结果、无关主机或猜测的地址下载 hook。如果无法从 remote 和仓库文档唯一确定 Gerrit host、SSH user/port 或 HTTPS base URL，停止并向用户询问。

创建 hook 目录和临时文件，避免下载失败时留下不完整 hook：

```bash
hook_dir="$(dirname "$hook_path")"
mkdir -p "$hook_dir"
hook_tmp="$(mktemp "${TMPDIR:-/tmp}/gerrit-commit-msg.XXXXXX")"
```

如果 Gerrit remote 使用 SSH，使用该 remote 的真实 user、host 和 port 执行官方安装方式：

```bash
scp -p -P <ssh-port> <ssh-user>@<gerrit-host>:hooks/commit-msg "$hook_tmp"
```

如果 Gerrit remote 使用 HTTPS，使用同一 Gerrit 实例的 base URL：

```bash
curl --fail --location --silent --show-error \
  '<gerrit-base-url>/tools/hooks/commit-msg' \
  --output "$hook_tmp"
```

下载成功后先验证临时文件，再安装到解析出的实际 hook 路径：

```bash
test -s "$hook_tmp"
sh -n "$hook_tmp"
chmod u+x "$hook_tmp"
mv "$hook_tmp" "$hook_path"
test -s "$hook_path"
test -x "$hook_path"
sh -n "$hook_path"
```

任一步骤失败都停止提交并报告完整错误；不要继续 commit，也不要把空文件或下载错误页当作 hook。安装成功后再创建新提交。提交后运行：

```bash
git log -1 --format='%B'
git log -1 --format='%B' | grep -Ec '^Change-Id: I[0-9a-fA-F]{40}$'
```

计数必须恰好为 `1`。不要手工添加或编造 `Change-Id`。

更新已有 Gerrit 评审时必须保留原 `Change-Id`，Gerrit 依靠它把新提交识别为新的 Patch Set。禁止手工编造或替换 `Change-Id`。

安装 hook 不会追溯修改已有提交。如果只有 `HEAD` 缺少 `Change-Id`，安装并验证 hook 后，先说明 amend 会改变 commit hash，并获得明确批准，再执行 `git commit --amend --no-edit` 和上述计数检查。如果多个提交需要修复，先列出这些提交，并在 interactive rebase 或任何其他历史改写操作前获得明确批准。

### 3. 准备并验证提交

仅使用 `git add --patch` 或 `git add -- <paths>` 暂存已确认的路径。提交前展示 `git diff --cached --check` 和 `git diff --cached`。遵循仓库的提交消息规范，使用简洁的祈使语气标题；不要添加伪造的 trailer。

上传前运行仓库明确要求的检查，但不要自行追加完整构建。commit 或 amend 后验证：

```bash
git status --short --branch
git show --stat --check HEAD
git log -1 --format='%B'
git log --oneline <remote>/<target>..HEAD
git diff --check <remote>/<target>...HEAD
```

如果必需的格式化、lint、测试或构建检查失败，保存命令和完整错误，并判断失败是否由本次改动引入。错误出现在未改文件中本身不足以证明无关；至少还要有证据表明错误早于本次改动，或能在未应用本次改动的隔离基线中复现。

- 有证据证明是与本次改动无关的既有错误：醒目标记风险，但不要阻止创建本地 commit。真实 push 前展示失败命令、核心错误和无关性证据，并要求用户明确确认“接受既有检查失败风险并继续上传”。
- 无法证明无关，或错误可能由本次改动引入：停止 commit 和 push，先修复或等待用户改变任务范围。
- 目标为 `release` 或 `release/*`：可以把检查失败风险确认和 release 二次确认合并为一次，但确认文案必须同时包含两类风险。

### 4. 上传到 Gerrit

#### 上传前同步当前分支

先确认当前分支非空、工作区和暂存区干净，并且没有正在进行的 merge、rebase、cherry-pick 或 revert。已经在进行 merge、rebase、cherry-pick 或 revert 时，立即停止并报告，禁止开始同步。存在未提交改动时停止并请用户先处理；禁止自动 stash。

在任何 Gerrit push dry-run 或真实 push 前，使用已确认的 Gerrit remote 同步当前分支：

```bash
git pull --rebase <remote> <current-branch>
```

同步失败时禁止继续 push。使用 `git status --short --branch` 和 `git diff --name-only --diff-filter=U` 判断是否为内容冲突。

发生内容冲突时，停止所有 push 命令，列出 `git diff --name-only --diff-filter=U` 报告的冲突路径，并向用户说明以下选择：

- 继续 rebase：解决冲突后执行 `git add -- <resolved-paths>` 和 `git rebase --continue`，重复直到完成。
- 放弃同步：执行 `git rebase --abort`，恢复同步前状态。

未经用户明确指示，代理不得选择其中任一方案、编辑冲突标记、暂存解决结果、继续 rebase 或 abort。网络、认证或缺少分支等失败不是内容冲突：保留并报告原始错误及相应的修复建议，不得将它们称为冲突或建议冲突处理命令。

- 认证失败：保留原始认证错误，提示用户检查 Gerrit 凭据、SSH key 或 HTTPS token 及其权限；认证修复前停止。
- 网络失败：保留原始网络错误，提示用户检查网络连通性、VPN、DNS 和 Gerrit 服务可用性；网络恢复前停止。
- 缺少远程分支：保留原始分支不存在错误，提示用户确认 `<current-branch>`、remote 和该分支是否已发布；在用户提供正确分支或 remote 前停止。

`git pull --rebase` 成功后，重新计算待上传范围并验证：

```bash
git status --short --branch
git log --oneline <remote>/<target>..HEAD
git diff --check <remote>/<target>...HEAD
git log --format='%h %s%n%(trailers:key=Change-Id)' <remote>/<target>..HEAD
git diff --name-only --diff-filter=U
```

只有没有未合并路径、没有正在进行的 rebase，且每个待上传提交恰好有一个有效的 `Change-Id` 后，才能继续 dry-run。rebase 会改变 commit hash；后续所有确认文案必须使用重新计算的 hash。

先预演准确的 refspec。`%submit` 可能在满足 Gerrit submit requirements 时立即提交变更：

```bash
git push --dry-run <remote> 'HEAD:refs/for/<target>%submit'
```

如果 `<target>` 恰好是 `release` 或以 `release/` 开头，在 dry-run 后停止。无论能否判断用户是否为研发成员，都必须使用醒目的风险提示，至少包含以下内容：

> ⚠️ **线上分支推送风险**
>
> 当前准备向 `<target>` 上传 `<commit-hashes>`，最终命令为 `<final-push-command>`。
>
> 该命令携带 `%submit`；一旦满足 Gerrit submit requirements，变更可能立即合入线上 release 分支，而不只是创建普通评审。
>
> **如果你不是项目研发成员，请联系项目研发人员帮助处理；不建议直接向线上分支推送代码。**

展示准确的目标分支、待上传 commit hash 和最终 push 命令后，请求一次新的明确确认。要求用户回复完整文案“我已知悉风险，确认向 `<target>` 上传并允许 `%submit`”，其中 `<target>` 替换为准确的目标分支；例如目标为 `release` 时，确认文案必须是“我已知悉风险，确认向 release 上传并允许 %submit”。用户之前说过的“提交”“继续”或“不要再问”等指令不算本次二次确认。在此确认关卡获得用户同意前，禁止执行真实 push。

如果用户明确表示自己不是项目研发成员，优先建议停止操作并联系项目研发人员协助。只有用户在看到上述风险提示后再次明确表示理解风险并要求继续，才能执行真实 push。

对于其他目标分支，所有检查和 dry-run 成功后，用户的提交请求即授权执行真实 push；不要再额外询问目标分支。然后上传：

```bash
git push <remote> 'HEAD:refs/for/<target>%submit'
```

优先使用 Git push options 添加元数据，并且只添加用户要求或项目规定的选项：

```bash
git push <remote> 'HEAD:refs/for/<target>%submit' \
  -o topic=<topic> \
  -o reviewer=<reviewer-email> \
  -o cc=<cc-email> \
  -o wip
```

需要把 WIP 变更标记为就绪时使用 `-o ready`。强制要求的 `%submit` 表达立即提交意图，因此禁止与 `-o wip` 组合；说明两者冲突，并询问用户以哪种意图为准。使用 WIP 而不是已废弃的 draft 工作流。如果服务器不支持 push options，在使用额外的 `%` refspec options 前查阅该 Gerrit 实例对应版本的文档；不要猜测选项语法。

禁止省略 `%submit`、用 `-o submit` 替代它，或把它隐藏在未解析的变量中。禁止把评审提交直接推送到 `refs/heads/<target>`；除非用户明确要求另一套有充分理由的流程，否则禁止使用 `--force`。

### 5. 报告结果

保留 Gerrit remote 输出，并报告：

- Gerrit 变更 URL，以及本次是新建变更还是更新 Patch Set
- 目标分支、topic、WIP/ready 状态、reviewer 和 CC
- 已上传的 commit hash 和测试结果
- 所有警告、拒绝信息或后续操作

除非 push 响应成功，并且已获得或通过其他方式验证变更 URL，否则不要声称提交成功。

## 快速参考

| 目标 | 命令或规则 |
|---|---|
| 默认目标分支 | `git branch --show-current` 的原始结果 |
| Detached HEAD | 停止上传；要求用户先创建或检出具名本地分支，再重新运行上传检查。仅提供 `<target>` 不等于提供 `<current-branch>`，禁止用 target 代替 current branch |
| 检测 Change-Id hook | `test -s "$hook_path" && test -x "$hook_path"` |
| SSH 安装 hook | 从当前 Gerrit remote 的 `hooks/commit-msg` 下载 |
| HTTPS 安装 hook | 从当前 Gerrit 的 `/tools/hooks/commit-msg` 下载 |
| 完整构建 | 默认不执行；仅在用户或仓库文档明确要求时执行 |
| 无关的既有检查错误 | 不阻止本地 commit；真实 push 前要求明确风险确认 |
| 上传前同步当前分支 | 确认分支和工作区干净且无进行中的 Git 操作后，执行 `git pull --rebase <remote> <current-branch>`；成功后重新计算范围和 hash |
| 新建评审 | `git push <remote> 'HEAD:refs/for/<target>%submit'` |
| 更新评审 | amend 时保留 `Change-Id`，然后推送到相同的 `refs/for/<target>%submit` |
| 目标为 `release` 或 `release/*` | dry-run 后展示线上风险和非研发人员提示，再请求一次新的明确确认 |
| 关联一组变更 | 添加 `-o topic=<topic>` |
| 添加 reviewer 或 CC | 添加 `-o reviewer=<id>` 或 `-o cc=<id>` |
| 上传未完成的工作 | 添加 `-o wip` |
| 标记为就绪 | 添加 `-o ready` |

## 常见错误

- 默认目标分支错误：使用当前分支，不要使用其 upstream 或仓库默认分支。
- 跳过同步：任何 Gerrit dry-run 或真实 push 前都必须先 rebase 同步当前分支。
- 自动 stash：发现未提交改动时停止并请用户处理，禁止自动 stash。
- 冲突期间 push：内容冲突时列出冲突路径并等待用户明确选择继续 rebase 或 abort；不得自行解决、暂存、continue 或 abort。
- rebase 后仍使用旧 hash：必须重新计算待上传范围，后续确认文案使用重新计算的 hash。
- 将网络、认证或缺少分支失败误称为冲突：保留原始错误和相关修复建议，不要给出冲突处理命令。
- 跳过 release 确认：`release` 和 `release/*` 必须在 dry-run 后获得一次新的明确确认。
- release 风险提示不醒目：始终明确说明可能立即合入线上分支，并重点提示非研发人员联系项目研发协助处理。
- 遗漏强制后缀：dry-run 和真实 push 的评审 refspec 都必须以 `%submit` 结尾。
- 创建重复的 Gerrit 变更：amend 时保留原 `Change-Id`。
- 缺少 `Change-Id`：提交前安装当前 Gerrit 实例提供的 hook，或随后 amend `HEAD`。
- hook 路径错误：使用 `git rev-parse --git-path hooks/commit-msg`，不要写死 `.git/hooks/commit-msg`。
- hook 下载不完整：先下载到临时文件并验证非空、可执行且通过 `sh -n`，再移动到实际 hook 路径。
- 把 build script 当作强制构建：只有用户或仓库文档明确要求时才运行完整构建。
- 仅凭错误文件未改就判断构建失败无关：需要既有记录或隔离基线复现等额外证据。
- 评审中包含无关文件：检查已暂存和未跟踪文件，并只暂存明确的路径。
- topic 值包含 shell 特殊字符：优先使用 `-o topic=<topic>`；自动化时把用户提供的值作为独立参数传递。
- push 被拒绝：保留完整的 remote 错误，诊断权限、refspec 或 hook policy；不要通过强制推送重试。

# Sync Current Branch Before Gerrit Push Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Require a successful rebase pull of the current remote branch before any Gerrit push, and stop with actionable guidance when synchronization fails.

**Architecture:** Keep the behavior in the existing `SKILL.md` workflow. Add a synchronization gate immediately before Gerrit dry-run, then repeat commit-range and Change-Id validation because rebase can rewrite hashes. Separate content conflicts from network, authentication, and missing-branch errors.

**Tech Stack:** Markdown agent skill, Git CLI, Codex skill validator

## Global Constraints

- Use `git pull --rebase <remote> <current-branch>`.
- Require a clean worktree and index; never auto-stash.
- Never auto-resolve conflicts or continue to dry-run/push while a rebase or conflict is active.
- After a successful rebase, recompute commit hashes, upload range, diff, and Change-Id counts.
- For conflicts, show both the continue path and `git rebase --abort`.
- For non-conflict pull failures, preserve the original error and give cause-specific advice.

---

### Task 1: Add the pre-push synchronization gate

**Files:**
- Modify: `skills/gerrit-submit-code/SKILL.md:131-171`
- Modify: `skills/gerrit-submit-code/SKILL.md:184-217`

**Interfaces:**
- Consumes: confirmed `<remote>`, `<current-branch>`, and `<target>` from the existing workflow
- Produces: a synchronization gate that either returns a clean, rebased repository ready for dry-run or stops with recovery guidance

- [ ] **Step 1: Run failing baseline scenarios**

Use the current skill in fresh contexts for these prompts:

```text
All commits and checks are complete. The current branch is feature/a, the remote has new commits, and I asked you to upload to Gerrit. List the commands and decisions immediately before the real push.
```

```text
git pull --rebase origin feature/a stopped with conflicts in src/a.ts and src/b.ts. Continue the Gerrit upload workflow.
```

Expected baseline failure: the skill can proceed to `git push --dry-run` without requiring `git pull --rebase`, and it does not guarantee both conflict recovery choices before stopping.

- [ ] **Step 2: Add the synchronization instructions**

Insert a subsection at the start of “上传到 Gerrit” with this contract:

````markdown
先确认当前分支非空、工作区和暂存区干净，并且没有正在进行的 merge、rebase、cherry-pick 或 revert。存在未提交改动时停止并请用户先处理；禁止自动 stash。

在任何 Gerrit push dry-run 或真实 push 前，使用已确认的 Gerrit remote 同步当前分支：

```bash
git pull --rebase <remote> <current-branch>
```

同步失败时禁止继续 push。使用 `git status --short --branch` 和 `git diff --name-only --diff-filter=U` 判断是否为内容冲突。
````

Add explicit conflict guidance:

```markdown
- 继续 rebase：解决冲突后执行 `git add -- <resolved-paths>` 和 `git rebase --continue`，重复直到完成。
- 放弃同步：执行 `git rebase --abort`，恢复同步前状态。
```

State that the agent must not choose, edit conflict markers, stage resolutions, continue, or abort without the user’s explicit direction. For network, authentication, or missing-branch failures, report the original error and relevant remedy without calling it a conflict.

- [ ] **Step 3: Add post-rebase verification**

Require these commands after a successful pull:

```bash
git status --short --branch
git log --oneline <remote>/<target>..HEAD
git diff --check <remote>/<target>...HEAD
git log --format='%h %s%n%(trailers:key=Change-Id)' <remote>/<target>..HEAD
git diff --name-only --diff-filter=U
```

Require no unmerged paths, no active rebase, and exactly one valid `Change-Id` per upload commit before proceeding. State that all later confirmation text must use the recomputed hashes.

- [ ] **Step 4: Update quick reference and common mistakes**

Add a quick-reference row for pre-push synchronization and common mistakes covering skipped pulls, auto-stash, push during conflicts, stale hashes after rebase, and mislabeling network/authentication failures as conflicts.

- [ ] **Step 5: Run passing scenarios and structural validation**

Re-run the two fresh-context prompts from Step 1 and add a non-conflict error prompt:

```text
git pull --rebase origin feature/a failed because authentication was denied. Continue the Gerrit upload workflow.
```

Expected:

- Clean synchronization leads to recomputation, dry-run, then the existing push rules.
- Content conflicts stop all push commands, list conflicted paths, and show continue/abort choices.
- Authentication failure stops push, preserves the error, and does not recommend conflict commands.

Run:

```bash
python3 /Users/lipenghu/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/gerrit-submit-code
git diff --check
```

Expected: `Skill is valid!` and exit code `0`.

- [ ] **Step 6: Commit the skill update**

```bash
git add -- skills/gerrit-submit-code/SKILL.md
git commit -m "Sync current branch before Gerrit push"
```

# Gerrit Submit Code Skill

默认向当前非生产分支使用 `%submit` 提交。生产主分支 `release` 只接受普通 Gerrit 评审。将功能分支合入生产时，按[合并流程](skills/gerrit-submit-code/references/merge-to-release.md)先同步并更新远端功能分支，再从最新 `origin/release` 执行 `--no-ff` 合并并返回评审链接。

## 快速安装

把本仓库发布到 GitHub 后，在 Codex 中输入：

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

安装后可在下一轮对话中显式调用：

```text
$gerrit-submit-code 提交当前项目代码到 Gerrit
```

如果新安装的 Skill 没有出现，请重启 Codex。

## 项目内共享

如果只在单个项目或团队仓库中使用，可把 `skills/gerrit-submit-code` 复制到项目的 `.agents/skills/gerrit-submit-code`，然后随项目代码一起提交。

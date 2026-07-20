# Gerrit Submit Code Skill

用于安全提交代码到 Gerrit 的 Codex Skill，包含 Change-Id hook 检测与安装、`%submit`、默认当前分支，以及 release 分支二次确认和风险提示。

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

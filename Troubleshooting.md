# Troubleshooting

排障遵循“先观察，再修改；先 identity/host，再 credential/SSH”的顺序。避免把 token 粘贴到 shell history、日志、issue 或 remote URL。常规用法细节请参考 CLI help/README；以下命令是诊断探针。

## 1. Confirm repository and resolution

```sh
ghis status --json
ghis profile list
ghis rule list
GHIS_BYPASS=1 git config --show-origin --get-all ghis.profile
```

查看 `resolution_source`、`profile`、author/committer、host/login、transport 和 warnings。`repository-binding` 是持久绑定；`rule` 是规则命中；`ambiguous`、`unresolved`、`invalid-explicit` 或 `invalid-repository-binding` 不应被当成已安全选择身份。后两种失效选择故意不会向下回退：重新绑定正确 Profile 或解除旧绑定。

若当前不是 Git repository，status 只能报告未发现仓库；进入目标仓库再诊断。非 Git 目录中没有 rule/binding/remote 上下文。

## 2. Inspect persisted Git state

```sh
ghis sync
GHIS_BYPASS=1 git config --show-origin --get-all user.name
GHIS_BYPASS=1 git config --show-origin --get-all user.email
GHIS_BYPASS=1 git config --show-origin --get-all user.signingKey
GHIS_BYPASS=1 git config --show-origin --get-all gpg.ssh.program
```

`sync` 重建 Profile fragment，并修复已登记仓库中的 fragment include、精确主机 helper 和 named hook；它不改写 global `user.name`/`user.email`，也不凭 state index 重建已解除的 binding。`--show-origin` 用于找出意外的 global/system/local/worktree 来源，或命令行 `-c`、环境变量造成的覆盖。

linked worktree 必须在自身 worktree config 拥有 ghis 值。若主 worktree 的身份出现在 linked worktree 中，检查是否有人手动在 shared `.git/config` 写入 `ghis.profile`/`includeIf`，不要通过复制配置来“修复”。

## 3. Diagnose credential and host failures

```sh
ghis doctor --json
GHIS_BYPASS=1 gh auth status --hostname HOST
```

确认 Profile 的 host/login 与 `gh auth status` 相同，特别是 GHES 非默认端口。token 过期或账号未登录时，以原生 `gh auth login --hostname HOST` 修复；不要把 `gh auth token` 输出写进 remote URL 或文本记录。

若包装 `gh` 拒绝 alias、extension 或 host mismatch，这是在 token 注入前的 fail-closed 行为。优先改为可验证的标准 `gh` 命令、显式目标 host/repo 或进入正确 remote 的仓库。只有调用者明确接管认证时才使用 `GHIS_BYPASS=1`。

Git HTTPS 提示认证、使用错误账号或停止时，检查当前 host 的 helper 顺序和 HTTP headers：

```sh
GHIS_BYPASS=1 git config --show-origin --get-all credential.https://HOST.helper
GHIS_BYPASS=1 git config --show-origin --get-all http.https://HOST.extraHeader
```

不要在输出中传播 header 或 shell helper 内容。绑定 Profile 的 helper 首个空值用于重置继承链；未绑定仓库和其他 host 不受它保护。

## 4. Diagnose SSH/1Password/signing failures

```sh
ghis --profile PROFILE doctor --json
ssh-add -L
ssh-keygen -lf "$HOME/.ssh/signing.pub" -E sha256
```

核对 Agent socket、`.pub` 内容与 fingerprint 对应同一把 key，并确认 signing program 路径可执行。Agent 公钥可列出不代表私钥已解锁或 1Password 已授权。HTTPS push 成功但 SSH signing commit 失败是正常的独立边界。

远程开发使用 `forwarded-agent` 时，先验证本地 SSH client 使用 `ssh -A` 或 `ForwardAgent yes`，远端 sshd 允许 `AllowAgentForwarding yes`，再在远端只做状态检查：

```sh
printf 'SSH_AUTH_SOCK=%s\\n' "${SSH_AUTH_SOCK:+available}"
ssh-add -L
ghis --profile PROFILE doctor --json
```

forwarded-agent 只使用当前会话的 `SSH_AUTH_SOCK`，不应把本地 `~/.1password/agent.sock` 路径写到远端配置。socket 缺失、Agent 不可达、没有 identities 或 fingerprint 不匹配时应停止，不要用另一把 key 回退。多跳 SSH、VS Code Remote 和容器需要逐层检查 forwarding；完整信任边界见 [Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding)。

排查具体 push/fetch 的 SSH 误判时，区分 fetch URL 与 push URL：

```sh
git remote -v
git remote get-url --all origin
git remote get-url --push --all origin
git config --get remote.pushDefault
git config --get-regexp '^branch\\..*\\.pushRemote$'
```

`pushurl`、`pushDefault`、branch push remote 和 `insteadOf`/`pushInsteadOf` 都可能使实际目标不同于 `origin`。不要把包含 token/userinfo 的 raw URL 复制到日志；只报告 host、transport 和脱敏 fingerprint。

核对 Agent socket、`.pub` 内容与 fingerprint 对应同一把 key，并确认 signing program 路径可执行。Agent 公钥可列出不代表私钥已解锁或 1Password 已授权。HTTPS push 成功但 SSH signing commit 失败是正常的独立边界。

SSH remote 需要 Host alias、ProxyJump 或 user SSH config 时，受限 `one-password`/`managed` mode 会故意失败或无法使用这些设定。改成 `external` 并自行保障 Agent/key 选择，或简化远端拓扑；不要削弱受限 mode 的 `-F /dev/null`/IdentityAgent 限制来临时拼接配置。
GitHub 上签名显示未验证时，先核对本地 key，再按账户确认它是对应账号的 **Signing Key**。默认 doctor 不访问 GitHub key API；需要在线确认时显式请求检查。不要将 signing key 因为 `.keys` 等认证 key 分发流程而复用为 Authentication Key。

## 5. Shell integration and bypass behavior

`doctor` 的 `shell_integration` 会区分：wrapper 已加载、已安装但当前 shell 未加载、仅有 repository persistence、未接入。新的 zsh 才会加载安装的函数。`command git`、绝对二进制路径和 `GHIS_BYPASS=1` 会跳过 wrapper；不过绑定仓库仍由 Git 自身读取 fragment，且 named hook（若已注册）仍可能执行。

若预期 wrapper 却没有 banner/host checking，检查当前 shell 是否真正加载集成，而非只检查 `.zshrc` 存在配置块。若 `ghis` 不在 `PATH`，wrapper 会退回原生 `git`/`gh`，此时没有 ghis 进程级保护。

## 6. Automation and agent integrations

Claude Hook/Codex developer instructions 的上下文提示不是实时状态。每次准备 commit/push 或 `gh` 写操作前，让 agent 重新执行 `ghis status --json`；复杂失败再执行 `ghis doctor --json` 和最小化的 Git read-only query。不要让 agent 把 status/doctor 的路径、login 或诊断输出无差别上传到外部服务。

不要用 bypass 避开 agent 指令或诊断失败。bypass 仅适用于用户明确允许且原生认证目标已单独验证的特殊命令；它不自动替 agent 选择正确账号，也不绕过已有 Git repository config。

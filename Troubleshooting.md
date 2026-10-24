# 故障排查

排障顺序：

1. 先观察，再修改；
2. 先 identity/host，再排查凭据和 SSH。

不要把 token 粘贴到 Shell history、日志、issue 或 remote URL。

常规用法见 CLI help 和 [README](https://github.com/Xe0rF/ghis/blob/develop/README.md)。以下命令只用于诊断。

## 1. 确认仓库与解析结果

**目标：**确认当前仓库选择了哪个 Profile，以及选择来源。

```sh
ghis status --json
ghis profile list
ghis rule list
GHIS_BYPASS=1 git config --show-origin --get-all ghis.profile
```

重点查看：

- `resolution_source`；
- `profile`；
- author/committer；
- host/login；
- transport；
- warnings。

| 状态 | 含义 |
| --- | --- |
| `repository-binding` | 持久绑定 |
| `rule` | 规则命中 |
| `ambiguous` | 规则结果有歧义 |
| `unresolved` | 无法解析 Profile |
| `invalid-explicit` | 显式 Profile 已失效 |
| `invalid-repository-binding` | 仓库绑定已失效 |

失效的显式选择或绑定不会向下回退。请重新绑定正确 Profile，或解除旧绑定。

如果当前不是 Git repository，进入目标仓库后再诊断。非 Git 目录没有 rule、binding 或 remote 上下文。

## 2. 检查持久化的 Git 状态

**目标：**找出身份和 signing 配置来自哪里。

```sh
ghis sync
GHIS_BYPASS=1 git config --show-origin --get-all user.name
GHIS_BYPASS=1 git config --show-origin --get-all user.email
GHIS_BYPASS=1 git config --show-origin --get-all user.signingKey
GHIS_BYPASS=1 git config --show-origin --get-all gpg.ssh.program
```

`sync` 会：

- 重建 Profile 配置片段；
- 修复已登记仓库的配置片段 include；
- 修复精确 host 凭据助手；
- 修复 named 钩子。

`sync` 不会：

- 改写 global `user.name`/`user.email`；
- 根据状态索引重建已解除的绑定；
- 添加或删除全局基线的 `include.path`（已安装时只重写生成文件）。

`--show-origin` 用于定位 global、system、local、worktree、命令行 `-c` 或环境变量造成的覆盖。

linked worktree 必须在自己的 worktree config 中保存 ghis 值。

如果主 worktree 的身份出现在 linked worktree 中，检查 shared `.git/config` 是否被手工写入 `ghis.profile` 或 `includeIf`。不要通过复制配置来“修复”。

## 3. 诊断凭据与主机故障

**目标：**确认 Profile host/login 与 `gh` 登录状态一致。

```sh
ghis doctor            # 分层文本
ghis doctor --json     # findings、repairs 与状态事实
GHIS_BYPASS=1 gh auth status --hostname HOST
```

`doctor` 会检查 system/global/local/worktree/命令行所有 Git 配置来源，以及相关环境变量（只报名字）、外部 SSH 配置和全局基线。输出按“外部来源 / 全局基线 / ghis 状态 / 当前仓库 / 外部依赖”分组。修复项是建议，ghis 不会自动执行。

特别检查 GHES 非默认端口。

如果 token 过期或账号未登录，使用原生命令修复：

```sh
gh auth login --hostname HOST
```

包装后的 `gh` 直接执行 `auth login`、`logout`、`switch`、`refresh`：不取 token，只清除继承的 token 变量并设置 `GH_HOST`，所以上面的修复命令在 wrapper 下可以直接运行。

不要把 `gh auth token` 输出写入 remote URL 或文本记录。

`gh auth refresh` 只作用于当前活动账号。需要新增 scope 时，先切换到 Profile 对应的账号，刷新后再切回：

```sh
gh auth switch --hostname HOST --user LOGIN
gh auth refresh --hostname HOST -s project
gh auth switch --hostname HOST --user 原活动账号
```

活动账号与 Profile 不一致时，包装后的 `gh auth refresh` 会停止并给出这三步；ghis 不会替你切换账号。

包装后的 `gh` 如果拒绝 alias、extension 或 host mismatch，说明目标在 token 注入前无法确认。

优先选择：

- 可验证的标准 `gh` 命令；
- 显式 host/repo；
- 进入 remote 正确的仓库。

只有调用者明确接管认证时，才使用 `GHIS_BYPASS=1`。

Git HTTPS 提示认证、使用错误账号或停止时，检查凭据助手和 HTTP header：

```sh
GHIS_BYPASS=1 git config --show-origin --get-all credential.https://HOST.helper
GHIS_BYPASS=1 git config --show-origin --get-all http.https://HOST.extraHeader
```

不要传播 header 或 Shell 凭据助手内容。

绑定 Profile 的首个空值用于重置继承链。未绑定仓库和其他 host 不受它保护。

### none 仓库的 HTTPS 操作失败

`none` 会在联网操作前提示一次。git 的凭据助手仍会被调用，但返回 `quit=true`，stderr 会说明该 Profile 的 `credential_mode` 为 `none`。这不是配置缺失，也不会回退到全局 helper 或终端提示。

```sh
GHIS_BYPASS=1 git config --show-origin --get-all credential.https://HOST.helper
```

看到 ghis 的空值重置与助手字符串是预期结果。要使用 HTTPS，请把 Profile 改为 `manage` 或 `command` 并运行 `ghis sync`；只用 SSH 时保持 `none`，并确认 remote 是 SSH URL。

### doctor 报告“外部来源”

绝对判定意味着：任何不是 ghis 片段或基线写入的身份、签名、helper、URL rewrite 等条目都会报出，即使它的值等于当前 Profile。这通常来自旧的全局 `user.name`/`user.email`、`gh auth setup-git` 写入的 helper，或 system 配置。

按报告中的 `repair.command` 手动处理，例如：

```sh
git config --file ~/.gitconfig --unset-all user.name
git config --file ~/.gitconfig --unset-all user.email
```

同一文件里还有 ghis 自有值时，`doctor` 会建议 `--edit` 而不是 `--unset-all`。system 配置需要管理员权限。ghis 不会自动删除这些条目。

`ghis sync` 修复 ghis 自己的片段、绑定、helper 和钩子；`ghis gitconfig setup` 安装或修复全局基线。两者都不会删除用户条目。

### command 模式取件失败

`doctor` 不执行 `credential_command`。手工运行该命令，确认它能单独输出 token：

```sh
ghis profile show PROFILE
```

常见原因：外部凭据存储未解锁（例如 `op` 需要先登录）、命令不在 `PATH`、或命令输出为空。命令必须只输出 token 本身，不要附带日志。该命令失败时 ghis 会停止凭据查询，不会回退到终端提示。

不要把命令输出粘贴到 issue 或日志。

## 4. 诊断 SSH、1Password 与签名故障

**目标：**确认 Agent、key、fingerprint 和 signing program 对应同一身份。

```sh
ghis --profile PROFILE doctor --json
ssh-add -L
ssh-keygen -lf "$HOME/.ssh/signing.pub" -E sha256
```

Agent 能列出公钥，不代表私钥已经解锁，也不代表 1Password 已授权。

HTTPS push 成功但 SSH signing commit 失败，是正常的独立边界。

### forwarded-agent

先确认：

- 本地 SSH client 使用 `ssh -A` 或 `ForwardAgent yes`；
- 远端 sshd 允许 `AllowAgentForwarding yes`；
- 多跳 SSH、VS Code Remote 和容器逐层转发 socket。

然后在远端只做状态检查：

```sh
printf 'SSH_AUTH_SOCK=%s\n' "${SSH_AUTH_SOCK:+available}"
ssh-add -L
ghis --profile PROFILE doctor --json
```

`forwarded-agent` 只使用当前会话的 `SSH_AUTH_SOCK`。

不要把本地 `~/.1password/agent.sock` 路径写入远端配置。socket 缺失、Agent 不可达、没有 identities 或 fingerprint 不匹配时，应停止而不是换 key。

完整边界见 [Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding)。

### fetch 与 push 目标

| 来源 | 影响 |
| --- | --- |
| fetch URL | `gh` 的仓库上下文和 Git fetch |
| `pushurl` | Git push 的目标 |
| `pushDefault` | 默认 push remote |
| branch push remote | 当前分支的 push remote |
| `insteadOf`/`pushInsteadOf` | 改写实际 URL |

```sh
git remote -v
git remote get-url --all origin
git remote get-url --push --all origin
git config --get remote.pushDefault
git config --get-regexp '^branch\\..*\\.pushRemote$'
```

不要把带 token/userinfo 的原始 URL 复制到日志。只报告 host、transport 和脱敏 fingerprint。

### 受限 SSH 与 GitHub 验证

需要 Host alias、ProxyJump 或用户 SSH config 时，受限 `one-password`/`managed` mode 会故意忽略这些设置。

请选择 `external` 并自行保障 Agent/key 选择，或简化远端拓扑。不要削弱 `-F /dev/null`/`IdentityAgent` 限制来临时拼接配置。

GitHub 显示签名未验证时：

1. 核对本地 key；
2. 确认它属于对应账号的 Signing Key；
3. 需要联网检查时显式请求 signing-key 验证。

不要因为 `.keys` 等 Authentication Key 分发流程而复用 Signing Key。

## 5. Shell 集成与绕过行为

`doctor` 的 `shell_integration` 会区分：

- 包装器已加载；
- 已安装但当前 Shell 未加载；
- 只有 repository persistence；
- 未接入。

`command git`、绝对二进制路径和 `GHIS_BYPASS=1` 会跳过包装器。

不过，绑定仓库仍会由 Git 读取配置片段，named 钩子也可能继续执行。

如果预期包装器却没有 banner 或 host checking，请确认当前 Shell 真正加载了集成，而不只是启动文件中存在配置块。

如果 `ghis` 不在 `PATH`，包装器会退回原生 `git`/`gh`，此时没有 ghis 的进程级保护。

## 6. 自动化与 Agent 集成

Claude Hook 和 Codex developer instructions 提供的上下文不是实时状态。

每次准备 commit、push 或 `gh` 写操作前，让 Agent 重新执行：

```sh
ghis status --json
```

复杂故障再执行 `ghis doctor --json` 和最小化的只读 Git 查询。

不要让 Agent 把 status/doctor 的路径、login 或完整诊断输出无差别上传到外部服务。

`GHIS_BYPASS=1` 不是通用修复方案。它只适用于用户明确允许，且原生认证目标已单独验证的特殊命令。

绕过不会自动替 Agent 选择正确账号，也不会撤销已有 Git repository config。

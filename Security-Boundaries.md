# 安全边界

## ghis 保护什么，不保护什么

`ghis` 的目标是让显示身份与实际 Git/`gh` 身份一致。

Profile 已选且 ghis 接管凭据时，凭据不可用会 fail closed。`credential_mode = none` 的 Profile 明确拒绝提供 HTTPS 凭据，见下文。

ghis 不会：

- 保存 GitHub token、私钥或 1Password secret；
- 保存 `command` 模式命令输出的 token；
- 上传 SSH key；
- 改写 remote；
- 替代系统级进程隔离、core dump 或终端安全；
- 自动删除或改写用户已有的 Git 配置（`doctor` 只读，修复命令由用户手动执行）；
- 修改 GitHub 账户设置。

长期 token 由 `gh` 的凭据存储负责，或由 `command` 模式所指定的外部凭据存储负责。ghis 的配置、缓存、状态、日志和命令行参数不含 token；`credential_command` 存的是取件命令，不是凭据本身。

内存中的 token buffer 会尽量清零，但这不是对恶意同机进程的保证。

## HTTPS 凭据边界

Profile 的 `credential_mode` 决定 HTTPS 凭据由谁提供。身份与签名不受它影响，三种模式下都由 ghis 管理。

| 模式 | 写入专用凭据助手 | 清空继承链 | token 来源 | 取不到凭据时 |
| --- | --- | --- | --- | --- |
| `manage` | 是 | 是 | `gh auth token` | 停止 |
| `none` | 是 | 是 | 不参与（helper 返回 `quit=true`） | 停止 |
| `command` | 是 | 是 | Profile 指定的命令 | 停止 |

三种模式写入完全相同的助手字符串和空值重置。差异只在助手进程内部：`manage` 向 `gh` 索取，`command` 执行 Profile 的 `credential_command`，`none` 直接拒绝。`unbind` 与 `doctor` 识别助手时不需要区分模式。

`command` 的命令以 argv 形式保存，逐项传给子进程，不经过 shell。执行前先清除继承的 `GH_TOKEN` 等 GitHub CLI 变量。命令输出即 token，去除首尾空白后由 ghis 配上 username 返回给 Git。命令失败或无输出时停止，行为与 `manage` 相同。

### none 拒绝的凭据

`none` 不是"保留继承链"：它写入与 `manage` 相同的空值重置和助手字符串，然后由 helper 返回 `quit=true`。因此 Git 不会尝试 system/global 继承来的 helper，也不会回退到终端提示或其他账号。

这适合只用 SSH remote、不希望 HTTPS 路径静默使用任何账号的场景。SSH 认证不受影响，仍由 Profile 的 `ssh.mode` 或系统 SSH 配置决定。

`none` 不改变命令行凭据助手覆盖检查：`manage`、`command` 与 `none` 一律拒绝 `-c credential.helper=...`。

### 凭据助手接受的请求

所有模式都安装同一个专用助手，只接受同时满足以下条件的请求：

| 条件 | 不满足时 |
| --- | --- |
| 使用 HTTPS | 拒绝 |
| host 与 Profile 匹配 | 拒绝 |
| Git 提供的 username 与 Profile 的 credential_username 匹配 | 拒绝 |
| 能取得所选账号 token | 拒绝 |

失败以 `quit=true` 结束 Git 的凭据查询，防止静默落到另一凭据助手或另一个账号。

包装后的联网 Git 还会检查：

- 命令行凭据助手覆盖；
- remote URL 内嵌密码；
- `Authorization`/`Proxy-Authorization` extraHeader；
- 可安全解析的 Git alias。

无法安全解析的 Shell alias 会在执行前停止。这个执行前检查只覆盖上述绕过路径，不会自动删除用户设置；覆盖 system/global/local/worktree 全范围的只读审计由 `ghis doctor` 提供。

## `gh` 目标边界

包装后的 `gh` 会在 token 注入前核对：

- `--hostname`；
- `--repo`/`-R`；
- API、PR、Issue、Gist URL；
- `project item-add --url`；
- `GH_REPO`；
- 当前 fetch remote。

位置参数只在仓库或条目类命令的首个操作数上参与 Profile 选择，例如 `repo clone` 的源仓库和 `pr view` 的 PR URL。`api` 的完整 URL 只提供 host；发布资产、clone 目标和 `attestation` 的 `oci://` 参数按内容处理，不会被当成仓库。

GitHub.com、Enterprise Cloud 和自建 GHES 使用相应的 token 环境变量。

ghis 不改变 `gh` 的全局活动账号。

无法确认目标主机的自定义 alias、extension 或未纳管顶层命令，会停止并提示明确绕过。

`gh` 使用 fetch remote 解析仓库上下文。Git push 使用 push URL 优先的 Git remote 逻辑。

一个仓库可能因此在 Git push 与 `gh` 中看到不同 remote，但两者都必须与 Profile host 一致。

多个 `pushurl` 或无法确认目标时，不能用 `origin` 猜测安全结论。

## SSH 传输与签名

| transport | 行为 |
| --- | --- |
| `external` | 用户负责系统 OpenSSH config、Agent、Host alias 和 ProxyJump |
| `one-password` | 使用 1Password SSH Agent 或 Profile 指定 socket，并核对 public key/fingerprint |
| `managed` | 使用受限执行边界，但不声称 Agent 来自 1Password |
| `forwarded-agent` | 只用于 signing；使用当前 SSH 会话的 `SSH_AUTH_SOCK`，要求显式 public key/fingerprint |

`forwarded-agent` 不会：

- 查找本机 1Password socket；
- 写入 `IdentityAgent`；
- 替换 socket；
- 自动发现远端的 `op-ssh-sign`。

SSH Agent forwarding 必须由用户和服务器预先配置。

受限 SSH 命令使用 `-F /dev/null`、`IdentitiesOnly=yes`、`ControlMaster=no` 和 `ControlPath=none`，并显式指定 Agent 与公钥。

它还会清除继承的 `GIT_SSH*`。因此 Host alias 和 ProxyJump 等用户 SSH config 不会生效；需要这些拓扑时选 `external`。

### Authentication Key 与 Signing Key

SSH remote Authentication Key 与 SSH commit Signing Key 是两件事。

HTTPS push 不需要 SSH key。开启 `signing.enabled` 才会生成 SSH signing 配置。

签名失败会停止 commit，不会换 key。

ghis 只读取 Agent 公钥、`.pub`、指纹和签名程序，不读取或复制私钥。

GitHub 上 key 的类型、账号归属和撤销由用户手工确认。

## 钩子、包装器与显式绕过

敏感 Git/`gh` 操作默认显示 compact Profile banner。

直接 Git 调用仍可能触发 ghis named 钩子，但没有包装器提供的：

- 本次解析；
- token 注入；
- 目标验证；
- managed SSH 环境。

以下是有意且可审计的显式绕过：

```sh
GHIS_BYPASS=1 git …
GHIS_BYPASS=1 gh …
command git …
command gh …
/path/to/git …
/path/to/gh …
```

绕过后，调用者重新负责身份与认证。

`GHIS_BYPASS` 只让 zsh 包装器直通真实程序，不能撤销已写入仓库的配置片段、凭据助手或钩子。

如果必须完全脱离 ghis，请在安全、隔离的临时 Git 配置环境中显式管理 Git 设置。

## 诊断信息脱敏

`doctor` 和 Git config diagnostics 只读检查 system/global/local/worktree/命令行所有 Git 配置来源，以及环境变量、SSH 配置和全局基线，并按 layer、source、key、影响给出修复建议。

判定是绝对的：任何不是 ghis 写入的条目都算外部来源，即使它的值恰好等于当前 Profile。该值仍然可能决定未绑定仓库或另一个 Profile 的身份。

以下内容会脱敏或限制长度：

- Authorization header；
- Proxy-Authorization；
- Shell 凭据助手正文；
- SSH command 内容；
- URL userinfo；
- inline SSH 公钥；
- 环境变量的值（只报变量名）；
- SSH 差异的具体值（只报键名）；
- 控制字符。

日志记录动作类型、路径和 Profile ID，但不记录 token、remote URL、密钥或凭据助手内容。

`doctor --json` 的 `findings` 数组和结构化字段比退出码更适合自动化判断。`repair` 只是建议，ghis 不会自动执行。

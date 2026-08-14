# Security Boundaries

## What ghis protects—and does not

ghis 的目标是让显示身份与实际 Git/`gh` 身份一致，并在 Profile 已选但凭据不可用时 fail closed。它不保存 GitHub token、私钥或 1Password secret，不上传 SSH key，不改写 remote，也不替代系统级进程隔离、core dump、终端安全、Git 全局配置审计或 GitHub 账户设置。

长期 token 由 `gh` 的凭据存储负责（系统 keyring 或 `gh` 支持的其他后端）。ghis 的 config、cache、state、日志和命令行参数不含 token。内存中的 token buffer 会尽量清零，但这不是对恶意同机进程的保证。

## HTTPS credential boundary

仓库绑定会为所选 Profile 的 GitHub host 安装专用 helper，并先写空 helper 清除 system/global 继承链。helper 拒绝以下请求：非 HTTPS、主机不匹配、Git 提供的 username 与 Profile login 不匹配、或无法取得该账号 token。失败以 `quit=true` 结束 Git 的 credential 查询，防止静默落到另一 helper 或另一个账号。

包装后的联网 Git 还审查可能绕过 Profile 的输入，包括命令行 helper 覆盖、remote URL 内嵌密码，以及适用当前主机的 `Authorization`/`Proxy-Authorization` extraHeader。普通可解析 Git alias 会继续审查；无法安全解析的 shell alias 会在执行前停止。该检查不是完整的 system/global Git 配置审计，也不会自动删除用户设置。

## `gh` target boundary

包装后的 `gh` 在 token 注入前核对 `--hostname`、`--repo`/`-R`、API/PR/Issue/Gist URL、`GH_REPO` 和当前 fetch remote。GitHub.com、Enterprise Cloud 和自建 GHES 使用相应 token 环境变量；不会改变 `gh` 全局活动账号。自定义 alias、extension 或未纳管的顶层命令若无法确认目标主机，会停止并提示明确绕过。

`gh` 使用 fetch remote 解析仓库上下文；Git push 认证则使用 push URL 优先的 Git remote 逻辑。一个仓库可以因此在 Git push 与 `gh` 上观察到不同 remote，但二者都必须与所选 Profile host 一致。对具体 Git 操作，ghis 还按命令解析实际 fetch/push target；多个 `pushurl` 或无法确认目标时不得用 `origin` 猜测安全结论。

## SSH transport and signing

- `external`：系统 OpenSSH config、Agent、Host alias 和 ProxyJump 由用户负责。若 remote 是 SSH，`ssh_unmanaged` 默认为警告继续，也可设为 `fail`。
- `one-password`：优先发现 1Password SSH Agent，或使用 Profile 指定 socket；执行时核对 public key/fingerprint，并限制到该 Agent/key。
- `managed`：与 one-password 使用同样的受限执行边界，但不声称 Agent 来自 1Password。
- `forwarded-agent`（仅用于 signing）：只使用当前 SSH 会话的 `SSH_AUTH_SOCK`，要求显式 public key/fingerprint；不查找本机 1Password socket、不写 `IdentityAgent`、不覆盖 socket，也不自动发现远端不存在的 `op-ssh-sign`。SSH Agent forwarding 必须由用户和服务器预先配置，详见 [Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding)。

受限 SSH 命令使用 `-F /dev/null`、`IdentitiesOnly=yes`、`ControlMaster=no`、`ControlPath=none`，显式指定 `IdentityAgent` 与公钥；并清除继承的 `GIT_SSH`、`GIT_SSH_COMMAND`、`GIT_SSH_VARIANT`。代价是 Host alias、ProxyJump 等用户 SSH config 不生效，需要这些拓扑时选 `external`。

SSH remote Authentication Key 与 SSH commit Signing Key 是两件事。HTTPS push 不需要 SSH key；开启 `signing.enabled` 才会生成 `gpg.format=ssh`、`user.signingKey`、`gpg.ssh.program` 和 `commit.gpgSign=true`。签名失败会停止 commit，不会换 key。ghis 只读取 Agent 公钥、`.pub`、指纹和签名程序，不读取/复制私钥；GitHub 上 key 类型、账号归属和撤销由用户手工确认。OpenPGP/GPG profile 未启用 SSH signing 时不会被覆盖。

## Hooks, wrapper, and explicit bypass

敏感 Git/`gh` 操作默认按 `display_identity = sensitive-commands` 显示 compact Profile banner；`always` 或 `never` 可改变提示。直接 Git 调用仍可能触发 ghis named hooks，但没有 wrapper 的本次解析、token 注入、目标验证和 managed SSH 环境。

以下方式是**有意的、可审计的显式绕过**：

```sh
GHIS_BYPASS=1 git …
GHIS_BYPASS=1 gh …
command git …
command gh …
/path/to/git …
/path/to/gh …
```

绕过时调用者重新接管身份与认证；不要把它当作常规操作。`GHIS_BYPASS` 只让 zsh wrapper 直通真实程序，不能撤销已经写入仓库的 fragment/helper/hook；因此绑定仓库的 Git 持久化设置可能仍生效。若必须完全脱离 ghis，请在安全、隔离的临时 Git 配置环境中显式管理 Git 设置。

## Diagnostic redaction

`doctor`/Git config diagnostics 只读合并后的 Git 配置，报告 scope、origin、影响和建议。Authorization header、Proxy-Authorization、shell helper body、SSH command 内容、URL userinfo、inline SSH 公钥及控制字符均脱敏/限制长度；日志记录固定动作类型、路径和 Profile ID，不记录 token、remote URL、密钥或 helper 内容。`doctor --json` 的 `warnings` 和结构化字段比退出码更适合自动化判断。

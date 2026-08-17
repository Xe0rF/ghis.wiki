# 安全边界

## ghis 保护什么，不保护什么

`ghis` 的目标是让显示身份与实际 Git/`gh` 身份一致。

Profile 已选但凭据不可用时，ghis 会 fail closed。

ghis 不会：

- 保存 GitHub token、私钥或 1Password secret；
- 上传 SSH key；
- 改写 remote；
- 替代系统级进程隔离、core dump 或终端安全；
- 代替 Git 全局配置审计；
- 修改 GitHub 账户设置。

长期 token 由 `gh` 的凭据存储负责。ghis 的配置、缓存、状态、日志和命令行参数不含 token。

内存中的 token buffer 会尽量清零，但这不是对恶意同机进程的保证。

## HTTPS 凭据边界

绑定仓库会为 Profile 的 GitHub host 安装专用凭据助手。

它先写空凭据助手，清除 system/global 继承链。

凭据助手只接受同时满足以下条件的请求：

| 条件 | 不满足时 |
| --- | --- |
| 使用 HTTPS | 拒绝 |
| host 与 Profile 匹配 | 拒绝 |
| Git 提供的 username 与 Profile login 匹配 | 拒绝 |
| 能取得所选账号 token | 拒绝 |

失败以 `quit=true` 结束 Git 的凭据查询，防止静默落到另一凭据助手或另一个账号。

包装后的联网 Git 还会检查：

- 命令行凭据助手覆盖；
- remote URL 内嵌密码；
- `Authorization`/`Proxy-Authorization` extraHeader；
- 可安全解析的 Git alias。

无法安全解析的 Shell alias 会在执行前停止。这个检查不是完整的 system/global Git 配置审计，也不会自动删除用户设置。

## `gh` 目标边界

包装后的 `gh` 会在 token 注入前核对：

- `--hostname`；
- `--repo`/`-R`；
- API、PR、Issue、Gist URL；
- `GH_REPO`；
- 当前 fetch remote。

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

`doctor` 和 Git config diagnostics 只读合并后的 Git 配置，并报告 scope、origin、影响和建议。

以下内容会脱敏或限制长度：

- Authorization header；
- Proxy-Authorization；
- Shell 凭据助手正文；
- SSH command 内容；
- URL userinfo；
- inline SSH 公钥；
- 控制字符。

日志记录动作类型、路径和 Profile ID，但不记录 token、remote URL、密钥或凭据助手内容。

`doctor --json` 的 `warnings` 和结构化字段比退出码更适合自动化判断。

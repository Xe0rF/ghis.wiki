# 安全与诊断

## 先说清楚保护边界

ghis 的目标是让“屏幕上显示的身份”和“Git/gh 实际使用的身份”尽量一致，并在已经选择 Profile 后拒绝静默回退到其他账号。它不接管 GitHub 账号管理，不保存私钥，也不替代操作系统、`gh`、Git、OpenSSH 或 1Password 自身的安全机制。

默认 HTTPS 工作方式不需要 SSH key。SSH Agent 和 `op-ssh-sign` 只在使用 SSH remote 或启用 SSH commit signing 时参与。

## token 怎样持久化和流转

GitHub token 的长期保存由 `gh` 负责。具体落在系统 keyring 还是 `gh` 自己允许的其他凭据存储，取决于本机的 `gh auth login` 配置；ghis 不复制这份长期凭据。

ghis 不调用 `gh auth switch`。每次需要某个 Profile 时，它运行：

```text
gh auth token --hostname HOST --user LOGIN
```

这样不会修改 `gh` 的全局活动账号，也不会让两个终端为了同一全局状态互相覆盖。

两条执行路径不同：

- **Git HTTPS**：仓库配置了精确到 Profile 主机的 credential helper。Git 通过标准输入输出协议询问 helper，helper 只为匹配的 HTTPS 主机和 login 返回这次操作的凭据。
- **gh CLI**：wrapper 清除继承的 GitHub token/host 环境变量，再把选中账号的 token 和 `GH_HOST` 只放进本次 `gh` 子进程环境。GitHub.com 与 Enterprise Cloud 使用 `GH_TOKEN`，自建 GitHub Enterprise Server 使用 `GH_ENTERPRISE_TOKEN`。

token 不会写入 ghis 的 `config.toml`、账号缓存、状态索引、操作记录或命令行参数。包含 token 的 Rust 缓冲区在离开作用域时会尽量清零；这减少进程内残留，但不等于替代系统级的进程隔离、core dump 策略或终端安全。

## HTTPS 为什么不会回退到错误账号

绑定仓库时，ghis 为 Profile 的 GitHub 主机写入两条有顺序的 helper 值：先用空值清除从 system/global 配置继承的 helper 链，再调用 ghis helper。该限制只作用于这个 HTTPS 主机，其他 Git 服务和跨主机 submodule 仍使用它们自己的凭据设置。

选中的 Profile 被视为权威来源。helper 遇到以下情况会返回 `quit=true`，让 Git 停止继续询问其他 helper 或弹出认证提示：

- 协议不是 HTTPS；
- 请求主机与 Profile 主机不一致；
- Git 明确给出的 username 与 Profile login 不一致；
- 无法从 `gh` 取得该账号的 token。

包装后的联网 Git 命令还会拒绝可能绕过所选 Profile 的配置，例如命令行覆盖 credential helper、目标主机 URL 内嵌密码，以及适用于该主机的 HTTP `Authorization` / `Proxy-Authorization` extraHeader。普通可解析的 Git alias 会继续展开检查；无法可靠审计的 shell alias 会在执行前停止。

包装后的 `gh` 命令会核对 `--hostname`、`--repo` / `-R`、仓库或 PR/Issue URL、当前 remote 等目标信息是否仍指向 Profile 主机。无法确认目标主机的自定义 gh alias 或 extension 会在取得 token 之前停止。

## SSH 和 1Password

Profile 的 SSH 模式决定联网认证怎样处理：

- `external`：保持用户现有的 `~/.ssh/config`、Agent 和 key 选择；是否允许由 `behavior.ssh_unmanaged` 决定。
- `one-password`：优先发现 1Password SSH Agent，也可以用 `agent_socket` 明确指定 socket；执行时核对配置的公钥/指纹，并把 SSH 限制到该 Agent 和公钥。
- `managed`：采用同样的受限 SSH 执行方式，用于明确由其他 SSH Agent 管理 key 的场景。

受限模式生成的 SSH 命令会忽略用户 SSH config，关闭已有连接复用，设置 `IdentitiesOnly=yes`，并明确指定 `IdentityAgent` 和公钥路径。这样可以避免另一个 Agent key 或旧复用连接抢先完成认证。代价是 `Host` alias、`ProxyJump` 等系统 SSH 配置也不会生效；需要这些能力时使用 `external` 并自行管理认证边界。

ghis 通过 `ssh-add -L` 读取 Agent 暴露的公钥，通过 `ssh-keygen` 计算指纹；它不打开或复制私钥，也不要求安装 `op` CLI。`op-ssh-sign` 是可选的签名程序，不是 token 存储，也不是 HTTPS 认证来源。

提交签名与 SSH remote 认证是两件事。`signing.enabled = true` 时，fragment 配置 SSH commit signing；签名公钥可独立于 SSH 传输公钥。ghis 不创建 key，也不会把 Authentication key 或 Signing key 上传到 GitHub，GitHub 账户端的 key 类型和归属需要用户自己确认。

## 身份提示和绕过

默认 `display_identity = "sensitive-commands"`，commit、push 以及部分可能读写远端的 Git/gh 命令执行前会显示仓库、Profile、提交姓名/邮箱、GitHub 主机/login、传输方式和签名状态。

绑定仓库时，如果当前 Git 支持 named hooks，ghis 还会登记 `prepare-commit-msg` 和 `pre-push` 检查，而不覆盖已有的传统 hook 文件。直接调用 Git 时，hook 会显示 Git 实际解析出的 author 和 committer；启用签名后，提交 hook 也会检查 Agent、公钥和签名程序。

`GHIS_BYPASS=1`、`command git`、`command gh` 或直接执行二进制绝对路径都可能绕过 wrapper。named hooks 若已安装仍可能运行，但 wrapper 提供的目标主机校验、进程级 token/SSH 环境和操作前提示不再完整，因此这些方式只适合明确由自己接管认证的命令。

## `ghis doctor` 当前会检查什么

```sh
ghis doctor
ghis --profile work doctor
ghis doctor --json
```

`doctor` 会：

- 读取并校验当前配置，解析当前仓库和 Profile；
- 检查 `git`、`gh`、`zsh` 是否可执行并显示版本；
- 调用 `gh auth status --json hosts` 发现账号并更新非敏感缓存；
- 尝试从 `gh` 取得当前 Profile 的 token，但不打印 token；
- 发现并检查 SSH Agent socket，统计公钥，并按公钥/指纹选择当前 key；
- 发现并检查 SSH 签名程序是否可执行。

`doctor` 的警告不一定转化为非零退出码；自动化脚本应读取 `--json` 字段和 `warnings`，不能只看退出状态。

当前版本的 `doctor` **不会**：

- 自动审计 system/global Git 配置中的 `user.name`、`user.email`、签名设置或所有潜在冲突；
- 在线确认公钥是否已作为正确账号的 GitHub Signing key 或 Authentication key 上传；
- 修复配置、重新登录 `gh`、修改 GitHub 账号或上传任何 key。

联网 Git 操作本身会检查有效 remote、URL rewrite 和 HTTP Authorization extraHeader 中几类能够绕过所选 Profile 的认证设置，但这不等于完整的全局 Git 配置审计。

## 推荐排障顺序

### 1. 先确认解析出了谁

```sh
ghis status
ghis status --json
ghis profile list
ghis rule list
GHIS_BYPASS=1 git config --show-origin --get-all ghis.profile
```

重点看 `resolution_source`、有效 author/committer、Profile 和 warning。绑定指向已删除 Profile 时，运行 `ghis use 正确的Profile` 重新绑定，或先 `ghis unbind`。

### 2. 再检查生成配置是否需要修复

```sh
ghis sync
GHIS_BYPASS=1 git config --show-origin --get-all user.name
GHIS_BYPASS=1 git config --show-origin --get-all user.email
GHIS_BYPASS=1 git config --show-origin --get-all user.signingKey
GHIS_BYPASS=1 git config --show-origin --get-all gpg.ssh.program
```

`ghis sync` 会重建 fragment，并修复状态索引中已登记仓库的 include、主机专用 credential helper 和 named hooks。它不会修改全局身份。`--show-origin` 可以看到最终值来自哪个配置文件；当前没有自动的全局冲突报告，需要人工判断意外的命令行、环境变量或更高优先级 Git 设置。

### 3. HTTPS 凭据失败

```sh
ghis doctor
GHIS_BYPASS=1 gh auth status --hostname github.com
```

确认目标 Profile 的 host/login 与 `gh auth status` 中的账号完全对应。账号未登录或凭据已失效时，用 `GHIS_BYPASS=1 gh auth login --hostname HOST` 交给原生 `gh` 修复；不要把 token 填进 remote URL，也不要把 `gh auth token` 的输出粘贴到日志或 issue。

### 4. SSH Agent 或签名失败

```sh
ghis --profile work doctor
SSH_AUTH_SOCK="$HOME/.1password/agent.sock" ssh-add -L
ssh-keygen -lf "$HOME/.ssh/work-signing.pub" -E sha256
```

核对 Profile 中的 socket、公钥文件和 fingerprint 是否属于同一把 key，并确认签名程序路径可执行。`ssh-add -L` 只显示公钥；仍不要把任何私钥文件交给 ghis。Agent 不可用不会影响纯 HTTPS push，但启用了 SSH commit signing 时会阻止提交签名。

### 5. 只在明确需要时绕过

无法审计的 alias、extension 或特殊 SSH 拓扑可能需要：

```sh
GHIS_BYPASS=1 git ...
GHIS_BYPASS=1 gh ...
```

绕过后 ghis 不再保证横幅身份与网络凭据一致。先用 `ghis status` 核对当前仓库，并由命令自身明确指定和保护认证信息。

# 高级场景

## 规则与绑定

规则用于描述稳定的目录、owner 或 Enterprise 边界。

绑定用于指定单个仓库或 worktree 的 Profile。

| 项目 | 规则 | 绑定 |
| --- | --- | --- |
| 作用 | 匹配一组仓库 | 指定一个仓库或 worktree |
| 优先级 | 按条件和 `priority` 解析 | 优先于规则 |
| 持久化 | 默认动态生效 | 写入仓库配置 |
| 适合场景 | 通用策略 | 明确的具体选择 |

规则的所有条件都必须匹配。最高 `priority` 胜出；同优先级指向不同 Profile 时保持歧义。

`gitdir` 匹配实际 Git 管理目录，不是工作树显示路径。`~`/`~/` 会展开；`remote`/`gitdir` 使用 glob。

建议用高优先级目录规则覆盖低优先级 owner 规则。

`auto_bind = true` 只在唯一规则命中时写入绑定。设置为 `false` 时，规则会一直动态生效。显式 `use` 的绑定始终优先于规则。

## 主仓库、关联 worktree 与裸仓库

每个非裸 worktree 都可以绑定不同 Profile。

绑定会启用 `extensions.worktreeConfig`，并把 ghis 相关值写入当前 worktree 配置。

因此，release worktree 可以使用工作账号，个人实验 worktree 可以使用个人账号，二者不会互相改写。

> 不要把 `ghis.profile` 或 `includeIf` 从 `config.worktree` 手工移回 shared config。否则 linked worktree 可能继承错误身份。

裸仓库没有工作树，ghis 使用 repository-local config。

`sync` 只修复状态索引中登记且仍能发现的仓库。删除状态不会解除仓库绑定，但会失去批量发现能力。

## 备用配置与 XDG 隔离

`--config PATH` 或 `GHIS_CONFIG` 指向的是完整配置源，不是增量覆盖层。

该文件的绝对路径决定独立的配置片段、缓存和状态命名空间。

即使两份配置都包含 `profiles.work`，也不会共享生成的 identity。

这适合隔离：

- 个人和工作环境；
- 自动化任务；
- 临时演练。

XDG 覆盖必须使用绝对路径。相对值会被忽略。

可以删除账号缓存，重新发现 `gh` 账号。可以删除状态，但不要把配置目录当缓存删除。

配置更新会执行校验、跨进程写锁和同目录原子替换。直接编辑 TOML 后运行 `sync`。

## GitHub Enterprise 与主机端口

Profile 的 `host` 可以使用 GitHub Enterprise Server，例如：

- `git.company.test`；
- `git.company.test:8443`。

host 比较会规范化大小写、末尾点和默认 HTTPS 443。

非默认端口属于 host，必须在以下位置保持一致：

- Profile；
- rules；
- remote；
- `gh` 目标。

自建 GHES 的 `gh` 子进程使用 `GH_ENTERPRISE_TOKEN`。GitHub.com/Enterprise Cloud 使用 `GH_TOKEN`。

自动 ID-based noreply email 只支持 `github.com`。Enterprise Profile 应明确提供提交邮箱。

SSH signing key 在 GitHub 端的登记属于账户操作。默认 `doctor` 不联网验证；只有显式的 signing-key 检查才会访问对应 host API。

## 非 Git 目录与非 Git 远程仓库

普通目录没有 Git 管理目录，因此没有：

- binding；
- `gitdir` rule；
- remote host/owner 上下文。

`status` 会报告当前目录不是 Git 仓库。未解析的原生命令仍按原行为运行。

如果 Agent 或脚本要在普通目录调用 `gh`，请在命令中明确 `--repo`/`--hostname`，或进入实际仓库后再执行。

非 GitHub remote、file remote、没有 owner/repo 形状的 URL，以及跨主机 submodule，不会自动成为 GitHub Profile 的认证目标。

ghis 只为 Profile 的精确 HTTPS host 安装凭据助手；所有 `credential_mode` 都写入同一助手，`none` 会拒绝请求。其他服务继续使用自己的凭据/SSH 配置。

## 非 GitHub forge

ghis 可以为其他 forge 管理提交身份。但它不能凭主机名区分 GitHub Enterprise 与 GitLab 或 Gitea，两者都是"一个非 github.com 的 HTTPS 主机"。因此模式由用户显式选择，不由 ghis 推断。

传输走 SSH 时选择 `none`。ghis 管理姓名、邮箱和签名，认证交给 SSH key 与 Agent。仓库仍会写入与其他模式相同的助手和空值重置，但 helper 以 `quit=true` 拒绝任何 HTTPS 凭据请求，不会退回全局 helper 或终端提示。

需要 ghis 参与多账号切换时选择 `command`，并为每个账号配置各自的取件命令。此时传输必须是 HTTPS：SSH 的 key 选择由 Agent 按主机完成，无法按账号切换。

```toml
[profiles.flowecho]
host = "git.flowecho.org"
login = "frez79"
git_name = "frez79"
git_email = "frez79@flowecho.org"
credential_mode = "command"
credential_command = ["op", "read", "op://Private/GitLab/frez79/credential"]
credential_username = "oauth2"

[[rules]]
id = "flowecho"
profile = "flowecho"
priority = 100
host = "git.flowecho.org"
```

规则按 host 匹配后，仓库解析到该 Profile。未配置规则的仓库不会回退到它：`default_profile` 只作用于主机与 Profile host 一致的仓库，避免把 GitHub 身份套到其他 forge 上。

## 1Password 与 SSH 签名

同一 Profile 可以只配置受限 SSH，也可以只启用 commit signing。两者互不要求。

1Password SSH Agent 提供公钥，并经由自身授权执行私钥操作。`op-ssh-sign` 是可选 Git signing program；两者都不需要 `op` CLI。

建议分开使用：

- Authentication Key：用于连接认证；
- Signing Key：用于提交签名。

这样更容易明确用途、撤销和审计。

远程开发可以使用 [Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding) 中的 `forwarded-agent` signing transport。

它只使用当前 SSH 会话的 `SSH_AUTH_SOCK`：

- 不把本地 socket 路径写入远端；
- 不传输私钥；
- 不自动启用 `ForwardAgent`。

本地 SSH client、远端 sshd、VS Code Remote 和容器链路必须分别配置和验证。

受限 mode 不加载用户 SSH config。依赖 Host alias、跳板机或复杂 ProxyJump 时，请使用 `external` 并自行管理认证边界。

## 多个远程仓库与推送 URL

`gh` 使用 fetch URL 获取仓库上下文。

Git push 还可能使用：

- `remote.<name>.pushurl`；
- `remote.pushDefault`；
- `branch.<name>.pushRemote`。

排查时先区分 fetch 和 push：

```sh
git remote -v
git config --get remote.pushDefault
git config --get-regexp '^branch\\..*\\.pushRemote$'
git config --get-regexp '^remote\\..*\\.pushurl$'
```

一个 remote 可以有多个 push URL，Git 可能依次访问全部地址。

URL rewrite（`insteadOf`/`pushInsteadOf`）还会改变实际 transport。

ghis 会逐个检查实际 push/fetch 目标。无法确认时保持保守状态，不把 `origin` 当作安全依据。

fetch context 和 push target 必须分别与 Profile host 核对。

## Agentic 集成：只提供上下文，不委托权限

Claude Code Hook 和 Codex developer instructions 可以在任务或会话开始时提醒 Agent：

1. 先检查当前目录、仓库和 Profile；
2. 在 commit、push 或 `gh` 写操作前重新确认。

此集成只用于减少误操作，不授予 Agent 身份切换权限。

- 只提供最小化的本地身份和工作流提示，不提供额外工具、网络访问或账户授权。
- 不把 token、私钥、完整凭据助手、SSH command 或机密 Git 配置放入 prompt。
- 不是 MCP server、skill 或联网文档检索层。
- 诊断应在需要时即时执行 `ghis status --json`、`ghis doctor --json` 和只读 Git 查询。
- 输出可能含路径和账号元数据，应按项目数据规则最小化传播。
- `GHIS_BYPASS=1` 是明确绕过，不是修复 Profile、host 或 Agent 失配的默认办法。
- Profile 解析或主机校验失败时，Agent 应展示诊断、请求决定或停止。

此集成不替代强制执行。强制执行仍来自 Git 持久化设置和本地 shim。安全边界见 [Security Boundaries](Security-Boundaries)。

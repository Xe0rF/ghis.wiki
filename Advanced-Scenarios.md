# Advanced Scenarios

## Rules as policy, bindings as exceptions

规则适合描述稳定的目录、owner 或 Enterprise 边界；绑定适合单个仓库/worktree 的明确例外。每条规则的所有条件都必须匹配，最高 `priority` 胜出；同优先级的不同 Profile 是歧义，ghis 不猜测。`gitdir` 匹配实际 Git 管理目录而非工作树显示路径，`~`/`~/` 会展开；`remote`/`gitdir` 使用 glob。

建议用较高优先级的目录规则覆盖较低优先级 owner 规则。例如工作目录优先于同一 owner 的普通仓库。保留一个单一的 default Profile 仅适合你愿意在未匹配仓库中使用它的场景；对高风险环境，将 `unresolved = "fail"`，并避免 default Profile。

`auto_bind = true` 只在 wrapper 通过**唯一规则**解析时写入绑定。若希望规则一直动态生效，设为 `false`；显式 `use` 的绑定始终优先于规则。

## Main repository, linked worktrees, and bare repositories

每个非 bare worktree 可绑定不同 Profile。绑定启用 `extensions.worktreeConfig` 并把 ghis 相关值写入该 worktree 的配置，因此在 release worktree 使用工作账号、在个人实验 worktree 使用个人账号不会互相重写。不要手工把 `ghis.profile` 或 `includeIf` 从 `config.worktree` 移回 shared config，否则 linked worktree 可能继承错误身份。

bare 仓库没有工作树，ghis 改用 repository-local config；规则中的 `gitdir` 可仍用于匹配。`sync` 只修复状态索引中登记过且仍可发现的仓库；删除 state 不会丢失仓库绑定，但失去批量发现能力。

## Alternate configuration and XDG isolation

`--config PATH` 或 `GHIS_CONFIG` 选择的文件是完整配置源，而不是增量 overlay。该文件的绝对路径决定独立的 fragment/cache/state 命名空间，即使两个文件都包含 `profiles.work` 也不会共享生成 identity。适合将个人/工作环境、自动化或临时演练隔离。

XDG 覆盖必须是绝对路径；相对值被忽略。可以删除 accounts cache 重新发现 `gh` 账号；可以删除 state，但不要把 configuration directory 当缓存删除。配置更新采用校验、跨进程写锁和同目录原子替换；直接编辑 TOML 后运行 `sync`。

## GitHub Enterprise and host ports

Profile `host` 可使用 GitHub Enterprise Server，例如 `git.company.test` 或 `git.company.test:8443`。host 比较会规范化大小写、末尾点和默认 HTTPS 443；非默认端口属于 host，必须在 Profile、rules、remote 和 `gh` 目标中一致。自建 GHES 的 `gh` 子进程使用 `GH_ENTERPRISE_TOKEN`，GitHub.com/Enterprise Cloud 使用 `GH_TOKEN`。

自动 ID-based noreply email 只支持 `github.com`；Enterprise Profile 请明确提供提交邮箱。SSH signing key 的 GitHub 端登记是账户操作，默认 `doctor` 不联网验证；只有显式的 signing-key 检查才会访问对应 host API。

## Non-Git directories and non-Git remotes

在普通目录中，`status` 会显示“当前目录不是 Git 仓库”。没有 Git 管理目录，就没有 binding、`gitdir` rule 或 remote host/owner 上下文；wrapper 让未解析的原生命令照常运行（除非命令本身失败），不伪造 Profile。若 agent 或脚本要在这种目录调用 `gh`，应在命令侧明确 `--repo`/`--hostname`，或进入实际仓库后再执行；不要期待路径规则代替 Git 上下文。

非 GitHub remote、file remote、没有 owner/repo 形状的 URL 和跨主机 submodule 不会自动成为 GitHub Profile 的认证目标。ghis 仅为 Profile 的精确 HTTPS host 安装 helper；其他服务继续使用自身 credential/SSH 配置。

## 1Password and SSH signing

可用同一 Profile 的受限 SSH 或仅启用 commit signing；两者并不互相要求。1Password SSH Agent 提供公钥并经由自身授权私钥操作，`op-ssh-sign` 是可选 Git signing program，均不需要 `op` CLI。建议分开 Authentication Key 与 Signing Key，以便目的明确、撤销和审计。

远程开发时可使用 [Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding) 的 `forwarded-agent` signing transport。它只消费 SSH 登录后当前会话的 `SSH_AUTH_SOCK`，不把本地 socket 路径写入远端，不传输私钥，也不自动启用 `ForwardAgent`。本地 SSH client、远端 sshd、VS Code Remote 或容器链路必须由用户分别配置和验证。

受限 mode 不加载用户 SSH config。依赖 Host alias、跳板机或复杂 ProxyJump 时使用 `external`，再以自己的 SSH config 管理认证边界；不要期待 ghis 的受限 mode 同时提供这些功能。

## Multiple remotes and push URLs

`gh` 的仓库上下文使用 fetch URL；Git push 可以使用 `remote.<name>.pushurl`、`remote.pushDefault` 或 `branch.<name>.pushRemote`。因此排查具体操作时，先区分：

```sh
git remote -v
git config --get remote.pushDefault
git config --get-regexp '^branch\\..*\\.pushRemote$'
git config --get-regexp '^remote\\..*\\.pushurl$'
```

一个 remote 可以有多个 push URL，Git 可能依次访问全部地址；URL rewrite（`insteadOf`/`pushInsteadOf`）还会改变实际生效的 transport。ghis 对实际 push/fetch 操作逐个检查有效目标；无法确认目标时保持保守状态，不把 `origin` 当作安全依据。fetch context 与 push target 必须分别与 Profile host 核对。

## Agentic integration: context, not delegated authority

AI coding agents 可获得 ghis 的**主动上下文投喂**，用来减少不知情的 Git/`gh` 操作：Claude Code Hook 与 Codex developer instructions 应在任务/会话开始时提示 agent 先检查当前目录、仓库和 Profile，并在 commit/push/`gh` 写操作前重新确认。此集成的设计边界是：

- 只投喂本地、最小化的身份/工作流提示；不把 token、私钥、完整 credential helper、SSH command 或机密 Git 配置注入 prompt。
- **不是** MCP server、skill 或联网文档检索层；agent 不通过 ghis 获得额外工具权限、网络访问或账户授权。
- 诊断依赖 agent 在需要时即时执行 shell 查询（如 `ghis status --json`、`ghis doctor --json`、Git 的只读 config 查询），而非会话启动时缓存的结论。命令输出仍可能含路径和账号元数据，应按项目数据处理规则最小化传播。
- shim/wrapper 可以通过 `GHIS_BYPASS=1` 明确绕过。agent 应仅在用户意图明确、替代认证已被验证且命令范围受控时使用；绕过不是修复 profile/host/Agent 失配的默认办法。
- agent 只建议和执行用户授权的操作。Profile 解析/主机校验失败时，应展示诊断、请求决定或停止，而非改用默认账号、修改 remote、登录账号或上传 key。

这使主动提示成为防错的人机接口，而不是自动授予 agent 身份切换能力的控制平面。相关强制执行仍来自 Git 持久化设置与本地 shim；边界细节见 [Security Boundaries](Security-Boundaries)。

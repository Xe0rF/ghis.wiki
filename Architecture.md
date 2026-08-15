# Architecture

## 分层

`ghis` 将用户级策略、Git 仓库状态与一次进程执行分开：

1. **用户配置**：XDG `config.toml` 保存 Profile、规则与 behavior；可用 `--config`/`GHIS_CONFIG` 选择一份完整替代配置，不会与默认配置合并。
2. **仓库发现与解析**：通过 Git 本身查询 `git-dir`、common dir、worktree 和 remote，而非靠目录猜测。Profile 按显式选择、绑定、规则、唯一 owner/login、默认值的顺序解析。
3. **Git 持久化**：绑定写入 Git 管理目录，生成受限权限的 Profile fragment；Git 自己通过 `includeIf.gitdir` 加载姓名、邮箱、可选 SSH 命令与签名设置。
4. **执行适配器**：zsh、bash、fish 和 PowerShell 7 函数把普通 `git`/`gh` 交给 `ghis`。运行 Git 时安装本次主机范围 helper；运行 `gh` 时只向子进程注入当前 Profile 的 token 和 `GH_HOST`。shell wrapper 只提供交互体验，Git fragment 和 credential helper 才是 IDE、CI、hook、submodule 等直接启动 Git 时的主要集成面。

```
Profile / rules / behavior
           │
           ▼
  repository + worktree + remote ──► deterministic resolution
           │                               │
           │ bind                           ├── Git fragment: commit identity / signing
           ▼                               ├── HTTPS helper: exact host / login
worktree-local Git config                  └── wrapper: gh token / host validation / banner
```

## Resolution is deterministic

解析一旦命中即停止。规则的所有已填写条件必须同时匹配；仅比较最高 `priority`，同一级指向不同 Profile 则为歧义，不随机选择。`auto_bind = true` 只会把唯一**规则**命中的结果持久化；显式选择、owner/login 推断和默认 Profile 都不会偷偷改写仓库。

规则可使用 `host`、`owner`、`repo`、完整 remote URL glob 和实际 Git 管理目录 (`gitdir`) glob。主机名会规范化，普通 HTTPS `:443` 与大小写/末尾点不会造成不同主机；非默认端口属于主机的一部分，应在 Enterprise Profile 和规则中保留。

## Worktree-native persistence

非 bare 仓库绑定时，ghis 启用 Git 的 `extensions.worktreeConfig`，把 `ghis.profile`、`includeIf.gitdir`、当前 Profile 主机的 credential helper 和可用的 named hooks 写在当前 worktree 的 `config.worktree`。主仓库与每个 linked worktree 可选不同 Profile，互不覆盖。bare 仓库没有 worktree，使用 ordinary local config。

fragment 位于配置目录而不是工作树，因而不会制造项目文件；修改 Profile 后重建 fragment，所有引用它的 worktree 都会读到更新。`ghis sync` 重建 fragments，并根据可丢弃的状态索引修复登记仓库的 include/helper/hook。仓库自身的 `ghis.profile` 始终是事实来源；状态索引不能凭空恢复已经解除的绑定。

## XDG data model

| 类别 | 默认位置 | 内容与恢复性 |
| --- | --- | --- |
| 配置 | `${XDG_CONFIG_HOME:-~/.config}/ghis/config.toml` | Profile、规则、behavior；应备份。 |
| fragments | `…/ghis/fragments/` | 可由配置重建；文件权限受限。 |
| 账号缓存 | `${XDG_CACHE_HOME:-~/.cache}/ghis/accounts.json` | `gh auth status` 的非敏感元数据；可删除。 |
| 状态 | `${XDG_STATE_HOME:-~/.local/state}/ghis/` | 仓库索引与脱敏操作记录；可删除，但 sync 将不再主动找到旧仓库。 |

只有绝对 XDG 路径有效，空值/相对路径回退默认位置。显式配置文件会为 fragment、cache 和 state 建立按其绝对路径哈希的独立命名空间，避免同名 Profile 相互污染。

## Network and process paths

对 Git HTTPS，绑定的仓库配置精确到 Profile 主机的 helper：先以空值截断继承的 helper 链，再调用 ghis helper。helper 仅在 HTTPS、匹配 host 与 login 且能从 `gh` 获得所选账号 token 时响应；否则 `quit=true`，不继续问其他 helper 或弹出认证提示。

对 `gh`，ghis 不调用 `gh auth switch`。它每次从 `gh auth token --hostname HOST --user LOGIN` 获取 token，清除继承的 GitHub token/host 环境变量，再只在该 `gh` 子进程中设置 `GH_HOST` 与 `GH_TOKEN`（GitHub.com/Enterprise Cloud）或 `GH_ENTERPRISE_TOKEN`（自建 GHES）。目标 URL、`--hostname`、`--repo`/`-R`、`GH_REPO` 与当前 remote 会在取 token 前进行主机一致性检查；无法可靠判断的 alias 或 extension 被拒绝。

SSH transport 与 commit signing 可独立配置。`external` 沿用用户 OpenSSH；`one-password` 和 `managed` 将连接限制到指定 Agent/public key，并忽略用户 SSH config、连接复用和继承的 `GIT_SSH*` 覆盖。详见 [Security Boundaries](Security-Boundaries)。

## Platform and shell boundaries

Linux and macOS use the XDG-style configuration, cache and state directories; Windows maps these roles to `APPDATA` and `LOCALAPPDATA` while still honoring an explicit `--config`. The four directory roles remain separate so a container can mount configuration/fragments read-only while keeping cache and state independent. A mounted `~/.config/gh` is not implied and may expose authentication state; prefer container-local login or an explicitly injected short-lived CI credential.

PowerShell integration targets PowerShell 7 (`pwsh`) and its current-user/current-host profile. Windows PowerShell 5.1 is not an automatic installation target. Windows agent launchers do not use unsafe batch `%*` forwarding; when a transparent argv-safe launcher is unavailable, ghis fails closed and asks the user to invoke the target CLI directly. BSD and other Unix systems reuse portions of the Unix core but remain experimental until real runtime and package evidence exists.

## Hooks are a residual guard, not the wrapper

在 Git 支持 named hooks 时，ghis 注册 `prepare-commit-msg` 和 `pre-push`，不会覆盖传统 `.git/hooks/*` 或 `core.hooksPath`。它们能在直接 Git 调用时检查 Git 实际 author/committer，启用签名时也检查 Agent/key/program；但它们不替代 wrapper 的每次解析、远端目标验证和进程级 token/SSH 环境。Git 版本不支持 named hooks 时，ghis 不安装会覆盖用户 hook 的替代品。

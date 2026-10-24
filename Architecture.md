# 架构

## 分层

`ghis` 将用户配置、Git 仓库状态和单次进程执行分开。

1. **用户配置**
   - XDG `config.toml` 保存 Profile 和规则。
   - `--config`/`GHIS_CONFIG` 可以选择一份完整配置。
   - 完整配置不会与默认配置合并。

2. **仓库发现与解析**
   - 通过 Git 查询 `git-dir`、common dir、worktree 和 remote。
   - 不根据目录名称猜测仓库。
   - Profile 按显式选择、绑定、规则、唯一 owner/login 和默认值解析。

3. **Git 持久化**
   - 绑定写入 Git 管理目录。
   - 生成权限受限的配置片段。
   - Git 通过 `includeIf.gitdir` 加载姓名、邮箱、SSH 命令和签名设置。

4. **执行适配**
   - zsh、bash、fish 和 PowerShell 7 将普通 `git`/`gh` 交给 `ghis`。
   - Git 使用主机范围的凭据助手。
   - `gh` 子进程只获得当前 Profile 的 token 和 `GH_HOST`。

Shell 包装器只改善交互体验。

Git 配置片段和凭据助手才是 IDE、CI、钩子、submodule 等直接启动 Git 时的主要集成面。

```text
Profile / rules / behavior
           │
           ▼
repository + worktree + remote ──► 确定性解析
           │                              │
           │ bind                        ├── 配置片段：提交身份 / signing
           ▼                            ├── HTTPS 凭据助手：精确 host / login
worktree-local Git config              └── 包装器：gh token / 主机校验 / 提示
```

## 确定性解析

解析一旦命中即停止。

规则的所有已填写条件必须同时匹配。只比较最高 `priority`；同一级指向不同 Profile 时保持歧义，不随机选择。

`auto_bind = true` 只会持久化唯一规则命中的结果。显式选择、owner/login 推断和默认 Profile 都不会改写仓库。

规则可以使用：

- `host`、`owner`、`repo`；
- 完整 remote URL glob；
- 实际 Git 管理目录（`gitdir`）glob。

主机名会规范化。普通 HTTPS `:443`、大小写和末尾点不会造成不同主机；非默认端口属于 host 的一部分。

## worktree 原生持久化

非裸仓库绑定时，ghis 启用 Git 的 `extensions.worktreeConfig`。

以下内容写入当前 worktree 的 `config.worktree`：

- `ghis.profile`；
- `includeIf.gitdir`；
- 当前 Profile host 的凭据助手（所有 `credential_mode` 都写入同一助手）；
- 可用的 named 钩子。

主仓库和每个 linked worktree 可以使用不同 Profile，互不覆盖。

Profile 片段同时写入 `user`、`author` 和 `committer` 的 name/email。Git 中 `author.*`/`committer.*` 优先于 `user.*`，因此仓库 local 或 include 进来的 `user.email` 无法覆盖已绑定仓库的 Profile 身份。

裸仓库没有 worktree，因此使用 repository-local config。

配置片段位于配置目录，不会制造项目文件。修改 Profile 后重建配置片段，所有引用它的 worktree 都会读取更新后的内容。

`ghis sync` 会重建配置片段，并根据可丢弃的状态索引修复已登记仓库的 include、凭据助手和钩子。

仓库自身的 `ghis.profile` 是事实来源。状态索引不能凭空恢复已经解除的绑定。

## 全局 Git 基线

`ghis gitconfig setup` 在用户全局 Git 配置中只增加一条：

```ini
[include]
	path = /path/to/config/ghis/global.gitconfig
```

生成文件只包含：

```ini
[user]
	useConfigOnly = true
```

未绑定 Profile 的仓库因此不会用 Git 自动推断的 `user@host` 提交，而是让 `git commit` 直接失败。ghis 只拥有这一条 include 和这个生成文件；`gitconfig uninstall` 用精确的 `--fixed-value --unset-all` 只移除自己的路径，其他全局内容保持原样。`teardown` 也会撤销这一条；`onboard` 默认安装。

基线文件放在 `ConfigPaths.config_dir`，不跟随 `--config` 的片段命名空间——全局基线是机器属性，不属于某个 Profile 集合。

## XDG 数据模型

| 类别 | 默认位置 | 内容与恢复性 |
| --- | --- | --- |
| 配置 | `${XDG_CONFIG_HOME:-~/.config}/ghis/config.toml` | Profile、规则；应备份 |
| 配置片段 | `…/ghis/fragments/` | 可由配置重建；权限受限 |
| 账号缓存 | `${XDG_CACHE_HOME:-~/.cache}/ghis/accounts.json` | `gh auth status` 的非敏感元数据；可删除 |
| 状态 | `${XDG_STATE_HOME:-~/.local/state}/ghis/` | 仓库索引和脱敏记录；可删除 |

只有绝对 XDG 路径有效。空值和相对路径会回退到默认位置。

显式配置文件会按绝对路径哈希建立独立的配置片段、缓存和状态命名空间，避免同名 Profile 相互污染。

## 网络与进程路径

### Git HTTPS

绑定仓库的凭据助手精确对应 Profile host。

`credential_mode` 为 `manage`、`command` 和 `none` 时都执行相同写入，执行顺序是：

1. 先用空值截断继承的凭据助手链；
2. 再调用 ghis 凭据助手；
3. `manage`/`command` 只在 HTTPS、host、credential username 和 token 都匹配时响应；`none` 直接拒绝。

否则返回 `quit=true`，不继续询问其他凭据助手，也不弹出认证提示。

`credential_mode` 为 `none` 时助手仍被调用，但返回 `quit=true` 和模式说明。它不会退回继承链，也不会改用另一个账号；SSH remote 不受影响。

### 取件来源

`manage` 通过以下命令取得 token：

```sh
gh auth token --hostname HOST --user LOGIN
```

`command` 改为执行 Profile 的 `credential_command`，逐项传递 argv，不经过 shell。命令失败或无输出时同样返回 `quit=true`。

两种方式都先清除继承的 GitHub CLI 环境变量，避免宿主的 token 覆盖结果。配置与实现细节见 [Security Boundaries](Security-Boundaries)。

### `gh`

ghis 不调用 `gh auth switch`。

每次运行时，它通过以下命令取得 token：

```sh
gh auth token --hostname HOST --user LOGIN
```

然后：

- 清除继承的 GitHub token/host 环境变量；
- 只在当前 `gh` 子进程中设置 `GH_HOST`；
- GitHub.com/Enterprise Cloud 使用 `GH_TOKEN`；
- 自建 GHES 使用 `GH_ENTERPRISE_TOKEN`。

取 token 前会检查目标 URL、`--hostname`、`--repo`/`-R`、`GH_REPO` 和当前 remote。

无法可靠判断的 alias 或 extension 会被拒绝。

`auth login`、`logout`、`switch`、`refresh` 需要修改 gh 的 keyring，因此不取 token：清除继承的 token 变量、设置 `GH_HOST` 后直接交给 gh。`refresh` 前会核对活动账号，与 Profile 不一致时停止。

### SSH transport 与 commit signing

两者可以独立配置。

- `external` 沿用用户 OpenSSH；
- `one-password` 和 `managed` 限制到指定 Agent/public key；
- 受限模式忽略用户 SSH config、连接复用和继承的 `GIT_SSH*` 覆盖。

详见 [Security Boundaries](Security-Boundaries)。

## 平台与 Shell 边界

Linux 和 macOS 使用 XDG 风格的配置、缓存和状态目录。

Windows 将这些角色映射到 `APPDATA` 和 `LOCALAPPDATA`，同时支持显式 `--config`。

四类目录保持分离，因此容器可以只读挂载配置和配置片段，同时让缓存、状态各自独立。

不要默认挂载 `~/.config/gh`。它可能暴露认证状态。优先在容器内登录，或显式注入短期 CI 凭据。

`command` 模式在容器里需要对应的外部凭据存储，而不只是 `gh` 的 keyring。挂载凭据存储会扩大容器的影响范围，应与注入短期 CI 凭据一并评估。

PowerShell 集成面向 PowerShell 7（`pwsh`）的当前用户/当前主机 Profile。Windows PowerShell 5.1 不属于自动安装目标。

Windows Agent launcher 不使用不安全的 batch `%*` 转发。无法提供透明且 argv 安全的 launcher 时，ghis 会停止并要求用户直接调用目标 CLI。

BSD 和其他 Unix 复用部分 Unix 核心，但在有真实运行时和打包证据前保持 experimental。

## 钩子只是补充检查

Git 支持 named 钩子时，ghis 注册 `prepare-commit-msg` 和 `pre-push`。

它不会覆盖：

- 传统 `.git/hooks/*`；
- `core.hooksPath`。

钩子可以在直接 Git 调用时检查实际 author/committer。启用 signing 时，也会检查 Agent、key 和 program。

钩子不替代包装器提供的：

- 每次解析；
- 远端目标校验；
- 进程级 token 环境；
- managed SSH 环境。

Git 不支持 named 钩子时，ghis 不安装会覆盖用户钩子的替代品。

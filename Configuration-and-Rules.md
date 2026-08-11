# 配置与规则

## 配置文件从哪里来

默认配置文件是：

```text
${XDG_CONFIG_HOME:-$HOME/.config}/ghis/config.toml
```

可以用全局参数 `--config PATH` 或环境变量 `GHIS_CONFIG` 选择另一份配置。ghis 不会把多份配置合并；本次选中的文件就是完整配置来源。使用非默认配置文件时，生成的 Git fragment 会按配置文件的绝对路径放进独立命名空间，避免两份配置中同名 Profile 相互覆盖。

配置格式当前为 `version = 1`。通过 ghis 的 CLI 或 TUI 修改时，程序会先校验引用关系，再加跨进程写锁并原子替换文件；现有注释和未知字段会尽量保留。直接手工编辑 TOML 后应运行 `ghis sync`，让生成片段和已登记仓库与新配置一致。

## 完整示例

```toml
version = 1

[behavior]
default_profile = "personal"
auto_bind = true
unresolved = "warn-and-continue"
credential_failure = "fail"
ssh_unmanaged = "warn-and-continue"
display_identity = "sensitive-commands"

[profiles.personal]
host = "github.com"
login = "alice"
git_name = "Alice"
git_email = "alice@users.noreply.github.com"

[profiles.personal.ssh]
mode = "external"

[profiles.work]
host = "github.com"
login = "alice-work"
git_name = "Alice Work"
git_email = "alice@company.example"

[profiles.work.ssh]
mode = "one-password"
public_key = "~/.ssh/alice-work-signing.pub"
fingerprint = "SHA256:REPLACE_ME"
agent_socket = "~/.1password/agent.sock"

[profiles.work.signing]
enabled = true
signing_key = "~/.ssh/alice-work-signing.pub"
program = "/opt/1Password/op-ssh-sign"

[[rules]]
id = "work-directory"
profile = "work"
priority = 100
gitdir = "~/src/work/**"

[[rules]]
id = "work-owner"
profile = "work"
priority = 50
host = "github.com"
owner = "alice-work"
```

`SHA256:REPLACE_ME` 只是占位符，必须替换为实际公钥指纹。只使用 HTTPS 且不启用 SSH commit signing 时，可以完全省略 Profile 的 `ssh` 和 `signing` 表。

## Profile

配置中的 `[profiles.<id>]` 是一套可选择的身份。`id` 是 ghis 内部引用名，不必等于 GitHub login，但必须非空且唯一。

| 字段 | 含义 |
| --- | --- |
| `host` | GitHub 主机，例如 `github.com` 或 GitHub Enterprise Server 主机。 |
| `login` | 该主机上已经由 `gh` 管理凭据的账号。 |
| `git_name` | 写入提交的作者/提交者姓名。 |
| `git_email` | 写入提交的作者/提交者邮箱。 |
| `ssh` | 可选的 SSH 传输设置；`external` 交给现有 SSH 配置，`one-password` / `managed` 限制到指定 Agent 和公钥。 |
| `signing` | 可选的 SSH commit signing 设置；开启后生成 `gpg.format=ssh`、签名公钥和 `commit.gpgSign=true`，显式配置或成功探测到签名程序时也会写入程序路径。 |

纳管 SSH 的配置只需要公钥路径、公钥指纹和 Agent socket；签名设置也应指向公钥或公钥文件。ghis 不复制私钥。SSH 传输与提交签名是两个用途：可以分别配置，也可以只启用签名。具体设置见 [1Password 与 SSH 签名](1Password-and-SSH-Signing)。

常用管理命令：

```sh
ghis profile list
ghis profile show personal
ghis profile edit personal --name "Alice" --email alice@example.com
ghis profile remove personal
```

删除 Profile 时，引用它的规则会一并删除；若它是默认 Profile，默认值会清空。已经写在仓库里的旧绑定不会被悄悄换成别的 Profile，后续操作会报告绑定失效，直到重新绑定或执行 `ghis unbind`。

## 身份解析顺序

ghis 按固定顺序选择 Profile，命中一项后就不再看后面的来源：

1. 本次显式指定的 `--profile ID` 或 `GHIS_PROFILE=ID`。
2. 当前仓库或 worktree 保存的 `ghis.profile` 绑定。
3. 当前仓库命中的最高优先级规则。
4. remote 的 owner 与某个 Profile 的 `login` 在同一主机上唯一对应。
5. `behavior.default_profile`。
6. 未解析。

显式指定或仓库绑定如果指向不存在的 Profile，ghis 包装执行 Git/gh 时会停止，不会继续向下寻找另一个账号。这样可以避免删除或改名 Profile 后静默使用错误身份。

显式 Profile、remote owner 推断和默认 Profile 都不会自动写入仓库。只有规则命中、`auto_bind = true`，并通过 wrapper 执行 Git 命令时，ghis 才把结果保存为仓库绑定；`auto_bind = false` 时，规则结果只对当前包装的命令生效。

## 规则怎样匹配

每个 `[[rules]]` 至少需要 `id`、`profile` 和 `priority`。`id` 在整份配置中唯一，`profile` 必须引用已存在的 Profile，`priority` 是整数。

可选条件如下：

| 条件 | 匹配方式 |
| --- | --- |
| `host` | 规范化后与 remote 主机相等。 |
| `owner` | 与 GitHub owner 比较，不区分 ASCII 大小写。 |
| `repo` | 与仓库名比较，不区分 ASCII 大小写。 |
| `remote` | 对完整 remote URL 做 glob 匹配。 |
| `gitdir` | 对 Git 实际管理目录做 glob 匹配；开头的 `~` 或 `~/` 会展开为当前用户主目录。 |

一条规则写了多个条件时，这些条件必须全部满足。没有填写的条件不参与判断。`remote` 和 `gitdir` 的 glob 会在配置校验阶段检查，非法模式会拒绝保存。

`priority` 不是概率或模糊“权重”，它只是确定的排序数字，数字越大越先使用。ghis 先丢弃所有低于最高命中优先级的规则：

- 最高优先级的规则都指向同一个 Profile 时，结果仍然唯一。
- 同一最高优先级指向多个不同 Profile 时，结果为歧义；ghis 不会从中随便挑一个。

例如路径规则使用 `priority = 100`，owner 规则使用 `priority = 50`，位于工作目录内的仓库会优先采用路径规则；其他属于该 owner 的仓库才采用 owner 规则。

常用管理命令：

```sh
ghis rule list
ghis rule add work-directory --profile work --priority 100 --gitdir '~/src/work/**'
ghis rule edit work-directory --profile work --priority 120 --gitdir '~/code/work/**'
ghis rule remove work-directory
```

`rule edit` 会用命令中给出的整条规则替换旧规则，因此要把仍需保留的条件一起写出。

## behavior 逐项说明

| 设置 | 默认值 | 实际作用 |
| --- | --- | --- |
| `default_profile` | 未设置 | 所有更高优先级来源都没有结果时使用的 Profile。空字符串或 `none` 表示关闭默认值。 |
| `auto_bind` | `true` | 唯一规则命中后，是否把结果写成当前仓库/worktree 的持久绑定。它不影响显式 Profile、owner 推断或默认 Profile。 |
| `unresolved` | `warn-and-continue` | 身份无法唯一解析时，警告后按原有 Git/gh 环境继续，或用 `fail` 停止 commit、push 等敏感操作。 |
| `credential_failure` | `fail` | 已选择 Profile 却无法从 `gh` 取得对应 token 时停止。v1 只有 `fail`，不能改成回退到其他账号。 |
| `ssh_unmanaged` | `warn-and-continue` | 操作可能通过 SSH 联网、但 Profile 没有纳管 SSH key 时，警告并交给系统 SSH，或用 `fail` 停止。 |
| `display_identity` | `sensitive-commands` | `always` 每次显示，`sensitive-commands` 只在敏感命令前显示，`never` 关闭包装器的身份横幅。 |

可以用 CLI 读写这些设置；键名带不带 `behavior.` 前缀都可以：

```sh
ghis config get display_identity
ghis config set display_identity always
ghis config set unresolved fail
ghis config set default_profile none
```

## 仓库绑定、worktree 和 fragment

执行 `ghis use PROFILE` 时，ghis 不会在项目工作目录创建配置文件，也不会改写全局 `user.name` 或 `user.email`。

对非 bare 仓库，ghis 启用 Git 原生的 `extensions.worktreeConfig`，并在当前 worktree 自己的 Git 配置中写入：

- `ghis.profile` 绑定标记；
- 指向 Profile fragment 的 `includeIf.gitdir:...path`；
- 当前 Profile 主机专用的 HTTPS credential helper；
- Git 支持 named hooks 时，由 ghis 管理的提交和 push 检查 hook。

`includeIf` 是 Git 自己的条件包含机制：只有实际 `gitdir` 满足条件时才加载对应 fragment。fragment 位于 XDG 配置目录，包含姓名、邮箱以及可选的受限 SSH 命令和提交签名设置。Profile 改动后只需重建这一个片段，所有引用它的 worktree 就会读到新值。

bare 仓库没有 worktree，因此绑定写入普通的 repository-local config。绑定和 fragment 的职责仍然相同。

`ghis sync` 会重建所有 Profile fragment，并根据状态索引检查以前登记过的绑定仓库；缺少或过期的 fragment include、主机专用 helper 和 named hooks 会被修复。仓库自身的 `ghis.profile` 始终是事实来源，状态索引不会替仓库凭空重新绑定身份。

## XDG 配置、缓存和状态

| 类型 | 默认路径 | 是否应保留 | 内容 |
| --- | --- | --- | --- |
| 配置 | `~/.config/ghis/config.toml` | 是 | Profile、规则和 behavior。 |
| 生成片段 | `~/.config/ghis/fragments/` | 可重建 | Profile 对应的 Git config fragment。 |
| 账号缓存 | `~/.cache/ghis/accounts.json` | 可删除 | `gh auth status` 得到的 host、login、验证状态等账号元数据，不含 token。 |
| 仓库索引 | `~/.local/state/ghis/repositories.json` | 可删除 | 配置文件路径、仓库/worktree 路径、Git 管理目录和 Profile ID。 |
| 操作记录 | `~/.local/state/ghis/ghis.log` | 可删除 | 有大小上限的绑定、解绑、同步检查/修复事件；记录时间、仓库路径、Profile ID 和固定动作类型。 |

如果设置了相应的绝对路径，`XDG_CONFIG_HOME`、`XDG_CACHE_HOME` 和 `XDG_STATE_HOME` 会替换表中的 `~/.config`、`~/.cache` 和 `~/.local/state`。相对的 XDG 路径会被忽略并使用默认位置。

删除 cache 只会让账号列表需要重新发现。删除 state 不会删除 Git 仓库里的真实绑定，但 `ghis sync` 将无法主动找到这些旧仓库，直到它们再次由 ghis 登记。不要把配置目录当作缓存删除；token 的持久化由 `gh` 自己的凭据存储负责，不在这些 XDG 文件里。

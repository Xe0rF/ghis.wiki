# Shell 集成

`ghis` 目前提供 zsh 集成。它定义 `git` 和 `gh` 两个 zsh 函数，将普通命令交给 `ghis` 处理；标准输入、输出、错误输出和退出状态会原样传递给真实的 Git 或 GitHub CLI。

## 安装和更新

先确保 `ghis` 可通过 `PATH` 找到，再在交互式 zsh 中执行：

```sh
ghis setup
```

首次执行会先询问确认，随后：

- 备份原 zsh 启动文件；
- 创建 `${XDG_CONFIG_HOME:-~/.config}/ghis/init.zsh`；
- 在 `.zshrc` 加入一个由 `ghis` 管理的 `source` 块。

如果设置了 `ZDOTDIR`，目标启动文件是 `$ZDOTDIR/.zshrc`，否则是 `~/.zshrc`。重复执行 `ghis setup` 只更新自己的标记块，不会重复追加，也不会修改 `PROMPT`、`RPROMPT` 或 Powerlevel10k 配置。

在脚本或非交互环境中，先检查生成结果，确认后再写入：

```sh
ghis setup --print
ghis setup --yes
```

安装后重新开启 zsh，或重新加载目标启动文件：

```sh
exec zsh
# 或：source "${ZDOTDIR:-$HOME}/.zshrc"
```

## 日常行为

启用后，下面的命令仍按原来的方式输入：

```sh
git status
git commit -m "更新文档"
git push
gh pr list
```

对于已解析 Profile 的仓库，wrapper 会在敏感操作前显示身份，并为 Git 的 HTTPS 凭据和 `gh` 子进程选择该 Profile 的 `gh` 账号。没有已绑定 Profile 的仓库遵循 `behavior.unresolved` 设置；默认是警告后继续。

wrapper 内部会设置 `GHIS_WRAPPER_ACTIVE=1` 防止递归。该变量是内部实现，日常使用不应手动设置。

每次进入目录时，初始化脚本会运行一次只读的 `git rev-parse --show-toplevel`，把结果保存为当前 shell 的 `GHIS_REPO_ROOT` 提示。它不联网、不打印输出，也不决定 Profile。若你的 zsh 已有需要独占的 `chpwd` 工作流，可在加载前设置：

```sh
export GHIS_DISABLE_CHPWD=1
```

## 临时绕过 wrapper

明确需要完全自行管理身份或认证时，可以只绕过一条命令：

```sh
GHIS_BYPASS=1 git status
GHIS_BYPASS=1 git push
GHIS_BYPASS=1 gh pr list
```

以下写法也会绕过 zsh 函数：

```sh
command git status
command gh pr list
/usr/bin/git status
```

绕过后不会显示身份横幅，也不会应用 ghis 的进程级 SSH 环境保护或 Profile HTTPS 凭据选择。它适合明确知道需要使用哪套 Git/gh 配置的场景，不应用于常规 commit 或 push。

如果 shell 中找不到 `ghis` 可执行文件，wrapper 会自动退回真实的 `git` 或 `gh`，避免阻断日常命令；这也意味着此时不会提供身份切换保护。

## 补全

`ghis completion zsh` 输出的是 wrapper 的补全桥接脚本，使已有 `_git` 和 `_gh` 补全函数继续服务于被包装后的命令。例如可将其写入 zsh 的函数搜索路径：

```sh
mkdir -p ~/.local/share/zsh/site-functions
ghis completion zsh > ~/.local/share/zsh/site-functions/_ghis
```

确保该目录在 `fpath` 中，并在 `compinit` 之前可见。脚本不会替换 GitHub CLI 或 Git 自己的补全逻辑。

## 卸载

运行：

```sh
ghis uninstall
```

它只删除 `.zshrc`（或 `$ZDOTDIR/.zshrc`）中完整的 ghis 管理块，保留原始备份和 `init.zsh`，方便恢复或检查。之后启动一个新的 zsh；当前 shell 已加载的函数会保留到该 shell 退出为止。

卸载 shell 集成不会解除任何仓库的 Profile 绑定。若要删除某个仓库绑定，请在仓库内运行 `ghis unbind`；升级程序后可重新运行 `ghis setup` 和 `ghis sync`。

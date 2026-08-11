# 开始使用

`ghis` 为每个 Git 工作树绑定一个 GitHub Profile。绑定后，普通的 `git commit`、`git push` 和 `gh pr ...` 会按该 Profile 使用提交姓名、邮箱和 `gh` 中对应账号的 HTTPS 凭据。

它不会调用 `gh auth switch`，也不会保存访问令牌或改写 remote。

## 前置条件

- Linux、zsh、Git 和 GitHub CLI（`gh`）可用。
- 已通过 `gh` 登录需要使用的 GitHub 账号。先运行 `gh auth status` 确认即可。
- 从源码安装还需要 Rust 1.97 或更高版本。

默认工作方式是 HTTPS。只要仓库的 remote 是 HTTPS，推送不需要 SSH key；`ghis` 会在需要时向 `gh` 请求选中账号的短暂 token，并交给当前 Git 进程。

## 安装

在项目根目录执行：

```sh
cargo install --locked --path .
ghis --version
```

`cargo install` 默认将程序放在 `~/.cargo/bin`。确认该目录已经在 `PATH` 中；`ghis setup` 写入的 zsh 初始化脚本会按 `PATH` 查找 `ghis`。

Arch Linux 也可以先生成本地归档，再用 pacman 安装：

```sh
scripts/package-release.sh
(cd packaging/arch && makepkg -si)
```

## 最短上手路径

先发现 `gh` 已保存的账号：

```sh
ghis discover
```

此命令只读取 `gh auth status` 并更新本地的非敏感账号缓存，不会切换 `gh` 的活动账号，也不会自动创建 Profile。

接着任选一种方式创建 Profile。

### 用 TUI 创建

运行：

```sh
ghis
```

TUI 默认读取账号缓存。按 `r` 可以在后台刷新账号；选中一个尚未创建 Profile 的账号后按 `Enter`，核对或编辑提交姓名和邮箱，再确认创建。对第二个账号重复一次即可。

常用按键为 `h/j/k/l`、`gg/G`、`Ctrl-u/Ctrl-d`、`/`、`n/N`、`Enter` 和 `Esc`。

### 用命令行创建

把示例值替换成从 `ghis discover` 得到的登录名，以及实际用于 Git 提交的姓名和邮箱：

```sh
ghis profile add personal \
  --login alice --name "Alice" --email alice@users.noreply.github.com

ghis profile add work \
  --login alice-work --name "Alice Work" --email alice@company.example
```

查看已创建的 Profile：

```sh
ghis profile list
ghis profile show personal
```

### 选择提交邮箱

GitHub 的 **Keep my email addresses private** 只会让 GitHub 网页操作默认使用 noreply 地址，不会自动修改本机 Git 配置。**Block command line pushes that expose my email** 也不会替你改写 commit；GitHub 检测到最近提交使用账号中的私有邮箱时会拒绝 push。

当前版本的 TUI 会尝试从 `GET /user/emails` 读取候选，按 primary、verified 排序后预填第一项。它不会读取上述两个开关，也不会主动优先 noreply；如果当前 `gh` token 没有该接口需要的额外 scope，就会要求手工填写。ghis 不会自动执行 `gh auth refresh`。

需要隐藏真实邮箱时，请在 GitHub 的 Emails 设置中确认该账号显示的 noreply 地址，并把它填入 Profile。现代格式通常是：

```text
ID+USERNAME@users.noreply.github.com
```

这里的 `ID` 是 GitHub 数字用户 ID，不是随意填写的序号。使用 ID-based 地址后，即使以后修改 username，旧提交仍能关联到账号。

GitHub 官方说明见 [Email addresses reference](https://docs.github.com/account-and-profile/reference/email-addresses-reference#your-noreply-email-address) 和 [Blocking command line pushes that expose your personal email address](https://docs.github.com/account-and-profile/how-tos/email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address)。

如果你使用的是 OpenPGP 智能卡签名，不要为此传 `--sign`。当前 `--sign` 是 SSH commit signing，会把 Git 的 `gpg.format` 设为 `ssh`。Profile 未启用该选项时，现有的 OpenPGP/GPG 签名设置不会被 Profile fragment 覆盖。

## 绑定仓库

进入仓库后，将它绑定到对应 Profile：

```sh
cd ~/src/project
ghis use work
```

也可以不切换目录：

```sh
ghis use work --repo ~/src/project
```

绑定写在 Git 管理目录的 worktree 级配置中，不会在项目工作树创建配置文件。每个 worktree 可以绑定不同 Profile。

确认当前解析结果和下一次敏感操作使用的身份：

```sh
ghis status
ghis status --json
```

解除当前仓库绑定：

```sh
ghis unbind
```

`ghis unbind --repo ~/src/project` 可用于不在仓库目录内的情况。

## 安装 shell 集成后照常工作

安装 zsh 集成并启动新的 zsh：

```sh
ghis setup
exec zsh
```

之后不需要在每条命令前写 `ghis`：

```sh
git commit -m "修复登录问题"
git push
gh pr list
```

在 commit、push 等敏感操作前，`ghis` 会显示当前 Profile 和提交身份，便于发现选错账号。绑定 Profile 的 HTTPS 操作取不到该账号凭据时会停止，不会回退到另一个账号。

若只想临时指定一次身份而不改变仓库绑定，可以显式调用：

```sh
ghis --profile personal git -- push
ghis --profile work gh -- pr list
```

有关 wrapper、绕过方式和卸载，请参阅 [Shell Integration](Shell-Integration)。

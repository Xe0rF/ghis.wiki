# 开发与打包

## 开发环境

项目使用 Rust 2024 edition，并由 `rust-toolchain.toml` 固定工具链。还需要 Git、GitHub CLI 和 zsh；SSH/1Password 相关检查需要 OpenSSH 工具，但测试不应访问真实 Agent 或 keyring。

常用开发命令：

```sh
cargo run -- --help
cargo run
cargo build --release --locked
```

无参数运行且 stdout 连接终端时会打开 TUI；在非交互输出中默认显示状态。

## 本地质量检查

提交前的基础检查与 CI 对齐：

```sh
cargo fmt --all -- --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
cargo doc --locked --no-deps
cargo deny check bans sources
cargo audit
```

依赖已经完整缓存时，可以给支持的 Cargo 命令加 `--offline`。测试必须使用临时 HOME/XDG、fake 外部命令和离线数据，不应读取真实 `gh` token、SSH Agent 或 1Password。

## 生成本地发布归档

运行：

```sh
scripts/package-release.sh
```

脚本会使用锁定依赖构建 release 二进制，在 `dist/` 生成当前平台的 `.tar.gz` 和 SHA-256 文件，并检查归档和 zsh completion。它还会重映射构建路径，减少产物中泄露本机用户名和目录的机会。

这只是本地发布产物。仓库当前没有可供用户下载的预编译版本，README 也不应把该归档写成现成安装渠道。

如果环境变量 `GHIS_RELEASE_TAG` 已设置，标签必须与 `Cargo.toml` 版本完全一致；例如 `0.1.0` 只接受 `v0.1.0`。

## Arch Linux 本地打包

Arch 配方位于 `packaging/arch/PKGBUILD`，不要把 `PKGBUILD` 放回项目根目录。先生成归档，再从配方目录运行 `makepkg`：

```sh
scripts/package-release.sh
(cd packaging/arch && makepkg -si)
```

README、LICENSE 或二进制变化都会改变归档校验和。更新配方前应重新生成归档并核对 SHA-256；不得用 `SKIP` 掩盖不一致。

该配方面向当前仓库的本地打包，不等于已经发布到 AUR。未来若发布 AUR，需要再决定源码包或 `-bin` 包，并补充真实 URL、远程 source 和 `.SRCINFO`。

## CI 与标签发布

CI 会执行格式检查、Clippy、测试、文档、依赖策略/安全审计和归档构建。标签工作流只有在验证任务全部通过后，才会创建 GitHub Release 并上传归档及校验文件。

配置好工作流不表示 Release 已经存在。创建标签、Release、远端仓库或上传产物都是外部写操作，应由维护者明确发起。

## 许可证元数据

Cargo 和 Arch 包均使用 SPDX 表达式 `AGPL-3.0-or-later`。发布归档必须包含完整 `LICENSE`；不要只保留简写或把它误写成仅限 `AGPL-3.0-only`。

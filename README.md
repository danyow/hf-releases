# hf 预编译二进制

[herdr-fleet](https://github.com/danyow/herdr-fleet)（hf）的 Rust 版静态二进制。源码仓库是私有的，这里只放发布产物，
由源码仓库的 CI 构建后镜像过来。

每个版本包含：

| 文件 | 平台 |
| --- | --- |
| `hf-x86_64-unknown-linux-musl` | Linux x86_64（静态链接） |
| `hf-aarch64-unknown-linux-musl` | Linux aarch64（静态链接） |
| `hf-aarch64-apple-darwin` | macOS Apple Silicon |
| `hf-x86_64-apple-darwin` | macOS Intel |
| `SHA256SUMS` | 上面各文件的校验和 |
| `VERSION` | 版本号 |

已装 hf 的机器用 `hf upgrade` 升级（校验后替换 `~/.local/bin/hf`，旧版本保留为 `hf.prev`，`hf upgrade --rollback` 回滚）。

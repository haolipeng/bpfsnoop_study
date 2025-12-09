<!--
 Copyright 2024 Leon Hwang.
 SPDX-License-Identifier: Apache-2.0
-->

# bpfsnoop

![](./img/logo.png)

`bpfsnoop` is a modernized kernel functions, kernel tracepoints and bpf programs tracing tool for the bpf era.

## Features and Usages

Please check [bpfsnoop.com](https://bpfsnoop.com) for more details.

### 📚 文档导航

| 文档 | 说明 | 适合人群 |
|-----|------|---------|
| **[🚀 快速入门](docs/QUICKSTART.md)** | 5 分钟上手指南，10 个最常用命令 | 新手用户 |
| **[🎯 实战入门](docs/PRACTICAL_GUIDE.md)** | **NEW!** 2-4 小时场景化教程，8 个真实调试案例 | 新手 & 进阶用户 ⭐ |
| **[📖 完整教程](docs/TUTORIAL.md)** | 全面的使用手册，包含详细示例和最佳实践 | 所有用户 |
| **[⚡ 命令速查表](docs/CHEATSHEET.md)** | 常用命令和选项快速参考 | 所有用户 |
| **[🎓 深度学习](LEARNING_GUIDE.md)** | 理论学习路径，深入理解 eBPF 原理 | 开发者 |
| **[🧪 动手实验](EXPERIMENTS.md)** | 8 个完整实验，巩固学习成果 | 学习者 |
| **[🔧 构建指南](docs/how_to_build.md)** | 编译和构建说明 | 开发者 |

## Quick Start

```bash
# Build
git submodule update --init --force --recursive
make

# Trace a kernel function
sudo ./bpfsnoop -k tcp_v4_connect

# Show function call graph
sudo ./bpfsnoop -k tcp_v4_connect -g

# Filter by PID
sudo ./bpfsnoop -k tcp_v4_connect --filter-pid 1234

# Trace ICMP packets
sudo ./bpfsnoop -k icmp_rcv --filter-pkt 'icmp' --output-pkt
```

See [Quick Start Guide](docs/QUICKSTART.md) for more examples.

## Acknowledgments

- [cilium/ebpf](https://github.com/cilium/ebpf) for interacting with bpf subsystem.
- [daludaluking/addr2line](https://github.com/daludaluking/addr2line) for translating addresses to file and line number by parsing debug info from vmlinux.
- [bpfsnoop/gapstone](https://github.com/bpfsnoop/gapstone) for disassembling machine native instructions.
- [jschwinger233/elibpcap](github.com/jschwinger233/elibpcap) for injecting pcap-filter expressions to bpf stubs.

## License

This project is licensed under the Apache-2.0 License - see the [LICENSE](LICENSE) file for details.

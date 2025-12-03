# bpfsnoop 用户手册与教程

> **版本**: 1.0
> **最后更新**: 2025-12-03
> **适用人群**: Linux 系统管理员、内核开发者、性能分析工程师

---

## 目录

- [简介](#简介)
- [安装与构建](#安装与构建)
- [快速入门](#快速入门)
- [核心功能详解](#核心功能详解)
- [实战示例](#实战示例)
- [高级用法](#高级用法)
- [命令行参数详解](#命令行参数详解)
- [故障排除](#故障排除)
- [最佳实践](#最佳实践)
- [FAQ](#faq)

---

## 简介

### 什么是 bpfsnoop？

bpfsnoop 是一个基于 eBPF 技术的现代化内核跟踪工具，它允许你在不修改内核代码、不重启系统的情况下，实时观察和分析：

- **内核函数**的执行情况
- **内核跟踪点**（tracepoint）的触发事件
- **BPF 程序**的运行状态
- **函数调用图**和执行路径
- **网络数据包**的处理流程
- **函数参数**和返回值

### 为什么选择 bpfsnoop？

相比传统的内核跟踪工具（如 ftrace、perf、SystemTap），bpfsnoop 具有以下优势：

| 特性 | bpfsnoop | ftrace | perf | SystemTap |
|-----|----------|--------|------|-----------|
| 零侵入性 | ✅ | ✅ | ✅ | ✅ |
| 安全性 | ✅ | ⚠️ | ✅ | ⚠️ |
| 易用性 | ✅ | ⚠️ | ⚠️ | ❌ |
| 动态过滤 | ✅ | ⚠️ | ❌ | ✅ |
| 函数调用图 | ✅ | ✅ | ❌ | ✅ |
| 包过滤 | ✅ | ❌ | ❌ | ⚠️ |
| 性能开销 | 低 | 低 | 中 | 高 |
| 内核版本要求 | 5.10+ | 任意 | 任意 | 任意 |

### 应用场景

- 🔍 **性能分析**：定位系统瓶颈，分析函数调用开销
- 🐛 **问题调试**：追踪内核函数执行路径，定位 bug
- 🌐 **网络分析**：跟踪数据包处理流程，诊断网络问题
- 🔒 **安全审计**：监控系统调用，检测异常行为
- 📚 **内核学习**：理解内核代码的实际执行过程

---

## 安装与构建

### 系统要求

#### 最低要求
- **操作系统**: Linux 内核 5.10+（推荐 5.15+）
- **架构**: x86_64 或 aarch64
- **权限**: root 或具有 CAP_BPF、CAP_PERFMON、CAP_NET_ADMIN 权限

#### 编译依赖
- **Go**: 1.24 或更高版本
- **Clang/LLVM**: 18 或更高版本
- **CMake**: 3.15+
- **autoconf**: 2.69+
- **bpftool**: 用于生成 vmlinux.h
- **git**: 用于克隆仓库和子模块

### 检查系统兼容性

```bash
# 检查内核版本
uname -r
# 输出应该 >= 5.10

# 检查内核是否启用 BPF
zgrep CONFIG_BPF /proc/config.gz | grep -v "^#"
# 应该看到 CONFIG_BPF=y

# 检查是否有 BTF 支持
ls /sys/kernel/btf/vmlinux
# 如果文件存在，说明支持 BTF

# 检查编译器版本
go version
# go version go1.24 或更高

clang --version
# clang version 18.0.0 或更高
```

### 从源码构建

#### Ubuntu/Debian 系统

```bash
# 1. 安装依赖
sudo apt-get update
sudo apt-get install -y \
    git \
    make \
    clang \
    llvm \
    libbpf-dev \
    bpftool \
    cmake \
    autoconf \
    pkg-config \
    golang-1.24

# 2. 克隆仓库
git clone https://github.com/bpfsnoop/bpfsnoop.git
cd bpfsnoop

# 3. 初始化子模块（包含 libpcap、libbpf、capstone）
git submodule update --init --force --recursive

# 4. 编译
make

# 5. 验证安装
sudo ./bpfsnoop --help
```

#### RHEL/CentOS/Fedora 系统

```bash
# 1. 安装依赖
sudo dnf install -y \
    git \
    make \
    clang \
    llvm \
    libbpf-devel \
    bpftool \
    cmake \
    autoconf \
    pkgconfig \
    golang

# 2-5. 与 Ubuntu 相同
```

#### 编译常见问题

**问题 1**: `vmlinux.h not found`

```bash
# 生成 vmlinux.h
sudo bpftool btf dump file /sys/kernel/btf/vmlinux format c > bpf/headers/vmlinux.h
```

**问题 2**: `submodule is empty`

```bash
# 重新初始化子模块
git submodule update --init --force --recursive
```

**问题 3**: `clang version too old`

```bash
# Ubuntu: 安装更新的 clang
sudo apt-get install clang-18

# 或者从 LLVM 官方安装
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 18
```

### 安装到系统

```bash
# 编译并安装
sudo make install

# 默认安装到 /usr/local/bin/bpfsnoop
bpfsnoop --help
```

---

## 快速入门

### 第一个示例：跟踪 TCP 连接

让我们从一个简单的例子开始，跟踪 `tcp_v4_connect` 函数（当应用程序建立 TCP 连接时会调用）。

```bash
# 在终端 1 中运行 bpfsnoop
sudo bpfsnoop -k tcp_v4_connect

# 在终端 2 中触发 TCP 连接
curl http://example.com
```

**输出示例**：

```
bpfsnoop is running..
[23:45:12] curl-12345  → tcp_v4_connect+0x0      return: 0
[23:45:12] curl-12345  → tcp_v4_connect+0x0      return: 0
```

**输出说明**：
- `[23:45:12]` - 事件时间戳
- `curl-12345` - 进程名称和 PID
- `→` - 函数退出（`←` 表示函数入口）
- `tcp_v4_connect+0x0` - 函数名称和偏移量
- `return: 0` - 函数返回值

### 第二个示例：查看函数参数

```bash
# 跟踪并输出函数的第一个参数（socket 结构）
sudo bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --output-arg 'sk->sk_family'
```

**输出示例**：

```
[23:50:15] curl-12350  → tcp_v4_connect+0x0      sk->sk_family: 2 (AF_INET)
```

### 第三个示例：过滤特定进程

```bash
# 只跟踪 PID 为 1234 的进程
sudo bpfsnoop -k tcp_v4_connect --filter-pid 1234
```

### 第四个示例：跟踪 ICMP 数据包

```bash
# 跟踪 ICMP 数据包的接收
sudo bpfsnoop -k icmp_rcv \
    --filter-pkt 'icmp and host 127.0.0.1' \
    --output-pkt

# 在另一个终端触发
ping -c 3 127.0.0.1
```

**输出示例**：

```
[23:55:20] ping-12400  → icmp_rcv+0x0   127.0.0.1:0 → 127.0.0.1:0 (ICMP)
```

---

## 核心功能详解

### 1. 内核函数跟踪 (`-k` / `--kfunc`)

#### 基本语法

```bash
-k '<函数名>[:<参数名>][:<参数类型>]'
```

#### 示例

```bash
# 1. 跟踪单个函数
sudo bpfsnoop -k tcp_v4_connect

# 2. 跟踪多个函数
sudo bpfsnoop -k tcp_v4_connect -k tcp_v6_connect

# 3. 使用通配符（跟踪所有以 tcp_ 开头的函数）
sudo bpfsnoop -k 'tcp_*'

# 4. 跟踪特定参数类型
sudo bpfsnoop -k 'tcp_v4_connect:sk:struct sock *'

# 5. 跟踪通用参数（所有具有 sk_buff 类型参数的函数）
sudo bpfsnoop -k '*:(struct sk_buff *)skb'
```

#### 通配符规则

- `*` - 匹配任意字符
- `?` - 匹配单个字符
- `[abc]` - 匹配 a、b 或 c
- `[!abc]` - 不匹配 a、b 或 c

**示例**：

```bash
# 跟踪所有 TCP 接收函数
sudo bpfsnoop -k 'tcp_*_rcv'

# 跟踪 IPv4 和 IPv6 的 connect
sudo bpfsnoop -k 'tcp_v[46]_connect'

# 跟踪除了 tcp_sendmsg 以外的 tcp_send* 函数
sudo bpfsnoop -k 'tcp_send*' -k '!tcp_sendmsg'
```

### 2. 内核跟踪点 (`-t` / `--tracepoint`)

跟踪点是内核中预定义的稳定跟踪接口。

```bash
# 1. 跟踪网络接收跟踪点
sudo bpfsnoop -t netif_receive_skb

# 2. 跟踪系统调用
sudo bpfsnoop -t 'syscalls:sys_enter_*'

# 3. 跟踪调度器事件
sudo bpfsnoop -t sched_switch -t sched_wakeup
```

**查看可用的跟踪点**：

```bash
# 列出所有跟踪点
ls /sys/kernel/debug/tracing/events/

# 列出网络相关的跟踪点
ls /sys/kernel/debug/tracing/events/net/
```

### 3. BPF 程序跟踪 (`-p` / `--prog`)

跟踪已加载的 BPF 程序的执行。

```bash
# 1. 通过 BPF 程序 ID 跟踪
sudo bpfsnoop -p 'id:123'

# 2. 通过程序名称跟踪
sudo bpfsnoop -p 'name:my_bpf_prog'

# 3. 通过 tag 跟踪
sudo bpfsnoop -p 'tag:a1b2c3d4e5f6g7h8'

# 4. 通过 pinned 文件跟踪
sudo bpfsnoop -p 'pinned:/sys/fs/bpf/my_prog'

# 5. 跟踪特定进程的所有 BPF 程序
sudo bpfsnoop -p 'pid:1234'

# 6. 跟踪所有 BPF 程序
sudo bpfsnoop -p '*'
```

**查看系统中的 BPF 程序**：

```bash
# 列出所有 BPF 程序
sudo bpftool prog list

# 查看特定程序的详细信息
sudo bpftool prog show id 123
```

### 4. 函数调用图 (`-g` / `--output-fgraph`)

生成函数的调用图，显示函数调用的层次关系。

```bash
# 1. 基本调用图
sudo bpfsnoop -k tcp_v4_connect -g

# 2. 限制调用深度（减少开销）
sudo bpfsnoop -k tcp_v4_connect -g --fgraph-max-depth 3

# 3. 只包含特定函数
sudo bpfsnoop -k tcp_v4_connect -g \
    --fgraph-include 'tcp_*' \
    --fgraph-include 'ip_*'

# 4. 排除特定函数（减少噪音）
sudo bpfsnoop -k tcp_v4_connect -g \
    --fgraph-exclude '_raw_*' \
    --fgraph-exclude 'lock_*'

# 5. 添加额外的子函数
sudo bpfsnoop -k tcp_v4_connect -g \
    --fgraph-extra 'tcp_send_mss'
```

**输出示例**：

```
[00:10:20] curl-12500
  → tcp_v4_connect
    → ip_route_connect
      → ip_route_output_flow
        → __ip_route_output_key
    → tcp_connect
      → tcp_connect_init
      → tcp_transmit_skb
    ← tcp_v4_connect return: 0
```

### 5. 参数过滤 (`--filter-arg`)

使用 C 表达式过滤函数调用，只显示满足条件的事件。

```bash
# 1. 过滤特定的 socket family
sudo bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --filter-arg 'sk->sk_family == 2'  # AF_INET

# 2. 过滤特定端口
sudo bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --filter-arg 'sk->sk_dport == 80 || sk->sk_dport == 443'

# 3. 组合条件
sudo bpfsnoop -k '__netif_receive_skb_core:skb:struct sk_buff *' \
    --filter-arg 'skb->len > 1500 && skb->protocol == 0x0800'

# 4. 过滤 BPF 程序类型
sudo bpfsnoop -k 'bpf_prog_load:attr:union bpf_attr *' \
    --filter-arg 'attr->prog_type == BPF_PROG_TYPE_TRACING'
```

**支持的 C 语法**：

- **算术运算符**: `+`, `-`, `*`, `/`, `%`
- **比较运算符**: `==`, `!=`, `>`, `<`, `>=`, `<=`
- **逻辑运算符**: `&&`, `||`, `!`
- **位运算符**: `&`, `|`, `^`, `~`, `<<`, `>>`
- **成员访问**: `->`, `.`
- **数组访问**: `[index]`
- **类型转换**: `(type)expr`
- **内置函数**: `sizeof()`, `buf()`, `pkt()`, `ip42()`

### 6. 网络包过滤 (`--filter-pkt`)

使用 pcap-filter 语法过滤网络数据包。

```bash
# 1. 过滤 ICMP 包
sudo bpfsnoop -k icmp_rcv --filter-pkt 'icmp'

# 2. 过滤特定主机
sudo bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'host 192.168.1.1'

# 3. 过滤特定端口
sudo bpfsnoop -k tcp_v4_rcv \
    --filter-pkt 'tcp port 80'

# 4. 组合过滤
sudo bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'tcp and src host 10.0.0.1 and dst port 443'

# 5. 过滤 DNS 查询
sudo bpfsnoop -k udp_rcv \
    --filter-pkt 'udp port 53'
```

**常用 pcap-filter 表达式**：

```bash
# 协议过滤
'tcp'                    # TCP 协议
'udp'                    # UDP 协议
'icmp'                   # ICMP 协议
'ip'                     # IPv4 协议
'ip6'                    # IPv6 协议

# 主机过滤
'host 192.168.1.1'       # 特定主机
'src host 10.0.0.1'      # 源主机
'dst host 10.0.0.2'      # 目标主机

# 端口过滤
'port 80'                # 任意方向的 80 端口
'src port 443'           # 源端口 443
'dst port 8080'          # 目标端口 8080
'portrange 1000-2000'    # 端口范围

# 网络过滤
'net 192.168.0.0/24'     # 子网
'net 192.168.0.0 mask 255.255.255.0'

# 组合过滤
'tcp and port 80'
'icmp or udp'
'not arp'
'tcp and (port 80 or port 443)'
```

### 7. 输出选项

#### 7.1 输出参数值 (`--output-arg`)

```bash
# 1. 输出单个字段
sudo bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --output-arg 'sk->sk_family'

# 2. 输出多个字段
sudo bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --output-arg 'sk->sk_family' \
    --output-arg 'sk->sk_dport' \
    --output-arg 'sk->sk_rcvbuf'

# 3. 输出复杂表达式
sudo bpfsnoop -k '__netif_receive_skb_core:skb:struct sk_buff *' \
    --output-arg 'skb->len' \
    --output-arg 'skb->data_len' \
    --output-arg 'skb->len - skb->data_len'  # 计算
```

#### 7.2 输出包信息 (`--output-pkt`)

```bash
# 显示数据包的源、目标 IP 和端口
sudo bpfsnoop -k icmp_rcv --output-pkt
```

**输出格式**：

```
[时间] 进程  → 函数  源IP:端口 → 目标IP:端口 (协议)
```

#### 7.3 输出调用栈 (`--output-stack`)

```bash
# 显示函数的调用栈
sudo bpfsnoop -k tcp_v4_connect --output-stack
```

**输出示例**：

```
[00:15:30] curl-12600  → tcp_v4_connect
  Stack trace:
    tcp_v4_connect+0x0
    __sys_connect+0x9e
    sys_connect+0x18
    do_syscall_64+0x5b
    entry_SYSCALL_64_after_hwframe+0x44
```

#### 7.4 输出指令执行路径 (`--output-insns`)

```bash
# 显示函数内部指令的执行路径
sudo bpfsnoop -k tcp_v4_connect --output-insns

# 或使用 (i) 前缀
sudo bpfsnoop -k '(i)tcp_v4_connect'
```

#### 7.5 输出 LBR 信息 (`--output-lbr`)

LBR（Last Branch Record）是 CPU 的硬件特性，记录最近的分支跳转。

```bash
# 输出分支跳转记录
sudo bpfsnoop -k tcp_v4_connect --output-lbr
```

### 8. 工作模式 (`-m` / `--mode`)

控制跟踪函数的入口、出口或两者。

```bash
# 1. 只跟踪函数退出（默认）
sudo bpfsnoop -k tcp_v4_connect -m exit

# 2. 只跟踪函数入口
sudo bpfsnoop -k tcp_v4_connect -m entry

# 3. 同时跟踪入口和退出
sudo bpfsnoop -k tcp_v4_connect -m entry,exit
```

**输出标识**：

- `→` - 函数退出（exit mode）
- `←` - 函数入口（entry mode）

---

## 实战示例

### 示例 1：诊断 TCP 连接慢的问题

**场景**：应用程序建立 TCP 连接很慢，需要找出瓶颈。

```bash
# 1. 跟踪完整的连接流程，输出调用图和时间
sudo bpfsnoop -k tcp_v4_connect -g \
    --fgraph-max-depth 5 \
    -m entry,exit

# 2. 在另一个终端触发连接
curl http://example.com

# 3. 分析输出，找出耗时最长的子函数
```

**输出分析**：

```
[10:30:00.000] curl-1000  ← tcp_v4_connect
[10:30:00.001]   ← ip_route_connect
[10:30:00.020]   → ip_route_connect  (耗时 19ms，瓶颈！)
[10:30:00.021]   ← tcp_connect
[10:30:00.022]   → tcp_connect
[10:30:00.025] → tcp_v4_connect return: 0
```

**结论**：`ip_route_connect` 耗时 19ms，可能是路由查找慢。

### 示例 2：追踪数据包丢失

**场景**：数据包在内核中丢失，需要找出丢包位置。

```bash
# 1. 跟踪所有 drop 相关的函数
sudo bpfsnoop -k '*drop*' -k '*free*' \
    --output-pkt \
    --filter-pkt 'host 192.168.1.100'

# 2. 或者跟踪特定的接收路径
sudo bpfsnoop -k __netif_receive_skb_core \
    -k ip_rcv \
    -k tcp_v4_rcv \
    --output-pkt \
    --filter-pkt 'tcp and host 192.168.1.100' \
    -m entry,exit

# 3. 发送测试包
ping 192.168.1.100

# 4. 查看哪个函数没有返回（说明包在那里被丢弃）
```

### 示例 3：分析 eBPF 程序性能

**场景**：eBPF 程序执行慢，需要优化。

```bash
# 1. 找到 BPF 程序 ID
sudo bpftool prog list | grep my_prog

# 2. 跟踪 BPF 程序及其调用的内核函数
sudo bpfsnoop -p 'id:123' -g --fgraph-max-depth 3

# 3. 触发 BPF 程序执行
# （取决于程序类型，如发送网络包、执行系统调用等）

# 4. 分析调用图，找出热点函数
```

### 示例 4：监控可疑的系统调用

**场景**：检测潜在的恶意行为，监控特定系统调用。

```bash
# 1. 监控 execve 系统调用（程序执行）
sudo bpfsnoop -k do_execve \
    --output-arg 'filename' \
    --output-stack

# 2. 监控 connect 系统调用（网络连接）
sudo bpfsnoop -k tcp_v4_connect -k tcp_v6_connect \
    --output-arg 'sk->sk_dport' \
    --filter-arg 'sk->sk_dport != 80 && sk->sk_dport != 443'

# 3. 监控文件打开
sudo bpfsnoop -k do_sys_open \
    --output-arg 'filename' \
    --filter-arg 'filename[0] == "/" && filename[1] == "e"'  # /etc/*
```

### 示例 5：XDP 程序调试

**场景**：调试 XDP（eXpress Data Path）程序。

```bash
# 1. 跟踪 XDP 程序的执行
sudo bpfsnoop -p 'name:my_xdp_prog' -g

# 2. 跟踪 XDP 相关的内核函数
sudo bpfsnoop -k 'xdp_*' --output-pkt

# 3. 发送测试包，观察 XDP 程序的行为
```

### 示例 6：理解内核网络栈

**场景**：学习 Linux 网络栈的实现。

```bash
# 1. 跟踪完整的接收路径
sudo bpfsnoop \
    -k __netif_receive_skb_core \
    -k ip_rcv \
    -k ip_rcv_finish \
    -k tcp_v4_rcv \
    -k tcp_rcv_established \
    --output-pkt \
    --output-stack \
    -m entry,exit

# 2. 发送一个 HTTP 请求
curl http://example.com

# 3. 观察数据包如何层层传递
```

---

## 高级用法

### 1. 反汇编内核函数 (`-d` / `--disasm`)

查看内核函数的汇编代码。

```bash
# 1. 反汇编函数
sudo bpfsnoop -k tcp_v4_connect -d

# 2. 指定反汇编字节数
sudo bpfsnoop -k tcp_v4_connect -d -B 512

# 3. 使用 Intel 语法（默认是 AT&T）
sudo bpfsnoop -k tcp_v4_connect -d --disasm-intel-syntax

# 4. 反汇编 BPF 程序
sudo bpfsnoop -p 'id:123' -d
```

**输出示例（AT&T 语法）**：

```asm
tcp_v4_connect:
  0: push   %rbp
  1: mov    %rsp,%rbp
  4: sub    $0x20,%rsp
  8: mov    %rdi,-0x8(%rbp)
  ...
```

**输出示例（Intel 语法）**：

```asm
tcp_v4_connect:
  0: push   rbp
  1: mov    rbp, rsp
  4: sub    rsp, 0x20
  8: mov    QWORD PTR [rbp-0x8], rdi
  ...
```

### 2. 查看函数原型 (`--show-func-proto`)

查看函数的参数类型和返回值类型。

```bash
# 1. 查看内核函数原型
sudo bpfsnoop -k tcp_v4_connect --show-func-proto

# 2. 查看 BPF 程序原型
sudo bpfsnoop -p 'id:123' --show-func-proto

# 3. 查看跟踪点原型
sudo bpfsnoop -t netif_receive_skb --show-func-proto
```

**输出示例**：

```c
int tcp_v4_connect(struct sock *sk, struct sockaddr *uaddr, int addr_len)
```

### 3. 查看结构体定义 (`-C` / `--show-type-proto`)

类似 `pahole` 工具，查看内核数据结构的定义。

```bash
# 1. 查看结构体
sudo bpfsnoop -C 'struct sock'

# 2. 查看联合体
sudo bpfsnoop -C 'union bpf_attr'

# 3. 查看枚举
sudo bpfsnoop -C 'enum bpf_prog_type'
```

**输出示例**：

```c
struct sock {
    struct sock_common __sk_common;          /*     0    88 */
    /* --- cacheline 1 boundary (64 bytes) was 24 bytes ago --- */
    socket_lock_t sk_lock;                   /*    88    32 */
    /* --- cacheline 1 boundary (64 bytes) was 56 bytes ago --- */
    atomic_t sk_drops;                       /*   120     4 */
    /* size: 1024, cachelines: 16, members: 89 */
};
```

### 4. 读取内核内存 (`--read`)

在不附加到函数的情况下，直接读取内核内存。

```bash
# 1. 读取全局变量
sudo bpfsnoop --read 'tcp_max_syn_backlog'

# 2. 读取内核数据结构
sudo bpfsnoop --read 'init_task.pid'
sudo bpfsnoop --read 'init_task.comm'

# 3. 使用复杂表达式
sudo bpfsnoop --read 'init_net.dev_base_head.next'
```

### 5. 限制输出事件数 (`--limit-events`)

```bash
# 只输出前 100 个事件后自动退出
sudo bpfsnoop -k tcp_v4_connect --limit-events 100
```

### 6. 输出到文件 (`-o` / `--output`)

```bash
# 1. 输出到文件
sudo bpfsnoop -k tcp_v4_connect -o /tmp/trace.log

# 2. 配合其他工具分析
sudo bpfsnoop -k tcp_v4_connect -o /tmp/trace.log
grep "return: -1" /tmp/trace.log  # 查找失败的调用
```

### 7. 跟踪内核模块函数 (`--kfunc-kmods`)

```bash
# 1. 跟踪特定内核模块的函数
sudo bpfsnoop -k 'nf_*' --kfunc-kmods nf_conntrack

# 2. 跟踪所有内核模块的函数
sudo bpfsnoop -k 'xfs_*' --kfunc-all-kmods
```

### 8. 详细日志 (`-v` / `--verbose`)

查看 bpfsnoop 的内部运行日志，用于调试。

```bash
sudo bpfsnoop -k tcp_v4_connect -v
```

**输出示例**：

```
Reading /proc/kallsyms ..
Current nofile rlimit: curr=1024 max=1048576
Detect 1 kernel functions traceable ..
Creating addr2line from vmlinux ..
Found vmlinux: /usr/lib/debug/boot/vmlinux-5.15.0-76-generic
Tracing bpf progs or kernel functions/tracepoints ..
bpfsnoop pid is 12345
bpfsnoop is running..
```

### 9. 组合使用多种功能

```bash
# 综合示例：跟踪 TCP 连接，输出调用图、参数、包信息
sudo bpfsnoop \
    -k 'tcp_v4_connect:sk:struct sock *' \
    -g \
    --fgraph-max-depth 3 \
    --output-arg 'sk->sk_dport' \
    --output-arg 'sk->sk_rcvbuf' \
    --output-stack \
    --filter-arg 'sk->sk_family == 2' \
    --limit-events 10 \
    -m entry,exit \
    -v \
    -o /tmp/tcp_trace.log
```

---

## 命令行参数详解

### 基本选项

| 参数 | 短选项 | 说明 |
|-----|-------|------|
| `--kfunc` | `-k` | 指定要跟踪的内核函数 |
| `--tracepoint` | `-t` | 指定要跟踪的内核跟踪点 |
| `--prog` | `-p` | 指定要跟踪的 BPF 程序 |
| `--mode` | `-m` | 跟踪模式：entry（入口）、exit（出口）或 entry,exit |
| `--verbose` | `-v` | 输出详细日志 |
| `--output` | `-o` | 输出文件路径 |

### 过滤选项

| 参数 | 说明 |
|-----|------|
| `--filter-pid` | 只跟踪指定 PID 的进程 |
| `--filter-arg` | 使用 C 表达式过滤函数参数 |
| `--filter-pkt` | 使用 pcap-filter 过滤网络包 |
| `--kfunc-kmods` | 只跟踪指定内核模块的函数 |
| `--kfunc-all-kmods` | 跟踪所有内核模块的函数 |

### 输出选项

| 参数 | 短选项 | 说明 |
|-----|-------|------|
| `--output-fgraph` | `-g` | 输出函数调用图 |
| `--output-arg` | - | 输出函数参数的值 |
| `--output-pkt` | - | 输出数据包信息 |
| `--output-stack` | - | 输出函数调用栈 |
| `--output-insns` | - | 输出指令执行路径 |
| `--output-lbr` | - | 输出 LBR 分支记录 |

### 函数调用图选项

| 参数 | 说明 |
|-----|------|
| `--fgraph-max-depth` | 调用图最大深度（默认 5） |
| `--fgraph-include` | 只包含特定函数 |
| `--fgraph-exclude` | 排除特定函数 |
| `--fgraph-extra` | 额外包含的函数（作为深度 1） |
| `--fgraph-proto` | 输出函数原型 |

### 反汇编选项

| 参数 | 短选项 | 说明 |
|-----|-------|------|
| `--disasm` | `-d` | 反汇编函数或 BPF 程序 |
| `--disasm-bytes` | `-B` | 反汇编的字节数 |
| `--disasm-intel-syntax` | - | 使用 Intel 汇编语法 |

### 信息查询选项

| 参数 | 短选项 | 说明 |
|-----|-------|------|
| `--show-func-proto` | - | 显示函数原型 |
| `--show-type-proto` | `-C` | 显示类型定义（如 struct、union） |
| `--read` | - | 读取内核内存 |

### 其他选项

| 参数 | 说明 |
|-----|------|
| `--limit-events` | 限制输出事件数量 |
| `--skip-tunnel` | 跳过隧道头部（如 VXLAN） |
| `--kernel-vmlinux` | 指定 vmlinux 目录 |

---

## 故障排除

### 问题 1：权限不足

**错误信息**：

```
Failed to load bpf spec: permission denied
```

**解决方案**：

```bash
# 方案 1：使用 sudo
sudo bpfsnoop -k tcp_v4_connect

# 方案 2：赋予 CAP_BPF 和 CAP_PERFMON 权限
sudo setcap cap_bpf,cap_perfmon=ep ./bpfsnoop
./bpfsnoop -k tcp_v4_connect
```

### 问题 2：内核不支持 eBPF

**错误信息**：

```
Failed to detect bpf features: operation not supported
```

**解决方案**：

```bash
# 检查内核版本
uname -r
# 需要 >= 5.10

# 检查内核配置
zgrep CONFIG_BPF /proc/config.gz
# 确保 CONFIG_BPF=y, CONFIG_BPF_SYSCALL=y

# 如果内核版本过低，升级内核
sudo apt-get install linux-image-generic-hwe-$(lsb_release -sr)
```

### 问题 3：找不到 BTF 信息

**错误信息**：

```
Failed to prepare kernel btf: no such file or directory
```

**解决方案**：

```bash
# 检查 BTF 文件是否存在
ls /sys/kernel/btf/vmlinux

# 如果不存在，安装 BTF
# Ubuntu/Debian:
sudo apt-get install linux-tools-common linux-tools-$(uname -r)

# 或者编译内核时启用 CONFIG_DEBUG_INFO_BTF=y
```

### 问题 4：函数未找到

**错误信息**：

```
Failed to find kernel functions: function 'xxx' not found
```

**解决方案**：

```bash
# 1. 检查函数是否存在
grep 'function_name' /proc/kallsyms

# 2. 函数可能被内联或优化掉
# 使用通配符或跟踪调用它的上层函数

# 3. 检查函数是否在内核模块中
lsmod | grep module_name
sudo bpfsnoop -k 'function_name' --kfunc-kmods module_name
```

### 问题 5：BPF 验证器错误

**错误信息**：

```
Failed to trace: BPF verifier error
```

**解决方案**：

```bash
# 1. 启用详细日志查看具体错误
sudo bpfsnoop -k tcp_v4_connect -v

# 2. 减少复杂度
# - 减少 --fgraph-max-depth
# - 简化 --filter-arg 表达式
# - 减少跟踪的函数数量

# 3. 检查内核版本是否太老
uname -r

# 4. 增加 BPF 验证器的复杂度限制
sudo sysctl -w kernel.unprivileged_bpf_disabled=0
```

### 问题 6：输出为空

**可能原因**：

1. 过滤条件太严格
2. 被跟踪的函数没有被调用
3. PID 过滤错误

**解决方案**：

```bash
# 1. 去掉所有过滤条件测试
sudo bpfsnoop -k tcp_v4_connect

# 2. 确认函数确实被调用
# 触发相应的操作（如建立网络连接）

# 3. 检查 PID 是否正确
ps aux | grep your_process
sudo bpfsnoop -k function_name --filter-pid correct_pid

# 4. 使用 -v 查看详细日志
sudo bpfsnoop -k tcp_v4_connect -v
```

### 问题 7：系统崩溃或卡死

**可能原因**：

函数调用图深度过大导致内核栈溢出。

**解决方案**：

```bash
# 1. 减小调用图深度
sudo bpfsnoop -k function_name -g --fgraph-max-depth 3

# 2. 不使用函数调用图
sudo bpfsnoop -k function_name

# 3. 使用 --fgraph-exclude 排除递归函数
sudo bpfsnoop -k function_name -g \
    --fgraph-exclude 'recursive_function'
```

### 问题 8：性能影响过大

**症状**：系统变慢，CPU 使用率高。

**解决方案**：

```bash
# 1. 减少跟踪的函数数量
# 不要使用 -k '*'

# 2. 使用更精确的过滤
sudo bpfsnoop -k function_name --filter-pid specific_pid

# 3. 不使用 --output-stack（开销大）

# 4. 减小函数调用图深度
sudo bpfsnoop -k function_name -g --fgraph-max-depth 2

# 5. 使用 --limit-events 限制输出
sudo bpfsnoop -k function_name --limit-events 1000
```

---

## 最佳实践

### 1. 性能考虑

#### ✅ 推荐做法

```bash
# 1. 使用精确的函数名而非通配符
sudo bpfsnoop -k tcp_v4_connect  # 好

# 2. 使用 PID 过滤
sudo bpfsnoop -k tcp_v4_connect --filter-pid 1234

# 3. 限制输出事件数
sudo bpfsnoop -k tcp_v4_connect --limit-events 100

# 4. 使用较小的调用图深度
sudo bpfsnoop -k tcp_v4_connect -g --fgraph-max-depth 3
```

#### ❌ 不推荐做法

```bash
# 1. 过度使用通配符
sudo bpfsnoop -k '*'  # 会跟踪大量函数，性能影响大

# 2. 过大的调用图深度
sudo bpfsnoop -k tcp_v4_connect -g --fgraph-max-depth 20  # 危险！

# 3. 在生产环境长时间运行而不限制事件数
sudo bpfsnoop -k tcp_v4_connect  # 可能产生大量输出
```

### 2. 调试策略

#### 从简单到复杂

```bash
# 步骤 1：基本跟踪
sudo bpfsnoop -k tcp_v4_connect

# 步骤 2：添加参数输出
sudo bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --output-arg 'sk->sk_dport'

# 步骤 3：添加过滤
sudo bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --output-arg 'sk->sk_dport' \
    --filter-arg 'sk->sk_dport == 80'

# 步骤 4：添加调用图
sudo bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --output-arg 'sk->sk_dport' \
    --filter-arg 'sk->sk_dport == 80' \
    -g --fgraph-max-depth 3
```

### 3. 安全建议

#### ⚠️ 风险函数

某些函数可能导致系统不稳定：

```bash
# 1. 避免跟踪调度器核心函数
# ❌ sudo bpfsnoop -k schedule
# ❌ sudo bpfsnoop -k __schedule

# 2. 避免跟踪锁函数
# ❌ sudo bpfsnoop -k _raw_spin_lock

# 3. 避免跟踪高频函数
# ❌ sudo bpfsnoop -k __x64_sys_read  # 调用频率极高
```

#### ✅ 安全做法

```bash
# 1. 先在测试环境验证

# 2. 使用 --limit-events 限制运行时间
sudo bpfsnoop -k function_name --limit-events 100

# 3. 准备好中断（Ctrl+C）

# 4. 在生产环境使用精确的过滤
sudo bpfsnoop -k function_name --filter-pid specific_pid
```

### 4. 输出处理

#### 实时分析

```bash
# 使用 grep 过滤输出
sudo bpfsnoop -k tcp_v4_connect | grep "return: -1"

# 统计调用次数
sudo bpfsnoop -k tcp_v4_connect | wc -l

# 查找特定 PID
sudo bpfsnoop -k tcp_v4_connect | grep "curl-1234"
```

#### 离线分析

```bash
# 1. 保存到文件
sudo bpfsnoop -k tcp_v4_connect -o /tmp/trace.log

# 2. 后续分析
grep "return: -1" /tmp/trace.log
awk '{print $3}' /tmp/trace.log | sort | uniq -c | sort -rn
```

### 5. 学习内核的方法

#### 从上到下

```bash
# 1. 从系统调用开始
sudo bpfsnoop -k do_sys_open --show-func-proto

# 2. 查看调用图
sudo bpfsnoop -k do_sys_open -g --fgraph-max-depth 2

# 3. 逐个深入子函数
sudo bpfsnoop -k vfs_open -g --fgraph-max-depth 2
```

#### 从下到上

```bash
# 1. 从底层驱动开始
sudo bpfsnoop -k e1000_xmit_frame

# 2. 向上追踪
sudo bpfsnoop -k dev_hard_start_xmit

# 3. 继续向上
sudo bpfsnoop -k dev_queue_xmit
```

---

## FAQ

### Q1: bpfsnoop 与 ftrace、perf 的区别？

**A**:

| 特性 | bpfsnoop | ftrace | perf |
|-----|----------|--------|------|
| 易用性 | 高（单一命令） | 中（需配置） | 中（复杂选项） |
| 动态过滤 | 强（C 表达式） | 弱 | 无 |
| 包过滤 | 支持 | 不支持 | 不支持 |
| 安全性 | 高（BPF 验证器） | 中 | 高 |
| 开销 | 低 | 低 | 中 |

### Q2: bpfsnoop 适合在生产环境使用吗？

**A**: 谨慎使用。虽然 bpfsnoop 基于 eBPF，具有安全保障，但在生产环境使用时应：

1. 先在测试环境验证
2. 使用精确的过滤条件
3. 限制输出事件数（`--limit-events`）
4. 避免跟踪高频函数
5. 不使用函数调用图或使用小深度

### Q3: 可以跟踪用户态函数吗？

**A**: 不可以。bpfsnoop 专注于内核跟踪。用户态函数跟踪可以使用：

- `uprobe`（eBPF 用户态探针）
- `gdb`
- `strace`（系统调用）
- `ltrace`（库函数）

### Q4: 为什么有些函数无法跟踪？

**A**: 可能的原因：

1. **函数被内联**：编译器优化时将小函数内联到调用处
2. **函数是 static**：且没有被外部调用
3. **函数在内核模块中**：需要使用 `--kfunc-kmods`
4. **内核未启用 BTF**：无法获取函数信息
5. **函数名拼写错误**：使用 `grep function_name /proc/kallsyms` 确认

### Q5: 如何减少性能开销？

**A**:

```bash
# 1. 精确匹配函数名
-k tcp_v4_connect  # 而不是 -k 'tcp_*'

# 2. 使用 PID 过滤
--filter-pid 1234

# 3. 使用参数过滤
--filter-arg 'sk->sk_dport == 80'

# 4. 限制事件数
--limit-events 1000

# 5. 不使用调用图或使用小深度
-g --fgraph-max-depth 2

# 6. 不使用 --output-stack（开销较大）
```

### Q6: 如何查看结构体成员？

**A**:

```bash
# 方法 1：使用 -C 选项
sudo bpfsnoop -C 'struct sock'

# 方法 2：使用 bpftool
sudo bpftool btf dump file /sys/kernel/btf/vmlinux format c | grep -A 50 'struct sock {'

# 方法 3：查看内核源码
# https://github.com/torvalds/linux
```

### Q7: 可以跟踪内核模块的函数吗？

**A**: 可以。

```bash
# 1. 查看内核模块
lsmod

# 2. 跟踪特定模块的函数
sudo bpfsnoop -k 'nf_nat_*' --kfunc-kmods nf_nat

# 3. 跟踪所有模块的函数
sudo bpfsnoop -k 'xfs_*' --kfunc-all-kmods
```

### Q8: 如何保存和分享跟踪结果？

**A**:

```bash
# 1. 保存到文件
sudo bpfsnoop -k tcp_v4_connect -o trace.log

# 2. 保存为 JSON（需要后处理）
sudo bpfsnoop -k tcp_v4_connect -o trace.txt
# 然后自己编写脚本转换为 JSON

# 3. 使用 script 命令记录完整会话
script -c "sudo bpfsnoop -k tcp_v4_connect" trace.log
```

### Q9: 如何跟踪特定容器内的事件？

**A**:

```bash
# 1. 找到容器内主进程的 PID
docker inspect -f '{{.State.Pid}}' container_name

# 2. 使用 PID 过滤
sudo bpfsnoop -k tcp_v4_connect --filter-pid PID

# 3. 或者在容器内运行 bpfsnoop（需要特权）
docker exec --privileged container_name bpfsnoop -k tcp_v4_connect
```

### Q10: 如何排查 "BPF verifier error"？

**A**:

```bash
# 1. 启用详细日志查看错误详情
sudo bpfsnoop -k function_name -v

# 2. 简化跟踪
# - 去掉 -g（调用图）
# - 简化 --filter-arg
# - 减少跟踪的函数数量

# 3. 检查内核版本
uname -r  # 推荐 5.15+

# 4. 更新内核
sudo apt-get install linux-image-generic-hwe-$(lsb_release -sr)
```

---

## 附录

### A. C 表达式语法参考

#### 支持的运算符

```c
// 算术运算符
+  -  *  /  %

// 比较运算符
==  !=  >  <  >=  <=

// 逻辑运算符
&&  ||  !

// 位运算符
&  |  ^  ~  <<  >>

// 成员访问
->  .

// 数组访问
[index]

// 类型转换
(type)expr
```

#### 内置函数

```c
// sizeof - 获取类型大小
sizeof(struct sock)

// buf - 读取内存缓冲区
buf(ptr, len)

// pkt - 读取数据包内容
pkt(offset, len)

// ip42 - 获取 IPv4 地址的字节
ip42(addr, index)  // index: 0-3
```

#### 示例表达式

```c
// 过滤 TCP 端口
sk->sk_dport == 80 || sk->sk_dport == 443

// 过滤大包
skb->len > 1500

// 组合条件
skb->protocol == 0x0800 && (skb->pkt_type == 0 || skb->pkt_type == 1)

// 使用 sizeof
sizeof(sk->sk_rcvbuf) > 8192

// 读取字符串前 4 字节
buf(filename, 4) == 0x6374652f  // "/etc"
```

### B. pcap-filter 语法参考

#### 基本语法

```
# 协议
tcp, udp, icmp, ip, ip6, arp

# 方向
src, dst

# 类型
host, net, port, portrange

# 逻辑运算
and, or, not, &&, ||, !
```

#### 常用示例

```bash
# 单协议
'tcp'
'icmp'

# 主机过滤
'host 192.168.1.1'
'src host 10.0.0.1'
'dst host 8.8.8.8'

# 端口过滤
'port 80'
'src port 443'
'dst port 22'
'portrange 1000-2000'

# 网络过滤
'net 192.168.0.0/24'
'src net 10.0.0.0/8'

# 组合过滤
'tcp and port 80'
'tcp and (port 80 or port 443)'
'host 192.168.1.1 and not port 22'

# 协议特定
'tcp[tcpflags] & tcp-syn != 0'  # SYN 包
'icmp[icmptype] == icmp-echo'   # ICMP echo
```

### C. 内核版本兼容性

| 功能 | 最低内核版本 | 推荐版本 |
|-----|------------|---------|
| 基本 eBPF | 4.0 | 5.10+ |
| BTF | 5.0 | 5.10+ |
| fentry/fexit | 5.5 | 5.10+ |
| BPF trampoline | 5.5 | 5.10+ |
| 函数调用图 | 5.5 | 5.15+ |
| bpf_probe_read_kernel | 5.5 | 5.10+ |

### D. 有用的资源

#### 官方文档
- bpfsnoop 官网: https://bpfsnoop.com
- GitHub 仓库: https://github.com/bpfsnoop/bpfsnoop

#### eBPF 学习资源
- eBPF 官网: https://ebpf.io
- cilium/ebpf 文档: https://pkg.go.dev/github.com/cilium/ebpf
- BPF 性能工具书: http://www.brendangregg.com/bpf-performance-tools-book.html

#### 内核文档
- Linux 内核源码: https://github.com/torvalds/linux
- 内核文档: https://www.kernel.org/doc/html/latest/

#### 社区
- eBPF Slack: https://ebpf.io/slack
- BPF 邮件列表: http://vger.kernel.org/vger-lists.html#bpf

---

## 总结

bpfsnoop 是一个强大而易用的内核跟踪工具，通过 eBPF 技术提供了：

✅ **零侵入性**：无需修改内核或重启系统
✅ **强大过滤**：C 表达式和 pcap-filter 语法
✅ **丰富输出**：调用图、参数、堆栈、包信息
✅ **高性能**：低开销的 eBPF 实现
✅ **安全性**：BPF 验证器保障内核安全

希望本教程能帮助你快速上手 bpfsnoop，探索 Linux 内核的奥秘！

如有问题或建议，请访问 [GitHub Issues](https://github.com/bpfsnoop/bpfsnoop/issues)。

---

**文档版本**: 1.0
**最后更新**: 2025-12-03
**许可证**: Apache-2.0

# bpfsnoop 实验手册

> **适用对象**: 完成理论学习，准备动手实践的开发者
> **前置条件**: 已阅读 `LEARNING_GUIDE.md` 前三个阶段
> **实验时长**: 每个实验 20-40 分钟，共约 4-6 小时

---

## 📋 目录

- [实验环境准备](#实验环境准备)
- [实验 1: 基础跟踪 - TCP 连接](#实验-1-基础跟踪---tcp-连接)
- [实验 2: 参数过滤 - BPF 程序加载](#实验-2-参数过滤---bpf-程序加载)
- [实验 3: 调用栈分析 - 系统调用追踪](#实验-3-调用栈分析---系统调用追踪)
- [实验 4: 函数调用图 - 网络协议栈](#实验-4-函数调用图---网络协议栈)
- [实验 5: 网络包过滤 - ICMP 跟踪](#实验-5-网络包过滤---icmp-跟踪)
- [实验 6: 高级过滤 - 复杂表达式](#实验-6-高级过滤---复杂表达式)
- [实验 7: 指令级跟踪 - 代码执行路径](#实验-7-指令级跟踪---代码执行路径)
- [实验 8: 自定义 - 修改 BPF 程序](#实验-8-自定义---修改-bpf-程序)
- [故障排查指南](#故障排查指南)
- [实验验证检查清单](#实验验证检查清单)

---

## 实验环境准备

### 1. 系统要求

```bash
# 检查 Linux 内核版本 (需要 5.10+，推荐 5.15+)
uname -r

# 检查是否有 root 权限
sudo -v

# 检查 BPF 特性支持
sudo cat /sys/kernel/debug/tracing/available_filter_functions | head -5

# 检查 BTF 支持
ls -lh /sys/kernel/btf/vmlinux
```

**预期输出**:
```
5.15.0-91-generic  # 或更高版本
[sudo] password for user:
tcp_v4_connect
tcp_v6_connect
...
-r--r--r-- 1 root root 5.2M /sys/kernel/btf/vmlinux
```

### 2. 构建 bpfsnoop

```bash
# 克隆仓库 (如果还没有)
cd /home/work/bpfsnoop

# 初始化子模块
git submodule update --init --force --recursive

# 构建
make

# 验证构建成功
./bpfsnoop --help
```

**预期输出**:
```
bpfsnoop - eBPF-based kernel function tracer

Usage:
  bpfsnoop [flags]

Flags:
  -k, --kfunc string        Kernel function to trace
  -t, --tracepoint string   Tracepoint to trace
  -p, --prog string         BPF program to trace
  ...
```

### 3. 准备测试工具

```bash
# 构建测试工具
cd cmd/localtest && go build
cd ../xdpcrc && go build
cd ../..

# 验证
./cmd/localtest/localtest --help
./cmd/xdpcrc/xdpcrc --help
```

### 4. 准备多终端环境

建议使用 tmux 或多个终端窗口：
- **终端 1**: 运行 bpfsnoop
- **终端 2**: 触发事件（执行命令）
- **终端 3**: 查看日志/调试信息（可选）

```bash
# 安装 tmux (如果没有)
sudo apt-get install tmux

# 启动 tmux 会话
tmux new -s bpfsnoop-lab

# 分屏 (Ctrl+b 然后按 ")
# 切换窗格 (Ctrl+b 然后按方向键)
```

---

## 实验 1: 基础跟踪 - TCP 连接

### 实验目标
- 理解 main.go → BPF 程序 → 事件处理的完整流程
- 观察函数参数和返回值
- 理解 fentry/fexit 事件

### 实验步骤

#### 步骤 1: 启动基础跟踪

**终端 1**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect
```

**预期输出**:
```
(等待事件...)
```

#### 步骤 2: 触发 TCP 连接

**终端 2**:
```bash
# 方法 1: 使用 curl
curl http://example.com

# 方法 2: 使用 wget
wget http://example.com -O /dev/null

# 方法 3: 使用 nc
nc -v example.com 80
```

#### 步骤 3: 观察输出

**终端 1 应该显示**:
```
[timestamp] tcp_v4_connect(sk=0xffff888012345678)
  pid=12345 comm=curl cpu=0
  → 0
```

**输出解读**:
```
[timestamp]          ← 事件发生时间
tcp_v4_connect       ← 被跟踪的函数名
(sk=0xffff...)       ← 函数参数 (struct sock *sk)
pid=12345            ← 进程 ID
comm=curl            ← 进程名
cpu=0                ← 执行的 CPU 编号
→ 0                  ← 返回值 (0 表示成功)
```

#### 步骤 4: 启用详细日志

**终端 1** (Ctrl+C 停止之前的命令):
```bash
sudo ./bpfsnoop -v -k tcp_v4_connect
```

**观察详细输出**:
```
[DEBUG] Loading kernel symbols from /proc/kallsyms...
[DEBUG] Found 123456 kernel symbols
[DEBUG] Loading kernel BTF from /sys/kernel/btf/vmlinux...
[DEBUG] Detecting BPF features...
[DEBUG] Found function: tcp_v4_connect at 0xffffffffc0123456
[DEBUG] Function has 1 parameter
[DEBUG] Attaching fentry program...
[DEBUG] Attaching fexit program...
[DEBUG] Ringbuf reader started, waiting for events...

[timestamp] tcp_v4_connect(sk=0xffff888012345678)
  pid=12345 comm=curl cpu=0
  → 0
```

### 实验验证

**检查点**:
- [ ] 成功启动 bpfsnoop，无错误信息
- [ ] 触发 TCP 连接后看到事件输出
- [ ] 输出包含正确的进程名 (curl/wget/nc)
- [ ] 返回值为 0（成功）或 -1（失败）
- [ ] 详细日志显示 BPF 程序加载过程

### 思考题

1. **为什么有时候看不到事件？**
   - 提示：某些程序可能使用 IPv6 (tcp_v6_connect)

2. **sk 参数的值是什么？**
   - 提示：这是内核 `struct sock` 结构体的地址

3. **返回值 -1 是什么意思？**
   - 提示：查看 errno 值，可能是连接被拒绝

### 扩展挑战

```bash
# 挑战 1: 同时跟踪 IPv4 和 IPv6
sudo ./bpfsnoop -k 'tcp_v*_connect'

# 挑战 2: 只跟踪失败的连接
sudo ./bpfsnoop -k tcp_v4_connect --filter-arg 'ret != 0'

# 挑战 3: 输出更多参数信息
sudo ./bpfsnoop -k tcp_v4_connect --output-arg 'sk->__sk_common.skc_daddr'
```

---

## 实验 2: 参数过滤 - BPF 程序加载

### 实验目标
- 理解 C 表达式编译器的工作原理
- 学习如何在内核态过滤事件
- 对比内核态过滤和用户态过滤的性能差异

### 实验步骤

#### 步骤 1: 跟踪所有 BPF 程序加载

**终端 1**:
```bash
sudo ./bpfsnoop -k bpf_prog_load
```

#### 步骤 2: 触发 BPF 程序加载

**终端 2**:
```bash
# 加载 XDP 程序
cd cmd/xdpcrc
sudo ./xdpcrc -d lo

# 你会看到多个 bpf_prog_load 事件
```

**终端 1 输出** (会有很多事件):
```
[12:34:56.001] bpf_prog_load(attr=0x...)
[12:34:56.002] bpf_prog_load(attr=0x...)
[12:34:56.003] bpf_prog_load(attr=0x...)
... (可能 10+ 个事件)
```

#### 步骤 3: 使用参数过滤，只跟踪 XDP 程序

**终端 1** (Ctrl+C 重新运行):
```bash
sudo ./bpfsnoop -k bpf_prog_load \
    --filter-arg 'attr->prog_type == BPF_PROG_TYPE_XDP'
```

**解释**:
- `attr`: bpf_prog_load 的第一个参数 (union bpf_attr *)
- `->prog_type`: 访问结构体字段
- `BPF_PROG_TYPE_XDP`: 常量值 (值为 6)

#### 步骤 4: 再次触发

**终端 2**:
```bash
# 先卸载
sudo ./xdpcrc -d lo -u

# 再加载
sudo ./xdpcrc -d lo
```

**终端 1 输出** (只有 1 个事件):
```
[12:34:56.123] bpf_prog_load(attr=0x...)
  pid=12345 comm=xdpcrc cpu=0
  → 3  (文件描述符)
```

#### 步骤 5: 对比性能

**无过滤** (所有事件都发送到用户态):
```bash
sudo ./bpfsnoop -k bpf_prog_load
# 触发后观察事件数量
```

**有过滤** (在内核态过滤):
```bash
sudo ./bpfsnoop -k bpf_prog_load \
    --filter-arg 'attr->prog_type == BPF_PROG_TYPE_XDP'
# 触发后观察事件数量 (应该少很多)
```

### 实验验证

**检查点**:
- [ ] 无过滤时能看到多个 bpf_prog_load 事件
- [ ] 有过滤时只看到 XDP 类型的事件
- [ ] 过滤表达式编译成功，无报错
- [ ] 理解过滤发生在内核态

### 思考题

1. **为什么无过滤时会有多个事件？**
   - 提示：一个 XDP 程序可能需要加载多个 BPF 程序（辅助程序）

2. **过滤发生在哪里？**
   - 答案：内核态，在 BPF 程序中直接求值

3. **如果过滤条件错误会怎样？**
   - 答案：编译时会报错，或者验证器拒绝加载

### 扩展挑战

```bash
# 挑战 1: 过滤 TC (Traffic Control) 程序
sudo ./bpfsnoop -k bpf_prog_load \
    --filter-arg 'attr->prog_type == BPF_PROG_TYPE_SCHED_CLS'

# 挑战 2: 复杂过滤条件 (逻辑与)
sudo ./bpfsnoop -k bpf_prog_load \
    --filter-arg 'attr->prog_type == BPF_PROG_TYPE_XDP && attr->insn_cnt > 100'

# 挑战 3: 指针解引用
sudo ./bpfsnoop -k tcp_v4_connect \
    --filter-arg '*sk->__sk_common.skc_state == TCP_CLOSE'

# 挑战 4: 输出自定义字段
sudo ./bpfsnoop -k bpf_prog_load \
    --output-arg 'attr->prog_type' \
    --output-arg 'attr->insn_cnt'
```

---

## 实验 3: 调用栈分析 - 系统调用追踪

### 实验目标
- 理解调用栈输出
- 学习符号化和源代码行号映射
- 分析函数调用关系

### 实验步骤

#### 步骤 1: 启用调用栈输出

**终端 1**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect --output-stack
```

#### 步骤 2: 触发事件

**终端 2**:
```bash
curl http://example.com
```

#### 步骤 3: 观察调用栈

**终端 1 输出**:
```
[12:34:56.123] tcp_v4_connect(sk=0xffff...)
  pid=12345 comm=curl cpu=0

  调用栈:
    tcp_v4_connect+0x0          [tcp_ipv4.c:123]
    __sys_connect+0x123         [socket.c:1234]
    __x64_sys_connect+0x45      [syscall_wrapper.h:56]
    do_syscall_64+0x67          [entry_64.S:89]
    entry_SYSCALL_64+0x89       [entry_64.S:120]

  → 0
```

**调用栈解读**:
```
调用栈是自底向上的:

  entry_SYSCALL_64        ← 系统调用入口 (汇编)
     ↓
  do_syscall_64           ← 系统调用分发
     ↓
  __x64_sys_connect       ← connect 系统调用包装
     ↓
  __sys_connect           ← 实际的 connect 实现
     ↓
  tcp_v4_connect          ← TCP 协议层连接 (被跟踪函数)
```

#### 步骤 4: 对比不同进程的调用栈

**终端 2**:
```bash
# 使用不同工具触发
curl http://example.com    # 调用栈 1
wget http://example.com    # 调用栈 2
nc example.com 80          # 调用栈 3
```

**观察**: 调用栈的差异

#### 步骤 5: 启用地址到行号映射

**前置条件**: 需要 vmlinux 调试符号

```bash
# 检查是否有 vmlinux
ls -lh /usr/lib/debug/boot/vmlinux-$(uname -r)

# 如果没有，安装调试符号 (Ubuntu)
sudo apt-get install linux-image-$(uname -r)-dbgsym
```

**终端 1**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect --output-stack --vmlinux /usr/lib/debug/boot/vmlinux-$(uname -r)
```

**输出会包含源文件和行号**:
```
tcp_v4_connect+0x0          net/ipv4/tcp_ipv4.c:123
__sys_connect+0x123         net/socket.c:1234
...
```

### 实验验证

**检查点**:
- [ ] 成功输出调用栈
- [ ] 调用栈包含符号名称
- [ ] 调用栈自底向上排列
- [ ] 能看到系统调用入口 (entry_SYSCALL_64)
- [ ] (可选) 能看到源文件和行号

### 思考题

1. **为什么调用栈是自底向上的？**
   - 提示：这是从用户态到内核态的调用顺序

2. **+0x123 是什么意思？**
   - 答案：函数内的偏移量（从函数起始地址算起）

3. **如果看不到符号名，只有地址怎么办？**
   - 提示：检查 /proc/kallsyms 是否可读

### 扩展挑战

```bash
# 挑战 1: 对比调用图和调用栈的区别
# 调用栈: 谁调用了这个函数 (向上追溯)
sudo ./bpfsnoop -k tcp_v4_connect --output-stack

# 调用图: 这个函数调用了谁 (向下追踪)
sudo ./bpfsnoop -k tcp_v4_connect -g

# 挑战 2: 限制栈深度
sudo ./bpfsnoop -k tcp_v4_connect --output-stack --stack-depth 5

# 挑战 3: 跟踪内核模块函数
sudo ./bpfsnoop -k nf_conntrack_in --output-stack
```

---

## 实验 4: 函数调用图 - 网络协议栈

### 实验目标
- 理解函数调用图的生成
- 分析函数之间的调用关系
- 观察函数执行时间

### 实验步骤

#### 步骤 1: 生成简单调用图

**终端 1**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect -g
```

#### 步骤 2: 触发事件

**终端 2**:
```bash
curl http://example.com
```

#### 步骤 3: 观察调用图

**终端 1 输出** (示例):
```
[12:34:56.100] tcp_v4_connect() {
  [12:34:56.101]   inet_hash_connect() {
    [12:34:56.102]     __inet_hash_connect() {
    } /* __inet_hash_connect: 50 us */
  } /* inet_hash_connect: 100 us */
  [12:34:56.103]   ip_route_connect() {
    [12:34:56.104]     ip_route_output_flow() {
    } /* ip_route_output_flow: 80 us */
  } /* ip_route_connect: 120 us */
  [12:34:56.105]   tcp_connect() {
  } /* tcp_connect: 200 us */
} /* tcp_v4_connect: 500 us */
```

**调用图解读**:
```
tcp_v4_connect (总耗时: 500 us)
  ├─ inet_hash_connect (100 us)
  │   └─ __inet_hash_connect (50 us)
  ├─ ip_route_connect (120 us)
  │   └─ ip_route_output_flow (80 us)
  └─ tcp_connect (200 us)
```

#### 步骤 4: 限制调用图深度

**终端 1**:
```bash
# 只显示 2 层
sudo ./bpfsnoop -k tcp_v4_connect -g --fgraph-max-depth 2

# 只显示 3 层
sudo ./bpfsnoop -k tcp_v4_connect -g --fgraph-max-depth 3
```

#### 步骤 5: 结合参数输出

**终端 1**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect -g \
    --output-arg 'sk->__sk_common.skc_state'
```

**输出**:
```
[12:34:56.100] tcp_v4_connect(sk->__sk_common.skc_state=7) {
  ...
} /* tcp_v4_connect: 500 us */
```

### 实验验证

**检查点**:
- [ ] 成功输出调用图
- [ ] 调用图显示嵌套关系（缩进）
- [ ] 每个函数显示执行时间
- [ ] 能限制调用图深度
- [ ] 能结合参数输出

### 思考题

1. **调用图和调用栈有什么区别？**
   - 调用栈: 向上追溯（谁调用了我）
   - 调用图: 向下追踪（我调用了谁）

2. **为什么子函数时间加起来小于父函数时间？**
   - 提示：父函数除了调用子函数，还有自己的执行时间

3. **如果调用图太深会怎样？**
   - 答案：可能栈溢出，使用 --fgraph-max-depth 限制

### 扩展挑战

```bash
# 挑战 1: 分析更复杂的函数
sudo ./bpfsnoop -k __netif_receive_skb_core -g --fgraph-max-depth 4

# 挑战 2: 结合 LBR 输出
sudo ./bpfsnoop -k tcp_v4_connect -g --output-lbr

# 挑战 3: 导出火焰图数据
sudo ./bpfsnoop -k tcp_v4_connect -g --flamegraph flamegraph.txt
# 然后使用 FlameGraph 工具可视化
```

---

## 实验 5: 网络包过滤 - ICMP 跟踪

### 实验目标
- 理解网络包过滤的工作原理
- 学习 pcap-filter 语法
- 分析网络包内容

### 实验步骤

#### 步骤 1: 跟踪所有网络包接收

**终端 1**:
```bash
sudo ./bpfsnoop -k __netif_receive_skb_core
```

**预期**: 会有大量事件（所有网络包）

#### 步骤 2: 过滤 ICMP 包

**终端 1** (Ctrl+C 重新运行):
```bash
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'icmp'
```

#### 步骤 3: 发送 ICMP 包

**终端 2**:
```bash
ping -c 3 8.8.8.8
```

#### 步骤 4: 观察输出

**终端 1 输出**:
```
[12:34:56.100] __netif_receive_skb_core(skb=0xffff...)
  pid=0 comm=swapper/0 cpu=0

[12:34:56.200] __netif_receive_skb_core(skb=0xffff...)
  pid=0 comm=swapper/0 cpu=0

... (每个 ping 请求/响应对应 2 个事件)
```

#### 步骤 5: 输出包信息

**终端 1**:
```bash
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'icmp' \
    --output-pkt
```

**输出**:
```
[12:34:56.100] __netif_receive_skb_core(skb=0xffff...)
  pid=0 comm=swapper/0 cpu=0
  packet: 192.168.1.100:0 → 8.8.8.8:0 (ICMP echo request)
```

#### 步骤 6: 更复杂的过滤

```bash
# 只过滤 ICMP echo request
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'icmp[icmptype] == icmp-echo'

# 过滤特定 IP
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'host 8.8.8.8 and icmp'

# 过滤 TCP 特定端口
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'tcp port 80 or tcp port 443'
```

### 实验验证

**检查点**:
- [ ] 无过滤时看到大量网络包事件
- [ ] ICMP 过滤后只看到 ping 包
- [ ] 能正确输出包信息（源/目标 IP）
- [ ] 能使用更复杂的 pcap-filter 表达式

### 思考题

1. **为什么 pid=0 且 comm=swapper？**
   - 答案：网络包在软中断上下文处理，不属于任何用户进程

2. **包过滤发生在哪里？**
   - 答案：内核态，在 BPF 程序中执行 pcap-filter 字节码

3. **pcap-filter 和 --filter-arg 有什么区别？**
   - pcap-filter: 专门用于网络包过滤
   - filter-arg: 通用的参数过滤

### 扩展挑战

```bash
# 挑战 1: 跟踪 HTTP 流量
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'tcp port 80' \
    --output-pkt

# 在另一终端
curl http://example.com

# 挑战 2: 结合参数过滤和包过滤
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'icmp' \
    --filter-arg 'skb->len > 100'

# 挑战 3: 输出包的详细内容
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'icmp' \
    --output-arg 'buf(skb->head, 64)'  # 输出前 64 字节
```

---

## 实验 6: 高级过滤 - 复杂表达式

### 实验目标
- 掌握 C 表达式的高级语法
- 理解指针解引用和结构体访问
- 学习内置函数的使用

### 实验步骤

#### 步骤 1: 指针解引用

```bash
# 跟踪 BPF 程序加载，过滤掉 NULL aux
sudo ./bpfsnoop -k bpf_prog_load \
    --filter-arg '*prog->aux != NULL'
```

**解释**:
- `*prog`: 解引用第一个参数（指针）
- `->aux`: 访问结构体字段
- `!= NULL`: 比较运算

#### 步骤 2: 嵌套结构体访问

```bash
# 访问多层嵌套
sudo ./bpfsnoop -k dev_xdp_install \
    --output-arg '*prog->aux->used_maps[0]->ops->map_lookup_elem'
```

**解释**:
- `*prog`: 解引用参数
- `->aux`: 访问 aux 字段
- `->used_maps[0]`: 数组索引
- `->ops->map_lookup_elem`: 链式访问

**触发**:
```bash
cd cmd/xdpcrc && sudo ./xdpcrc -d lo
```

#### 步骤 3: 使用内置函数 - buf()

```bash
# 读取内存缓冲区
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --output-arg 'buf(skb->head, 64)'  # 读取前 64 字节
```

**触发**:
```bash
ping -c 1 8.8.8.8
```

**输出**:
```
[12:34:56] __netif_receive_skb_core(buf(skb->head, 64)=[0x45, 0x00, 0x00, 0x54, ...])
```

#### 步骤 4: 使用内置函数 - ip42()

```bash
# 提取 IPv4 地址对（源/目标）
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'icmp' \
    --output-arg 'ip42(skb->head, skb->network_header)'
```

**输出**:
```
[12:34:56] __netif_receive_skb_core(ip42(...)=(192.168.1.100, 8.8.8.8))
```

#### 步骤 5: 复合条件

```bash
# 多个条件组合 (逻辑与)
sudo ./bpfsnoop -k tcp_v4_connect \
    --filter-arg 'sk->__sk_common.skc_state == TCP_CLOSE && sk->sk_protocol == IPPROTO_TCP'

# 多个条件组合 (逻辑或)
sudo ./bpfsnoop -k bpf_prog_load \
    --filter-arg 'attr->prog_type == BPF_PROG_TYPE_XDP || attr->prog_type == BPF_PROG_TYPE_SCHED_CLS'
```

#### 步骤 6: 使用 sizeof()

```bash
# 获取类型大小
sudo ./bpfsnoop -k tcp_v4_connect \
    --output-arg 'sizeof(struct sock)'
```

### 实验验证

**检查点**:
- [ ] 能成功使用指针解引用
- [ ] 能访问嵌套结构体字段
- [ ] 能使用内置函数 buf(), ip42()
- [ ] 能组合多个条件表达式
- [ ] 理解表达式在内核态求值

### 思考题

1. **为什么能直接访问内核结构体字段？**
   - 答案：通过 BTF 获取类型信息，编译时计算偏移量

2. **buf() 函数最多能读取多少字节？**
   - 答案：有限制，通常最多几百字节（避免栈溢出）

3. **如果表达式访问了 NULL 指针会怎样？**
   - 答案：bpf_probe_read 会安全地返回错误，不会崩溃

### 扩展挑战

```bash
# 挑战 1: 复杂的网络包解析
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'tcp' \
    --output-arg 'pkt(skb->head, skb->len)'

# 挑战 2: 条件输出（三元运算符，如果支持）
sudo ./bpfsnoop -k tcp_v4_connect \
    --output-arg 'sk->__sk_common.skc_state'

# 挑战 3: 位运算
sudo ./bpfsnoop -k tcp_v4_connect \
    --filter-arg '(sk->sk_flags & 0x01) != 0'
```

---

## 实验 7: 指令级跟踪 - 代码执行路径

### 实验目标
- 理解指令级跟踪
- 观察函数内部执行路径
- 结合反汇编分析代码

### 实验步骤

#### 步骤 1: 启用指令跟踪

```bash
# (i) 前缀表示指令级跟踪
sudo ./bpfsnoop -k '(i)tcp_v4_connect'
```

**注意**: 指令跟踪开销较大，只用于调试

#### 步骤 2: 触发事件

```bash
curl http://example.com
```

#### 步骤 3: 观察输出

**输出示例**:
```
[12:34:56.100] tcp_v4_connect+0x0
[12:34:56.101] tcp_v4_connect+0x5
[12:34:56.102] tcp_v4_connect+0xa
[12:34:56.103] tcp_v4_connect+0x12
...
[12:34:56.200] tcp_v4_connect+0x123 → return
```

**解读**: 每行是一条执行的指令地址

#### 步骤 4: 结合反汇编查看

```bash
# 使用 objdump 反汇编内核模块（如果可用）
# 或者查看 bpfsnoop 的反汇编输出

sudo ./bpfsnoop -k '(i)tcp_v4_connect' --disasm
```

**输出可能包含汇编指令**:
```
[12:34:56.100] tcp_v4_connect+0x0    push   %rbp
[12:34:56.101] tcp_v4_connect+0x1    mov    %rsp,%rbp
[12:34:56.102] tcp_v4_connect+0x4    sub    $0x20,%rsp
...
```

#### 步骤 5: 结合 LBR 输出

```bash
sudo ./bpfsnoop -k tcp_v4_connect --output-lbr
```

**LBR 显示分支指令**:
```
[12:34:56.123] tcp_v4_connect(sk=0xffff...)
  LBR:
    0xffffffffc0123456 → 0xffffffffc0123490  (conditional jump taken)
    0xffffffffc0123490 → 0xffffffffc01234a0  (call instruction)
    0xffffffffc01234a0 → 0xffffffffc0555000  (call inet_hash_connect)
```

### 实验验证

**检查点**:
- [ ] 能启用指令级跟踪
- [ ] 能看到指令地址序列
- [ ] (可选) 能看到反汇编输出
- [ ] 能使用 LBR 追踪分支指令

### 思考题

1. **指令跟踪为什么开销大？**
   - 答案：每条指令都会触发 BPF 程序，频率非常高

2. **什么时候使用指令跟踪？**
   - 答案：调试特定代码路径，分析执行流程

3. **LBR 和指令跟踪有什么区别？**
   - LBR: 只记录分支指令（由硬件支持）
   - 指令跟踪: 记录所有指令（由 BPF 实现）

---

## 实验 8: 自定义 - 修改 BPF 程序

### 实验目标
- 实际修改 BPF 程序代码
- 添加自定义调试信息
- 理解 BPF 程序的编译流程

### 实验步骤

#### 步骤 1: 添加 bpf_printk 调试日志

**编辑** `bpf/bpfsnoop.c`:
```c
SEC("fentry")
int BPF_PROG(fentry_bpfsnoop, ...)
{
    // 在函数开头添加调试日志
    __u32 cpu = bpf_get_smp_processor_id();
    bpf_printk("=== fentry triggered on CPU %d ===", cpu);

    // 原有代码...
    struct bpfsnoop_config *config;
    // ...
}
```

#### 步骤 2: 重新编译

```bash
make clean
make
```

#### 步骤 3: 运行并查看内核日志

**终端 1**:
```bash
sudo cat /sys/kernel/debug/tracing/trace_pipe
```

**终端 2**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect
```

**终端 3**:
```bash
curl http://example.com
```

**终端 1 应该显示**:
```
<...>-12345 [000] .... 12345.123456: bpf_trace_printk: === fentry triggered on CPU 0 ===
```

#### 步骤 4: 添加自定义统计

**编辑** `bpf/bpfsnoop.c`，添加一个计数器 map:
```c
// 在文件顶部添加
struct {
    __uint(type, BPF_MAP_TYPE_ARRAY);
    __uint(max_entries, 1);
    __type(key, __u32);
    __type(value, __u64);
} event_counter SEC(".maps");

// 在 fentry 函数中增加计数
SEC("fentry")
int BPF_PROG(fentry_bpfsnoop, ...)
{
    __u32 zero = 0;
    __u64 *count = bpf_map_lookup_elem(&event_counter, &zero);
    if (count) {
        __sync_fetch_and_add(count, 1);
        bpf_printk("Event count: %llu", *count);
    }

    // 原有代码...
}
```

#### 步骤 5: 在 Go 代码中读取计数器

**编辑** `internal/bpfsnoop/bpfsnoop.go`，在 Run 函数结束时:
```go
func Run(...) {
    // ... 原有代码 ...

    // 在函数返回前添加
    var count uint64
    if err := objs.EventCounter.Lookup(uint32(0), &count); err == nil {
        fmt.Printf("\nTotal events captured: %d\n", count)
    }
}
```

**注意**: 需要在 `bpf2go` 生成的代码中添加对应的 map 定义

#### 步骤 6: 测试修改

```bash
make
sudo ./bpfsnoop -k tcp_v4_connect

# 触发几次
curl http://example.com
curl http://example.com

# Ctrl+C 退出，查看计数
```

### 实验验证

**检查点**:
- [ ] 成功添加 bpf_printk 日志
- [ ] 能在 trace_pipe 中看到日志
- [ ] 成功重新编译并运行
- [ ] (可选) 添加自定义 map 和统计

### 思考题

1. **bpf_printk 的限制是什么？**
   - 答案：只能打印到内核 trace buffer，性能开销大

2. **如何避免 BPF 验证器错误？**
   - 答案：遵循 BPF 编程规范，使用 #pragma unroll，边界检查

3. **修改 BPF 程序后需要重启吗？**
   - 答案：不需要，重新运行 bpfsnoop 即可加载新程序

---

## 故障排查指南

### 问题 1: "permission denied" 错误

**症状**:
```
Error: failed to load BPF program: permission denied
```

**解决方案**:
```bash
# 1. 确保使用 sudo
sudo ./bpfsnoop -k tcp_v4_connect

# 2. 检查 /sys/kernel/debug 是否挂载
sudo mount -t debugfs debugfs /sys/kernel/debug

# 3. 检查 BPF LSM 是否启用
cat /sys/kernel/security/lsm
```

### 问题 2: "function not found" 错误

**症状**:
```
Error: function tcp_v4_connect not found
```

**解决方案**:
```bash
# 1. 检查函数是否存在
sudo cat /proc/kallsyms | grep tcp_v4_connect

# 2. 检查拼写是否正确

# 3. 检查内核模块是否加载
lsmod | grep tcp

# 4. 尝试其他函数名
sudo ./bpfsnoop -k tcp_connect
```

### 问题 3: BPF 验证器错误

**症状**:
```
Verifier log:
  invalid access to packet, off=0 size=8
```

**解决方案**:
```bash
# 1. 简化过滤表达式
# 错误: --filter-arg 'very_complex_expression'
# 正确: --filter-arg 'simple_expression'

# 2. 检查指针访问
# 错误: --filter-arg 'ptr->field'  (ptr 可能为 NULL)
# 正确: --filter-arg '*ptr != NULL && ptr->field'

# 3. 查看完整的验证器日志 (-v 标志)
sudo ./bpfsnoop -v -k tcp_v4_connect
```

### 问题 4: 无事件输出

**症状**: bpfsnoop 运行但没有任何输出

**解决方案**:
```bash
# 1. 确认函数确实被调用
# 使用 strace 检查
sudo strace -e bpf ./bpfsnoop -k tcp_v4_connect

# 2. 检查过滤条件
# 移除所有过滤，看是否有输出
sudo ./bpfsnoop -k tcp_v4_connect  # 无过滤

# 3. 检查 ringbuf
# 查看 BPF maps
sudo bpftool map list | grep bpfsnoop

# 4. 启用详细日志
sudo ./bpfsnoop -v -k tcp_v4_connect
```

### 问题 5: 编译失败

**症状**:
```
make: *** [bpfsnoop] Error 1
```

**解决方案**:
```bash
# 1. 检查依赖
make --version  # GNU Make 4.0+
go version      # Go 1.24+
clang --version # Clang 18+

# 2. 清理并重新构建
make clean
git submodule update --init --force --recursive
make

# 3. 检查子模块
git submodule status

# 4. 查看详细错误
make V=1
```

### 问题 6: 符号未找到

**症状**: 输出只有地址，没有符号名

**解决方案**:
```bash
# 1. 检查 kallsyms 权限
sudo cat /proc/kallsyms | head

# 2. 检查 kptr_restrict
cat /proc/sys/kernel/kptr_restrict
# 如果是 2，改为 0 或 1
sudo sysctl kernel.kptr_restrict=1

# 3. 使用 --vmlinux 指定调试符号
sudo ./bpfsnoop -k tcp_v4_connect \
    --vmlinux /usr/lib/debug/boot/vmlinux-$(uname -r)
```

---

## 实验验证检查清单

### 实验 1: 基础跟踪
- [ ] 能启动 bpfsnoop，无错误
- [ ] 能看到 TCP 连接事件
- [ ] 输出包含进程信息 (pid, comm)
- [ ] 能看到返回值

### 实验 2: 参数过滤
- [ ] 过滤表达式编译成功
- [ ] 只看到匹配条件的事件
- [ ] 理解过滤发生在内核态

### 实验 3: 调用栈
- [ ] 能输出调用栈
- [ ] 调用栈包含符号名
- [ ] 调用栈自底向上排列

### 实验 4: 调用图
- [ ] 能生成调用图
- [ ] 调用图显示嵌套关系
- [ ] 显示函数执行时间

### 实验 5: 网络包过滤
- [ ] pcap-filter 编译成功
- [ ] 只看到匹配的网络包
- [ ] 能输出包信息

### 实验 6: 高级过滤
- [ ] 能使用指针解引用
- [ ] 能访问嵌套结构体
- [ ] 能使用内置函数

### 实验 7: 指令跟踪
- [ ] 能启用指令级跟踪
- [ ] 能看到指令序列

### 实验 8: 自定义
- [ ] 能修改 BPF 程序
- [ ] 能重新编译
- [ ] 修改后的程序正常工作

---

## 下一步

完成所有实验后，你应该：

✅ **掌握技能**:
- 使用 bpfsnoop 跟踪内核函数
- 编写 C 表达式过滤事件
- 分析函数调用关系
- 调试 BPF 程序

✅ **理解原理**:
- eBPF 程序的工作机制
- 用户态和内核态的交互
- 事件处理流程
- 编译器的设计

✅ **实践能力**:
- 修改和调试代码
- 分析性能问题
- 解决常见错误

**继续探索**:
1. 阅读 `internal/cc/` 源码，深入理解编译器
2. 研究更复杂的 BPF 程序（如 fgraph, insn）
3. 为 bpfsnoop 贡献代码或文档
4. 应用 bpfsnoop 解决实际问题

祝实验愉快！🚀

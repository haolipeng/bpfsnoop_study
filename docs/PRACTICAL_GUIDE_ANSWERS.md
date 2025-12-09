# bpfsnoop 实战入门教程 - 参考答案

> **文档说明**: 本文档提供《实战入门教程》中所有挑战任务和练习的参考答案。
>
> ⚠️ **学习建议**: 请先独立完成练习，遇到困难再查看答案。照搬答案无法真正掌握技能。

**文档版本**: v1.0 (2025-12-09)
**对应教程**: [PRACTICAL_GUIDE.md](PRACTICAL_GUIDE.md) v1.0

---

## 目录

- [第 2 章答案](#第-2-章答案)
- [第 3 章答案](#第-3-章答案)
- [第 4 章答案](#第-4-章答案)
- [第 5 章答案](#第-5-章答案)
- [第 6 章答案](#第-6-章答案)
- [第 7 章答案](#第-7-章答案)
- [第 8 章答案](#第-8-章答案)

---

## 第 2 章答案

### 🔧 练习 1: 跟踪 UDP 包

**问题**: 修改命令跟踪 UDP 包（例如 DNS 查询）

**参考答案**:
```bash
# 1. 使用 pcap-filter 语法指定 UDP 协议
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'udp' -m entry,exit

# 2. 更具体：只跟踪 DNS 请求（UDP port 53）
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'udp and port 53' -m entry,exit

# 3. 测试：发送 DNS 查询
nslookup google.com

# 4. 预期输出：看到 UDP DNS 包的接收事件
```

**关键知识点**:
- `udp` - 匹配所有 UDP 协议包
- `port 53` - 匹配目标或源端口为 53 的包
- `udp and port 53` - 组合条件

---

### 🏆 挑战任务 1: 诊断 TCP 连接问题

**问题**: SSH 连接到远程服务器失败，用 bpfsnoop 诊断

**参考答案**:

```bash
# 步骤 1: 跟踪 TCP 连接建立
sudo ./bpfsnoop -k tcp_v4_connect --filter-arg 'daddr:192.168.1.100' -m entry,exit

# 预期看到：
# - [entry] 连接开始
# - [exit] 返回值：0 表示成功，负数表示失败

# 步骤 2: 如果返回负数，查看错误码
sudo ./bpfsnoop -k tcp_v4_connect --filter-arg 'daddr:192.168.1.100 && $retval < 0' \
  --output-arg 'error:$retval' -m entry,exit

# 常见错误码：
# -111: Connection refused (目标端口没有监听)
# -113: No route to host (网络不可达)
# -110: Connection timed out (防火墙或网络延迟)

# 步骤 3: 检查网络包层面
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'tcp and host 192.168.1.100'

# 如果看不到任何返回包（SYN-ACK），说明：
# - 防火墙拦截
# - 路由问题
# - 对方服务器宕机
```

**诊断决策树**:
```
tcp_v4_connect 返回值?
├─ 0 (成功) → 连接正常，问题在应用层
├─ -111 → 端口未监听，检查服务是否启动
├─ -113 → 网络不可达，检查路由表和防火墙
└─ -110 → 超时，检查防火墙规则和网络延迟
```

---

### 🏆 挑战任务 2: 网络丢包诊断

**问题**: 发送 100 个 ping 包，但只收到 80 个回复

**参考答案**:

```bash
# 步骤 1: 同时跟踪发送和接收
# 终端 1: 跟踪 ICMP 包的接收
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'icmp' | \
  tee received.log

# 终端 2: 发送 ping
ping -c 100 -i 0.01 8.8.8.8 | tee ping.log

# 步骤 2: 分析丢包位置
# 统计接收到的 ICMP reply 数量
grep "type 0" received.log | wc -l   # ICMP echo reply

# 步骤 3: 对比 ping 统计
# ping.log 显示: 100 packets transmitted, 80 received, 20% packet loss

# 步骤 4: 检查内核层丢包
sudo ./bpfsnoop -k kfree_skb --output-stack -m entry
# kfree_skb: 内核丢弃网络包时调用的函数
# 查看调用栈，定位丢包原因：
#   - iptables 规则丢弃
#   - 网卡 RX ring buffer 满
#   - 内存不足

# 步骤 5: 检查 iptables
sudo iptables -L -v -n | grep DROP

# 步骤 6: 检查网卡统计
ip -s link show eth0
# 查看 RX errors, dropped, overruns
```

**可能原因**:
1. **网络层丢包**: ISP 或路由器问题（无法用 bpfsnoop 诊断）
2. **内核层丢包**: iptables、nftables 规则（可用 bpfsnoop 跟踪 `kfree_skb`）
3. **网卡层丢包**: RX buffer 满（查看 `ip -s link` 统计）

---

## 第 3 章答案

### 🔧 练习 1: 跟踪进程的文件写操作

**问题**: 跟踪 `cat test.txt > output.txt` 的写操作

**参考答案**:
```bash
# 步骤 1: 运行 cat 命令（后台执行，方便获取 PID）
cat test.txt > output.txt &
PID=$!

# 步骤 2: 跟踪 write 系统调用
sudo ./bpfsnoop -k ksys_write --filter-pid $PID -m entry,exit \
  --output-arg 'fd:$arg1,count:$arg2'

# 预期输出：
# [entry] fd: 1 (stdout，被重定向到 output.txt), count: <文件大小>
# [exit] retval: <实际写入字节数>

# 步骤 3: 确认文件描述符对应的文件
sudo ls -l /proc/$PID/fd/1
# 输出: /proc/<PID>/fd/1 -> /path/to/output.txt
```

**扩展**: 跟踪所有文件操作
```bash
sudo ./bpfsnoop -k ksys_read -k ksys_write -k do_sys_openat2 \
  --filter-pid $PID -m entry,exit
```

---

### 🏆 挑战任务 1: 找出占用 CPU 的函数

**问题**: 进程 CPU 使用率 90%，找出热点函数

**参考答案**:
```bash
# 方法 1: 使用调用图统计函数调用次数
sudo ./bpfsnoop -k 'myapp.*' --filter-pid $PID -g | \
  awk '{print $NF}' | sort | uniq -c | sort -nr | head -20

# 输出示例：
#  125689 myapp.calculateHash
#   45234 myapp.processData
#   12345 myapp.main

# 方法 2: 使用 LBR (Last Branch Record) 分析热点路径
sudo ./bpfsnoop --lbr --filter-pid $PID -m entry,exit | \
  head -1000 > lbr.log

# 分析 lbr.log 中出现频率最高的代码地址

# 方法 3: 结合 perf 定位具体代码行
perf record -g -p $PID sleep 10
perf report

# 方法 4: 定位到具体函数后，分析调用栈
sudo ./bpfsnoop -k myapp.calculateHash --output-stack \
  --filter-pid $PID -m entry,exit | head -100

# 查看是哪个调用路径导致频繁调用
```

**优化建议**:
1. 如果 `calculateHash` 被重复调用相同参数 → 添加缓存
2. 如果在循环中调用 → 移到循环外
3. 如果算法复杂度高 → 优化算法（如用哈希表替代线性查找）

---

### 🏆 挑战任务 2: 诊断进程僵死

**问题**: 进程看起来在运行，但没有任何输出或响应

**参考答案**:
```bash
# 步骤 1: 检查进程状态
ps aux | grep <process_name>
# 查看 STAT 列：
#   R - Running (正常)
#   S - Sleeping (等待 I/O)
#   D - Uninterruptible sleep (等待磁盘 I/O，可能是问题)
#   Z - Zombie (僵尸进程)

# 步骤 2: 查看进程在做什么（系统调用）
sudo ./bpfsnoop -k '__x64_sys_*' --filter-pid $PID -m entry,exit | head -50

# 常见情况：
# A. 看到大量 futex → 等待锁（死锁或锁竞争）
# B. 看到 poll/select → 等待 I/O 事件
# C. 看到 read → 等待输入（可能卡在读取）
# D. 没有任何输出 → 可能在 CPU 密集计算或死循环

# 步骤 3: 如果是等待锁，查看调用栈
sudo ./bpfsnoop -k do_futex --filter-pid $PID --output-stack -m entry,exit

# 输出示例：
# Stack:
#   pthread_mutex_lock
#   myapp.processRequest
#   myapp.worker
#
# 说明：worker 函数在等待 mutex 锁

# 步骤 4: 找出谁持有锁（需要应用支持死锁检测）
# 使用 gdb attach 到进程
gdb -p $PID
(gdb) thread apply all bt   # 查看所有线程的调用栈
(gdb) info threads          # 查看线程状态

# 步骤 5: 如果是死循环，使用 perf 定位
perf record -g -p $PID sleep 5
perf report   # 查看热点代码
```

**诊断决策树**:
```
进程状态?
├─ D (不可中断睡眠) → 等待磁盘 I/O，检查存储系统
├─ S (睡眠) → 等待事件
│   ├─ 大量 futex → 死锁，用 gdb 查看线程状态
│   ├─ poll/select → 等待 I/O，检查文件描述符
│   └─ read/recv → 等待输入，检查输入源
├─ R (运行中) → CPU 密集
│   ├─ 有系统调用 → 正常工作
│   └─ 无系统调用 → 可能死循环，用 perf 分析
└─ Z (僵尸) → 父进程未 wait，检查父进程
```

---

## 第 4 章答案

### 🔧 练习 1: 分析静态文件服务性能

**问题**: Nginx 服务静态文件，分析端到端延迟

**参考答案**:
```bash
# 步骤 1: 跟踪 Nginx 的关键函数
sudo ./bpfsnoop \
  -k ngx_http_process_request \
  -k ngx_http_send_response \
  -k ngx_http_finalize_request \
  --filter-comm nginx -g -m entry,exit

# 步骤 2: 发送测试请求
curl http://localhost/large-file.dat -o /dev/null

# 步骤 3: 分析输出
# [entry] ngx_http_process_request - 请求开始
#   ├─ [entry] ngx_http_core_find_config_phase - 配置查找
#   ├─ [entry] ngx_http_static_handler - 静态文件处理器
#   │   └─ [entry] ngx_open_cached_file - 打开文件（可能有缓存）
#   ├─ [entry] ngx_http_send_response - 发送响应
#   │   └─ [entry] ngx_linux_sendfile - 使用 sendfile 零拷贝
#   └─ [entry] ngx_http_finalize_request
# [exit] duration: 2.5ms

# 关键指标：
# - ngx_open_cached_file: 文件打开时间（有缓存应该 < 0.1ms）
# - ngx_linux_sendfile: 数据传输时间（取决于文件大小和网络）
```

**优化建议**:
- 如果 `ngx_open_cached_file` 慢 → 调整 Nginx `open_file_cache` 配置
- 如果 `sendfile` 慢 → 检查网络带宽和磁盘 I/O

---

### 🏆 挑战任务 1: 完整诊断 Redis 慢查询

**问题**: Redis GET 命令偶尔慢（> 10ms）

**参考答案**:
```bash
# 步骤 1: 跟踪 Redis 命令处理
sudo ./bpfsnoop -k processCommand --filter-comm redis-server \
  -m entry,exit --output-arg 'cmd:$arg1->argv[0]'

# 步骤 2: 过滤慢查询（duration > 10ms = 10,000,000 ns）
sudo ./bpfsnoop -k processCommand --filter-comm redis-server \
  -m entry,exit --filter-arg '$duration > 10000000'

# 步骤 3: 分析慢查询的调用图
sudo ./bpfsnoop -k processCommand -k lookupKey -k dbRandomKey \
  --filter-comm redis-server -g -m entry,exit

# 步骤 4: 检查是否有阻塞操作
# 常见原因：
# A. KEYS * 命令（遍历所有 key）
# B. SAVE 命令（同步保存到磁盘）
# C. 大 key 操作（如大 list/set）

# 步骤 5: 检查系统层面
# a) 内存换页（swap）
sudo ./bpfsnoop -k handle_mm_fault --filter-comm redis-server -m entry,exit
# 如果有输出 → Redis 内存被换出到 swap，性能下降

# b) 磁盘 I/O（AOF/RDB 持久化）
sudo ./bpfsnoop -k vfs_write --filter-comm redis-server -m entry,exit
# 检查写入频率和大小

# 步骤 6: 使用 Redis 自带工具
redis-cli --latency-history
redis-cli --bigkeys   # 找出大 key
redis-cli slowlog get 10   # 查看慢查询日志
```

**根因分析**:
```
慢查询原因?
├─ 命令本身复杂度高
│   └─ 解决: 避免 KEYS, SMEMBERS 等 O(N) 命令
├─ 大 key 操作
│   └─ 解决: 拆分大 key，使用 pipeline
├─ 内存换页（swap）
│   └─ 解决: 增加内存或减少 Redis 使用量
├─ 持久化阻塞（SAVE）
│   └─ 解决: 使用 BGSAVE 或调整 AOF 策略
└─ 网络延迟
    └─ 解决: 使用 Unix socket 或优化网络
```

---

## 第 5 章答案

### 🔧 练习 1: 过滤大文件读取

**问题**: 只跟踪读取超过 1MB 的操作

**参考答案**:
```bash
# 方法 1: 过滤参数（读取大小）
sudo ./bpfsnoop -k ksys_read \
  --filter-arg '$arg2 > 1048576' \
  -m entry,exit --output-arg 'size:$arg2'

# 方法 2: 过滤返回值（实际读取大小）
sudo ./bpfsnoop -k ksys_read \
  --filter-arg '$retval > 1048576' \
  -m entry,exit --output-arg 'read_bytes:$retval'

# 注意区别：
# - $arg2: 用户请求读取的大小（可能大于实际读取）
# - $retval: 实际读取的字节数
```

**测试**:
```bash
# 创建 2MB 文件
dd if=/dev/zero of=test.dat bs=1M count=2

# 读取文件
cat test.dat > /dev/null

# 应该看到 bpfsnoop 捕获到读取事件
```

---

### 🏆 挑战任务 1: 复杂网络过滤

**问题**: 只跟踪 80/443 端口的 TCP SYN 包

**参考答案**:
```bash
# pcap-filter 语法（最简单）
sudo ./bpfsnoop -k __netif_receive_skb_core \
  --filter-pkt 'tcp[tcpflags] & tcp-syn != 0 and (port 80 or port 443)'

# 解释：
# - tcp[tcpflags] & tcp-syn != 0: TCP flags 中 SYN 位为 1
# - port 80 or port 443: 源或目标端口为 80 或 443

# 测试：
# 终端 1: 运行 bpfsnoop
# 终端 2: 发起 HTTP 连接
curl http://example.com
curl https://example.com

# 应该看到：
# - SYN 包（客户端 → 服务器）
# - SYN-ACK 包（服务器 → 客户端，也有 SYN 位）
```

**进阶**: 只看 SYN 不看 SYN-ACK
```bash
# SYN-ACK 的 flags 是 SYN+ACK (0x12)
# 纯 SYN 的 flags 是 0x02
sudo ./bpfsnoop -k __netif_receive_skb_core \
  --filter-pkt 'tcp[tcpflags] == 0x02 and (port 80 or port 443)'
```

---

### 🏆 挑战任务 2: 结构体嵌套访问

**问题**: 访问 `task_struct->mm->start_brk`

**参考答案**:
```bash
# 方法 1: 使用 BPF_CORE_READ（推荐）
sudo ./bpfsnoop -k do_brk_flags \
  --output-arg 'start_brk:$task->mm->start_brk' \
  -m entry

# 说明：
# - $task: 当前进程的 task_struct（bpfsnoop 自动提供）
# - ->mm: 指向进程内存描述符
# - ->start_brk: 堆的起始地址

# 方法 2: 如果 BTF 不可用，需要手动计算偏移
# （不推荐，仅用于老内核）

# 查看输出示例：
# [entry] start_brk: 0x55c8a4000000
```

**验证**:
```bash
# 对比 /proc/<pid>/maps 中的 heap 段
cat /proc/self/maps | grep heap
# 输出: 55c8a4000000-55c8a4021000 rw-p ... [heap]
# 起始地址应该匹配 start_brk
```

---

## 第 6 章答案

### 🔧 练习 1: 对比调用栈和调用图

**问题**: 使用 `--output-stack` 和 `-g` 分析 `malloc` 的不同

**参考答案**:
```bash
# 方法 1: 调用栈（从当前函数到 main 的路径）
sudo ./bpfsnoop -k malloc --output-stack -m entry | head -20

# 输出示例：
# [12:34:56] malloc
#   Stack trace:
#     malloc
#     parseJSON         ← 调用 malloc 的函数
#     handleRequest     ← 调用 parseJSON 的函数
#     main              ← 程序入口
#
# 含义: 这次 malloc 是在 main → handleRequest → parseJSON 调用链中发生的

# 方法 2: 调用图（从根函数到所有子函数的树）
sudo ./bpfsnoop -k handleRequest -g -m entry,exit | head -50

# 输出示例：
# [12:34:56] handleRequest
#   ├─ parseJSON
#   │  ├─ malloc          ← 可以看到 malloc 在 parseJSON 中被调用
#   │  └─ validateSchema
#   ├─ queryDatabase
#   │  ├─ mysql_real_query
#   │  └─ mysql_store_result
#   │     └─ malloc       ← 另一个 malloc 调用点
#   └─ sendResponse

# 对比总结：
# - 调用栈: 自下而上，看"是谁调用了我"（适合定位来源）
# - 调用图: 自上而下，看"我调用了谁"（适合理解流程）
```

**使用场景**:
- **调用栈**: 定位问题来源（如内存泄漏的分配点）
- **调用图**: 理解程序逻辑流程和性能瓶颈

---

### 🏆 挑战任务 1: 内存泄漏检测

**问题**: 找出哪个代码路径分配了内存但没释放

**参考答案**:
```bash
# 步骤 1: 同时跟踪 malloc 和 free，记录调用栈
sudo ./bpfsnoop -k malloc -k free --filter-pid $PID \
  --output-stack --output-arg 'ptr:$retval,size:$arg0' \
  -m entry,exit > mem.log

# 运行 5 分钟后停止

# 步骤 2: 分析日志，找出未配对的 malloc
# 提取所有 malloc 的地址
grep "malloc.*retval:" mem.log | awk '{print $NF}' | sort > allocated.txt

# 提取所有 free 的地址
grep "free.*arg0:" mem.log | awk '{print $NF}' | sort > freed.txt

# 找出差集（已分配但未释放）
comm -23 allocated.txt freed.txt > leaked.txt

# 步骤 3: 查看泄漏内存的分配调用栈
# 假设泄漏地址是 0x7f1234567890
grep "0x7f1234567890" mem.log -A 10

# 输出示例：
# malloc retval: 0x7f1234567890, size: 1024
#   Stack:
#     malloc
#     loadConfig          ← 泄漏点！
#     initialize
#     main

# 步骤 4: 检查源代码
# 查看 loadConfig 函数，确认是否缺少 free()

# 步骤 5: 使用专业工具验证
valgrind --leak-check=full ./myapp
# 或
heaptrack ./myapp
```

**自动化脚本**:
```python
#!/usr/bin/env python3
# analyze_leak.py - 分析 bpfsnoop 内存跟踪日志

import re
from collections import defaultdict

allocated = {}  # {addr: (size, stack)}
freed = set()

with open('mem.log') as f:
    current_stack = []
    for line in f:
        # 匹配 malloc
        if m := re.search(r'malloc.*retval: (0x[0-9a-f]+), size: (\d+)', line):
            addr, size = m.groups()
            allocated[addr] = (size, '\n'.join(current_stack))

        # 匹配 free
        elif m := re.search(r'free.*arg0: (0x[0-9a-f]+)', line):
            addr = m.group(1)
            freed.add(addr)

        # 匹配调用栈
        elif 'Stack trace:' in line:
            current_stack = []
        elif line.strip() and line.startswith('    '):
            current_stack.append(line.strip())

# 找出泄漏
leaks = {addr: info for addr, info in allocated.items() if addr not in freed}

# 按调用栈分组统计
leak_by_stack = defaultdict(list)
for addr, (size, stack) in leaks.items():
    leak_by_stack[stack].append(int(size))

# 输出报告
print(f"Total leaks: {len(leaks)} allocations")
print(f"Total leaked memory: {sum(int(size) for size, _ in leaks.values())} bytes\n")

for stack, sizes in sorted(leak_by_stack.items(), key=lambda x: sum(x[1]), reverse=True):
    print(f"Leak source ({len(sizes)} allocations, {sum(sizes)} bytes):")
    print(stack)
    print()
```

---

### 🏆 挑战任务 2: 性能热点识别

**问题**: CPU 使用率高，找出最耗时的函数

**参考答案**:
```bash
# 方法 1: 使用调用图，找出 duration 最长的函数
sudo ./bpfsnoop -k 'myapp.*' --filter-pid $PID -g -m entry,exit | \
  grep "duration:" | sort -t: -k2 -nr | head -20

# 输出示例：
# myapp.calculateHash    duration: 2345.67ms  ← 热点！
# myapp.processData      duration: 456.78ms
# myapp.validateInput    duration: 12.34ms

# 方法 2: 统计函数调用次数 × 平均耗时
sudo ./bpfsnoop -k myapp.calculateHash -m entry,exit | \
  awk '/duration:/ {sum+=$NF; count++} END {print "Avg:", sum/count, "ms, Count:", count}'

# 方法 3: 使用 perf 热点分析（更准确）
perf record -g -F 99 -p $PID sleep 10
perf report --stdio | head -50

# 方法 4: 结合火焰图可视化
perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg
```

**优化策略**:
1. **如果某函数耗时长但调用少** → 优化算法复杂度
2. **如果某函数耗时短但调用极多** → 减少调用次数（缓存、批处理）
3. **如果多个函数都慢** → 可能是 I/O 瓶颈，检查磁盘/网络

---

## 第 7 章答案

### 🔧 练习 1: 诊断模式应用

**问题**: HTTP API 响应时间从 100ms 增加到 500ms

**参考答案**:
```bash
# 按照第 7 章的"模式 2: HTTP/API 响应慢"流程

# 步骤 1: 确定慢在哪里（网络、应用、数据库）
sudo ./bpfsnoop -k handleHTTPRequest -k dbQuery -k dbExecute \
  --filter-pid $PID -g -m entry,exit

# 假设发现 dbQuery 从 10ms 增加到 400ms

# 步骤 2: 分析数据库查询
sudo ./bpfsnoop -k dbQuery --filter-pid $PID -m entry,exit \
  --output-arg 'sql:$arg1' --filter-arg '$duration > 100000000'

# 输出: SELECT * FROM users WHERE status = 'active'  (duration: 420ms)

# 步骤 3: 检查是否有慢查询
mysql -e "SHOW PROCESSLIST;"
mysql -e "EXPLAIN SELECT * FROM users WHERE status = 'active';"

# 发现: 没有使用索引，全表扫描 100 万行

# 步骤 4: 添加索引
mysql -e "CREATE INDEX idx_status ON users(status);"

# 步骤 5: 验证修复
sudo ./bpfsnoop -k dbQuery --filter-pid $PID -m entry,exit
# 新的 duration: 5ms ✓

# 步骤 6: 持续监控
sudo timeout 1h ./bpfsnoop -k dbQuery --filter-pid $PID \
  --filter-arg '$duration > 100000000' -m entry,exit | \
  tee slow-queries.log
```

---

## 第 8 章答案

### 🏆 挑战任务 1: 诊断连接池耗尽

**参考答案**:
```bash
# 步骤 1: 同时跟踪 Dial 和 Close
sudo ./bpfsnoop -k 'net.(*Dialer).Dial' -k 'net.(*Conn).Close' \
  --filter-pid $PID --output-stack -m entry,exit | \
  tee conn-trace.log

# 运行几分钟后，分析日志

# 步骤 2: 统计 Dial 和 Close 的数量
DIAL_COUNT=$(grep "Dial.*entry" conn-trace.log | wc -l)
CLOSE_COUNT=$(grep "Close.*entry" conn-trace.log | wc -l)

echo "Connections opened: $DIAL_COUNT"
echo "Connections closed: $CLOSE_COUNT"
echo "Leaked: $((DIAL_COUNT - CLOSE_COUNT))"

# 步骤 3: 找出没有配对 Close 的 Dial 调用栈
# 提取所有 Dial 的时间戳
grep "Dial.*entry" conn-trace.log | awk '{print $1}' > dial-times.txt

# 找出某个 Dial 之后没有对应 Close 的情况
# （简化方法：查看最近 10 个 Dial 的调用栈）
grep "Dial.*entry" conn-trace.log -A 10 | tail -100

# 输出示例：
# [12:34:56] net.(*Dialer).Dial
#   Stack:
#     net.Dial
#     fetchUserData        ← 泄漏点！
#     handleRequest
#     http.HandlerFunc
#
# 没有看到对应的 Close 调用栈

# 步骤 4: 检查源代码
# fetchUserData 函数可能的问题：

# ❌ 错误代码：
func fetchUserData(userID int) (*User, error) {
    conn, err := net.Dial("tcp", "api.example.com:80")
    if err != nil {
        return nil, err
    }

    // 发送请求...
    // 如果这里发生错误，conn 没有被关闭！
    data, err := readResponse(conn)
    if err != nil {
        return nil, err  // ← 直接返回，忘记 Close
    }

    conn.Close()
    return parseUser(data), nil
}

# ✅ 正确代码：
func fetchUserData(userID int) (*User, error) {
    conn, err := net.Dial("tcp", "api.example.com:80")
    if err != nil {
        return nil, err
    }
    defer conn.Close()  // ← 确保一定会关闭

    data, err := readResponse(conn)
    if err != nil {
        return nil, err
    }

    return parseUser(data), nil
}

# 步骤 5: 修复后验证
# 重新运行跟踪，确认 Dial 和 Close 数量相等
```

---

### 🏆 挑战任务 2: 诊断 CPU 使用率突增

**参考答案**:
```bash
# 步骤 1: 使用 perf 采样（最快）
perf record -g -F 999 -p $PID sleep 10
perf report --stdio | head -100

# 假设输出显示：
#   85.23%  [.] runtime.mapassign_faststr
#    8.12%  [.] myapp.processEvent
#    3.45%  [.] runtime.growslice

# 发现: runtime.mapassign_faststr (map 赋值) 占用 85% CPU！

# 步骤 2: 找出是哪里在操作 map
sudo ./bpfsnoop -k 'myapp.*' --filter-pid $PID -g | \
  grep -C 5 "map"

# 或使用 pprof 分析
# （需要应用启用 pprof）
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# 步骤 3: 查看源代码，假设找到：
# ❌ 问题代码：
func processEvent(event Event) {
    // 每次都创建新 map 并填充大量数据
    cache := make(map[string]interface{})
    for _, item := range event.Items {  // Items 有 10000 个元素
        cache[item.Key] = transform(item.Value)
    }

    // 只使用一次就丢弃
    result := cache[event.TargetKey]
    send(result)
}

# 问题分析：
# 1. 每次调用都创建新 map（开销大）
# 2. map 插入 10000 次（map 需要多次 rehash）
# 3. 如果 processEvent 每秒调用 1000 次 → 每秒 1000 万次 map 操作

# ✅ 优化方案 1: 使用全局 map + 锁
var globalCache sync.Map  // 或 map[string]interface{} + sync.RWMutex

func processEvent(event Event) {
    // 只查询，不重建
    if val, ok := globalCache.Load(event.TargetKey); ok {
        send(val)
        return
    }

    // 缓存未命中才计算
    result := transform(lookupValue(event.TargetKey))
    globalCache.Store(event.TargetKey, result)
    send(result)
}

# ✅ 优化方案 2: 如果不需要 map，用 slice
func processEvent(event Event) {
    // 直接处理目标 item，不构建完整 map
    for _, item := range event.Items {
        if item.Key == event.TargetKey {
            result := transform(item.Value)
            send(result)
            return
        }
    }
}

# ✅ 优化方案 3: 预分配 map 容量
func processEvent(event Event) {
    cache := make(map[string]interface{}, len(event.Items))  // 预分配
    // 避免 map rehash 开销
    for _, item := range event.Items {
        cache[item.Key] = transform(item.Value)
    }
    // ...
}

# 步骤 4: 性能对比测试
# 优化前:
# CPU: 80%, QPS: 1000

# 优化后（方案 1）:
# CPU: 15%, QPS: 5000  ← 5倍提升！

# 步骤 5: 持续监控
perf record -g -F 99 -p $PID sleep 60
perf report --stdio
# 确认 map 操作不再是热点
```

**关键学习点**:
1. **CPU 热点识别**: `perf record` + `perf report` 是最快方法
2. **Go 程序特点**: 注意 runtime.* 函数（如 mapassign, growslice）
3. **优化原则**:
   - 减少分配（复用对象）
   - 预分配容量（避免扩容）
   - 选择合适数据结构（map vs slice vs array）

---

## 通用调试技巧总结

### 系统化问题诊断流程

```
1. 定义问题
   ├─ 现象是什么？（慢、错误、崩溃）
   ├─ 可复现吗？（100% / 间歇性 / 偶发）
   └─ 影响范围？（所有请求 / 特定条件）

2. 收集信息
   ├─ 系统指标（CPU、内存、I/O、网络）
   ├─ 应用日志（错误、警告、慢日志）
   └─ 用户反馈（操作步骤、错误消息）

3. 提出假设
   ├─ 基于经验（常见问题模式）
   ├─ 基于监控（指标异常点）
   └─ 基于日志（错误关联）

4. 验证假设
   ├─ 使用 bpfsnoop 跟踪关键路径
   ├─ 对比正常/异常情况差异
   └─ 逐层排除（网络 → 应用 → 数据库）

5. 定位根因
   ├─ 调用栈（找来源）
   ├─ 调用图（找瓶颈）
   └─ 参数/返回值（找异常数据）

6. 修复验证
   ├─ 临时缓解（紧急止血）
   ├─ 根本修复（代码/配置改进）
   └─ 持续监控（确保不复发）
```

### bpfsnoop 使用速查表

| 场景 | 命令模板 |
|------|---------|
| 跟踪函数调用 | `-k <func> -m entry,exit` |
| 查看函数参数 | `--output-arg 'name:$arg0'` |
| 查看返回值 | `--output-arg 'ret:$retval'` |
| 过滤条件 | `--filter-arg '$arg0 > 100'` |
| 查看调用栈 | `--output-stack` |
| 查看调用图 | `-g` |
| 网络包过滤 | `--filter-pkt 'tcp and port 80'` |
| 进程过滤 | `--filter-pid <pid>` |
| 只跟踪慢操作 | `--filter-arg '$duration > 1000000000'` |
| 反汇编 | `--output-insn` |
| LBR 分析 | `--lbr` |

### 常见错误和解决方案

| 错误 | 原因 | 解决方案 |
|------|------|---------|
| Permission denied | 权限不足 | 使用 `sudo` |
| Unknown function | 函数名错误或不存在 | 检查符号表: `nm <binary>` |
| BTF not found | 内核不支持 BTF | 使用老内核兼容模式或升级内核 |
| Too many events | 事件频率过高 | 添加过滤器或采样 |
| Verifier error | eBPF 程序太复杂 | 简化过滤条件 |

---

## 进一步学习

完成这些练习后，建议：

1. **实践项目**: 在真实项目中应用这些技巧
2. **阅读源码**: 研究 bpfsnoop 内部实现
3. **学习 eBPF**: 深入理解 eBPF 原理和限制
4. **参与社区**: 分享经验、贡献代码

---

**文档维护**: 如发现答案有误或有更好的方案，欢迎提交 PR！

**许可证**: Apache-2.0

# bpfsnoop 命令速查表

> **快速参考常用命令和选项**

---

## 基本命令格式

```bash
sudo bpfsnoop [选项] [目标]
```

---

## 跟踪目标

### 内核函数 (`-k` / `--kfunc`)

```bash
# 跟踪单个函数
-k tcp_v4_connect

# 跟踪多个函数
-k tcp_v4_connect -k tcp_v6_connect

# 使用通配符
-k 'tcp_*'              # 所有 tcp_ 开头的函数
-k 'tcp_v[46]_connect'  # tcp_v4_connect 或 tcp_v6_connect

# 指定参数类型
-k 'tcp_v4_connect:sk:struct sock *'

# 通用参数匹配
-k '*:(struct sk_buff *)skb'  # 所有有 skb 参数的函数
```

### 跟踪点 (`-t` / `--tracepoint`)

```bash
# 跟踪单个跟踪点
-t netif_receive_skb

# 使用通配符
-t 'syscalls:sys_enter_*'
-t 'sched_*'
```

### BPF 程序 (`-p` / `--prog`)

```bash
# 通过 ID
-p 'id:123'

# 通过名称
-p 'name:my_bpf_prog'

# 通过 tag
-p 'tag:a1b2c3d4e5f6g7h8'

# 通过 pinned 文件
-p 'pinned:/sys/fs/bpf/my_prog'

# 通过进程 PID
-p 'pid:1234'

# 所有 BPF 程序
-p '*'
```

---

## 过滤选项

### 进程过滤

```bash
--filter-pid 1234              # 只跟踪特定 PID
```

### 参数过滤（C 表达式）

```bash
--filter-arg 'sk->sk_family == 2'                    # IPv4
--filter-arg 'sk->sk_dport == 80'                    # 端口 80
--filter-arg 'sk->sk_dport == 80 || sk->sk_dport == 443'  # HTTP/HTTPS
--filter-arg 'skb->len > 1500'                       # 大包
--filter-arg 'prog->type == BPF_PROG_TYPE_TRACING'   # BPF 程序类型
```

### 网络包过滤（pcap-filter）

```bash
--filter-pkt 'icmp'                      # ICMP 协议
--filter-pkt 'tcp'                       # TCP 协议
--filter-pkt 'host 192.168.1.1'          # 特定主机
--filter-pkt 'port 80'                   # 端口 80
--filter-pkt 'tcp and port 80'           # TCP 80 端口
--filter-pkt 'tcp and (port 80 or port 443)'         # HTTP/HTTPS
--filter-pkt 'src host 10.0.0.1 and dst port 443'   # 源主机和目标端口
```

### 模块过滤

```bash
--kfunc-kmods nf_conntrack    # 只跟踪特定内核模块
--kfunc-all-kmods             # 跟踪所有内核模块
```

---

## 输出选项

### 基本输出

```bash
-m entry              # 只输出函数入口
-m exit               # 只输出函数出口（默认）
-m entry,exit         # 同时输出入口和出口

-o /path/to/file      # 输出到文件
--limit-events 100    # 限制输出事件数
-v                    # 详细日志
```

### 函数调用图

```bash
-g                            # 输出调用图
--fgraph-max-depth 5          # 调用图最大深度（默认 5）
--fgraph-include 'tcp_*'      # 只包含特定函数
--fgraph-exclude '_raw_*'     # 排除特定函数
--fgraph-extra 'tcp_send_mss' # 额外包含的函数
--fgraph-proto                # 输出函数原型
```

### 参数和数据输出

```bash
--output-arg 'sk->sk_family'           # 输出参数值
--output-arg 'skb->len'                # 可以多次使用
--output-arg 'skb->len - skb->data_len' # 支持表达式

--output-pkt           # 输出包信息（IP、端口）
--output-stack         # 输出调用栈
--output-insns         # 输出指令执行路径
--output-lbr           # 输出 LBR 分支记录
```

---

## 信息查询

```bash
# 查看函数原型
--show-func-proto

# 查看类型定义
-C 'struct sock'
-C 'union bpf_attr'
-C 'enum bpf_prog_type'

# 反汇编
-d                        # 反汇编函数/BPF 程序
-B 512                    # 反汇编字节数
--disasm-intel-syntax     # 使用 Intel 语法

# 读取内核内存
--read 'tcp_max_syn_backlog'
--read 'init_task.pid'
```

---

## C 表达式语法

### 运算符

```c
// 算术
+  -  *  /  %

// 比较
==  !=  >  <  >=  <=

// 逻辑
&&  ||  !

// 位运算
&  |  ^  ~  <<  >>

// 成员访问
->  .

// 数组
[index]

// 类型转换
(type)expr
```

### 内置函数

```c
sizeof(type)        // 类型大小
buf(ptr, len)       // 读取内存
pkt(offset, len)    // 读取数据包
ip42(addr, index)   // IPv4 地址字节（index: 0-3）
```

---

## pcap-filter 语法

### 协议

```
tcp  udp  icmp  ip  ip6  arp  icmp6
```

### 方向

```
src  dst
```

### 类型

```
host  net  port  portrange
```

### 逻辑运算

```
and  or  not  &&  ||  !
```

### 示例

```bash
'tcp'
'tcp and port 80'
'host 192.168.1.1'
'src host 10.0.0.1'
'dst port 443'
'portrange 1000-2000'
'net 192.168.0.0/24'
'tcp and (port 80 or port 443)'
'icmp and host 127.0.0.1'
```

---

## 常用组合命令

### 网络调试

```bash
# TCP 连接跟踪
sudo bpfsnoop -k tcp_v4_connect -k tcp_v6_connect \
    --output-arg 'sk->sk_dport' -m entry,exit

# 数据包接收路径
sudo bpfsnoop -k __netif_receive_skb_core -k ip_rcv -k tcp_v4_rcv \
    --output-pkt --filter-pkt 'tcp and port 80'

# ICMP 调试
sudo bpfsnoop -k icmp_rcv \
    --filter-pkt 'icmp and host 127.0.0.1' \
    --output-pkt

# 丢包分析
sudo bpfsnoop -k kfree_skb -k consume_skb \
    --filter-pkt 'host 192.168.1.100' \
    --output-stack
```

### 性能分析

```bash
# 函数调用图分析
sudo bpfsnoop -k tcp_sendmsg -g \
    --fgraph-max-depth 5 \
    -m entry,exit

# 热点函数分析
sudo bpfsnoop -k 'tcp_*' \
    --filter-pid 1234 \
    --limit-events 1000

# 指令级分析
sudo bpfsnoop -k tcp_v4_connect --output-insns
```

### BPF 程序调试

```bash
# 跟踪 BPF 程序执行
sudo bpfsnoop -p 'id:123' -g

# 查看 BPF 程序原型
sudo bpfsnoop -p 'id:123' --show-func-proto

# 反汇编 BPF 程序
sudo bpfsnoop -p 'id:123' -d
```

### 系统监控

```bash
# 监控文件打开
sudo bpfsnoop -k do_sys_open \
    --output-arg 'filename' \
    --filter-pid 1234

# 监控进程执行
sudo bpfsnoop -k do_execve \
    --output-arg 'filename' \
    --output-stack

# 监控网络连接
sudo bpfsnoop -k tcp_v4_connect -k tcp_v6_connect \
    --output-arg 'sk->sk_dport' \
    --filter-arg 'sk->sk_dport != 80 && sk->sk_dport != 443'
```

---

## 性能优化技巧

### ✅ 推荐

```bash
# 精确匹配
-k tcp_v4_connect

# PID 过滤
--filter-pid 1234

# 参数过滤
--filter-arg 'condition'

# 限制事件数
--limit-events 100

# 小的调用图深度
-g --fgraph-max-depth 3
```

### ❌ 避免

```bash
# 过度通配符
-k '*'  # 跟踪所有函数

# 过大的调用图深度
--fgraph-max-depth 20

# 长时间无限制运行
# （不使用 --limit-events）

# 跟踪高频函数
-k schedule
-k _raw_spin_lock
```

---

## 故障排除速查

| 问题 | 解决方案 |
|-----|---------|
| 权限不足 | 使用 `sudo` |
| 找不到函数 | `grep function_name /proc/kallsyms` |
| 输出为空 | 去掉过滤、确认函数被调用、使用 `-v` |
| BPF 验证器错误 | 使用 `-v` 查看详情、简化跟踪 |
| 系统变慢 | 减少函数数量、添加过滤、使用 `--limit-events` |
| 找不到 BTF | 检查 `/sys/kernel/btf/vmlinux` |

---

## 快速参考链接

- [完整教程](TUTORIAL.md) - 详细的使用手册
- [快速入门](QUICKSTART.md) - 5 分钟上手指南
- [官方网站](https://bpfsnoop.com) - 更多示例和文档
- [GitHub](https://github.com/bpfsnoop/bpfsnoop) - 源码和问题反馈

---

**提示**：
- 所有命令都需要 root 权限（使用 `sudo`）
- 使用 `Ctrl+C` 停止 bpfsnoop
- 使用 `-v` 查看详细日志以排查问题
- 使用 `--limit-events` 避免输出过多

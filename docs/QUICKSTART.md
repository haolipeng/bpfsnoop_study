# bpfsnoop 快速入门指南

> **5 分钟快速上手 bpfsnoop**

---

> 💡 **想要更深入的学习？** 这是一个 5 分钟的快速入门指南。
> 如果你想通过真实场景深入学习 bpfsnoop（2-4 小时），
> 推荐阅读 [**实战入门教程**](PRACTICAL_GUIDE.md)。

---

## 安装

```bash
# 克隆仓库
git clone https://github.com/bpfsnoop/bpfsnoop.git
cd bpfsnoop

# 初始化子模块
git submodule update --init --force --recursive

# 编译
make

# 验证
sudo ./bpfsnoop --help
```

---

## 10 个最常用的命令

### 1. 跟踪单个内核函数

```bash
sudo ./bpfsnoop -k tcp_v4_connect
```

**用途**：查看函数何时被调用及返回值

---

### 2. 查看函数调用图

```bash
sudo ./bpfsnoop -k tcp_v4_connect -g
```

**用途**：理解函数内部调用了哪些子函数

---

### 3. 过滤特定进程

```bash
# 先找到进程 PID
ps aux | grep your_app

# 只跟踪该进程
sudo ./bpfsnoop -k tcp_v4_connect --filter-pid 1234
```

**用途**：减少噪音，只关注特定应用

---

### 4. 查看函数参数

```bash
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --output-arg 'sk->sk_family' \
    --output-arg 'sk->sk_dport'
```

**用途**：查看函数调用时的参数值

---

### 5. 跟踪网络包处理

```bash
sudo ./bpfsnoop -k icmp_rcv \
    --filter-pkt 'icmp' \
    --output-pkt
```

**触发测试**：
```bash
# 在另一个终端
ping -c 3 127.0.0.1
```

**用途**：分析网络数据包处理流程

---

### 6. 使用条件过滤

```bash
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --filter-arg 'sk->sk_dport == 80 || sk->sk_dport == 443'
```

**用途**：只跟踪访问 HTTP/HTTPS 的连接

---

### 7. 查看函数原型

```bash
sudo ./bpfsnoop -k tcp_v4_connect --show-func-proto
```

**输出示例**：
```c
int tcp_v4_connect(struct sock *sk, struct sockaddr *uaddr, int addr_len)
```

**用途**：了解函数的参数类型

---

### 8. 查看结构体定义

```bash
sudo ./bpfsnoop -C 'struct sock'
```

**用途**：理解内核数据结构的字段和布局

---

### 9. 反汇编内核函数

```bash
sudo ./bpfsnoop -k tcp_v4_connect -d --disasm-intel-syntax
```

**用途**：查看函数的汇编代码

---

### 10. 跟踪 BPF 程序

```bash
# 查看所有 BPF 程序
sudo bpftool prog list

# 跟踪特定程序（假设 ID 是 123）
sudo ./bpfsnoop -p 'id:123' -g
```

**用途**：调试 eBPF 程序执行

---

## 实用技巧

### 技巧 1：保存输出到文件

```bash
sudo ./bpfsnoop -k tcp_v4_connect -o /tmp/trace.log
```

### 技巧 2：限制输出数量

```bash
# 只输出 100 个事件后自动退出
sudo ./bpfsnoop -k tcp_v4_connect --limit-events 100
```

### 技巧 3：查看详细日志（调试用）

```bash
sudo ./bpfsnoop -k tcp_v4_connect -v
```

### 技巧 4：同时跟踪入口和出口

```bash
sudo ./bpfsnoop -k tcp_v4_connect -m entry,exit
```

### 技巧 5：使用通配符跟踪多个函数

```bash
# 跟踪所有 TCP 发送相关函数
sudo ./bpfsnoop -k 'tcp_send*'
```

---

## 常见问题快速解决

### Q: 提示权限不足？

```bash
# 使用 sudo
sudo ./bpfsnoop -k tcp_v4_connect
```

---

### Q: 找不到函数？

```bash
# 检查函数是否存在
grep 'function_name' /proc/kallsyms

# 使用通配符
sudo ./bpfsnoop -k 'tcp_*'
```

---

### Q: 输出为空？

1. 确认函数确实被调用了（触发相应操作）
2. 去掉过滤条件测试
3. 使用 `-v` 查看详细日志

```bash
sudo ./bpfsnoop -k tcp_v4_connect -v
```

---

### Q: 系统变慢？

1. 减少跟踪的函数数量
2. 添加 PID 过滤
3. 使用 `--limit-events`
4. 不使用 `-g` 或减小 `--fgraph-max-depth`

```bash
# 性能友好的方式
sudo ./bpfsnoop -k tcp_v4_connect \
    --filter-pid 1234 \
    --limit-events 100 \
    --fgraph-max-depth 2
```

---

## 典型使用场景

### 场景 1：调试 TCP 连接问题

```bash
sudo ./bpfsnoop -k tcp_v4_connect \
    -k tcp_v6_connect \
    --output-arg 'sk->sk_dport' \
    -m entry,exit
```

### 场景 2：追踪数据包丢失

```bash
sudo ./bpfsnoop -k __netif_receive_skb_core \
    -k kfree_skb \
    --filter-pkt 'host 192.168.1.100' \
    --output-pkt
```

### 场景 3：分析函数性能

```bash
sudo ./bpfsnoop -k tcp_sendmsg \
    -g \
    --fgraph-max-depth 3 \
    -m entry,exit
```

### 场景 4：监控系统调用

```bash
sudo ./bpfsnoop -k do_sys_open \
    --output-arg 'filename' \
    --filter-pid 1234
```

---

## 下一步

- 📖 阅读 [完整教程](TUTORIAL.md) 了解所有功能
- 🌐 访问 [bpfsnoop.com](https://bpfsnoop.com) 查看更多示例
- 💬 遇到问题？查看 [GitHub Issues](https://github.com/bpfsnoop/bpfsnoop/issues)

---

**提示**：记得使用 `Ctrl+C` 停止 bpfsnoop！

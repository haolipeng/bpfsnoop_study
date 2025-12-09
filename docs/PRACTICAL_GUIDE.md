# bpfsnoop 实战入门：从问题到解决方案

> **目标读者**: 完全新手 & 有 Linux 经验的用户
> **学习时长**: 2-4 小时
> **学习方式**: 通过 8 个真实场景，边做边学
> **前置知识**: 基础的 Linux 命令行操作

---

## 💡 本教程与其他文档的区别

如果你在选择阅读哪份文档，这里是快速指南：

| 你想... | 推荐文档 | 时长 |
|--------|---------|------|
| **5 分钟快速体验** | [QUICKSTART.md](QUICKSTART.md) | 5 分钟 |
| **通过实际问题学习** | **本教程** ⭐ | 2-4 小时 |
| **查找具体命令参数** | [TUTORIAL.md](TUTORIAL.md) | 参考手册 |
| **深入理解 eBPF 原理** | [LEARNING_GUIDE.md](../LEARNING_GUIDE.md) | 8+ 小时 |
| **做更多动手实验** | [EXPERIMENTS.md](../EXPERIMENTS.md) | 4-6 小时 |
| **快速查命令** | [CHEATSHEET.md](CHEATSHEET.md) | 速查表 |

**本教程的特色**:
- ✅ 场景驱动：从真实问题出发，而非功能列表
- ✅ 互动学习：每章都有检查点、练习和挑战
- ✅ 循序渐进：从简单到复杂，平缓的学习曲线
- ✅ 实战导向：所有命令都可以直接运行

---

## 📋 目录

### 基础篇 (Level 1: 跟着做)
- [第 0 章: 准备工作](#第-0-章-准备工作) (15 分钟)
- [第 1 章: "我的网络连接为什么这么慢?"](#第-1-章-我的网络连接为什么这么慢) (20 分钟)
- [第 2 章: "为什么我 ping 不通?"](#第-2-章-为什么我-ping-不通) (25 分钟)

### 进阶篇 (Level 2: 理解原理)
- [第 3 章: "这个进程在干什么?"](#第-3-章-这个进程在干什么) (30 分钟)
- [第 4 章: "我的 HTTP 服务响应慢"](#第-4-章-我的-http-服务响应慢) (30 分钟)
- [第 5 章: 掌握过滤器 - 让输出更精准](#第-5-章-掌握过滤器) (25 分钟)

### 高级篇 (Level 3: 独立解决)
- [第 6 章: 深入理解调用关系](#第-6-章-深入理解调用关系) (30 分钟)
- [第 7 章: 进阶技巧与最佳实践](#第-7-章-进阶技巧与最佳实践) (25 分钟)
- [第 8 章: 综合实战 - 复杂问题诊断](#第-8-章-综合实战) (30 分钟)

---

## 第 0 章: 准备工作

> **本章目标**: 确保你的环境已就绪，能成功运行 bpfsnoop
> **预计时间**: 15 分钟

### 0.1 系统要求检查

在开始之前，让我们确认你的系统满足要求。

#### ✅ 检查清单

**1. Linux 内核版本**

```bash
uname -r
```

**要求**: 5.10 或更高版本（推荐 5.15+）

**示例输出**:
```
5.15.0-91-generic  ✅
```

如果版本太低，你需要升级内核。

---

**2. Root 权限**

```bash
sudo -v
```

**要求**: 能够使用 sudo 执行命令

bpfsnoop 需要 root 权限才能加载 eBPF 程序到内核。

---

**3. BPF 文件系统**

```bash
ls -l /sys/kernel/debug/tracing/
```

**要求**: 目录存在且可访问

如果提示权限不足，执行：
```bash
sudo mount -t debugfs debugfs /sys/kernel/debug
```

---

**4. BTF 支持**

```bash
ls -lh /sys/kernel/btf/vmlinux
```

**要求**: 文件存在（通常 5MB 左右）

**示例输出**:
```
-r--r--r-- 1 root root 5.2M /sys/kernel/btf/vmlinux  ✅
```

BTF (BPF Type Format) 提供内核类型信息，bpfsnoop 需要它来理解内核数据结构。

---

**5. 验证 bpfsnoop 已安装**

```bash
./bpfsnoop --help
```

如果还没安装，参考[构建文档](how_to_build.md)。

---

### 0.2 第一次运行 bpfsnoop

让我们运行最简单的命令，确保一切正常。

#### 步骤 1: 跟踪一个内核函数

**在终端执行**:

```bash
sudo ./bpfsnoop -k tcp_v4_connect
```

**命令解析**:
- `sudo`: 需要 root 权限
- `./bpfsnoop`: 运行 bpfsnoop 程序
- `-k tcp_v4_connect`: 跟踪名为 `tcp_v4_connect` 的内核函数

**你应该看到**:
```
(等待事件...)
```

这表示 bpfsnoop 已经成功启动，正在等待 `tcp_v4_connect` 函数被调用。

---

#### 步骤 2: 触发事件

**打开另一个终端**，执行任何会建立 TCP 连接的命令：

```bash
curl http://example.com
```

---

#### 步骤 3: 观察输出

**回到第一个终端**，你应该看到类似这样的输出：

```
[12:34:56.123456] curl-12345  tcp_v4_connect
  pid=12345 comm=curl cpu=0
  → 0
```

🎉 **恭喜！** 你已经成功运行了 bpfsnoop！

---

#### 步骤 4: 停止 bpfsnoop

按 `Ctrl+C` 停止程序。

---

### 0.3 理解输出格式

让我们仔细看看刚才的输出，理解每个部分的含义。

```
[12:34:56.123456] curl-12345  tcp_v4_connect
    ↑               ↑      ↑         ↑
    │               │      │         └─ 函数名
    │               │      └─ 进程 ID (PID)
    │               └─ 进程名
    └─ 时间戳 (时:分:秒.微秒)

  pid=12345 comm=curl cpu=0
   ↑         ↑         ↑
   │         │         └─ 执行的 CPU 核心编号
   │         └─ 进程命令名
   └─ 进程 ID

  → 0
  ↑ ↑
  │ └─ 返回值 (0 通常表示成功)
  └─ 函数退出标记
```

#### 关键信息解读

**时间戳**: `[12:34:56.123456]`
- 事件发生的精确时间
- 精确到微秒
- 用于性能分析和时序诊断

**进程信息**: `curl-12345`
- 格式: `进程名-PID`
- 告诉你是哪个程序触发的这个内核函数
- 在诊断问题时非常有用

**函数名**: `tcp_v4_connect`
- 被跟踪的内核函数
- 这是一个负责建立 IPv4 TCP 连接的函数

**返回值**: `→ 0`
- `→` 表示函数已经退出（返回）
- `0` 是返回值，通常表示成功
- `-1` 或其他非零值通常表示错误

---

### 0.4 常见输出模式

#### 模式 1: 只有进入，没有退出

```
[12:34:56.123456] curl-12345  tcp_v4_connect
  pid=12345 comm=curl cpu=0
```

**含义**: 函数被调用了，但还没有返回（可能正在执行中）

---

#### 模式 2: 同时显示进入和退出

```
[12:34:56.123456] curl-12345  tcp_v4_connect
  pid=12345 comm=curl cpu=0
  → 0
```

**含义**: 函数被调用并已返回，返回值是 0

这是默认行为，bpfsnoop 会同时跟踪函数的进入(entry)和退出(exit)。

---

#### 模式 3: 带参数的输出

```
[12:34:56.123456] curl-12345  tcp_v4_connect(sk=0xffff888012345678)
  pid=12345 comm=curl cpu=0
  → 0
```

**含义**: 显示了函数参数
- `sk=0xffff888012345678`: 第一个参数名为 `sk`，值是一个内存地址

---

### 0.5 预备知识速查

在继续之前，你应该了解这些概念：

#### 什么是内核函数？

**简单理解**:
- Linux 内核是操作系统的核心，负责管理硬件和资源
- 内核函数是内核代码的组成部分，完成具体任务
- 例如: `tcp_v4_connect` 负责建立 TCP 连接

**类比**:
- 应用程序 = 你的房子
- 内核 = 小区的基础设施（水电煤）
- 内核函数 = 具体的服务（开水龙头、开灯）

bpfsnoop 让你能"透视"这些底层服务的运作过程。

---

#### 什么是 eBPF？

**简单理解**:
- eBPF 是一种让用户态程序安全地在内核中运行代码的技术
- bpfsnoop 使用 eBPF 在内核中"埋点"
- 当目标函数被调用时，eBPF 程序会捕获信息并发送给用户态

**类比**:
- 传统方式 = 装监控摄像头（需要改房子结构，风险高）
- eBPF 方式 = 派一个可信的观察员（安全、灵活、随时撤走）

**重要**:
- eBPF 程序会经过内核验证器检查，确保安全
- 不会导致系统崩溃或安全问题
- 性能开销很小

---

### ✅ 检查点 0.1: 你准备好了吗？

在继续之前，请确认：

- [ ] 我的系统满足所有要求（内核版本、BTF、权限）
- [ ] 我成功运行了第一个 bpfsnoop 命令
- [ ] 我看到了事件输出
- [ ] 我理解了输出格式的基本含义
- [ ] 我知道如何停止 bpfsnoop (Ctrl+C)

**如果有任何问题**:
- 检查"系统要求"部分
- 查看 [故障排查指南](TROUBLESHOOTING.md)（待创建）
- 或者继续阅读，很多问题会在后续章节得到解答

---

### 💡 小贴士

**1. 使用详细模式**

如果想看更多调试信息：
```bash
sudo ./bpfsnoop -v -k tcp_v4_connect
```

`-v` 标志会输出 bpfsnoop 的内部操作过程，帮助理解发生了什么。

---

**2. 多终端工作**

建议使用 tmux 或多个终端窗口：
- **终端 1**: 运行 bpfsnoop
- **终端 2**: 执行触发命令（curl, ping 等）
- **终端 3**: (可选) 查看系统状态

安装 tmux:
```bash
sudo apt-get install tmux
```

快速入门:
```bash
# 启动 tmux
tmux

# 分屏 (Ctrl+b 然后按 ")
# 切换窗格 (Ctrl+b 然后按方向键)
```

---

### 下一步

✅ 环境已就绪！现在让我们开始第一个真实场景：

→ [第 1 章: "我的网络连接为什么这么慢?"](#第-1-章-我的网络连接为什么这么慢)

---

## 第 1 章: "我的网络连接为什么这么慢?"

> **本章目标**:
> - 掌握基本的内核函数跟踪
> - 理解函数调用图的作用
> - 学会识别性能瓶颈
>
> **预计时间**: 20 分钟
> **难度**: ⭐ (入门)

### 1.1 问题场景

小明是一名运维工程师，今天用户投诉 Web 应用访问很慢。他打开浏览器访问公司的内部系统，发现从输入 URL 到看到页面要等 **5 秒以上**，这明显不正常。

#### 初步排查

小明开始逐一排查：

**❓ 是 DNS 解析慢吗？**
```bash
dig example.com
```
结果: 只需 50ms，排除 ✅

**❓ 是服务器处理慢吗？**
```bash
# 直接访问服务器 IP，跳过 DNS
curl http://192.168.1.100
```
结果: 还是很慢，排除应用层问题 ✅

**❓ 是网络延迟高吗？**
```bash
ping 192.168.1.100
```
结果: 延迟正常，只有 10ms ✅

**❗结论**: 问题可能出在 **TCP 连接建立阶段**！

但是，TCP 三次握手在内核中完成，应用层看不到细节。这时候，bpfsnoop 就派上用场了。

---

### 1.2 使用 bpfsnoop 跟踪 TCP 连接

#### 步骤 1: 启动基础跟踪

**在终端 1 执行**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect
```

**命令解析**:
- `-k tcp_v4_connect`: 跟踪 TCP IPv4 连接函数
  - 这是 Linux 内核中负责建立 TCP 连接的核心函数
  - 当你执行 `curl`、`wget`、浏览器访问等操作时，最终都会调用它

**预期输出**:
```
(等待事件...)
```

---

#### 步骤 2: 触发 TCP 连接

**在终端 2 执行**:
```bash
curl http://example.com
```

或者：
```bash
wget http://example.com -O /dev/null
```

---

#### 步骤 3: 观察输出

**终端 1 应该显示**:
```
[12:34:56.100] curl-12345  tcp_v4_connect
  pid=12345 comm=curl cpu=0
  → 0
```

**输出解读**:
- 时间戳: `12:34:56.100`
- 进程: `curl` (PID 12345)
- 函数: `tcp_v4_connect`
- 返回值: `0` (成功)

**但是，这还看不出哪里慢！**我们需要知道函数的**执行时间**。

---

### 1.3 测量函数执行时间

要看函数执行了多久，我们需要分别跟踪函数的**进入 (entry)** 和**退出 (exit)**。

#### 使用 -m 参数

**停止之前的命令 (Ctrl+C)**，然后执行：

```bash
sudo ./bpfsnoop -k tcp_v4_connect -m entry,exit
```

**新参数**:
- `-m entry,exit`: 同时显示函数的进入和退出
  - `entry`: 函数被调用时
  - `exit`: 函数返回时

**再次触发**:
```bash
curl http://example.com
```

**输出示例**:
```
[12:34:56.100] curl-12345  ← tcp_v4_connect+0x0
  pid=12345 comm=curl cpu=0

[12:34:56.125] curl-12345  → tcp_v4_connect+0x0
  pid=12345 comm=curl cpu=0
  return: 0
  duration: 25000 us (25 ms)
```

**关键信息**:
- `←` 表示函数进入 (entry)
- `→` 表示函数退出 (exit)
- `duration: 25000 us`: 执行耗时 25 毫秒（25,000 微秒）

**分析**:
- 如果 `tcp_v4_connect` 执行了 25ms，这算正常还是慢？
- 需要知道这 25ms 都花在哪里了！

---

### 1.4 使用函数调用图深入分析

`tcp_v4_connect` 内部会调用很多子函数，比如：
- 查找路由 (路由表查询)
- 分配端口 (端口管理)
- 初始化连接状态

哪个子函数最慢？让我们用**函数调用图**来看。

#### 启用调用图

**执行**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect -g
```

**新参数**:
- `-g`: 输出函数调用图 (graph)
  - 会跟踪目标函数及其调用的所有子函数
  - 显示调用层次和耗时

**再次触发**:
```bash
curl http://example.com
```

**输出示例**:
```
[12:40:00.000] curl-12400  → tcp_v4_connect {
[12:40:00.001]   → inet_hash_connect {
[12:40:00.003]   } /* inet_hash_connect: 2 ms */
[12:40:00.003]   → ip_route_connect {
[12:40:00.020]   } /* ip_route_connect: 17 ms */  ⚠️ 瓶颈!
[12:40:00.020]   → tcp_connect {
[12:40:00.023]   } /* tcp_connect: 3 ms */
[12:40:00.023] } /* tcp_v4_connect: 23 ms */
```

**调用图解读**:

```
tcp_v4_connect (总耗时 23 ms)
  ├─ inet_hash_connect (2 ms)    ← 分配端口，很快
  ├─ ip_route_connect (17 ms)    ← 路由查找，最慢！⚠️
  └─ tcp_connect (3 ms)          ← 初始化连接，正常
```

🎯 **发现**: `ip_route_connect` 占用了 **17ms**，是主要瓶颈！

---

### 1.5 问题诊断与解决

现在我们知道问题出在**路由查找**阶段。可能的原因：

#### 1. 路由表太大

**检查路由表条目数量**:
```bash
ip route show | wc -l
```

**正常**: 10-100 条
**异常**: 1000+ 条

**解决**: 清理不必要的路由规则

---

#### 2. 默认网关配置问题

**查看默认路由**:
```bash
ip route show default
```

**示例输出**:
```
default via 192.168.1.1 dev eth0
```

**可能的问题**:
- 网关不可达
- 网关响应慢
- 有多个默认路由冲突

---

#### 3. 网络配置问题

其他可能影响路由查找的因素：
- MTU 配置不当
- 网卡驱动问题
- 防火墙规则过多

**检查网卡状态**:
```bash
ip link show
ethtool eth0  # 查看网卡详细信息
```

---

### 1.6 本章小结

通过这个场景，你学会了：

✅ **跟踪内核函数**
- 使用 `-k` 参数指定函数名
- 默认会跟踪函数的进入和退出

✅ **测量执行时间**
- 使用 `-m entry,exit` 显式指定跟踪模式
- 查看 `duration` 了解函数耗时

✅ **使用函数调用图**
- 使用 `-g` 参数启用调用图
- 识别调用层次和各子函数的耗时
- 快速定位性能瓶颈

✅ **诊断思路**
- 从表层现象（网络慢）深入到内核层面
- 通过调用图找到具体的瓶颈函数
- 结合系统工具（ip、ethtool）进一步分析

---

### ✅ 检查点 1.1: 你掌握了吗？

请确认你能回答以下问题：

- [ ] 如何跟踪一个内核函数？
- [ ] `-m entry,exit` 的作用是什么？
- [ ] 如何启用函数调用图？
- [ ] 调用图中的 `{ }` 和缩进表示什么？
- [ ] 如何从调用图中识别瓶颈函数？
- [ ] `return: 0` 表示什么？

**不确定？** 回顾上面的内容，或者直接动手试试！

---

### 🔧 动手练习 1.1: 分析你自己的连接

**任务**: 用 bpfsnoop 分析你自己的 SSH 连接建立过程

#### 步骤

1. **启动跟踪** (支持 IPv4 和 IPv6)
   ```bash
   sudo ./bpfsnoop -k tcp_v4_connect -k tcp_v6_connect -g
   ```

2. **建立 SSH 连接**
   ```bash
   ssh localhost
   # 或者
   ssh user@remote_server
   ```

3. **观察输出并回答**:
   - 连接建立总耗时: _____ ms
   - 最慢的子函数: _____
   - 返回值: _____ (0=成功, -1=失败)

4. **思考题**:
   - SSH 连接和 HTTP 连接的调用图有什么不同？
   - 为什么要同时跟踪 IPv4 和 IPv6？

**提示**: 如果看不到输出，可能是：
- 你的 SSH 使用了 IPv6 (只跟踪了 IPv4)
- 连接已建立，没有新的连接尝试（退出重新连接）
- 需要 sudo 权限

---

### 🏆 挑战 1: 进阶任务

**挑战 1A** (难度 ⭐⭐): 只跟踪连接失败的情况

**目标**: 使用参数过滤，只显示返回值不为 0 的事件

**提示**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect --filter-arg '返回值的条件'
```

返回值在 eBPF 中通过特殊变量访问（我们会在第 5 章详细学习）。

<details>
<summary>💡 查看答案</summary>

```bash
# 方法 1: 使用返回值过滤（需要 fexit 支持）
sudo ./bpfsnoop -k tcp_v4_connect --filter-arg '$retval != 0'

# 方法 2: 手动过滤输出
sudo ./bpfsnoop -k tcp_v4_connect | grep -v 'return: 0'
```

触发失败连接：
```bash
# 连接一个不存在的端口
nc -v localhost 12345

# 连接一个被防火墙阻止的地址
curl http://192.0.2.1  # TEST-NET-1 保留地址
```

</details>

---

**挑战 1B** (难度 ⭐⭐⭐): 统计哪个函数被调用次数更多

**目标**: 同时跟踪 `tcp_v4_connect` 和 `tcp_v6_connect`，统计它们被调用的次数

<details>
<summary>💡 查看答案</summary>

```bash
# 跟踪 30 秒，然后统计
timeout 30 sudo ./bpfsnoop -k tcp_v4_connect -k tcp_v6_connect > /tmp/connections.log

# 统计 IPv4 连接
grep tcp_v4_connect /tmp/connections.log | wc -l

# 统计 IPv6 连接
grep tcp_v6_connect /tmp/connections.log | wc -l
```

触发多个连接：
```bash
# 循环访问网站
for i in {1..10}; do
    curl -s http://example.com > /dev/null
    curl -s http://ipv6.google.com > /dev/null
done
```

**思考**: 为什么 IPv6 连接可能更多或更少？

</details>

---

**挑战 1C** (难度 ⭐⭐⭐⭐): 分析为什么连接会失败

**目标**: 当连接失败时，使用调用栈 (`--output-stack`) 分析失败的原因

<details>
<summary>💡 查看答案</summary>

```bash
sudo ./bpfsnoop -k tcp_v4_connect --output-stack
```

触发失败连接后，观察调用栈：
```
[timestamp] nc-12345  tcp_v4_connect
  pid=12345 comm=nc cpu=0

  Call Stack:
    tcp_v4_connect+0x0
    __sys_connect+0x123
    do_syscall_64+0x67
    entry_SYSCALL_64+0x89

  → -111  (ECONNREFUSED)
```

返回值 `-111` 对应 `ECONNREFUSED` 错误码。

查看错误码含义：
```bash
errno -l | grep 111
# ECONNREFUSED 111 Connection refused
```

</details>

---

### 常见问题 FAQ

**Q1: 为什么我看不到任何输出？**

A: 可能的原因：
1. ❌ 没有使用 `sudo`
2. ❌ 你的程序使用 IPv6，但只跟踪了 IPv4
   - 解决: 同时跟踪 `-k tcp_v6_connect`
3. ❌ 连接已经建立，没有新的连接尝试
   - 解决: 关闭程序，重新连接

---

**Q2: 输出太多怎么办？**

A: 如果系统中有很多程序在建立连接，输出会刷屏。解决方法：

```bash
# 方法 1: 只跟踪特定进程
sudo ./bpfsnoop -k tcp_v4_connect --filter-pid $(pgrep curl)

# 方法 2: 只跟踪特定命令
sudo ./bpfsnoop -k tcp_v4_connect --filter-comm curl

# 方法 3: 将输出保存到文件
sudo ./bpfsnoop -k tcp_v4_connect > connections.log
```

我们会在第 3 章详细学习进程过滤。

---

**Q3: 如何停止 bpfsnoop？**

A: 按 `Ctrl+C` 即可安全退出。

bpfsnoop 会自动清理所有 eBPF 程序，不会对系统留下任何影响。

---

**Q4: 调用图为什么有时不完整？**

A: 可能的原因：
1. 某些子函数被内联优化了（编译器优化）
2. 子函数执行太快，来不及捕获
3. 调用图深度限制（默认最多跟踪几层）

可以调整深度：
```bash
sudo ./bpfsnoop -k tcp_v4_connect -g --fgraph-max-depth 5
```

---

**Q5: duration 显示的单位是什么？**

A: 默认是微秒 (us, microseconds)

换算关系：
- 1 秒 = 1,000 毫秒 (ms) = 1,000,000 微秒 (us)
- 1 毫秒 = 1,000 微秒

例如:
- `duration: 25000 us` = 25 ms = 0.025 秒

---

### 延伸阅读

想了解更多？

- **参数详解**: [TUTORIAL.md - 命令行参数](TUTORIAL.md#命令行参数)
- **调用图原理**: [LEARNING_GUIDE.md - 第 4 章](../LEARNING_GUIDE.md#第四阶段高级特性)
- **更多实验**: [EXPERIMENTS.md - 实验 1](../EXPERIMENTS.md#实验-1-基础跟踪)
- **命令速查**: [CHEATSHEET.md - 基础跟踪](CHEATSHEET.md#基础跟踪)

---

### 下一步

🎉 **太棒了！** 你已经掌握了 bpfsnoop 的核心功能：
- ✅ 跟踪内核函数
- ✅ 测量执行时间
- ✅ 使用调用图定位瓶颈

在下一章，我们将学习如何诊断网络数据包问题，包括：
- 如何过滤特定类型的数据包
- 如何定位丢包位置
- 如何使用 pcap-filter 语法

→ [继续第 2 章: "为什么我 ping 不通?"](#第-2-章-为什么我-ping-不通)

---

## 第 2 章: "为什么我 ping 不通?"

> **本章目标**:
> - 学习网络包过滤技术
> - 定位数据包丢失位置
> - 掌握 pcap-filter 语法基础
>
> **预计时间**: 25 分钟
> **难度**: ⭐⭐ (基础)

---

### 2.1 问题场景：小李的网络诊断难题

**故事背景**:

小李是一名运维工程师。某天收到告警：应用服务器 `app-server-01` 无法访问数据库服务器 `db-server-02`。

```bash
# 在 app-server-01 上
ping db-server-02
# 没有任何响应...
```

普通工具的局限：
- `ping` 只能告诉你"不通"，但不知道包在哪里丢的
- `tcpdump` 能抓包，但看不到内核内部处理流程
- 防火墙规则很复杂，不确定是否是防火墙的问题

**今天我们要学会**: 使用 bpfsnoop 追踪 ICMP 数据包在 Linux 内核中的处理流程，精确定位丢包位置。

---

### 2.2 理解 Linux 网络栈中的 ICMP 处理

在开始之前，先简单了解 ping 的工作原理：

```
                发送端                        接收端
   应用层       ping 程序                     (内核处理)
                    ↓                             ↑
   传输层       (跳过，ICMP 不走传输层)
                    ↓                             ↑
   网络层       ICMP echo request ───────→   icmp_rcv 函数
                ip_queue_xmit                     ↓
                    ↓                       处理并回复
                    ↓                             ↓
   链路层       网卡驱动 ───────→         网卡驱动
                数据包发送                    数据包接收
                                                  ↓
                    ← ───────────────── ICMP echo reply
```

**关键内核函数**:
- **发送端**: `icmp_send()` - 发送 ICMP 包
- **接收端**: `icmp_rcv()` - 接收并处理 ICMP 包
- **网络层入口**: `__netif_receive_skb_core()` - 所有进入内核的数据包都经过这里

---

### 2.3 跟踪 ICMP 包的接收

#### 步骤 1: 跟踪 ICMP 接收函数

```bash
sudo ./bpfsnoop -k icmp_rcv
```

#### 步骤 2: 在另一个终端触发 ping

```bash
ping -c 3 127.0.0.1
```

#### 步骤 3: 观察输出

```
[12:45:01.100123] ping-23456  icmp_rcv
  pid=0 comm=swapper/0 cpu=0
  → 0

[12:45:02.200234] ping-23456  icmp_rcv
  pid=0 comm=swapper/0 cpu=0
  → 0

[12:45:03.300345] ping-23456  icmp_rcv
  pid=0 comm=swapper/0 cpu=0
  → 0
```

**关键观察**:
- ✅ 每个 ping 请求都触发了 `icmp_rcv` 函数
- ✅ 返回值都是 0（成功处理）
- 注意 `pid=0 comm=swapper/0`：这是因为数据包接收在软中断上下文中处理，不属于任何用户进程

---

### 2.4 使用 pcap-filter 过滤特定数据包

**问题**: 系统中可能有很多网络流量，我们只想看 ICMP 包。

**解决方案**: 使用 `--filter-pkt` 参数和 pcap-filter 语法。

#### 步骤 1: 跟踪网络层入口，只看 ICMP 包

```bash
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'icmp'
```

**解释**:
- `__netif_receive_skb_core`: 网络层入口函数，所有进入的包都经过这里
- `--filter-pkt 'icmp'`: 只跟踪 ICMP 协议的包
- 这个过滤是在**内核态**完成的，非常高效！

#### 步骤 2: 触发 ping

```bash
ping -c 3 8.8.8.8
```

#### 步骤 3: 观察输出

```
[12:50:00.100] swapper/0-0  __netif_receive_skb_core
  pid=0 comm=swapper/0 cpu=0
  → 0

[12:50:01.100] swapper/0-0  __netif_receive_skb_core
  pid=0 comm=swapper/0 cpu=0
  → 0

[12:50:02.100] swapper/0-0  __netif_receive_skb_core
  pid=0 comm=swapper/0 cpu=0
  → 0
```

**成功！** 只看到 ICMP 包的处理，其他协议的包（如 TCP、UDP）都被过滤掉了。

---

### 2.5 查看数据包内容

想要看到数据包的具体内容吗？使用 `--output-pkt` 参数！

```bash
sudo ./bpfsnoop -k icmp_rcv --filter-pkt 'icmp' --output-pkt
```

**输出示例**:

```
[12:55:00.123] swapper/0-0  icmp_rcv
  pid=0 comm=swapper/0 cpu=0

  Packet (skb=0xffff88810abcd000, len=84):
  45 00 00 54 12 34 40 00  40 01 a3 b4 c0 a8 01 64  E..T.4@.@......d
  08 08 08 08 08 00 f7 ff  00 01 00 01 61 62 63 64  ............abcd
  65 66 67 68 69 6a 6b 6c  6d 6e 6f 70 71 72 73 74  efghijklmnopqrst
                        ↑
                   ICMP 类型 (08 = echo request)

  → 0
```

**解读**:
- 数据包内容以十六进制显示
- 可以看到 IP 头、ICMP 头和数据部分
- `08 00` 表示 ICMP echo request (ping 请求)
- `00 00` 表示 ICMP echo reply (ping 回复)

> 💡 **提示**: 如果你不熟悉十六进制，不用担心！重点是知道有这个功能，需要时再深入学习。

---

### 2.6 定位丢包位置

**核心技能**: 如果 ping 不通，如何用 bpfsnoop 找到丢包位置？

#### 诊断思路

```
发送方                     接收方
  ping
   ↓
icmp_send ──→ 网络 ──→ __netif_receive_skb_core ──→ ip_rcv ──→ icmp_rcv
   (A)                        (B)                    (C)       (D)
```

**检查点**:
- **(A)** 如果 `icmp_send` 没触发 → ping 程序本身有问题
- **(B)** 如果 `__netif_receive_skb_core` 没触发 → 包没到达网卡（网络问题）
- **(C)** 如果 `ip_rcv` 没触发 → 在网卡层就被丢弃了（驱动问题）
- **(D)** 如果 `icmp_rcv` 没触发 → 在 IP 层被丢弃了（路由或防火墙问题）

#### 实战：诊断 ping 不通

**场景设置**: 在本机测试，模拟防火墙丢包。

##### 步骤 1: 正常情况下先观察

```bash
# 终端 1：跟踪接收路径
sudo ./bpfsnoop -k __netif_receive_skb_core -k ip_rcv -k icmp_rcv --filter-pkt 'icmp'

# 终端 2：ping 本机
ping -c 2 127.0.0.1
```

**预期输出**（每个 ping 触发 3 个函数）:
```
[timestamp] swapper/0-0  __netif_receive_skb_core
[timestamp] swapper/0-0  ip_rcv
[timestamp] swapper/0-0  icmp_rcv
```

✅ 正常：三个函数都被调用了，数据包完整处理。

---

##### 步骤 2: 使用 iptables 模拟丢包（故障注入）

```bash
# 添加防火墙规则，丢弃所有 ICMP 包
sudo iptables -A INPUT -p icmp -j DROP
```

##### 步骤 3: 再次测试

```bash
# 终端 1：保持 bpfsnoop 运行
sudo ./bpfsnoop -k __netif_receive_skb_core -k ip_rcv -k icmp_rcv --filter-pkt 'icmp'

# 终端 2：ping（会失败）
ping -c 2 127.0.0.1
# 没有响应...
```

**输出可能是**:
```
[timestamp] swapper/0-0  __netif_receive_skb_core
[timestamp] swapper/0-0  ip_rcv
# icmp_rcv 没有被调用！
```

**分析**:
- ✅ `__netif_receive_skb_core` 被调用 → 包到达了网卡
- ✅ `ip_rcv` 被调用 → IP 层处理了
- ❌ `icmp_rcv` **没有**被调用 → 包在 IP 层之后被丢弃了

**结论**: 丢包发生在 IP 层之后、ICMP 处理之前，很可能是**防火墙规则**导致的！

---

##### 步骤 4: 清理测试环境

```bash
# 删除刚才添加的防火墙规则
sudo iptables -D INPUT -p icmp -j DROP

# 验证恢复正常
ping -c 2 127.0.0.1
# 应该能 ping 通了
```

---

### 2.7 更多 pcap-filter 语法

`--filter-pkt` 支持强大的 pcap-filter 语法（和 `tcpdump` 相同）。

#### 常用过滤表达式

| 表达式 | 说明 | 示例 |
|--------|------|------|
| `icmp` | 只看 ICMP 协议 | `--filter-pkt 'icmp'` |
| `tcp` | 只看 TCP 协议 | `--filter-pkt 'tcp'` |
| `udp` | 只看 UDP 协议 | `--filter-pkt 'udp'` |
| `host 1.2.3.4` | 只看与该 IP 通信的包 | `--filter-pkt 'host 8.8.8.8'` |
| `port 80` | 只看 80 端口 | `--filter-pkt 'port 80'` |
| `tcp port 443` | 只看 TCP 443 端口 | `--filter-pkt 'tcp port 443'` |
| `src host 1.2.3.4` | 只看来自该 IP 的包 | `--filter-pkt 'src host 192.168.1.1'` |
| `dst port 22` | 只看目标端口 22 | `--filter-pkt 'dst port 22'` |

#### 组合表达式

使用 `and`、`or`、`not` 组合条件：

```bash
# ICMP 且来自 8.8.8.8
sudo ./bpfsnoop -k icmp_rcv --filter-pkt 'icmp and src host 8.8.8.8'

# TCP 80 端口或 443 端口
sudo ./bpfsnoop -k tcp_v4_rcv --filter-pkt 'tcp and (port 80 or port 443)'

# 不是来自 127.0.0.1 的包
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'not src host 127.0.0.1'
```

> 💡 **提示**: 复杂表达式要用引号括起来，避免 shell 解析错误。

---

### ✅ 检查点 2.1

请确认你能回答以下问题：

- [ ] `icmp_rcv` 函数的作用是什么？
- [ ] `--filter-pkt` 和 `--filter-arg` 有什么区别？
- [ ] 如何判断数据包在哪个层被丢弃？
- [ ] pcap-filter 的 `and` 和 `or` 如何使用？

<details>
<summary>💡 查看答案</summary>

1. **`icmp_rcv` 的作用**:
   - Linux 内核中处理接收到的 ICMP 数据包的函数
   - 负责解析 ICMP 头、验证校验和、处理不同类型的 ICMP 消息

2. **`--filter-pkt` vs `--filter-arg`**:
   - `--filter-pkt`: 基于**数据包内容**过滤（协议、IP、端口等），使用 pcap-filter 语法
   - `--filter-arg`: 基于**函数参数**过滤（C 表达式），例如 `pid == 1234`
   - 两者都在**内核态**过滤，性能都很高

3. **判断丢包位置**:
   - 逐层跟踪关键函数：`__netif_receive_skb_core` → `ip_rcv` → `icmp_rcv`
   - 观察哪个函数**没有被调用**，就是在那之前被丢弃的

4. **`and` 和 `or` 使用**:
   - `and`: 两个条件都必须满足，例如 `tcp and port 80`
   - `or`: 满足任一条件即可，例如 `port 80 or port 443`
   - 复杂表达式用括号：`tcp and (port 80 or port 443)`

</details>

---

### 🔧 动手练习 2.1

**任务**: 诊断为什么 ping 特定网站失败

**步骤**:

1. 选择一个你想测试的网站（例如 `example.com`）

2. 跟踪 ICMP 发送和接收：
   ```bash
   sudo ./bpfsnoop -k icmp_send -k icmp_rcv --filter-pkt 'icmp' --output-pkt
   ```

3. 在另一个终端 ping：
   ```bash
   ping -c 3 example.com
   ```

4. 观察并回答：
   - `icmp_send` 被调用了几次？
   - `icmp_rcv` 被调用了几次？
   - 如果两者数量一致，说明什么？
   - 如果 `icmp_rcv` 少于 `icmp_send`，说明什么？

**预期学习成果**:
- 理解发送和接收的对应关系
- 学会判断是否有丢包

---

### 🔧 动手练习 2.2

**任务**: 过滤特定 IP 的流量

**场景**: 你的服务器有很多网络流量，你只想看来自特定 IP 的数据包。

**步骤**:

1. 获取你的网关 IP：
   ```bash
   ip route | grep default
   # default via 192.168.1.1 dev eth0
   ```

2. 只跟踪来自网关的包：
   ```bash
   sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'src host 192.168.1.1'
   ```

3. 触发一些网络活动（浏览网页、SSH 等）

4. 观察输出，验证是否只看到了来自该 IP 的包

**进阶**: 尝试组合多个条件，例如 `src host 192.168.1.1 and tcp port 22`

---

### 🏆 挑战 2

**挑战 2A** (难度 ⭐⭐): 追踪 DNS 查询

**目标**: DNS 使用 UDP 53 端口，追踪 DNS 查询和响应

<details>
<summary>💡 查看提示</summary>

- DNS 查询是 UDP 协议
- 端口号是 53
- 可以跟踪 `udp_rcv` 或 `__netif_receive_skb_core`

</details>

<details>
<summary>💡 查看答案</summary>

```bash
# 跟踪 UDP 接收，过滤 DNS 端口
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'udp port 53' --output-pkt
```

触发 DNS 查询：
```bash
# 在另一个终端
nslookup example.com
# 或
dig example.com
```

观察输出中的 UDP 包，应该能看到：
- DNS 查询包（你的机器 → DNS 服务器）
- DNS 响应包（DNS 服务器 → 你的机器）

</details>

---

**挑战 2B** (难度 ⭐⭐⭐): 定位 TCP 连接失败

**目标**: 当 `curl` 连接失败时，找到是在哪个环节失败的

<details>
<summary>💡 查看提示</summary>

- TCP 连接建立涉及多个函数：`tcp_v4_connect`、`tcp_v4_rcv`、`tcp_rcv_state_process`
- 可以同时跟踪这些函数
- 观察哪个函数的返回值不是 0

</details>

<details>
<summary>💡 查看答案</summary>

```bash
# 跟踪 TCP 连接相关函数
sudo ./bpfsnoop -k tcp_v4_connect -k tcp_rcv_state_process -m entry,exit
```

触发连接失败：
```bash
# 连接一个不存在的端口
curl http://localhost:12345
```

观察输出：
```
[timestamp] curl-12345  tcp_v4_connect
  → -111  (ECONNREFUSED)

# tcp_rcv_state_process 可能不会被调用，因为没有收到回复
```

返回值 `-111` 表示 `ECONNREFUSED`，说明连接被拒绝（对方没有监听该端口）。

</details>

---

**挑战 2C** (难度 ⭐⭐⭐⭐): 分析网络风暴

**目标**: 系统突然收到大量网络包，找出来源

<details>
<summary>💡 查看提示</summary>

- 跟踪 `__netif_receive_skb_core` 可以看到所有进入的包
- 使用 `--output-pkt` 查看包内容
- 不要使用过滤器，让 bpfsnoop 记录所有包
- 将输出保存到文件，事后分析

</details>

<details>
<summary>💡 查看答案</summary>

```bash
# 跟踪所有进入的包，限制 1000 个事件后停止
sudo ./bpfsnoop -k __netif_receive_skb_core --output-pkt --limit-events 1000 -o /tmp/network_storm.log
```

事后分析日志：
```bash
# 统计哪个 IP 发送的包最多
grep "src host" /tmp/network_storm.log | sort | uniq -c | sort -rn | head

# 统计协议分布
grep -E "(tcp|udp|icmp)" /tmp/network_storm.log | sort | uniq -c
```

**注意**: 在生产环境中要谨慎使用，确保不会因跟踪产生太大开销。

</details>

---

### 常见问题 FAQ

**Q1: 为什么输出中的 pid 是 0？**

A: 数据包接收在**软中断（softirq）上下文**中处理，不属于任何用户进程，所以显示 `pid=0 comm=swapper/0`。

- `swapper` 是内核的空闲进程
- 数字 `/0` 表示 CPU 核心编号

这是正常现象，不是错误。

---

**Q2: `--filter-pkt` 会影响性能吗？**

A: 过滤是在**内核态 eBPF 程序**中完成的，非常高效！

- ✅ **推荐**: 使用 `--filter-pkt` 在内核态过滤
- ❌ **不推荐**: 不加过滤，所有事件发到用户态再过滤

内核态过滤可以减少数据传输，降低 CPU 使用，是性能最优的方式。

详细原理参见 ASCII 图：[过滤器原理](assets/diagrams/filter-principle.ascii)

---

**Q3: 如何保存数据包内容用于后续分析？**

A: 使用 `-o` 参数保存到文件：

```bash
sudo ./bpfsnoop -k icmp_rcv --filter-pkt 'icmp' --output-pkt -o /tmp/icmp_trace.log
```

后续可以用 `less`、`grep` 等工具分析：
```bash
less /tmp/icmp_trace.log
grep "echo request" /tmp/icmp_trace.log
```

---

**Q4: 可以在远程服务器上使用 bpfsnoop 吗？**

A: 可以！但要注意：

1. **需要 root 权限**（或 CAP_BPF + CAP_PERFMON）
2. **SSH 连接可能会产生干扰**：如果你通过 SSH 连接服务器，SSH 的网络流量也会被跟踪到
3. **建议使用过滤**：过滤掉 SSH 端口避免干扰
   ```bash
   sudo ./bpfsnoop -k tcp_v4_rcv --filter-pkt 'not port 22'
   ```

---

**Q5: ping 显示"Destination Host Unreachable"和没有响应有什么区别？**

A: 这两种情况在内核跟踪中有不同表现：

**"Destination Host Unreachable"**:
- 路由器或中间设备返回了 ICMP "unreachable" 消息
- 你会在 `icmp_rcv` 中看到 type=3 (Destination Unreachable) 的 ICMP 包

**没有响应（超时）**:
- `icmp_send` 被调用（发送了请求）
- 但 `icmp_rcv` 没有收到任何回复（echo reply）
- 可能是对方关机、防火墙丢包、网络故障等

使用 bpfsnoop 可以明确区分这两种情况！

---

### 延伸阅读

想了解更多？

- **网络栈架构**: [packet-flow.ascii](assets/diagrams/packet-flow.ascii) - Linux 网络数据包处理流程图
- **pcap-filter 完整语法**: `man pcap-filter` 或访问 [tcpdump.org](https://www.tcpdump.org/manpages/pcap-filter.7.html)
- **更多网络调试**: [TUTORIAL.md - 网络包跟踪](TUTORIAL.md#网络包跟踪)
- **过滤器原理**: [filter-principle.ascii](assets/diagrams/filter-principle.ascii)

---

### 下一步

🎉 **太棒了！** 你已经掌握了网络包跟踪的核心技能：
- ✅ 使用 pcap-filter 过滤数据包
- ✅ 定位数据包丢失位置
- ✅ 分析 ICMP、TCP、UDP 等协议

在下一章，我们将学习如何监控特定进程的行为，包括：
- 如何过滤特定进程 (PID)
- 如何追踪文件访问
- 如何监控系统调用

→ [继续第 3 章: "这个进程在干什么?"](#第-3-章-这个进程在干什么)

---

## 第 3 章: "这个进程在干什么?"

> **本章目标**:
> - 学习如何监控特定进程的行为
> - 掌握 PID 过滤技巧
> - 追踪文件访问和系统调用
>
> **预计时间**: 30 分钟
> **难度**: ⭐⭐ (基础)

---

### 3.1 问题场景：张工的可疑进程调查

**故事背景**:

张工是一名安全工程师。今天系统监控显示 CPU 使用率异常，`top` 命令发现一个名为 `worker` 的进程占用了 80% 的 CPU。

```bash
top
# PID   USER  %CPU  COMMAND
# 8888  www   80.2  /usr/bin/worker
```

**问题**:
- 这个进程在做什么？
- 它在访问哪些文件？
- 它在进行网络通信吗？
- 是正常行为还是恶意程序？

普通工具的局限：
- `strace` 会显著降低性能（可能让 CPU 占用从 80% 变成 100%）
- `lsof` 只能看当前打开的文件，看不到历史访问
- `tcpdump` 看不到是哪个进程发送的包

**今天我们要学会**: 使用 bpfsnoop 以极低的性能开销监控特定进程的内核行为。

---

### 3.2 使用 PID 过滤追踪特定进程

#### 步骤 1: 获取进程 PID

```bash
# 方法 1: 使用 ps
ps aux | grep worker
# www  8888  80.2  /usr/bin/worker

# 方法 2: 使用 pgrep
pgrep worker
# 8888

# 方法 3: 使用 pidof
pidof worker
# 8888
```

---

#### 步骤 2: 跟踪该进程的 TCP 连接

```bash
sudo ./bpfsnoop -k tcp_v4_connect --filter-pid 8888
```

**解释**:
- `-k tcp_v4_connect`: 跟踪 TCP IPv4 连接建立
- `--filter-pid 8888`: 只跟踪 PID 为 8888 的进程

---

#### 步骤 3: 观察输出

如果进程尝试建立网络连接，你会看到：

```
[13:20:10.123] worker-8888  tcp_v4_connect
  pid=8888 comm=worker cpu=2
  → 0
```

如果没有输出，说明这个进程**没有建立新的 TCP 连接**。

> 💡 **关键理解**: `--filter-pid` 过滤是在**内核态**完成的，非常高效。即使系统有成千上万的网络连接，bpfsnoop 也只会处理来自这个 PID 的事件。

---

### 3.3 追踪进程的文件访问

#### 场景：查看进程在读写哪些文件

**方法 1: 追踪文件打开操作**

```bash
sudo ./bpfsnoop -k do_sys_openat2 --filter-pid 8888
```

**`do_sys_openat2` 是什么？**
- 内核中处理 `open()` 系统调用的函数
- 几乎所有文件打开操作都会经过这个函数
- 包括 `open`, `openat`, `fopen` 等

---

**方法 2: 查看文件名参数**

仅仅知道函数被调用还不够，我们想看**打开了哪个文件**！

```bash
sudo ./bpfsnoop -k 'do_sys_openat2:filename:const char *' \
    --output-arg 'filename' \
    --filter-pid 8888
```

**解释**:
- `do_sys_openat2:filename:const char *`: 指定参数名和类型
- `--output-arg 'filename'`: 输出这个参数的值
- `--filter-pid 8888`: 只看这个进程

**示例输出**:

```
[13:25:00.100] worker-8888  do_sys_openat2(filename="/var/log/worker.log")
  pid=8888 comm=worker cpu=1
  → 3  (返回文件描述符)

[13:25:00.200] worker-8888  do_sys_openat2(filename="/etc/config.json")
  pid=8888 comm=worker cpu=1
  → 4

[13:25:00.300] worker-8888  do_sys_openat2(filename="/tmp/.hidden")
  pid=8888 comm=worker cpu=1
  → 5
```

**观察**:
- 进程正在访问 `/var/log/worker.log` - 正常日志文件
- 读取 `/etc/config.json` - 配置文件
- 访问 `/tmp/.hidden` - **可疑！** 隐藏文件，需要进一步调查

---

### 3.4 追踪网络数据发送

#### 场景：进程在向哪里发送数据？

```bash
sudo ./bpfsnoop -k tcp_sendmsg --filter-pid 8888 -m entry,exit
```

**输出示例**:

```
[13:30:00.100] worker-8888 → tcp_sendmsg {
  pid=8888 comm=worker cpu=0
[13:30:00.105] worker-8888 } /* tcp_sendmsg: 5 ms, 1024 bytes */
  → 1024

[13:30:05.100] worker-8888 → tcp_sendmsg {
[13:30:05.102] worker-8888 } /* tcp_sendmsg: 2 ms, 512 bytes */
  → 512
```

**分析**:
- 进程每隔 5 秒发送一次数据
- 每次发送 512-1024 字节
- 这可能是**定期上报数据**，需要确认目标 IP

---

#### 进阶：查看连接的目标地址

```bash
sudo ./bpfsnoop -k 'tcp_sendmsg:sk:struct sock *' \
    --output-arg 'sk->__sk_common.skc_daddr' \
    --output-arg 'sk->__sk_common.skc_dport' \
    --filter-pid 8888
```

**输出示例**:

```
[13:35:00.100] worker-8888  tcp_sendmsg(...)
  sk->__sk_common.skc_daddr = 0x08080808  (8.8.8.8)
  sk->__sk_common.skc_dport = 0x1f90       (8080, 注意字节序)
  → 1024
```

**解读**:
- 目标 IP: `8.8.8.8`
- 目标端口: `8080`（注意端口号是网络字节序，需要转换）
- 如果这是一个未知的外部 IP，可能是可疑行为！

> 💡 **提示**: IP 地址以小端序显示，`0x08080808` 实际是 `8.8.8.8`。

---

### 3.5 组合多个跟踪点

#### 场景：全面监控进程行为

同时跟踪多个关键函数，获取完整行为画像：

```bash
sudo ./bpfsnoop \
    -k tcp_v4_connect \
    -k do_sys_openat2 \
    -k tcp_sendmsg \
    --filter-pid 8888 \
    -o /tmp/process_behavior.log
```

让 bpfsnoop 运行 1-2 分钟，收集进程的行为数据，然后分析日志：

```bash
# 统计打开了哪些文件
grep "do_sys_openat2" /tmp/process_behavior.log

# 统计建立了多少个连接
grep "tcp_v4_connect" /tmp/process_behavior.log | wc -l

# 查看数据发送频率
grep "tcp_sendmsg" /tmp/process_behavior.log | head -20
```

**分析结果**:
- 如果频繁打开 `/tmp` 下的随机文件 → 可能在下载恶意脚本
- 如果连接多个不同的外部 IP → 可能是扫描或 C&C 通信
- 如果定期发送固定大小的数据 → 可能是数据泄露

---

### 3.6 动态启动的进程如何跟踪？

**问题**: 如果进程还没有启动，如何跟踪？

**解决方案**: 使用进程名过滤，而不是 PID。

```bash
# 跟踪所有名为 "curl" 的进程
sudo ./bpfsnoop -k tcp_v4_connect --filter-comm 'curl'
```

**区别**:
- `--filter-pid 8888`: 只跟踪 PID 为 8888 的进程
- `--filter-comm 'curl'`: 跟踪所有命令名为 `curl` 的进程（包括新启动的）

**示例**:

```bash
# 终端 1: 启动 bpfsnoop
sudo ./bpfsnoop -k tcp_v4_connect --filter-comm 'curl'

# 终端 2: 之后再运行 curl
curl http://example.com
curl http://google.com
```

两次 `curl` 都会被跟踪到，即使它们的 PID 不同。

---

### 3.7 追踪系统调用入口

#### 更通用的方法：跟踪系统调用层

```bash
# 跟踪所有系统调用入口
sudo ./bpfsnoop -k __x64_sys_read -k __x64_sys_write --filter-pid 8888
```

**常见系统调用函数**:

| 系统调用 | 内核函数 | 用途 |
|---------|---------|------|
| `read()` | `__x64_sys_read` | 读取文件或 socket |
| `write()` | `__x64_sys_write` | 写入文件或 socket |
| `open()` | `__x64_sys_openat` | 打开文件 |
| `close()` | `__x64_sys_close` | 关闭文件 |
| `socket()` | `__x64_sys_socket` | 创建 socket |
| `connect()` | `__x64_sys_connect` | 连接到远程地址 |
| `execve()` | `__x64_sys_execve` | 执行新程序 |

**示例：监控进程是否执行了新程序**

```bash
sudo ./bpfsnoop -k __x64_sys_execve --filter-pid 8888
```

如果看到输出，说明进程调用了 `execve()`，启动了子进程或替换了自己。这在安全分析中很重要！

---

### ✅ 检查点 3.1

请确认你能回答以下问题：

- [ ] `--filter-pid` 和 `--filter-comm` 有什么区别？
- [ ] 如何查看进程打开的文件名？
- [ ] 如何判断进程是否在进行网络通信？
- [ ] 为什么使用 bpfsnoop 比 strace 性能开销小？

<details>
<summary>💡 查看答案</summary>

1. **`--filter-pid` vs `--filter-comm`**:
   - `--filter-pid`: 按照进程 ID 过滤，只跟踪特定 PID 的进程
   - `--filter-comm`: 按照进程名过滤，跟踪所有名字匹配的进程（包括新启动的）
   - 例子：`--filter-pid 1234` 只跟踪 PID 1234，而 `--filter-comm 'nginx'` 跟踪所有 nginx 进程

2. **查看进程打开的文件名**:
   - 跟踪 `do_sys_openat2` 函数
   - 使用 `--output-arg 'filename'` 输出文件名参数
   - 完整命令：`sudo ./bpfsnoop -k 'do_sys_openat2:filename:const char *' --output-arg 'filename' --filter-pid <PID>`

3. **判断进程是否在进行网络通信**:
   - 跟踪网络相关函数：`tcp_v4_connect`, `tcp_sendmsg`, `tcp_recvmsg`
   - 如果有输出，说明进程正在建立连接或收发数据
   - 进一步查看 socket 结构体的字段可以获取目标 IP 和端口

4. **bpfsnoop 比 strace 性能开销小的原因**:
   - **strace**: 基于 `ptrace`，每个系统调用都需要**上下文切换**（内核态 → 用户态 → 内核态），开销极大
   - **bpfsnoop**: 基于 eBPF，在**内核态**直接记录事件，只在有事件时才通过 ringbuf 传递到用户态
   - 性能差异：strace 可能导致 10-100 倍的性能下降，bpfsnoop 通常只有 1-5% 的开销

</details>

---

### 🔧 动手练习 3.1

**任务**: 监控你自己的 shell 进程

**步骤**:

1. 获取当前 shell 的 PID：
   ```bash
   echo $$
   # 输出：12345
   ```

2. 在另一个终端跟踪这个 shell：
   ```bash
   sudo ./bpfsnoop -k do_sys_openat2 --filter-pid 12345
   ```

3. 在原来的 shell 中执行一些命令：
   ```bash
   ls /etc
   cat /etc/hostname
   echo "test" > /tmp/test.txt
   ```

4. 观察 bpfsnoop 的输出，看看 shell 访问了哪些文件

**预期学习成果**:
- 理解进程如何与文件系统交互
- 观察 shell 自动补全时访问的文件（如 `.bash_history`）

---

### 🔧 动手练习 3.2

**任务**: 对比 `--filter-pid` 和 `--filter-comm`

**步骤**:

1. 使用 PID 过滤：
   ```bash
   # 终端 1
   sudo ./bpfsnoop -k tcp_v4_connect --filter-pid $$

   # 终端 2（在原 shell 中）
   curl http://example.com
   ```
   观察：应该能看到 curl 的连接

2. 使用进程名过滤：
   ```bash
   # 终端 1
   sudo ./bpfsnoop -k tcp_v4_connect --filter-comm 'curl'

   # 终端 2
   curl http://example.com
   ```
   观察：也能看到连接

3. 对比：
   - 关闭 bpfsnoop，重新启动一个新的 shell，获取新的 PID
   - 再次测试，观察哪个过滤方式能捕获到新 shell 中的 curl

**预期结果**:
- `--filter-pid` 只能跟踪特定 PID
- `--filter-comm` 可以跟踪所有同名进程

---

### 🏆 挑战 3

**挑战 3A** (难度 ⭐⭐): 找出进程在和谁通信

**目标**: 给定一个进程 PID，找出它连接的所有远程 IP 地址

<details>
<summary>💡 查看提示</summary>

- 跟踪 `tcp_v4_connect` 函数
- 使用 `--output-arg` 输出 socket 结构体中的目标地址字段
- Socket 结构体路径：`sk->__sk_common.skc_daddr`

</details>

<details>
<summary>💡 查看答案</summary>

```bash
# 假设要监控 PID 12345
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --output-arg 'sk->__sk_common.skc_daddr' \
    --output-arg 'sk->__sk_common.skc_dport' \
    --filter-pid 12345 \
    -o /tmp/connections.log
```

运行一段时间后，分析日志：
```bash
# 提取所有目标 IP
grep "skc_daddr" /tmp/connections.log | sort -u

# 如果需要转换 IP 格式（从十六进制转为点分十进制）
# 可以写一个简单的脚本，或者手动转换
```

IP 地址转换：
- `0x08080808` = 8.8.8.8
- `0xc0a80101` = 192.168.1.1

</details>

---

**挑战 3B** (难度 ⭐⭐⭐): 检测进程是否在读取敏感文件

**目标**: 监控进程，如果它访问了 `/etc/shadow` 或 `/root/.ssh` 等敏感文件，立即告警

<details>
<summary>💡 查看提示</summary>

- 跟踪 `do_sys_openat2` 并输出文件名
- 可以使用 `grep` 过滤输出中的敏感路径
- 或者使用 `--filter-arg` 在内核态过滤（更高级）

</details>

<details>
<summary>💡 查看答案</summary>

**方法 1: 用户态过滤（简单）**

```bash
sudo ./bpfsnoop -k 'do_sys_openat2:filename:const char *' \
    --output-arg 'filename' \
    --filter-pid 12345 \
    | grep -E '(shadow|\.ssh|\.gnupg)'
```

**方法 2: 内核态过滤（高级，需要 C 表达式支持）**

这个方法在第 5 章会详细学习，先给出预览：

```bash
# 注意：文件名字符串比较在 eBPF 中比较复杂，通常建议用用户态过滤
# 这里只是演示概念
```

**告警脚本**:
```bash
#!/bin/bash
sudo ./bpfsnoop -k 'do_sys_openat2:filename:const char *' \
    --output-arg 'filename' \
    --filter-pid "$1" \
    | while read line; do
    if echo "$line" | grep -qE 'shadow|\.ssh'; then
        echo "[ALERT] 敏感文件访问: $line" | tee -a /var/log/security_alert.log
        # 可以发送邮件或通知
    fi
done
```

</details>

---

**挑战 3C** (难度 ⭐⭐⭐⭐): 分析进程的完整行为链

**目标**: 给定一个可疑进程，生成它的完整行为报告

<details>
<summary>💡 查看提示</summary>

需要跟踪：
1. 文件访问：`do_sys_openat2`
2. 网络连接：`tcp_v4_connect`
3. 数据发送：`tcp_sendmsg`
4. 进程创建：`__x64_sys_execve`
5. 运行时长：使用 `-m entry,exit` 查看函数耗时

</details>

<details>
<summary>💡 查看答案</summary>

```bash
#!/bin/bash
# 行为分析脚本
PID=$1
OUTPUT_FILE="/tmp/process_analysis_${PID}.log"

echo "开始分析进程 PID: $PID"
echo "输出文件: $OUTPUT_FILE"

sudo ./bpfsnoop \
    -k 'do_sys_openat2:filename:const char *' \
    -k tcp_v4_connect \
    -k tcp_sendmsg \
    -k __x64_sys_execve \
    --output-arg 'filename' \
    --filter-pid "$PID" \
    -m entry,exit \
    -o "$OUTPUT_FILE" &

BPFSNOOP_PID=$!

echo "bpfsnoop 已启动 (PID: $BPFSNOOP_PID)，监控 60 秒..."
sleep 60

kill $BPFSNOOP_PID

echo "分析完成，生成报告..."

echo "=== 进程行为分析报告 ===" > "${OUTPUT_FILE}.report"
echo "分析时间: $(date)" >> "${OUTPUT_FILE}.report"
echo "" >> "${OUTPUT_FILE}.report"

echo "### 文件访问统计" >> "${OUTPUT_FILE}.report"
grep "do_sys_openat2" "$OUTPUT_FILE" | wc -l | awk '{print "总访问次数: " $1}' >> "${OUTPUT_FILE}.report"

echo "" >> "${OUTPUT_FILE}.report"
echo "### 网络连接统计" >> "${OUTPUT_FILE}.report"
grep "tcp_v4_connect" "$OUTPUT_FILE" | wc -l | awk '{print "总连接次数: " $1}' >> "${OUTPUT_FILE}.report"

echo "" >> "${OUTPUT_FILE}.report"
echo "### 数据发送统计" >> "${OUTPUT_FILE}.report"
grep "tcp_sendmsg" "$OUTPUT_FILE" | wc -l | awk '{print "总发送次数: " $1}' >> "${OUTPUT_FILE}.report"

echo "" >> "${OUTPUT_FILE}.report"
echo "### 子进程创建" >> "${OUTPUT_FILE}.report"
grep "execve" "$OUTPUT_FILE" | wc -l | awk '{print "execve 调用次数: " $1}' >> "${OUTPUT_FILE}.report"

echo "" >> "${OUTPUT_FILE}.report"
echo "详细日志请查看: $OUTPUT_FILE"

cat "${OUTPUT_FILE}.report"
```

运行：
```bash
chmod +x analyze_process.sh
./analyze_process.sh 12345
```

</details>

---

### 常见问题 FAQ

**Q1: 如何快速找到进程的 PID？**

A: 多种方法：

```bash
# 方法 1: ps + grep
ps aux | grep process_name

# 方法 2: pgrep（最简单）
pgrep process_name

# 方法 3: pidof
pidof process_name

# 方法 4: 如果是当前 shell
echo $$
```

---

**Q2: `--filter-pid` 会遗漏子进程吗？**

A: 会！`--filter-pid` 只跟踪指定 PID 的进程，不包括它的子进程。

如果需要跟踪进程树（父进程 + 所有子进程），可以：
- 使用 `--filter-comm` 按进程名过滤（如果子进程同名）
- 或者不使用 PID 过滤，事后从日志中筛选相关进程

**进阶方法**（需要脚本支持）:
```bash
# 获取进程及其所有子进程的 PID
pstree -p 12345 | grep -o '([0-9]\+)' | grep -o '[0-9]\+'

# 为每个 PID 启动一个 bpfsnoop... (比较复杂，实际使用中可能不太实用)
```

---

**Q3: 为什么有些系统调用函数名不一样？**

A: 系统调用的内核函数名因架构和内核版本而异：

**x86_64**:
- 现代内核（5.0+）：`__x64_sys_open`
- 旧内核：`sys_open`

**ARM64**:
- `__arm64_sys_open`

**查找正确的函数名**:
```bash
# 搜索内核符号
sudo grep sys_open /proc/kallsyms

# 或者使用 bpftrace 的 tracepoint
sudo bpftrace -l 'tracepoint:syscalls:sys_enter_open*'
```

如果不确定，使用 **tracepoint** 更稳定（在第 5 章会学习）。

---

**Q4: 进程运行得很快就退出了，如何跟踪？**

A: 使用 `--filter-comm` 按进程名过滤，在进程启动前就启动 bpfsnoop：

```bash
# 终端 1: 先启动 bpfsnoop
sudo ./bpfsnoop -k tcp_v4_connect --filter-comm 'curl'

# 终端 2: 再运行短暂的进程
curl http://example.com
```

bpfsnoop 会一直运行，直到你按 Ctrl+C 停止。

---

**Q5: 如何监控所有进程，但排除某个 PID？**

A: bpfsnoop 目前不直接支持"排除"语法，但可以：

**方法 1**: 不使用 PID 过滤，事后用 `grep -v` 过滤
```bash
sudo ./bpfsnoop -k tcp_v4_connect | grep -v 'pid=12345'
```

**方法 2**: 使用 `--filter-arg` 过滤（内核态，更高效）
```bash
# 过滤掉特定 PID（需要访问 task_struct，有些场景可能不适用）
# 这是高级用法，将在第 5 章详细讲解
```

---

### 延伸阅读

想了解更多？

- **系统调用列表**: `man syscalls` 或访问 [Linux Syscall Reference](https://syscalls.kernelgrok.com/)
- **进程跟踪原理**: [LEARNING_GUIDE.md - 第 3 章](../LEARNING_GUIDE.md)
- **更多过滤技巧**: [TUTORIAL.md - 过滤器详解](TUTORIAL.md#过滤器)
- **性能对比**: [Why eBPF is better than ptrace](https://brendangregg.com/blog/2019-01-01/learn-ebpf-tracing.html)

---

### 下一步

🎉 **恭喜！** 你已经掌握了进程监控的核心技能：
- ✅ 使用 PID 和进程名过滤
- ✅ 追踪文件访问和网络通信
- ✅ 监控系统调用

在下一章，我们将学习如何分析 HTTP 服务的性能问题，包括：
- 组合网络包跟踪和函数跟踪
- 性能瓶颈定位
- 端到端延迟分析

→ [继续第 4 章: "我的 HTTP 服务响应慢"](#第-4-章-我的-http-服务响应慢)

---

---

## 第 4 章: "我的 HTTP 服务响应慢"

> **本章目标**:
> - 组合网络包跟踪和函数跟踪
> - 分析端到端延迟
> - 定位性能瓶颈
>
> **预计时间**: 30 分钟
> **难度**: ⭐⭐⭐ (进阶)

---

### 4.1 问题场景：王工的生产环境性能危机

**故事背景**:

王工负责维护一个电商网站的后端API服务。最近用户投诉页面加载很慢，运维监控显示：
- 平均响应时间从 50ms 飙升到 500ms
- P99 延迟达到 2 秒
- CPU 和内存使用率正常（30%）

```bash
# 测试 API 响应时间
time curl http://localhost:8080/api/products
# real    0m0.523s  （太慢了！）
```

**初步排查**:
- 应用日志没有明显错误
- 数据库查询时间正常
- 网络带宽充足

**疑问**:
- 延迟发生在哪个环节？
- 是内核网络栈的问题吗？
- 还是应用程序代码的问题？

**今天我们要学会**: 使用 bpfsnoop 进行端到端的性能分析，精确定位延迟瓶颈。

---

### 4.2 分析思路：端到端延迟拆解

HTTP 请求的完整处理流程：

```
客户端 curl
    ↓
① TCP 连接建立 (3-way handshake)
    ↓
② HTTP 请求发送 (tcp_sendmsg)
    ↓
③ 服务器接收请求 (__netif_receive_skb_core → tcp_v4_rcv)
    ↓
④ 应用程序处理 (read → 业务逻辑 → write)
    ↓
⑤ HTTP 响应发送 (tcp_sendmsg)
    ↓
⑥ 客户端接收响应
```

**我们需要测量每个环节的延迟！**

---

### 4.3 步骤 1: 跟踪 TCP 连接建立

首先，确认连接建立是否有延迟。

```bash
sudo ./bpfsnoop -k tcp_v4_connect -m entry,exit
```

**触发请求**:

```bash
# 在另一个终端
curl http://localhost:8080/api/products
```

**预期输出**:

```
[14:30:00.100] curl-9876 → tcp_v4_connect {
  pid=9876 comm=curl cpu=0
[14:30:00.102] curl-9876 } /* tcp_v4_connect: 2 ms */
  → 0
```

**分析**:
- 连接建立耗时 2ms - **正常**
- 如果耗时超过 100ms，说明连接建立有问题（DNS、路由等）

---

### 4.4 步骤 2: 跟踪数据包接收

```bash
sudo ./bpfsnoop -k __netif_receive_skb_core -k tcp_v4_rcv \
    --filter-pkt 'tcp port 8080' \
    -m entry,exit
```

**输出示例**:

```
# 客户端发送请求
[14:30:00.105] swapper/0-0 → __netif_receive_skb_core {
[14:30:00.106] swapper/0-0 } /* __netif_receive_skb_core: 1 ms */

[14:30:00.106] swapper/0-0 → tcp_v4_rcv {
[14:30:00.107] swapper/0-0 } /* tcp_v4_rcv: 1 ms */

# 服务器发送响应（很久之后...）
[14:30:00.550] swapper/0-0 → __netif_receive_skb_core {
...
```

**关键发现**:
- 请求在 `14:30:00.107` 到达内核
- 响应在 `14:30:00.550` 发出
- **中间有 443ms 的空白时间** - 这就是应用程序处理时间！

---

### 4.5 步骤 3: 跟踪应用程序读写

现在我们知道延迟主要在应用程序处理，继续深入分析。

假设服务器进程是 nginx (PID 1234)：

```bash
sudo ./bpfsnoop \
    -k __x64_sys_read \
    -k __x64_sys_write \
    --filter-pid 1234 \
    -m entry,exit
```

**输出示例**:

```
# 读取请求
[14:30:00.107] nginx-1234 → __x64_sys_read {
[14:30:00.108] nginx-1234 } /* __x64_sys_read: 1 ms */
  → 512  (读取了 512 字节)

# 长时间处理...

# 写入响应
[14:30:00.545] nginx-1234 → __x64_sys_write {
[14:30:00.547] nginx-1234 } /* __x64_sys_write: 2 ms */
  → 2048  (写入了 2048 字节)
```

**关键发现**:
- read 在 `14:30:00.108` 完成
- write 在 `14:30:00.545` 开始
- **中间有 437ms** - 这是应用程序处理业务逻辑的时间！

---

### 4.6 步骤 4: 深入应用程序内部

现在我们知道瓶颈在应用程序的业务逻辑处理。假设应用是一个Go/Python/Node.js服务，可以跟踪关键函数。

#### 示例：跟踪 Go HTTP handler

```bash
# 假设知道关键的 Go 函数（通过源码分析）
sudo ./bpfsnoop -k 'main.handleProducts' -m entry,exit --filter-pid 1234
```

**或者，使用函数调用图查看整体调用关系**:

```bash
sudo ./bpfsnoop -k __x64_sys_read --filter-pid 1234 -g --fgraph-max-depth 5
```

**输出示例** (简化):

```
[14:30:00.107] nginx-1234 → __x64_sys_read {
[14:30:00.108]   → vfs_read {
[14:30:00.108]     → tcp_recvmsg {
[14:30:00.108]     } /* tcp_recvmsg: 0.5 ms */
[14:30:00.108]   } /* vfs_read: 0.8 ms */
[14:30:00.108] } /* __x64_sys_read: 1 ms */

# 返回到应用程序
# ... 437ms 的应用程序处理时间 ...

[14:30:00.545] nginx-1234 → __x64_sys_write {
...
```

**结论**: 延迟不在内核网络栈，而在应用程序处理！

---

### 4.7 完整性能分析示例

综合使用多个跟踪点，生成完整的延迟分析报告。

```bash
#!/bin/bash
# 性能分析脚本
SERVER_PID=1234
PORT=8080

echo "开始性能分析..."
echo "服务器 PID: $SERVER_PID, 端口: $PORT"
echo ""

# 启动 bpfsnoop
sudo ./bpfsnoop \
    -k tcp_v4_connect \
    -k __netif_receive_skb_core \
    -k tcp_v4_rcv \
    -k __x64_sys_read \
    -k __x64_sys_write \
    --filter-pkt "tcp port $PORT" \
    --filter-pid $SERVER_PID \
    -m entry,exit \
    -o /tmp/perf_analysis.log &

BPFSNOOP_PID=$!

echo "bpfsnoop 已启动 (PID: $BPFSNOOP_PID)"
echo "请在另一个终端执行: curl http://localhost:$PORT/api/products"
echo "等待 10 秒..."

sleep 10

kill $BPFSNOOP_PID

echo ""
echo "=== 分析结果 ==="

# 提取关键时间戳
echo "1. TCP 连接建立:"
grep "tcp_v4_connect" /tmp/perf_analysis.log | head -2

echo ""
echo "2. 请求接收:"
grep "__netif_receive_skb_core" /tmp/perf_analysis.log | head -2

echo ""
echo "3. 应用程序读取:"
grep "__x64_sys_read" /tmp/perf_analysis.log | head -2

echo ""
echo "4. 应用程序写入:"
grep "__x64_sys_write" /tmp/perf_analysis.log | head -2

echo ""
echo "详细日志: /tmp/perf_analysis.log"
```

---

### 4.8 实战案例：定位数据库查询慢

#### 场景扩展

进一步分析发现，应用程序在等待数据库响应。如何验证？

**方法 1: 跟踪应用到数据库的连接**

```bash
# 假设数据库在 192.168.1.100:3306
sudo ./bpfsnoop -k tcp_sendmsg -k tcp_recvmsg \
    --filter-pid 1234 \
    --filter-pkt 'host 192.168.1.100 and port 3306' \
    -m entry,exit
```

**输出示例**:

```
# 发送查询
[14:30:00.110] app-1234 → tcp_sendmsg {
[14:30:00.111] app-1234 } /* tcp_sendmsg: 1 ms */
  → 256  (SQL 查询)

# 很久之后才收到响应
[14:30:00.540] app-1234 → tcp_recvmsg {
[14:30:00.541] app-1234 } /* tcp_recvmsg: 1 ms */
  → 4096  (查询结果)
```

**关键发现**:
- SQL 查询发送后，等待了 430ms 才收到结果
- **问题定位**：数据库查询慢！

**下一步行动**:
- 优化 SQL 查询（添加索引）
- 检查数据库服务器负载
- 考虑使用缓存

---

### 4.9 性能对比：优化前后

#### 优化前

```
端到端延迟: 500ms
  - TCP 连接: 2ms
  - 请求接收: 2ms
  - 应用处理: 437ms  ← 瓶颈
    - 业务逻辑: 5ms
    - 数据库查询: 430ms  ← 真正的瓶颈
    - 数据序列化: 2ms
  - 响应发送: 2ms
```

#### 优化后（添加数据库索引 + Redis 缓存）

```bash
sudo ./bpfsnoop -k tcp_sendmsg -k tcp_recvmsg \
    --filter-pid 1234 \
    --filter-pkt 'host 192.168.1.100 and port 3306' \
    -m entry,exit
```

**新的输出**:

```
# 查询缓存命中，不需要访问数据库
# 或者数据库查询很快

[14:35:00.110] app-1234 → tcp_sendmsg {
[14:35:00.111] app-1234 } /* tcp_sendmsg: 1 ms */

[14:35:00.115] app-1234 → tcp_recvmsg {  ← 只用了 4ms！
[14:35:00.115] app-1234 } /* tcp_recvmsg: 0ms */
```

#### 优化后的端到端延迟

```
端到端延迟: 15ms  ← 降低了 97%！
  - TCP 连接: 2ms
  - 请求接收: 2ms
  - 应用处理: 8ms
    - Redis 缓存查询: 3ms
    - 数据序列化: 2ms
  - 响应发送: 3ms
```

---

### ✅ 检查点 4.1

请确认你能回答以下问题：

- [ ] 如何测量端到端延迟的各个环节？
- [ ] 如何判断延迟是在内核还是应用程序？
- [ ] 为什么要组合使用网络包过滤和 PID 过滤？
- [ ] 如何验证数据库查询是瓶颈？

<details>
<summary>💡 查看答案</summary>

1. **测量端到端延迟**:
   - 分段跟踪关键函数：tcp_v4_connect, __netif_receive_skb_core, tcp_v4_rcv, __x64_sys_read, __x64_sys_write
   - 使用 `-m entry,exit` 查看每个函数的耗时
   - 对比时间戳，找出空白时间段（即瓶颈）

2. **判断延迟位置**:
   - **内核延迟**: 网络函数本身耗时长（如 tcp_v4_rcv 耗时 100ms）
   - **应用延迟**: 内核函数很快返回，但 read 和 write 之间有长时间间隔

3. **组合使用过滤器的原因**:
   - `--filter-pkt`: 过滤特定端口/协议的网络包，减少噪音
   - `--filter-pid`: 只跟踪特定应用程序进程，忽略其他进程
   - 组合使用：既看到网络层处理，又看到应用程序行为

4. **验证数据库查询是瓶颈**:
   - 跟踪应用到数据库的 TCP 通信（tcp_sendmsg + tcp_recvmsg）
   - 观察发送查询和接收结果之间的时间差
   - 如果时间差很大（> 100ms），说明数据库查询慢

</details>

---

### 🔧 动手练习 4.1

**任务**: 分析本地 HTTP 服务的性能

**步骤**:

1. 启动一个简单的 HTTP 服务器：
   ```bash
   # Python 3
   python3 -m http.server 8000 &
   SERVER_PID=$!
   echo "服务器 PID: $SERVER_PID"
   ```

2. 跟踪服务器的网络和系统调用：
   ```bash
   sudo ./bpfsnoop \
       -k __x64_sys_read \
       -k __x64_sys_write \
       --filter-pid $SERVER_PID \
       -m entry,exit
   ```

3. 在另一个终端发送请求：
   ```bash
   curl http://localhost:8000/
   ```

4. 观察输出，回答：
   - read 和 write 之间的时间差是多少？
   - 这个时间差代表什么？

**预期学习成果**:
- 理解应用程序处理请求的过程
- 学会识别处理时间

---

### 🏆 挑战 4

**挑战 4A** (难度 ⭐⭐⭐): 绘制延迟火焰图

**目标**: 使用 bpfsnoop 的调用图功能，找出哪个子函数最慢

<details>
<summary>💡 查看提示</summary>

- 使用 `-g` 选项生成函数调用图
- 使用 `--fgraph-max-depth` 控制深度
- 在应用程序处理请求时跟踪关键函数

</details>

<details>
<summary>💡 查看答案</summary>

```bash
# 跟踪应用程序读取请求时的调用图
sudo ./bpfsnoop -k __x64_sys_read \
    --filter-pid 1234 \
    -g \
    --fgraph-max-depth 10 \
    -o /tmp/flamegraph.log
```

触发请求后，查看日志：
```bash
less /tmp/flamegraph.log
```

分析每个子函数的耗时，找出最慢的：
```
__x64_sys_read {
  vfs_read {             /* 1 ms */
    tcp_recvmsg {        /* 0.5 ms */
      tcp_cleanup_rbuf {
      }
    }
  }
}
```

**进阶**: 将输出转换为火焰图（需要额外工具，如 FlameGraph）

</details>

---

**挑战 4B** (难度 ⭐⭐⭐⭐): 对比不同负载下的性能

**目标**: 在低负载和高负载下分别测量，找出性能下降的原因

<details>
<summary>💡 查看提示</summary>

- 低负载：单个请求
- 高负载：并发多个请求（使用 ab 或 wrk 工具）
- 对比 CPU 时间、等待时间、锁竞争

</details>

<details>
<summary>💡 查看答案</summary>

**低负载测试**:
```bash
# 终端 1
sudo ./bpfsnoop -k __x64_sys_read -k __x64_sys_write \
    --filter-pid 1234 -m entry,exit -o /tmp/low_load.log

# 终端 2
curl http://localhost:8080/api/products
```

**高负载测试**:
```bash
# 终端 1
sudo ./bpfsnoop -k __x64_sys_read -k __x64_sys_write \
    --filter-pid 1234 -m entry,exit -o /tmp/high_load.log

# 终端 2（使用 ab 发送 1000 个并发请求）
ab -n 1000 -c 100 http://localhost:8080/api/products
```

**对比分析**:
```bash
# 低负载平均延迟
grep "sys_read" /tmp/low_load.log | grep "ms" | awk '{print $NF}' | ...

# 高负载平均延迟
grep "sys_read" /tmp/high_load.log | grep "ms" | awk '{print $NF}' | ...
```

**可能的发现**:
- 高负载下延迟显著增加 → 可能是锁竞争、线程池饱和
- 高负载下某些函数耗时激增 → 资源争用（CPU、内存、网络）

**下一步**:
- 如果是锁竞争，考虑使用 bpftrace 跟踪 mutex/spinlock
- 如果是线程池，增加线程数或使用异步 I/O

</details>

---

### 常见问题 FAQ

**Q1: 为什么需要同时跟踪网络层和应用层？**

A: 端到端延迟包含多个环节，单独跟踪一个层次无法完整定位问题：

- **只跟踪网络层**: 看不到应用程序处理时间
- **只跟踪应用层**: 看不到网络传输和内核处理时间

**最佳实践**: 组合跟踪，逐层排除，找到瓶颈所在层次。

---

**Q2: 如何减少跟踪开销？**

A: 跟踪本身会有一定开销，特别是在高并发场景。减少开销的方法：

1. **使用精确的过滤器**：
   ```bash
   # 只跟踪特定端口和进程
   sudo ./bpfsnoop -k tcp_v4_rcv \
       --filter-pkt 'port 8080' \
       --filter-pid 1234
   ```

2. **限制跟踪深度**：
   ```bash
   # 调用图深度不要太深
   sudo ./bpfsnoop -k func -g --fgraph-max-depth 3
   ```

3. **限制事件数量**：
   ```bash
   # 收集 1000 个事件后自动停止
   sudo ./bpfsnoop -k func --limit-events 1000
   ```

4. **不使用调用图**（如果不需要）：
   ```bash
   # 调用图会增加开销
   sudo ./bpfsnoop -k func  # 不加 -g
   ```

---

**Q3: 时间戳不准确怎么办？**

A: bpfsnoop 使用内核的高精度时钟，精度在纳秒级。如果发现时间戳异常：

1. **检查系统时钟同步**：
   ```bash
   timedatectl status
   # 确保 NTP synchronized: yes
   ```

2. **跨 CPU 的时间戳可能有微小偏差**（纳秒级）：
   - 这通常不影响毫秒级的性能分析
   - 如果需要极高精度，使用单核绑定

3. **虚拟机中的时钟可能不准**：
   - 物理机更准确
   - 使用相对时间差，而不是绝对时间戳

---

**Q4: 如何跟踪 HTTPS (TLS) 流量？**

A: bpfsnoop 跟踪的是**内核层**，在 TLS 解密之前。因此：

- ✅ **可以跟踪**: TCP 连接、数据包接收/发送
- ❌ **无法看到**: 解密后的 HTTP 内容

**如果需要看 HTTPS 内容**:
- 使用用户态工具：eBPF 跟踪 OpenSSL 函数（如 `SSL_read`, `SSL_write`）
- 或者在应用程序层添加日志

**bpfsnoop 的优势**: 仍然可以分析延迟，即使是 HTTPS！

```bash
sudo ./bpfsnoop -k tcp_sendmsg -k tcp_recvmsg \
    --filter-pkt 'tcp port 443' \
    --filter-pid $NGINX_PID \
    -m entry,exit
```

---

**Q5: 能否跟踪 UDP 协议的性能？**

A: 当然可以！UDP 类似 TCP，但没有连接建立过程。

**跟踪 UDP 发送/接收**:
```bash
sudo ./bpfsnoop -k udp_sendmsg -k udp_rcv \
    --filter-pkt 'udp port 53' \
    -m entry,exit
```

**常见 UDP 应用**:
- DNS (端口 53)
- DHCP (端口 67/68)
- QUIC/HTTP3 (端口 443)

---

### 延伸阅读

想了解更多？

- **性能分析方法论**: [Brendan Gregg's USE Method](http://www.brendangregg.com/usemethod.html)
- **Linux 网络栈性能**: [LEARNING_GUIDE.md](../LEARNING_GUIDE.md)
- **火焰图工具**: [FlameGraph](https://github.com/brendangregg/FlameGraph)
- **压测工具**: `ab`, `wrk`, `siege`

---

### 下一步

🎉 **恭喜！** 你已经掌握了性能分析的核心技能：
- ✅ 端到端延迟拆解
- ✅ 定位性能瓶颈
- ✅ 组合使用多种跟踪技术

在下一章，我们将深入学习过滤器的高级用法，包括：
- C 表达式语法详解
- 复杂过滤条件编写
- 内核数据结构访问

→ [继续第 5 章: 掌握过滤器](#第-5-章-掌握过滤器)

---

---

## 第 5 章: 掌握过滤器

> **本章目标**:
> - 深入理解 C 表达式语法
> - 掌握复杂过滤条件的编写
> - 学会访问内核数据结构
>
> **预计时间**: 25 分钟
> **难度**: ⭐⭐⭐ (进阶)

---

### 5.1 为什么过滤器如此重要？

回顾我们在前面章节学到的：

```bash
# 第 2 章：包过滤
sudo ./bpfsnoop -k icmp_rcv --filter-pkt 'icmp'

# 第 3 章：PID 过滤
sudo ./bpfsnoop -k tcp_v4_connect --filter-pid 1234

# 第 4 章：组合过滤
sudo ./bpfsnoop -k tcp_sendmsg --filter-pkt 'port 8080' --filter-pid 1234
```

这些都是**基础过滤**。但在实际工作中，我们常常需要更复杂的过滤条件：

**场景 1**: 只跟踪失败的系统调用
```bash
# 只看返回值 < 0 的情况
--filter-arg '$retval < 0'
```

**场景 2**: 只跟踪大数据包
```bash
# 只看大于 1500 字节的包
--filter-arg 'skb->len > 1500'
```

**场景 3**: 只跟踪特定 TCP 状态
```bash
# 只看 ESTABLISHED 状态的连接
--filter-arg 'sk->sk_state == 1'
```

**本章重点**: 学习如何编写这些高级过滤表达式！

---

### 5.2 过滤器的两种类型

bpfsnoop 支持两种过滤器，它们工作在不同的层次：

| 过滤器类型 | 参数 | 过滤对象 | 语法 | 应用场景 |
|-----------|------|---------|------|---------|
| **包过滤器** | `--filter-pkt` | 网络数据包内容 | pcap-filter (tcpdump 语法) | 协议、IP、端口 |
| **参数过滤器** | `--filter-arg` | 函数参数/返回值 | C 表达式 | 结构体字段、数值比较 |

**关键区别**:
- `--filter-pkt`: 看不到函数参数，只看包内容（IP头、TCP头等）
- `--filter-arg`: 看不到包内容，只看函数参数（指针、结构体等）

**最佳实践**: 两者可以组合使用！

```bash
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --filter-pkt 'tcp port 80' \              # 包过滤：只看 80 端口
    --filter-arg 'sk->sk_state == 1'          # 参数过滤：只看 ESTABLISHED
```

---

### 5.3 C 表达式语法基础

#### 5.3.1 基本数据类型和比较

**支持的运算符**:

```c
// 比较运算
==    // 等于
!=    // 不等于
>     // 大于
<     // 小于
>=    // 大于等于
<=    // 小于等于

// 逻辑运算
&&    // 与
||    // 或
!     // 非

// 算术运算（有限支持）
+     // 加
-     // 减
*     // 乘
/     // 除
%     // 取模
```

**示例**:

```bash
# 只跟踪返回值为 -1 的函数调用
--filter-arg '$retval == -1'

# 只跟踪返回值小于 0 的（错误）
--filter-arg '$retval < 0'

# 只跟踪返回值在 100-200 之间的
--filter-arg '$retval >= 100 && $retval <= 200'
```

---

#### 5.3.2 访问结构体字段

**语法**: `指针->字段名` 或 `结构体.字段名`

**示例 1: 访问 socket 结构体**

```bash
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --filter-arg 'sk->sk_family == 2'  # AF_INET (IPv4)
```

**结构体字段路径**:

```bash
# 直接字段
sk->sk_state

# 嵌套字段（使用多级箭头）
sk->__sk_common.skc_dport

# 等价的写法（使用宏展开）
sk->sk_dport  # 某些内核版本中的简化形式
```

---

#### 5.3.3 特殊变量

bpfsnoop 提供了一些特殊变量：

| 变量 | 含义 | 示例 |
|------|------|------|
| `$retval` | 函数返回值 | `$retval != 0` |
| `$pid` | 进程 PID | `$pid == 1234` |
| `$comm` | 进程命令名 | （字符串比较较复杂，通常用 --filter-comm） |

**注意**: `$retval` 只能在 `fexit`（函数出口）时使用，`fentry`（函数入口）时还没有返回值！

---

### 5.4 实战示例：常见过滤场景

#### 场景 1: 只跟踪失败的 TCP 连接

```bash
sudo ./bpfsnoop -k tcp_v4_connect \
    --filter-arg '$retval < 0' \
    -m entry,exit
```

**输出示例**:

```
[15:00:01.100] curl-5678  tcp_v4_connect
  → -111  (ECONNREFUSED)

[15:00:02.200] curl-5679  tcp_v4_connect
  → -110  (ETIMEDOUT)
```

只会看到失败的连接，成功的（返回值 0）被过滤掉了。

---

#### 场景 2: 只跟踪大数据包

**问题**: 系统中大部分是小包，我只关心大包（可能是性能瓶颈）

```bash
sudo ./bpfsnoop -k '__netif_receive_skb_core:skb:struct sk_buff *' \
    --filter-arg 'skb->len > 1500' \
    --output-arg 'skb->len'
```

**输出示例**:

```
[15:05:00.100] swapper/0-0  __netif_receive_skb_core(...)
  skb->len = 9000  # Jumbo frame!
  → 0

[15:05:01.200] swapper/0-0  __netif_receive_skb_core(...)
  skb->len = 2048
  → 0
```

只会看到大于 1500 字节的包。

---

#### 场景 3: 只跟踪特定端口的连接

**使用参数过滤而非包过滤**:

```bash
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --filter-arg 'sk->__sk_common.skc_dport == 0x5000' \
    --output-arg 'sk->__sk_common.skc_dport'
```

**注意**: 端口号是**网络字节序**！
- 80 端口 (0x0050) 在网络字节序是 0x5000
- 443 端口 (0x01BB) 在网络字节序是 0xBB01

**更好的方法**: 同时使用包过滤

```bash
sudo ./bpfsnoop -k tcp_v4_connect \
    --filter-pkt 'tcp port 80'  # 更简单！
```

---

#### 场景 4: 组合多个条件

**需求**: 只跟踪到 8.8.8.8 的失败连接

```bash
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --filter-arg 'sk->__sk_common.skc_daddr == 0x08080808 && $retval < 0' \
    --output-arg 'sk->__sk_common.skc_daddr' \
    -m entry,exit
```

**解释**:
- `skc_daddr == 0x08080808`: 目标 IP 是 8.8.8.8
- `$retval < 0`: 连接失败
- `&&`: 两个条件都要满足

---

### 5.5 调试过滤表达式

**问题**: 过滤表达式写错了怎么办？

#### 步骤 1: 先不加过滤，看看字段值

```bash
# 查看字段实际值
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --output-arg 'sk->__sk_common.skc_dport' \
    --output-arg 'sk->__sk_common.skc_daddr'
```

观察输出：
```
sk->__sk_common.skc_dport = 0x5000  # 80 端口（网络字节序）
sk->__sk_common.skc_daddr = 0x08080808  # 8.8.8.8
```

#### 步骤 2: 根据实际值编写过滤条件

```bash
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --filter-arg 'sk->__sk_common.skc_dport == 0x5000'
```

#### 步骤 3: 验证过滤是否生效

触发几个不同的连接，确认只有符合条件的被输出。

---

### 5.6 查看内核结构体定义

**问题**: 如何知道结构体有哪些字段？

#### 方法 1: 使用 bpfsnoop 的 `-C` 选项

```bash
sudo ./bpfsnoop -C 'struct sock'
```

**输出示例**（简化）:

```c
struct sock {
    struct sock_common __sk_common;  // 0      16
    unsigned int sk_padding : 1;      // 16:0   4
    unsigned int sk_kern_sock : 1;    // 16:1   4
    ...
    __u16 sk_type;                    // 20     2
    int sk_rcvbuf;                    // 24     4
    ...
};
```

这显示了字段名、偏移量、大小。

---

#### 方法 2: 查看内核源码

```bash
# 在内核源码中搜索
grep -r "struct sock {" /usr/src/linux/
```

或者在线查看：https://elixir.bootlin.com/linux/latest/source

---

#### 方法 3: 使用 `pahole`

```bash
# 安装 dwarves 包
sudo apt install dwarves

# 查看结构体布局
pahole -C sock /path/to/vmlinux
```

---

### 5.7 pcap-filter 高级语法

虽然我们在第 2 章学习了基础 pcap-filter，这里补充一些高级用法。

#### 语法回顾

```bash
# 基础协议
icmp, tcp, udp, arp, ip, ip6

# 主机和端口
host 1.2.3.4
port 80
src host 1.2.3.4
dst port 443

# 组合
tcp and port 80
host 1.1.1.1 or host 8.8.8.8
not port 22
```

---

#### 高级语法

**按协议字段过滤**:

```bash
# TCP flags
'tcp[tcpflags] & tcp-syn != 0'  # 只看 SYN 包

# IP fragment
'ip[6:2] & 0x1fff != 0'  # 分片包

# TCP window size
'tcp[14:2] > 8192'  # 窗口大于 8192
```

**按包大小过滤**:

```bash
# 小包
'less 64'

# 大包
'greater 1500'

# 特定范围
'len >= 100 and len <= 200'
```

**按网络段过滤**:

```bash
# CIDR 表示法
'src net 192.168.0.0/16'

# 广播和组播
'broadcast'
'multicast'
```

---

### 5.8 过滤器性能考虑

#### 哪个更快？

**原则**: 越早过滤越好，越精确越好。

| 过滤方式 | 性能 | 说明 |
|---------|------|------|
| `--filter-pkt` | ⭐⭐⭐⭐⭐ | 在数据包接收时就过滤，最早 |
| `--filter-arg` | ⭐⭐⭐⭐ | 在函数入口过滤，很早 |
| `--filter-pid` | ⭐⭐⭐⭐ | 在函数入口过滤，很早 |
| 用户态 `grep` | ⭐ | 所有事件都要发到用户态，最慢 |

**最佳实践**:

```bash
# ✅ 好：在内核态过滤
sudo ./bpfsnoop -k tcp_v4_connect --filter-pid 1234 --filter-arg '$retval < 0'

# ❌ 差：在用户态过滤
sudo ./bpfsnoop -k tcp_v4_connect | grep 'pid=1234' | grep -- '→ -'
```

**为什么内核态过滤更快？**

参考我们在第 2 章看到的图表：[filter-principle.ascii](assets/diagrams/filter-principle.ascii)

简而言之：
- 内核态过滤：不匹配的事件直接丢弃，不占用 ringbuf，不传输到用户态
- 用户态过滤：所有事件都要传输，浪费带宽和 CPU

---

### ✅ 检查点 5.1

请确认你能回答以下问题：

- [ ] `--filter-pkt` 和 `--filter-arg` 的区别是什么？
- [ ] 如何访问嵌套的结构体字段？
- [ ] `$retval` 变量在什么时候可用？
- [ ] 端口号的网络字节序是什么意思？

<details>
<summary>💡 查看答案</summary>

1. **`--filter-pkt` vs `--filter-arg`**:
   - `--filter-pkt`: 过滤网络包内容（IP、端口、协议），使用 tcpdump 语法
   - `--filter-arg`: 过滤函数参数/返回值，使用 C 表达式语法
   - 可以组合使用

2. **访问嵌套字段**:
   - 使用多级箭头：`sk->__sk_common.skc_dport`
   - 每个 `->` 表示解引用一层指针
   - 可以用 `-C` 选项查看结构体定义

3. **`$retval` 可用时机**:
   - 只能在函数**退出**（fexit）时使用
   - 函数入口（fentry）时还没有返回值
   - 需要使用 `-m entry,exit` 或默认模式

4. **网络字节序**:
   - 网络协议使用**大端序**（Big Endian）
   - x86 CPU 使用**小端序**（Little Endian）
   - 端口 80 (0x0050) 在网络字节序中是 0x5000
   - 使用 `--filter-pkt` 会自动处理字节序，不用担心

</details>

---

### 🔧 动手练习 5.1

**任务**: 过滤失败的文件打开操作

**步骤**:

1. 跟踪文件打开，查看返回值：
   ```bash
   sudo ./bpfsnoop -k __x64_sys_openat -m entry,exit | head -20
   ```

2. 观察成功和失败的返回值：
   - 成功：返回文件描述符（>= 0）
   - 失败：返回负数错误码（< 0）

3. 只跟踪失败的：
   ```bash
   sudo ./bpfsnoop -k __x64_sys_openat \
       --filter-arg '$retval < 0' \
       -m entry,exit
   ```

4. 触发失败：
   ```bash
   # 在另一个终端
   cat /nonexistent_file
   ls /root/.ssh  # 如果你没有权限
   ```

**预期学习成果**:
- 理解返回值过滤
- 学会调试权限和文件问题

---

### 🔧 动手练习 5.2

**任务**: 过滤特定大小的网络包

**步骤**:

1. 先查看包大小分布：
   ```bash
   sudo ./bpfsnoop -k '__netif_receive_skb_core:skb:struct sk_buff *' \
       --output-arg 'skb->len' \
       --limit-events 100
   ```

2. 只看大包（> 1000 字节）：
   ```bash
   sudo ./bpfsnoop -k '__netif_receive_skb_core:skb:struct sk_buff *' \
       --filter-arg 'skb->len > 1000' \
       --output-arg 'skb->len'
   ```

3. 触发大包传输：
   ```bash
   # 下载一个大文件
   curl -O http://example.com/largefile.zip
   ```

**预期学习成果**:
- 学会访问 sk_buff 结构体
- 理解数值比较过滤

---

### 🏆 挑战 5

**挑战 5A** (难度 ⭐⭐⭐): 只跟踪 IPv6 连接

**目标**: 使用 `--filter-arg` 过滤出 IPv6 连接（不使用 --filter-pkt）

<details>
<summary>💡 查看提示</summary>

- IPv4 的地址族（family）是 AF_INET (2)
- IPv6 的地址族是 AF_INET6 (10)
- Socket 结构体中的字段：`sk->sk_family`

</details>

<details>
<summary>💡 查看答案</summary>

```bash
sudo ./bpfsnoop -k 'tcp_v6_connect:sk:struct sock *' \
    --filter-arg 'sk->sk_family == 10' \
    --output-arg 'sk->sk_family'
```

或者直接跟踪 IPv6 专用函数：
```bash
sudo ./bpfsnoop -k tcp_v6_connect
```

触发 IPv6 连接：
```bash
curl http://[::1]:8080/  # 连接 IPv6 loopback
curl -6 http://ipv6.google.com/
```

</details>

---

**挑战 5B** (难度 ⭐⭐⭐⭐): 组合复杂过滤条件

**目标**: 只跟踪满足以下所有条件的事件：
- TCP 协议
- 目标端口 80 或 443
- 返回值 < 0（失败）

<details>
<summary>💡 查看答案</summary>

```bash
sudo ./bpfsnoop -k 'tcp_v4_connect:sk:struct sock *' \
    --filter-pkt 'tcp and (port 80 or port 443)' \
    --filter-arg '$retval < 0' \
    --output-arg 'sk->__sk_common.skc_dport' \
    -m entry,exit
```

**解释**:
- `--filter-pkt 'tcp and (port 80 or port 443)'`: 包过滤，只看 TCP 80/443
- `--filter-arg '$retval < 0'`: 参数过滤，只看失败的
- 两个过滤器同时生效（AND 关系）

触发测试：
```bash
# 连接一个不存在的 HTTP 服务器
curl http://192.0.2.1  # TEST-NET-1，无法访问
curl https://10.255.255.1  # 私有地址，可能连不上
```

</details>

---

### 常见问题 FAQ

**Q1: 如何知道结构体字段的正确名称？**

A: 三种方法：

1. **使用 bpfsnoop 的 `-C` 选项**：
   ```bash
   sudo ./bpfsnoop -C 'struct sock'
   ```

2. **查看内核源码**：
   在 https://elixir.bootlin.com/linux/latest/source 搜索

3. **试错法**：
   先不加过滤，用 `--output-arg` 输出字段，看看值是否正确
   ```bash
   sudo ./bpfsnoop -k 'func:arg:type' --output-arg 'arg->field'
   ```

---

**Q2: 为什么有些字段名前面有两个下划线 `__`？**

A: 这是 C 语言的命名约定：

- 单下划线 `_field`: 内部使用，不推荐直接访问
- 双下划线 `__field`: 更底层的内部实现
- 无下划线 `field`: 公开 API

**示例**:
```c
struct sock {
    struct sock_common __sk_common;  // 底层实现
    ...
};

// 访问时：
sk->__sk_common.skc_dport  // 需要使用双下划线
```

在 bpfsnoop 中，你必须使用结构体定义中的**实际字段名**（包括下划线）。

---

**Q3: 字符串比较怎么做？**

A: eBPF 中的字符串比较比较复杂，因为安全限制。

**不推荐**（通常不支持）:
```bash
--filter-arg 'filename == "/etc/passwd"'  # 可能不工作
```

**推荐方法**:
1. 使用其他过滤器（如 `--filter-comm` 对进程名过滤）
2. 或者在用户态使用 `grep` 过滤：
   ```bash
   sudo ./bpfsnoop -k 'do_sys_openat2:filename:const char *' \
       --output-arg 'filename' \
       | grep '/etc/passwd'
   ```

**原因**: eBPF 验证器限制了循环和复杂操作，字符串比较需要循环。

---

**Q4: 过滤表达式的最大长度是多少？**

A: 通常没有硬性限制，但建议：

- 保持表达式简洁（< 100 字符）
- 复杂逻辑拆分成多个简单条件
- 优先使用包过滤（`--filter-pkt`），再用参数过滤（`--filter-arg`）

**示例**（过于复杂）:
```bash
# ❌ 太复杂
--filter-arg '(sk->sk_state == 1 || sk->sk_state == 2) && (sk->sk_family == 2 || sk->sk_family == 10) && $retval >= 0'
```

**改进**（拆分）:
```bash
# ✅ 更清晰
--filter-pkt 'tcp'  # 先用包过滤
--filter-arg 'sk->sk_state == 1 && $retval >= 0'  # 再用参数过滤
```

---

**Q5: 如何处理位运算和掩码？**

A: bpfsnoop 支持位运算：

```bash
# 检查 TCP flags 中的 SYN 位
--filter-arg 'tcp_flags & 0x02 != 0'

# 检查 IP fragment 标志
--filter-arg 'ip_flags & 0x1fff != 0'
```

**支持的位运算**:
- `&` (AND)
- `|` (OR)
- `^` (XOR)
- `~` (NOT)
- `<<` (左移)
- `>>` (右移)

---

### 延伸阅读

想了解更多？

- **BTF (BPF Type Format)**: [kernel.org BTF](https://www.kernel.org/doc/html/latest/bpf/btf.html)
- **内核结构体文档**: [elixir.bootlin.com](https://elixir.bootlin.com/linux/latest/source)
- **pcap-filter 完整语法**: `man pcap-filter`
- **eBPF 限制**: [ebpf.io](https://ebpf.io/what-is-ebpf)

---

### 下一步

🎉 **恭喜！** 你已经掌握了高级过滤技术：
- ✅ C 表达式语法
- ✅ 内核结构体访问
- ✅ 组合复杂过滤条件

在下一章，我们将深入学习调用关系分析，包括：
- 调用栈 vs 调用图的区别
- 如何分析函数调用链
- 性能热点识别

→ [继续第 6 章: 深入理解调用关系](#第-6-章-深入理解调用关系)

---

---

## 第 6 章: 深入理解调用关系

> **本章目标**:
> - 理解调用栈和调用图的区别
> - 掌握函数调用链分析技巧
> - 学会识别性能热��
>
> **预计时间**: 30 分钟
> **难度**: ⭐⭐⭐ (进阶)

---

### 6.1 问题引入：两种"调用关系"

在前面的章节中，我们使用了两个重要参数：

```bash
# 调用图
sudo ./bpfsnoop -k tcp_v4_connect -g

# 调用栈
sudo ./bpfsnoop -k tcp_v4_connect --output-stack
```

**问题**: 它们有什么区别？什么时候用哪个？

让我们通过一个具体例子来理解。

---

### 6.2 调用栈 (Call Stack) vs 调用图 (Call Graph)

#### 直观对比

想象一个函数调用过程：

```
main()
  → doWork()
      → processData()
          → validateInput()  ← 我们在这里跟踪
```

**调用栈 (--output-stack)**: 从当前函数**向上**追溯，回答"谁调用了我？"

```
validateInput         ← 当前函数
  ↑
processData          ← 谁调用的？
  ↑
doWork
  ↑
main
```

**调用图 (-g)**: 从当前函数**向下**追踪，回答"我调用了谁？"

```
validateInput         ← 当前函数
  ↓
  checkLength         ← 我调用了谁？
  ↓
  checkFormat
  ↓
  return
```

参考我们在第 0 章看到的可视化：[stack-vs-graph.ascii](assets/diagrams/stack-vs-graph.ascii)

---

### 6.3 调用栈的使用场景

#### 场景 1: 追踪函数的调用来源

**问题**: 内核函数 `tcp_v4_connect` 被调用了，但不知道是谁触发的。

```bash
sudo ./bpfsnoop -k tcp_v4_connect --output-stack
```

**输出示例**:

```
[16:00:00.100] curl-7890  tcp_v4_connect
  pid=7890 comm=curl cpu=0

  Call Stack:
    tcp_v4_connect+0x0        ← 当前函数
    __sys_connect+0x123       ← 系统调用层
    do_syscall_64+0x67        ← syscall 入口
    entry_SYSCALL_64+0x89     ← 用户态 → 内核态入口

  → 0
```

**解读**:
1. `curl` 程序调用了 `connect()` 系统调用
2. 系统调用进入内核 (`entry_SYSCALL_64`)
3. 分发到具体的系统调用处理函数 (`do_syscall_64`)
4. 最终调用到 `__sys_connect`
5. `__sys_connect` 调用了 `tcp_v4_connect`

**用途**: 定位问题根源，确认是哪个代码路径触发的。

---

#### 场景 2: 分析异常调用路径

**问题**: 同一个函数在不同情况下被调用，想区分调用路径。

```bash
sudo ./bpfsnoop -k kfree --output-stack --limit-events 10
```

可能看到多种不同的调用栈：

```
# 路径 1: 网络包释放
kfree
  ↑
__kfree_skb
  ↑
tcp_v4_rcv

# 路径 2: 文件系统释放
kfree
  ↑
kmem_cache_free
  ↑
ext4_free_inode
```

**用途**: 识别不同的执行路径，定位特定场景的问题。

---

### 6.4 调用图的使用场景

#### 场景 1: 性能分析 - 找出慢函数

**问题**: `tcp_v4_connect` 很慢（100ms），想知道是哪个子函数慢。

```bash
sudo ./bpfsnoop -k tcp_v4_connect -g -m entry,exit
```

**输出示例**:

```
[16:10:00.100] curl-8000 → tcp_v4_connect {
  pid=8000 comm=curl cpu=0

[16:10:00.102]   → inet_hash_connect {
[16:10:00.105]   } /* inet_hash_connect: 3 ms */

[16:10:00.105]   → ip_route_connect {
[16:10:00.195]   } /* ip_route_connect: 90 ms */  ⚠️ 瓶颈！

[16:10:00.195]   → tcp_connect {
[16:10:00.197]   } /* tcp_connect: 2 ms */

[16:10:00.200] } /* tcp_v4_connect: 100 ms */
  → 0
```

**分析**:
- `inet_hash_connect`: 3ms - 正常
- `ip_route_connect`: **90ms** - **这是瓶颈！**
- `tcp_connect`: 2ms - 正常

**结论**: 问题在路由查找，可能是路由表太大或路由缓存未命���。

---

#### 场景 2: 理解函数执行流程

**问题**: 不熟悉内核代码，想了解函数内部做了什么。

```bash
sudo ./bpfsnoop -k icmp_rcv -g --fgraph-max-depth 5
```

**输出**:

```
[16:15:00.100] swapper/0-0 → icmp_rcv {

[16:15:00.100]   → __skb_checksum_complete {
[16:15:00.101]   } /* __skb_checksum_complete: 1 ms */

[16:15:00.101]   → icmp_socket_deliver {
[16:15:00.101]     → ping_rcv {
[16:15:00.102]     } /* ping_rcv: 1 ms */
[16:15:00.102]   } /* icmp_socket_deliver: 1 ms */

[16:15:00.103] } /* icmp_rcv: 3 ms */
```

**理解流程**:
1. 首先校验 ICMP 校验和 (`__skb_checksum_complete`)
2. 然后分发到具体的 ICMP 类型处理 (`icmp_socket_deliver`)
3. 对于 ping，调用 `ping_rcv` 处理

**用途**: 学习和理解内核代码逻辑。

---

### 6.5 组合使用：完整的调用链分析

**最强大的技巧**: 同时使用调用栈和调用图！

```bash
sudo ./bpfsnoop -k tcp_v4_connect \
    --output-stack \
    -g \
    -m entry,exit
```

**输出**:

```
[16:20:00.100] curl-8100  tcp_v4_connect
  pid=8100 comm=curl cpu=0

  Call Stack (向上追溯):
    tcp_v4_connect+0x0
    __sys_connect+0x123
    do_syscall_64+0x67
    entry_SYSCALL_64+0x89

  ↓↓↓ 函数开始执行 ↓↓↓

[16:20:00.102]   → inet_hash_connect {    (向下追踪)
[16:20:00.105]   } /* 3 ms */

[16:20:00.105]   → ip_route_connect {
[16:20:00.195]   } /* 90 ms */  ⚠️

[16:20:00.200] } /* tcp_v4_connect: 100 ms */
  → 0
```

**完整画面**:
- **调用栈**: 告诉你是 `curl` 通过 `connect()` 系统调用触发的
- **调用图**: 告诉你瓶颈在 `ip_route_connect` 子函数

**这就是完整的调用链分析！**

---

### 6.6 控制调用图深度

**问题**: 调用图太深，输出太多信息。

#### 参数: `--fgraph-max-depth`

```bash
# 只看 2 层深度
sudo ./bpfsnoop -k tcp_v4_connect -g --fgraph-max-depth 2
```

**深度对比**:

**深度 1**（只看直接子函数）:
```
tcp_v4_connect {
  → inet_hash_connect { }
  → ip_route_connect { }
  → tcp_connect { }
}
```

**深度 3**（看到孙函数）:
```
tcp_v4_connect {
  → inet_hash_connect {
      → __inet_hash_connect {
          → inet_bhash2_update_saddr { }
      }
  }
  → ip_route_connect { ... }
}
```

**建议**:
- 初次分析：depth = 2-3（不要太深）
- 发现瓶颈后：针对慢函数增加深度
- 学习代码流程：depth = 5-10

---

### 6.7 实战案例：定位内存泄漏

#### 场景

系统内存使用持续增长，怀疑有内存泄漏。使用调用栈找出是谁分配的内存没有释放。

**步骤 1: 跟踪内存分配**

```bash
sudo ./bpfsnoop -k kmalloc --output-stack --limit-events 100 -o /tmp/alloc.log
```

**步骤 2: 跟踪内存释放**

```bash
sudo ./bpfsnoop -k kfree --output-stack --limit-events 100 -o /tmp/free.log
```

**步骤 3: 对比分析**

```bash
# 统计分配的调用栈
grep -A 10 "kmalloc" /tmp/alloc.log | grep "+" | sort | uniq -c | sort -rn

# 统计释放的调用栈
grep -A 10 "kfree" /tmp/free.log | grep "+" | sort | uniq -c | sort -rn
```

**发现**:

```
# 分配调用栈 Top 3
  150 tcp_sendmsg+0x50
  100 ext4_create+0x100
   80 __alloc_skb+0x20     ← 这个很多

# 释放调用栈 Top 3
  140 tcp_write_xmit+0x80
   90 ext4_evict_inode+0x50
   20 kfree_skb+0x10        ← 释放很少！
```

**结论**: `__alloc_skb` 分配了 80 次，但 `kfree_skb` 只释放了 20 次，**可能有 skb 泄漏！**

---

### 6.8 性能热点识别

**目标**: 找出系统中最耗时的函数。

#### 方法 1: 使用调用图统计耗时

```bash
sudo ./bpfsnoop -k __sys_read -g -m entry,exit --limit-events 1000 -o /tmp/profile.log
```

**分析日志**:

```bash
# 提取所有函数耗时
grep "ms */" /tmp/profile.log | awk '{print $(NF-2), $(NF-1)}' | sort -rn | head -20
```

**输出**:

```
850 ms     vfs_read            ← 最慢！
800 ms     ext4_file_read_iter
750 ms     generic_file_buffered_read
...
```

**结论**: 文件读取慢，可能是磁盘 I/O 瓶颈。

---

#### 方法 2: 使用调用栈找出热点调用路径

```bash
sudo ./bpfsnoop -k schedule --output-stack --limit-events 10000 -o /tmp/sched.log
```

**分析**:

```bash
# 统计最常见的调用栈（进程在等待什么）
grep -A 15 "schedule" /tmp/sched.log | grep "+" | sort | uniq -c | sort -rn | head
```

**输出**:

```
 5000  __wait_on_buffer+0x50      ← 大部分时间在等待磁盘 I/O
 2000  tcp_sendmsg+0x200          ← 等待网络发送
  500  do_nanosleep+0x80
```

**结论**: 系统主要瓶颈在磁盘 I/O。

---

### ✅ 检查点 6.1

请确认你能回答以下问题：

- [ ] 调用栈和调用图有什么区别？
- [ ] 什么时候用调用栈？什么时候用调用图？
- [ ] 如何控制调用图的深度？
- [ ] 如何用调用栈定位内存泄漏？

<details>
<summary>💡 查看答案</summary>

1. **调用栈 vs 调用图**:
   - **调用栈** (`--output-stack`): 向上追溯，显示谁调用了当前函数
   - **调用图** (`-g`): 向下追踪，显示当前函数调用了谁
   - 类比：调用栈看"祖先"，调用图看"后代"

2. **使用场景**:
   - **调用栈**: 定位问题根源、分析触发路径、区分不同的调用场景
   - **调用图**: 性能分析、找出慢函数、理解执行流程
   - **组合使用**: 完整的调用链分析

3. **控制调用图深度**:
   - 使用 `--fgraph-max-depth N` 参数
   - 默认深度通常是无限（或很大）
   - 建议：初次分析用 2-3 层，深入分析用 5-10 层

4. **定位内存泄漏**:
   - 分别跟踪 `kmalloc` 和 `kfree` 的调用栈
   - 统计每个调用栈出现的次数
   - 对比分配和释放次数，找出不匹配的路径
   - 不匹配的路径就是潜在的泄漏点

</details>

---

### 🔧 动手练习 6.1

**任务**: 对比调用栈和调用图

**步骤**:

1. 先用调用栈：
   ```bash
   sudo ./bpfsnoop -k tcp_v4_connect --output-stack
   ```

2. 触发连接：
   ```bash
   curl http://example.com
   ```

3. 观察调用栈，回答：是哪个系统调用触发的？

4. 再用调用图：
   ```bash
   sudo ./bpfsnoop -k tcp_v4_connect -g -m entry,exit
   ```

5. 再次触发连接，观察调用图，回答：`tcp_v4_connect` 调用了哪些子函数？

**预期学习成果**:
- 清楚理解调用栈和调用图的区别
- 学会使用它们分析不同的问题

---

### 🔧 动手练习 6.2

**任务**: 找出慢函数

**步骤**:

1. 启动一个 Python HTTP 服务器（它比较慢）：
   ```bash
   python3 -m http.server 9000 &
   ```

2. 跟踪系统调用的调用图：
   ```bash
   sudo ./bpfsnoop -k __x64_sys_read -g --fgraph-max-depth 3 -m entry,exit
   ```

3. 触发请求：
   ```bash
   curl http://localhost:9000/
   ```

4. 观察输出，找出哪个子函数最耗时

**预期学习成果**:
- 学会使用调用图做性能分析
- 理解深度参数的作用

---

### 🏆 挑战 6

**挑战 6A** (难度 ⭐⭐⭐): 分析函数被调用的频率

**目标**: 统计哪个调用路径最频繁地调用 `tcp_sendmsg`

<details>
<summary>💡 查看提示</summary>

- 使用 `--output-stack` 跟踪调用栈
- 收集足够多的事件（如 1000 个）
- 统计相同调用栈出现的次数

</details>

<details>
<summary>💡 查看答案</summary>

```bash
# 收集 1000 个事件
sudo ./bpfsnoop -k tcp_sendmsg --output-stack --limit-events 1000 -o /tmp/sendmsg.log

# 统计调用栈频率
# 提取调用栈，计数，排序
grep -A 20 "Call Stack" /tmp/sendmsg.log | \
    awk '/Call Stack/,/^$/' | \
    grep "+" | \
    sort | uniq -c | sort -rn | head -10
```

**输出示例**:

```
  450   tcp_sendmsg+0x0
  450   __sys_sendto+0x100      ← 最常见路径
  300   tcp_sendmsg+0x0
  300   kernel_sendmsg+0x50     ← 第二常见（内核内部调用）
```

**分析**:
- 用户态程序调用 `send()` 系统调用（450 次）
- 内核内部调用 `kernel_sendmsg`（300 次）

</details>

---

**挑战 6B** (难度 ⭐⭐⭐⭐): 绘制完整的调用链图

**目标**: 对于一个特定的请求，绘制从系统调用到网卡发送的完整调用链

<details>
<summary>💡 查看提示</summary>

- 同时使用 `--output-stack` 和 `-g`
- 选择一个关键函数（如 `tcp_sendmsg`）
- 使用较大的调用图深度

</details>

<details>
<summary>💡 查看答案</summary>

```bash
# 跟踪 tcp_sendmsg 的完整调用链
sudo ./bpfsnoop -k tcp_sendmsg \
    --output-stack \
    -g \
    --fgraph-max-depth 5 \
    -m entry,exit \
    --limit-events 1
```

**触发请求**:

```bash
curl http://example.com
```

**输出**（简化）:

```
Call Stack (向上):
  tcp_sendmsg+0x0
    ↑
  sock_sendmsg+0x50
    ↑
  __sys_sendto+0x100
    ↑
  entry_SYSCALL_64

Call Graph (向下):
tcp_sendmsg {
  → tcp_send_mss {
  }
  → tcp_push {
    → __tcp_push_pending_frames {
      → tcp_write_xmit {
        → __tcp_transmit_skb {
          → ip_queue_xmit {
          }
        }
      }
    }
  }
}
```

**完整调用链**:

```
用户程序 send()
  ↓
entry_SYSCALL_64 (系统调用入口)
  ↓
__sys_sendto
  ↓
sock_sendmsg
  ↓
tcp_sendmsg ← 我们跟踪的函数
  ↓
tcp_push
  ↓
__tcp_push_pending_frames
  ↓
tcp_write_xmit
  ↓
__tcp_transmit_skb
  ↓
ip_queue_xmit (IP 层)
  ↓
(继续到网卡驱动...)
```

</details>

---

### 常见问题 FAQ

**Q1: 调用栈为什么有时候只显示地址，没有函数名？**

A: 这通常是因为缺少符号信息。

**解决方法**:

1. **内核符号**: 确保 `/proc/kallsyms` 可读
   ```bash
   sudo cat /proc/kallsyms | grep tcp_v4_connect
   ```

2. **用户态符号**: 需要调试符号
   ```bash
   # Debian/Ubuntu
   sudo apt install libc6-dbg
   ```

3. **内核模块**: 可能需要加载模块的符号

---

**Q2: 调用图太深，输出太多怎么办？**

A: 使用 `--fgraph-max-depth` 限制深度：

```bash
# 只看 3 层
sudo ./bpfsnoop -k func -g --fgraph-max-depth 3
```

**建议深度**:
- 快速浏览：2-3 层
- 详细分析：5-7 层
- 完整追踪：10+ 层（谨慎使用，输出会很多）

---

**Q3: 如何过滤特定的调用栈？**

A: bpfsnoop 本身不支持调用栈过滤，但可以事后处理：

```bash
# 只看包含 "tcp" 的调用栈
sudo ./bpfsnoop -k schedule --output-stack | grep -A 15 "tcp"

# 保存后分析
sudo ./bpfsnoop -k func --output-stack -o /tmp/stack.log
grep -A 20 "target_function" /tmp/stack.log
```

---

**Q4: 调用图显示的耗时准确吗？**

A: 基本准确，但有些注意事项：

**准确的情况**:
- 函数执行时间 > 1ms：误差小于 1%
- 纯 CPU 计算：很准确

**不太准确的情况**:
- 极短函数（< 1μs）：测量开销相对大
- 包含睡眠/等待：只测量 CPU 时间，不包括等待时间
- 高并发：可能受调度影响

**最佳实践**:
- 用于识别数量级差异（10ms vs 100ms）
- 用于找出相对慢的函数
- 不要过度依赖绝对数值

---

**Q5: 能否跟踪用户态函数的调用图？**

A: bpfsnoop 主要用于内核函数。对于用户态：

**替代方案**:
1. **uprobe**: bpfsnoop 支持有限的 uprobe（检查文档）
2. **bpftrace**: 更适合用户态跟踪
   ```bash
   sudo bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc { @[ustack] = count(); }'
   ```
3. **perf**: 传统的性能分析工具
   ```bash
   sudo perf record -g -p PID
   sudo perf report
   ```

---

### 延伸阅读

想了解更多？

- **Flame Graphs**: [Brendan Gregg's Blog](http://www.brendangregg.com/flamegraphs.html)
- **Linux Tracing Systems**: [LWN Article](https://lwn.net/Articles/608497/)
- **Call Graph Analysis**: [Performance Analysis Methodology](http://www.brendangregg.com/methodology.html)
- **内核调用链**: 查看我们的 ASCII 图 [stack-vs-graph.ascii](assets/diagrams/stack-vs-graph.ascii)

---

### 下一步

🎉 **恭喜！** 你已经掌握了调用关系分析：
- ✅ 调用栈 vs 调用图
- ✅ 性能瓶颈定位
- ✅ 调用链完整分析

在下一章，我们将学习进阶技巧和最佳实践，包括：
- 常见问题的诊断模式
- 性能优化建议
- 生产环境使用注意事项

→ [继续第 7 章: 进阶技巧与最佳实践](#第-7-章-进阶技巧与最佳实践)

---

---

## 第 7 章: 进阶技巧与最佳实践

> **本章目标**:
> - 掌握常见问题的诊断模式
> - 了解生产环境使用注意事项
> - 学习性能优化技巧
>
> **预计时间**: 25 分钟
> **难度**: ⭐⭐⭐⭐ (高级)

---

### 7.1 常见问题诊断模式

在实际工作中，我们经常遇到一些典型的问题。这里总结了诊断这些问题的标准模式。

#### 模式 1: 网络连接慢 / 失败

**症状**: 应用程序连接超时或很慢

**诊断步骤**:

```bash
# 1. 检查连接是否成功建立
sudo ./bpfsnoop -k tcp_v4_connect --filter-arg '$retval < 0' -m entry,exit

# 2. 如果连接失败，查看调用栈定位原因
sudo ./bpfsnoop -k tcp_v4_connect --output-stack --filter-arg '$retval < 0'

# 3. 如果连接成功但慢，用调用图找瓶颈
sudo ./bpfsnoop -k tcp_v4_connect -g -m entry,exit --filter-pid <PID>

# 4. 检查网络包是否正常收发
sudo ./bpfsnoop -k __netif_receive_skb_core -k tcp_sendmsg \
    --filter-pkt 'tcp port <PORT>' -m entry,exit
```

**常见原因及对策**:
- DNS 解析慢 → 检查 `/etc/resolv.conf`，考虑本地 DNS 缓存
- 路由查找慢 → 简化路由表，启用路由缓存
- 防火墙丢包 → 检查 `iptables` 规则

---

#### 模式 2: HTTP/API 响应慢

**症状**: Web 服务响应时间长

**诊断步骤**:

```bash
# 1. 端到端延迟分解
sudo ./bpfsnoop \
    -k tcp_v4_connect \
    -k __netif_receive_skb_core \
    -k __x64_sys_read \
    -k __x64_sys_write \
    --filter-pid <SERVER_PID> \
    --filter-pkt 'tcp port <PORT>' \
    -m entry,exit

# 2. 如果应用处理慢，查看调用图
sudo ./bpfsnoop -k __x64_sys_read -g --fgraph-max-depth 5 \
    --filter-pid <SERVER_PID> -m entry,exit

# 3. 如果数据库查询慢
sudo ./bpfsnoop -k tcp_sendmsg -k tcp_recvmsg \
    --filter-pkt 'host <DB_IP> and port <DB_PORT>' \
    --filter-pid <SERVER_PID> -m entry,exit
```

**优化方向**:
- 应用层慢 → 优化业务逻辑、添加缓存
- 数据库慢 → 优化查询、添加索引
- 网络慢 → 检查带宽、优化序列化

---

#### 模式 3: CPU 使用率高

**症状**: CPU 占用 100%，但不知道在做什么

**诊断步骤**:

```bash
# 1. 找出最频繁被调用的函数
sudo ./bpfsnoop -k schedule --output-stack \
    --limit-events 10000 -o /tmp/cpu_profile.log

# 分析热点调用栈
grep -A 20 "Call Stack" /tmp/cpu_profile.log | \
    grep "+" | sort | uniq -c | sort -rn | head -20

# 2. 跟踪特定进程的函数调用
sudo ./bpfsnoop -k <SUSPECTED_FUNC> -g \
    --filter-pid <PID> -m entry,exit --limit-events 100
```

**常见原因**:
- 死循环 → 调用栈会显示一直在同一个函数
- 锁竞争 → 大量时间在 `mutex_lock` 或 `spin_lock`
- 过度系统调用 → 频繁的 `__x64_sys_*` 调用

---

#### 模式 4: 内存泄漏

**症状**: 内存使用持续增长

**诊断步骤**:

```bash
# 1. 跟踪内存分配和释放
sudo ./bpfsnoop -k __kmalloc --output-stack --limit-events 1000 -o /tmp/alloc.log &
PID1=$!

sudo ./bpfsnoop -k kfree --output-stack --limit-events 1000 -o /tmp/free.log &
PID2=$!

# 运行一段时间后停止
sleep 60
kill $PID1 $PID2

# 2. 对比分析
comm -23 \
    <(grep "+" /tmp/alloc.log | sort -u) \
    <(grep "+" /tmp/free.log | sort -u) \
    | head -20
```

**定位泄漏点**:
- 找到只分配不释放的调用路径
- 检查代码中是否缺少 `free` 或 `kfree`
- 使用 `kmemleak` 工具进一步确认

---

### 7.2 生产环境使用注意事项

#### 注意事项 1: 性能开销

**eBPF 的开销虽小，但在生产环境仍需谨慎。**

**最小化开销的方法**:

1. **使用精确过滤**:
   ```bash
   # ✅ 好：精确过滤
   sudo ./bpfsnoop -k tcp_v4_connect \
       --filter-pid 1234 \
       --filter-pkt 'tcp port 80' \
       --filter-arg '$retval < 0'

   # ❌ 差：没有过滤，所有事件都处理
   sudo ./bpfsnoop -k tcp_v4_connect
   ```

2. **限制事件数量**:
   ```bash
   # 只收集 1000 个事件后自动停止
   sudo ./bpfsnoop -k func --limit-events 1000
   ```

3. **避免高频函数**:
   ```bash
   # ❌ 非常高频，慎用
   sudo ./bpfsnoop -k schedule
   sudo ./bpfsnoop -k kmalloc

   # ✅ 相对低频，更安全
   sudo ./bpfsnoop -k tcp_v4_connect
   sudo ./bpfsnoop -k do_sys_openat2
   ```

4. **控制调用图深度**:
   ```bash
   # 深度太大会增加开销
   sudo ./bpfsnoop -k func -g --fgraph-max-depth 3  # 合理
   ```

---

#### 注意事项 2: 安全性

**生产环境的安全考虑**:

1. **权限控制**:
   - bpfsnoop 需要 root 或 `CAP_BPF` + `CAP_PERFMON`
   - 不要给普通用户 sudo 权限运行
   - 考虑使用 `sudo` 配置限制可执行的命令

2. **数据敏感性**:
   - 跟踪可能暴露敏感数据（如网络包内容）
   - 使用 `--output-pkt` 时要特别小心
   - 保存的日志文件要设置合适的权限

3. **审计日志**:
   ```bash
   # 记录所有 bpfsnoop 使用
   echo "$(date) $(whoami) executed: $0 $@" >> /var/log/bpfsnoop-audit.log
   ```

---

#### 注意事项 3: 稳定性

**避免影响系统稳定性**:

1. **测试环境先验证**:
   - 在生产环境使用前，先在测试环境验证
   - 确认不会导致性能下降或系统不稳定

2. **逐步部署**:
   - 先在单台机器测试
   - 确认无问题后再扩大范围

3. **设置超时**:
   ```bash
   # 使用 timeout 防止长时间运行
   timeout 60 sudo ./bpfsnoop -k func
   ```

4. **监控系统资源**:
   ```bash
   # 在另一个终端监控
   watch -n 1 'ps aux | grep bpfsnoop; free -h'
   ```

---

### 7.3 性能优化技巧

#### 技巧 1: 分批处理大规模跟踪

**场景**: 需要跟踪大量事件，但一次性处理会有压力

**方法**: 分批收集，逐步分析

```bash
#!/bin/bash
# 分批收集脚本

for i in {1..10}; do
    echo "收集批次 $i/10..."
    sudo ./bpfsnoop -k tcp_v4_connect \
        --limit-events 1000 \
        -o /tmp/batch_$i.log

    # 简单统计
    grep -c "tcp_v4_connect" /tmp/batch_$i.log

    sleep 10
done

echo "合并所有批次..."
cat /tmp/batch_*.log > /tmp/all_batches.log
```

---

#### 技巧 2: 使用采样降低开销

**场景**: 函数调用非常频繁，全量跟踪开销大

**方法**: 只跟踪一部分事件

```bash
# 方法 1: 限制事件数量
sudo ./bpfsnoop -k kmalloc --limit-events 100

# 方法 2: 限制时间
timeout 10 sudo ./bpfsnoop -k schedule

# 方法 3: 组合使用过滤器
sudo ./bpfsnoop -k tcp_sendmsg \
    --filter-pid 1234 \
    --filter-arg 'size > 1000' \  # 只看大消息
    --limit-events 500
```

---

#### 技巧 3: 离线分析日志

**场景**: 实时输出太多，难以阅读

**方法**: 保存到文件，离线分析

```bash
# 1. 收集阶段（在生产环境）
sudo ./bpfsnoop -k tcp_v4_connect \
    -g -m entry,exit \
    --limit-events 10000 \
    -o /tmp/production_trace.log

# 2. 分析阶段（可以在本地）
# 提取失败的连接
grep -- '→ -' /tmp/production_trace.log

# 统计耗时分布
grep 'ms' /tmp/production_trace.log | \
    awk '{print $NF}' | sed 's/ms//' | \
    sort -n | uniq -c

# 找出最慢的 10 个
grep 'ms' /tmp/production_trace.log | \
    sort -k 9 -rn | head -10
```

---

### 7.4 最佳实践总结

#### 🎯 诊断问题的黄金法则

1. **从现象到根因，逐层深入**:
   ```
   现象：API 响应慢
     ↓
   第一层：是网络慢还是应用慢？ (端到端分析)
     ↓
   第二层：应用的哪个部分慢？ (调用图分析)
     ↓
   第三层：为什么这个函数慢？ (深入调用栈)
   ```

2. **先过滤，再分析**:
   - 不要一开始就跟踪所有事件
   - 使用 `--filter-pid`, `--filter-pkt`, `--filter-arg` 缩小范围
   - 用 `--limit-events` 限制数据量

3. **组合使用工具**:
   - bpfsnoop 擅长内核跟踪
   - 配合 `perf`, `strace`, `tcpdump` 获得完整画面
   - 使用 `flamegraph` 可视化性能数据

---

#### 📋 常用命令速查

**快速诊断网络问题**:
```bash
# TCP 连接失败
sudo ./bpfsnoop -k tcp_v4_connect --filter-arg '$retval < 0'

# 丢包检测
sudo ./bpfsnoop -k __netif_receive_skb_core -k icmp_rcv \
    --filter-pkt 'icmp'
```

**快速诊断性能问题**:
```bash
# 找出慢函数
sudo ./bpfsnoop -k <func> -g -m entry,exit --fgraph-max-depth 3

# 完整调用链
sudo ./bpfsnoop -k <func> --output-stack -g -m entry,exit
```

**快速诊断进程问题**:
```bash
# 进程在做什么
sudo ./bpfsnoop -k __x64_sys_read -k __x64_sys_write \
    --filter-pid <PID> -m entry,exit

# 进程访问了哪些文件
sudo ./bpfsnoop -k 'do_sys_openat2:filename:const char *' \
    --output-arg 'filename' --filter-pid <PID>
```

---

#### ⚠️ 避免的陷阱

1. **不要在生产环境随意使用 `--output-pkt`**:
   - 可能泄露敏感数据
   - 输出量大，性能开销高

2. **不要跟踪极高频函数而不加过滤**:
   ```bash
   # ❌ 危险：schedule 每秒可能被调用数万次
   sudo ./bpfsnoop -k schedule

   # ✅ 安全：加上过滤和限制
   sudo ./bpfsnoop -k schedule --filter-pid 1234 --limit-events 100
   ```

3. **不要长时间运行而不监控**:
   - 使用 `timeout` 命令设置时间限制
   - 监控 bpfsnoop 自身的 CPU 和内存使用

4. **不要忽视内核版本兼容性**:
   - 不同内核版本函数名可能不同
   - 结构体字段可能变化
   - 使用前检查内核版本：`uname -r`

---

### 7.5 故障排查清单

当 bpfsnoop 本身遇到问题时，按这个清单排查：

#### ✅ 加载 BPF 程序失败

**症状**: "failed to load BPF program" 或验证器错误

**排查**:
1. 检查内核版本：
   ```bash
   uname -r  # 需要 5.10+
   ```

2. 检查 BTF 支持：
   ```bash
   ls /sys/kernel/btf/vmlinux  # 应该存在
   ```

3. 检查权限：
   ```bash
   sudo ./bpfsnoop ...  # 确保用 sudo
   ```

4. 查看详细错误：
   ```bash
   sudo ./bpfsnoop -v -k func  # -v 显示详细日志
   ```

---

#### ✅ 找不到函数符号

**症状**: "symbol not found" 或 "invalid function name"

**排查**:
1. 检查函数是否存在：
   ```bash
   sudo grep <func_name> /proc/kallsyms
   ```

2. 尝试模糊搜索：
   ```bash
   sudo grep -i tcp_connect /proc/kallsyms
   ```

3. 检查内核模块是否加载：
   ```bash
   lsmod | grep <module>
   ```

---

#### ✅ 没有输出

**症状**: bpfsnoop 运行了但没有任何输出

**排查**:
1. 检查过滤条件是否太严格：
   ```bash
   # 去掉所有过滤试试
   sudo ./bpfsnoop -k tcp_v4_connect
   ```

2. 检查函数是否真的被调用：
   ```bash
   # 触发事件
   curl http://example.com
   ```

3. 增加详细输出：
   ```bash
   sudo ./bpfsnoop -v -k tcp_v4_connect
   ```

---

### 常见问题 FAQ

**Q1: bpfsnoop 会影响系统性能吗？**

A: 会有一定影响，但通常很小：

- **轻量级跟踪**（带过滤）：< 1% CPU 开销
- **中等跟踪**（无过滤，低频函数）：1-5% CPU 开销
- **重度跟踪**（高频函数，调用图）：5-10% CPU 开销

**最佳实践**: 生产环境使用时始终加过滤，限制事件数量。

---

**Q2: 可以在容器中使用 bpfsnoop 吗？**

A: 可以，但有限制：

- ✅ **特权容器**: 可以正常使用
  ```bash
  docker run --privileged ...
  ```

- ⚠️ **非特权容器**: 需要特定权限
  ```bash
  docker run --cap-add=SYS_ADMIN --cap-add=SYS_RESOURCE ...
  ```

- 📝 **注意**: 容器内跟踪的是宿主机内核，会看到所有容器的事件

---

**Q3: bpfsnoop 和 bpftrace 有什么区别？**

A: 两者定位不同：

**bpfsnoop**:
- 专注于内核函数和网络包跟踪
- 内置常用功能（调用图、包过滤）
- 易于使用，不需要编写脚本

**bpftrace**:
- 更通用的 eBPF 脚本语言
- 灵活性高，可以自定义复杂逻辑
- 需要学习脚本语法

**推荐**: 简单场景用 bpfsnoop，复杂场景用 bpftrace。

---

**Q4: 如何在自动化脚本中使用 bpfsnoop？**

A: 示例自动化脚本：

```bash
#!/bin/bash
# 自动诊断脚本

set -e

PID=$1
if [ -z "$PID" ]; then
    echo "Usage: $0 <PID>"
    exit 1
fi

echo "=== 诊断进程 $PID ==="

# 1. 检查进程是否存在
if ! ps -p $PID > /dev/null; then
    echo "错误：进程 $PID 不存在"
    exit 1
fi

# 2. 收集 30 秒的跟踪数据
echo "收集跟踪数据（30 秒）..."
timeout 30 sudo ./bpfsnoop \
    -k __x64_sys_read \
    -k __x64_sys_write \
    -k tcp_sendmsg \
    --filter-pid $PID \
    -m entry,exit \
    -o /tmp/trace_$PID.log \
    2>&1 | tee /tmp/trace_$PID.err.log

# 3. 分析结果
echo "=== 分析结果 ==="
echo "系统调用统计："
grep -E "(sys_read|sys_write)" /tmp/trace_$PID.log | wc -l

echo "网络发送统计："
grep "tcp_sendmsg" /tmp/trace_$PID.log | wc -l

echo ""
echo "详细日志：/tmp/trace_$PID.log"
```

---

**Q5: 如何导出数据用于长期存储和分析？**

A: 多种格式可选：

**文本格式**（默认）:
```bash
sudo ./bpfsnoop -k func -o trace.txt
```

**JSON 格式**（如果支持）:
```bash
sudo ./bpfsnoop -k func --output-format json -o trace.json
```

**后处理为 CSV**:
```bash
# 提取关键字段
sudo ./bpfsnoop -k tcp_v4_connect -m entry,exit | \
    awk '{print $1 "," $2 "," $3}' > trace.csv
```

---

### 延伸阅读

想了解更多？

- **eBPF 最佳实践**: [BPF Performance Tools Book](http://www.brendangregg.com/bpf-performance-tools-book.html)
- **生产环境监控**: [Observability Engineering](https://www.oreilly.com/library/view/observability-engineering/9781492076438/)
- **性能分析方法论**: [Systems Performance](http://www.brendangregg.com/systems-performance-2nd-edition-book.html)

---

### 下一步

🎉 **恭喜！** 你已经掌握了进阶技巧和最佳实践：
- ✅ 常见问题诊断模式
- ✅ 生产环境使用注意事项
- ✅ 性能优化技巧

在最后一章，我们将通过一个综合实战案例，把所有知识串联起来：
- 真实的复杂问题场景
- 完整的诊断过程
- 从发现问题到解决问题的全流程

→ [继续第 8 章: 综合实战](#第-8-章-综合实战)

---

---

## 第 8 章: 综合实战 - 复杂问题诊断

> **本章目标**:
> - 综合运用前面所有章节的知识
> - 完整演练一个复杂的生产环境问题诊断流程
> - 掌握系统化的问题定位方法论
>
> **预计时间**: 30-45 分钟
> **难度**: ⭐⭐⭐⭐⭐

---

### 8.1 问题背景

你是一家电商平台的 SRE 工程师，负责维护核心交易系统。今天早上 9:00，运维监控系统发出告警：

```
[CRITICAL] Order Service API - Timeout Rate: 15%
时间: 09:03:42
影响: 用户下单失败，收到 "系统繁忙，请稍后重试" 错误
```

**系统架构**:
```
用户浏览器
    ↓ HTTPS
API Gateway (Nginx)
    ↓ HTTP
Order Service (Go, Port 8080)
    ↓ MySQL Protocol
Database (MySQL 5.7)
```

**初步症状**:
- 超时不是 100%，而是**间歇性**发生（约 15% 的请求）
- 重试通常会成功
- CPU、内存、磁盘 I/O 都正常
- 数据库慢查询日志没有异常
- Nginx 访问日志显示部分请求响应时间 > 5s

**你的任务**: 在 30 分钟内定位根因并提出解决方案。

---

### 8.2 诊断流程 - 第一步：确定问题边界

**目标**: 判断问题出在哪一层（网络 / 应用 / 数据库）

#### 8.2.1 检查网络连通性

首先排除网络层问题：

```bash
# 1. 从 API Gateway 到 Order Service 的连通性
ping -c 5 order-service.internal

# 2. 检查 TCP 连接建立是否有异常
sudo ./bpfsnoop -k tcp_v4_connect --filter-arg '$retval < 0' \
  --filter-comm nginx -m entry,exit
```

**预期结果**:
- ping 正常，延迟 < 1ms
- 没有 TCP 连接失败的事件

✅ **检查点 1**:
- 如果看到 `tcp_v4_connect` 返回负值（错误），说明什么？
- 如果没有任何输出，说明什么？

<details>
<summary>💡 点击查看答案</summary>

- 返回负值：网络层有问题（端口不通、防火墙拦截等）
- 没有输出：网络连接建立正常，问题在应用层或数据库层
</details>

**实际观察**: 没有输出 → **网络层正常**，继续排查应用层。

---

#### 8.2.2 确定超时发生的具体位置

Order Service 的典型请求流程：
```
接收请求 → 参数校验 → 查询库存 → 锁定库存 → 写入订单 → 返回结果
```

使用调用图找出哪个环节慢：

```bash
# 获取 Order Service 的 PID
PID=$(pgrep -f order-service)

# 跟踪关键函数的调用图
sudo ./bpfsnoop -k net.(*Conn).Read -k net.(*Conn).Write \
  -k database/sql.(*DB).Query -k database/sql.(*DB).Exec \
  --filter-pid $PID -g -m entry,exit
```

**触发请求**（另一个终端）:
```bash
# 模拟正常请求
curl -X POST http://order-service:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"user_id": 123, "product_id": 456, "quantity": 1}'
```

**观察结果示例**:
```
[09:15:23] PID 12345 (order-service)
  net.(*Conn).Read               [entry] duration: 0.05ms
  ├─ json.Unmarshal              [entry] duration: 0.12ms
  ├─ validateOrder               [entry] duration: 0.08ms
  ├─ database/sql.(*DB).Query    [entry] duration: 2850.34ms ⚠️
  │  └─ mysql.(*Conn).writeCommandPacket
  │     └─ net.(*Conn).Write     [entry] duration: 0.03ms
  ├─ database/sql.(*DB).Exec     [entry] duration: 0.45ms
  └─ net.(*Conn).Write           [entry] duration: 0.02ms
```

🔍 **发现**: `database/sql.(*DB).Query` 耗时 2850ms，远超正常值（应该 < 10ms）！

✅ **检查点 2**:
从调用图可以看出，慢查询发生在哪个操作？
<details>
<summary>💡 点击查看答案</summary>

查询库存操作（`database/sql.(*DB).Query`），而不是写入订单（`Exec` 只用了 0.45ms）
</details>

---

### 8.3 诊断流程 - 第二步：深入数据库层

#### 8.3.1 确定是哪个 SQL 查询慢

Order Service 可能执行多个查询，需要精确定位：

```bash
# 跟踪所有 SQL 查询，输出查询语句
sudo ./bpfsnoop -k database/sql.(*DB).Query \
  --filter-pid $PID -m entry,exit \
  --output-arg 'query:$arg1'  # 第一个参数是 SQL 语句
```

**实际输出**:
```
[09:17:45] PID 12345 comm order-service
  database/sql.(*DB).Query
    [entry] query: "SELECT stock FROM inventory WHERE product_id = ?"
    [exit]  duration: 2956.78ms, retval: 0

[09:17:48] PID 12345 comm order-service
  database/sql.(*DB).Query
    [entry] query: "SELECT id, name FROM users WHERE id = ?"
    [exit]  duration: 0.82ms, retval: 0
```

🔍 **发现**: 库存查询（`SELECT stock FROM inventory`）间歇性慢！

---

#### 8.3.2 检查数据库连接是否有问题

慢查询可能是：
1. SQL 本身慢（索引缺失、锁等待）
2. 网络延迟高
3. 数据库连接池耗尽，等待连接

检查 TCP 连接状态：

```bash
# 跟踪到 MySQL 的网络 I/O
sudo ./bpfsnoop -k tcp_sendmsg -k tcp_recvmsg \
  --filter-pid $PID --filter-arg 'dport:3306 || sport:3306' \
  -m entry,exit
```

**观察**（间歇性出现）:
```
[09:20:12] tcp_sendmsg [entry]
  pid: 12345, comm: order-service
  sport: 54321, dport: 3306
  size: 67 bytes
  [exit] duration: 0.05ms ✓

[等待 2500ms...]  ⚠️ 长时间没有 tcp_recvmsg 事件

[09:20:14.5] tcp_recvmsg [entry]
  pid: 12345, comm: order-service
  sport: 54321, dport: 3306
  size: 128 bytes
  [exit] duration: 0.03ms
```

🔍 **关键发现**:
- SQL 发送后（`tcp_sendmsg`）立即完成
- 但**等待了 2500ms 才收到响应**（`tcp_recvmsg`）
- 网络传输本身很快（发送和接收都是 0.0xms）

这说明延迟发生在**数据库服务器处理查询**期间！

---

#### 8.3.3 深入数据库内核层

既然数据库慢查询日志没有记录，问题可能在**锁等待**。检查数据库内核层的锁操作：

```bash
# 跟踪 MySQL 相关的内核函数（需要知道 mysqld 的 PID）
MYSQL_PID=$(pgrep -f mysqld)

# 跟踪文件锁和互斥锁
sudo ./bpfsnoop -k do_futex -k __fput \
  --filter-pid $MYSQL_PID --output-stack -m entry,exit
```

**输出分析**（间歇性出现）:
```
[09:22:34] do_futex [entry]
  pid: 5678, comm: mysqld
  Stack trace:
    do_futex
    __x64_sys_futex
    do_syscall_64
    entry_SYSCALL_64_after_hwframe
    [mysqld] pthread_mutex_lock
    [mysqld] ha_innobase::external_lock  ⚠️
    [mysqld] mysql_execute_command

  [exit] duration: 2234.56ms  ⚠️ 锁等待！
```

🎯 **根因定位**:
- `ha_innobase::external_lock` 是 InnoDB 表级锁
- `pthread_mutex_lock` 等待了 2234ms
- 说明有**其他事务持有表锁**，导致查询等待！

---

### 8.4 诊断流程 - 第三步：找出锁的持有者

#### 8.4.1 查看谁在持有锁

```bash
# 在数据库中查询锁信息
mysql -e "SELECT * FROM information_schema.INNODB_LOCKS;"
mysql -e "SELECT * FROM information_schema.INNODB_LOCK_WAITS;"
```

**输出**:
```
+-------------+--------------+---------------+
| requesting_ | blocking_    | lock_mode     |
| trx_id      | trx_id       |               |
+-------------+--------------+---------------+
| 823947      | 823901       | X (排他锁)     |
+-------------+--------------+---------------+
```

查看阻塞事务的来源：

```bash
mysql -e "SELECT * FROM information_schema.INNODB_TRX WHERE trx_id = 823901;"
```

**输出**:
```
trx_id: 823901
trx_started: 2025-12-09 09:18:23  (已运行 5 分钟！)
trx_query: UPDATE inventory SET stock = stock - 1 WHERE product_id = 789
```

🔍 **发现**: 有一个**长时间运行的 UPDATE 事务**没有提交！

---

#### 8.4.2 找出是哪个应用实例导致的

从应用日志中搜索 `product_id = 789`：

```bash
grep "product_id.*789" /var/log/order-service/*.log
```

**发现**:
```
[2025-12-09 09:18:23] INFO: Processing order for product 789
[2025-12-09 09:18:23] ERROR: Failed to send notification: connection timeout
[2025-12-09 09:18:23] WARN: Retrying notification... (attempt 1/5)
...
(没有看到事务提交的日志)
```

🎯 **根本原因明确**:
1. 应用在更新库存后，尝试发送通知（如短信、邮件）
2. 通知服务超时，应用进入**重试循环**
3. **事务一直没有提交**，持有表锁
4. 后续的库存查询都被阻塞，导致超时

**代码问题**（伪代码）:
```go
// ❌ 错误的代码
tx.Begin()
tx.Exec("UPDATE inventory SET stock = stock - 1 WHERE product_id = ?", pid)

// 在事务中调用外部服务！
err := sendNotification(order)  // 可能超时 30 秒
if err != nil {
    retry()  // 重试会继续占用事务
}

tx.Commit()  // 永远执行不到这里
```

---

### 8.5 解决方案与验证

#### 8.5.1 临时解决（紧急止血）

```bash
# 1. 找出持有锁的线程 ID
mysql -e "SELECT trx_mysql_thread_id FROM information_schema.INNODB_TRX
          WHERE trx_id = 823901;"
# 输出: 12789

# 2. 杀掉该连接
mysql -e "KILL 12789;"

# 3. 监控超时率
watch -n 1 'curl -s http://api-gateway/metrics | grep timeout_rate'
```

**结果**: 超时率立即降为 0%。

---

#### 8.5.2 根本修复（代码改进）

**修改后的代码**:
```go
// ✅ 正确的代码
tx.Begin()
tx.Exec("UPDATE inventory SET stock = stock - 1 WHERE product_id = ?", pid)
tx.Exec("INSERT INTO orders (...) VALUES (...)")
tx.Commit()  // 先提交事务，释放锁

// 异步发送通知（不阻塞主流程）
go func() {
    err := sendNotification(order)
    if err != nil {
        log.Error("Notification failed, will retry later")
        // 放入消息队列，由单独的 worker 处理
        notificationQueue.Push(order)
    }
}()
```

**关键改进**:
1. 事务只包含数据库操作，**不包含外部 I/O**
2. 通知改为**异步**发送
3. 失败的通知放入**消息队列**，避免重试阻塞主流程

---

#### 8.5.3 验证修复效果

部署新代码后，使用 bpfsnoop 验证：

```bash
# 1. 验证事务提交时间正常
sudo ./bpfsnoop -k database/sql.(*Tx).Commit \
  --filter-pid $(pgrep order-service) -m entry,exit

# 预期: duration < 10ms

# 2. 验证查询不再等待
sudo ./bpfsnoop -k database/sql.(*DB).Query \
  --filter-pid $(pgrep order-service) -m entry,exit

# 预期: duration < 10ms，没有 2000ms+ 的慢查询

# 3. 持续监控 30 分钟
timeout 30m sudo ./bpfsnoop -k database/sql.(*DB).Query \
  --filter-pid $(pgrep order-service) -m entry,exit \
  --filter-arg '$duration > 1000000000' | # 超过 1 秒的查询
  tee slow-queries.log
```

**结果**:
- 30 分钟内没有任何慢查询
- 监控系统显示超时率持续为 0%
- 问题修复 ✅

---

### 8.6 完整诊断方法论总结

从这个案例中，我们学到了系统化的问题诊断流程：

```
1. 确定问题边界
   ├─ 网络层检查 (tcp_v4_connect, ping)
   ├─ 应用层检查 (函数调用图)
   └─ 数据库层检查 (SQL 跟踪)

2. 逐层深入分析
   ├─ 定位慢操作 (duration 分析)
   ├─ 分析网络传输 (tcp_sendmsg/recvmsg)
   └─ 检查内核层 (锁、系统调用)

3. 找出根本原因
   ├─ 数据库锁分析 (INNODB_LOCKS)
   ├─ 应用日志关联
   └─ 代码逻辑审查

4. 验证解决方案
   ├─ 临时止血（紧急修复）
   ├─ 根本修复（代码改进）
   └─ 持续监控（确保不复发）
```

---

### 8.7 综合练习

🏆 **挑战任务 1: 诊断连接池耗尽** (难度: ⭐⭐⭐⭐)

**场景**:
- 应用日志显示 `database connection pool exhausted`
- 数据库 `max_connections = 100`，当前连接数 `Threads_connected = 98`
- 怀疑有连接泄漏

**任务**:
1. 使用 bpfsnoop 跟踪 `net.(*Conn).Close`，找出哪些连接没有被关闭
2. 结合调用栈，定位代码中的泄漏点
3. 提出修复方案

<details>
<summary>💡 提示</summary>

```bash
# 跟踪连接的打开和关闭
sudo ./bpfsnoop -k net.Dial -k net.(*Conn).Close \
  --filter-pid $PID --output-stack -m entry,exit

# 分析哪些打开的连接没有对应的关闭事件
# 查看调用栈，找出是哪个函数忘记调用 Close()
```
</details>

---

🏆 **挑战任务 2: 诊断 CPU 使用率突增** (难度: ⭐⭐⭐⭐⭐)

**场景**:
- 应用 CPU 使用率从 5% 突增到 80%
- 没有流量突增
- 没有明显的日志异常

**任务**:
1. 使用 bpfsnoop 结合 LBR 找出热点函数
2. 分析是否有死循环或低效算法
3. 提出优化方案

<details>
<summary>💡 提示</summary>

```bash
# 1. 使用调用图找出调用次数最多的函数
sudo ./bpfsnoop -k 'some_package.*' --filter-pid $PID -g | \
  sort | uniq -c | sort -nr | head -20

# 2. 使用 LBR 分析热点代码路径
sudo ./bpfsnoop --lbr --filter-pid $PID

# 3. 对比正常时期和异常时期的调用模式差异
```
</details>

---

### 8.8 进一步学习资源

完成本教程后，你已经掌握了 bpfsnoop 的核心使用技巧。接下来可以：

1. **深入理论**: 阅读 [学习指南 (LEARNING_GUIDE.md)](../LEARNING_GUIDE.md)
   - eBPF 原理
   - bpfsnoop 内部实现
   - 高级特性（自定义 BPF 程序）

2. **动手实验**: 完成 [实验任务 (EXPERIMENTS.md)](../EXPERIMENTS.md)
   - 8 个进阶实验
   - 涵盖内核开发、性能调优、安全审计

3. **参与社区**:
   - 提交 Issue: https://github.com/bpfsnoop/bpfsnoop/issues
   - 贡献代码: 查看 CONTRIBUTING.md
   - 分享经验: 写博客、演讲、教程

---

### 8.9 常见问题

**Q1: 生产环境使用 bpfsnoop 会影响性能吗？**

A: 有轻微影响，但通常可忽略：
- 函数跟踪: < 5% CPU 开销（取决于事件频率）
- 调用图: 约 10-15% 开销（需要额外的栈展开）
- 建议：先在测试环境验证，生产环境按需启用

**Q2: 如何在容器环境中使用 bpfsnoop？**

A:
```bash
# 1. 在宿主机运行 bpfsnoop
sudo ./bpfsnoop -k tcp_v4_connect --filter-pid <容器内进程PID>

# 2. 或在特权容器中运行
docker run --privileged --pid=host -v /sys:/sys bpfsnoop/bpfsnoop -k ...
```

**Q3: bpfsnoop 支持其他语言的程序吗（Python、Java）？**

A: 支持，但有限制：
- **Go/C/Rust**: 完美支持（原生二进制）
- **Python/Ruby**: 支持，但需要跟踪 C 运行时函数（如 `socket`, `read`）
- **Java**: 需要跟踪 JNI 层或内核函数，用户态 Java 函数不可见

**Q4: 忘记 bpfsnoop 命令怎么办？**

A: 使用速查表：
```bash
# 查看速查表
cat << 'EOF'
功能                     | 命令示例
------------------------|---------------------------
跟踪内核函数             | -k <func>
跟踪跟踪点               | -t <tracepoint>
函数调用图               | -g
调用栈                   | --output-stack
参数过滤                 | --filter-arg '<expr>'
网络包过滤               | --filter-pkt '<pcap>'
进程过滤                 | --filter-pid <pid>
输出参数/返回值           | --output-arg '<expr>'
反汇编                   | --output-insn
LBR 分析                 | --lbr
EOF
```

**Q5: 遇到 "permission denied" 错误怎么办？**

A:
```bash
# 1. 确保使用 root 权限
sudo ./bpfsnoop ...

# 2. 检查 CAP_BPF 权限（Linux 5.8+）
capsh --print | grep cap_bpf

# 3. 检查内核配置
zgrep CONFIG_BPF /proc/config.gz
```

---

✅ **恭喜你完成了整个教程！**

你现在已经能够：
- ✅ 独立诊断网络、应用、数据库层的性能问题
- ✅ 使用 bpfsnoop 的所有核心功能
- ✅ 理解 eBPF 跟踪的原理和最佳实践
- ✅ 在生产环境中安全、高效地使用 bpfsnoop

**预计总学习时间**: 2.5 - 4 小时
**涵盖知识点**: 网络、进程、性能、过滤器、调用关系、最佳实践、综合诊断
**完成练习数量**: 15+ 检查点, 10+ 练习, 8+ 挑战任务

---

## 参与反馈

这份教程还在持续完善中。如果你有任何建议或发现问题，欢迎：

- 提交 Issue: https://github.com/bpfsnoop/bpfsnoop/issues
- 贡献内容: 查看 [CONTRIBUTING.md](../CONTRIBUTING.md)（待创建）

---

**文档版本**: v1.0 (2025-12-09)
**状态**: 已完成 (第 0-8 章全部完成)
**作者**: bpfsnoop 团队 + Claude Code
**许可证**: Apache-2.0

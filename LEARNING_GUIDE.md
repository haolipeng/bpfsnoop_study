# bpfsnoop 初学者学习指南

> **目标读者**: 想要深入理解 bpfsnoop 如何工作的开发者
> **前置知识**: 基础的 Go 语言、C 语言、Linux 内核概念
> **学习时长**: 建议分 4 个阶段，每阶段 2-4 小时

---

> 🎯 **更喜欢边做边学？** 本指南侧重理论和内部实现。
> 如果你想从实战场景入手，推荐先看 [**实战入门教程**](docs/PRACTICAL_GUIDE.md)，
> 通过 8 个真实调试案例快速上手。

---

## 📋 目录

- [第一阶段：理解整体流程](#第一阶段理解整体流程)
- [第二阶段：深入 eBPF 内核态程序](#第二阶段深入-ebpf-内核态程序)
- [第三阶段：用户态事件处理](#第三阶段用户态事件处理)
- [第四阶段：高级特性](#第四阶段高级特性)
- [调试技巧](#调试技巧)
- [动手实验](#动手实验)

---

## 第一阶段：理解整体流程

### 1.1 项目架构全景

```
┌─────────────────────────────────────────────────────────────┐
│                       bpfsnoop 架构                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  用户态 (Go)                    内核态 (eBPF C)              │
│  ┌──────────────┐              ┌──────────────┐            │
│  │  main.go     │              │ bpfsnoop.c   │            │
│  │  - 解析参数  │              │ - fentry     │            │
│  │  - 加载 BPF  │              │ - fexit      │            │
│  │  - 符号解析  │              │ - tracepoint │            │
│  └──────┬───────┘              └──────┬───────┘            │
│         │                             │                     │
│         │  1. 加载 BPF 程序           │                     │
│         ├─────────────────────────────>                     │
│         │                             │                     │
│         │                      2. 内核函数被调用            │
│         │                             │                     │
│         │  3. 事件提交 (ringbuf)      │                     │
│         <─────────────────────────────┤                     │
│         │                             │                     │
│  ┌──────▼───────┐              ┌──────▼───────┐            │
│  │ bpfsnoop.go  │              │   ringbuf    │            │
│  │   Run()      │◄─────────────│  64MB 缓冲区 │            │
│  │ - 读取事件   │              └──────────────┘            │
│  │ - 格式化输出 │                                           │
│  └──────────────┘                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 从命令行到输出的完整流程

```
步骤 1: 用户输入命令
┌────────────────────────────────────────────────────┐
│ $ sudo ./bpfsnoop -k tcp_v4_connect                │
└────────────────────────────────────────────────────┘
                      │
                      ▼
步骤 2: main.go 解析参数并初始化
┌────────────────────────────────────────────────────┐
│ main.go:main()                                      │
│  ├─ ParseFlags() → 解析 "-k tcp_v4_connect"       │
│  ├─ NewKallsyms() → 读取 /proc/kallsyms           │
│  ├─ PrepareKernelBTF() → 加载内核类型信息         │
│  ├─ FindKernelFuncs() → 查找函数地址              │
│  └─ DetectBPFFeatures() → 检测 BPF 特性          │
└────────────────────────────────────────────────────┘
                      │
                      ▼
步骤 3: 加载并配置 BPF 程序
┌────────────────────────────────────────────────────┐
│ bpf_spec.go:LoadBpfsnoop()                         │
│  ├─ 加载预编译的 bpfsnoop_bpfel.o                 │
│  ├─ 注入配置 (函数地址、参数数量等)                │
│  └─ NewBPFTracing() → 创建跟踪对象                │
└────────────────────────────────────────────────────┘
                      │
                      ▼
步骤 4: 挂载 BPF 程序到内核
┌────────────────────────────────────────────────────┐
│ bpf_tracing.go:Attach()                            │
│  └─ 将 fentry/fexit 程序挂载到 tcp_v4_connect     │
└────────────────────────────────────────────────────┘
                      │
                      ▼
步骤 5: 内核执行目标函数 → BPF 程序触发
┌────────────────────────────────────────────────────┐
│ 内核: tcp_v4_connect() 被调用                      │
│  └─ BPF fentry 程序执行 (bpf/bpfsnoop.c)          │
│       ├─ 获取函数参数                              │
│       ├─ 执行参数过滤 (如果配置)                   │
│       ├─ 捕获调用栈                                │
│       └─ 提交事件到 ringbuf                        │
└────────────────────────────────────────────────────┘
                      │
                      ▼
步骤 6: 用户态读取并处理事件
┌────────────────────────────────────────────────────┐
│ bpfsnoop.go:Run()                                  │
│  ├─ ringbuf.Reader.Read() → 读取事件              │
│  ├─ 解析事件类型 (funcEntry/funcExit)             │
│  ├─ 格式化参数 (output_arg.go)                    │
│  ├─ 输出调用栈 (如果启用)                         │
│  └─ 写入 stdout                                    │
└────────────────────────────────────────────────────┘
                      │
                      ▼
步骤 7: 用户看到输出
┌────────────────────────────────────────────────────┐
│ [12:34:56.123] tcp_v4_connect(sk=0xffff...)       │
│   pid=1234 comm=curl                               │
│   → 返回值: 0                                      │
└────────────────────────────────────────────────────┘
```

### 1.3 阅读 main.go (236 行)

**位置**: `/home/work/bpfsnoop/main.go`

**关键代码片段**:

```go
func main() {
    // 第 1 步: 解析命令行参数
    flags := bpfsnoop.ParseFlags()

    // 第 2 步: 移除 memlock 限制 (eBPF 需要)
    assert.NoErr(unix.Setrlimit(unix.RLIMIT_MEMLOCK, &unix.Rlimit{
        Cur: unix.RLIM_INFINITY,
        Max: unix.RLIM_INFINITY,
    }))

    // 第 3 步: 加载内核符号表
    ksyms := bpfsnoop.NewKallsyms()

    // 第 4 步: 加载内核 BTF (类型信息)
    btfSpec := bpfsnoop.PrepareKernelBTF()

    // 第 5 步: 检测 BPF 特性
    bpfsnoop.DetectBPFFeatures(ksyms)

    // 第 6 步: 加载 BPF 程序规格
    bpfSpec := bpfsnoop.LoadBpfsnoop()

    // 第 7 步: 发现目标函数
    kfuncs := bpfsnoop.FindKernelFuncs(flags, ksyms, btfSpec)

    // 第 8 步: 创建 BPF 跟踪对象
    bpfTracing := bpfsnoop.NewBPFTracing(bpfSpec, kfuncs)

    // 第 9 步: 挂载 BPF 程序
    bpfTracing.Attach()

    // 第 10 步: 启动事件处理循环
    bpfsnoop.Run(bpfTracing, flags)
}
```

**学习任务**:
1. 打开 `main.go`，逐行阅读注释
2. 识别出上述 10 个关键步骤
3. 理解每个步骤的作用

---

## 第二阶段：深入 eBPF 内核态程序

### 2.1 BPF 程序结构

**位置**: `/home/work/bpfsnoop/bpf/bpfsnoop.c` (~500 行)

```
bpfsnoop.c 结构
├── [头文件包含]
│   ├── vmlinux.h          ← 内核类型定义
│   ├── bpf/bpf_helpers.h  ← BPF helper 函数
│   └── bpfsnoop_*.h       ← 项目自定义头文件
│
├── [BPF Maps 定义]
│   ├── bpfsnoop_events    ← ringbuf (64MB) 存储事件
│   ├── bpfsnoop_stacks    ← 存储调用栈
│   ├── bpfsnoop_sess      ← 会话管理 (关联 entry/exit)
│   ├── bpfsnoop_lbrs      ← LBR 数据
│   └── bpfsnoop_config    ← 配置参数 (用户态写入)
│
├── [辅助函数]
│   ├── gen_session_id()   ← 生成会话 ID
│   ├── filter_arg()       ← 参数过滤 (桩函数，用户态注入)
│   ├── output_fn_args()   ← 参数输出 (桩函数，用户态注入)
│   └── filter_pkt()       ← 包过滤 (桩函数，用户态注入)
│
├── [主程序: fentry]
│   └── SEC("fentry")
│       fentry_bpfsnoop()  ← 函数进入时触发
│
└── [主程序: fexit]
    └── SEC("fexit")
        fexit_bpfsnoop()   ← 函数退出时触发
```

### 2.2 BPF Maps 详解

```
┌─────────────────────────────────────────────────────────────┐
│                       BPF Maps 架构                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  [1] bpfsnoop_events (RINGBUF, 64MB)                        │
│  ┌────────────────────────────────────────────────────┐     │
│  │  [event1] [event2] [event3] ... [eventN]          │     │
│  │    ▲                                               │     │
│  │    └── 用户态读取指针                              │     │
│  └────────────────────────────────────────────────────┘     │
│       ▲                                                      │
│       └── BPF 程序写入 (bpf_ringbuf_submit)                 │
│                                                              │
│  [2] bpfsnoop_sess (HASH MAP)                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │  session_id → struct sess                          │     │
│  │  0x12345678 → {started: 100, outputs: [...]}      │     │
│  │  0xabcdef00 → {started: 200, outputs: [...]}      │     │
│  └────────────────────────────────────────────────────┘     │
│       └── 用于关联 fentry 和 fexit 事件                     │
│                                                              │
│  [3] bpfsnoop_stacks (STACK_TRACE)                          │
│  ┌────────────────────────────────────────────────────┐     │
│  │  stack_id → [ip1, ip2, ip3, ..., ip127]           │     │
│  │  123      → [0xffff..., 0xffff..., ...]           │     │
│  └────────────────────────────────────────────────────┘     │
│       └── 存储调用栈 (最多 127 层)                          │
│                                                              │
│  [4] bpfsnoop_config (ARRAY, 1 entry)                       │
│  ┌────────────────────────────────────────────────────┐     │
│  │  [0] → struct config {                             │     │
│  │         func_ip: 0xffffffffc0123456,               │     │
│  │         fn_args_nr: 3,                             │     │
│  │         flags: OUTPUT_STACK | OUTPUT_LBR,          │     │
│  │         ...                                        │     │
│  │       }                                            │     │
│  └────────────────────────────────────────────────────┘     │
│       └── 用户态配置 BPF 程序行为                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 fentry 程序流程

**位置**: `bpf/bpfsnoop.c` 第 60-150 行左右

```
fentry_bpfsnoop() 执行流程
│
├─ [1] 获取配置
│   config = bpf_map_lookup_elem(&bpfsnoop_config, &zero);
│
├─ [2] 获取函数参数 (最多 12 个)
│   for (i = 0; i < 12; i++)
│       bpf_get_func_arg(ctx, i, &args[i]);
│
├─ [3] 参数过滤 (如果配置)
│   if (config->flags & FILTER_ARG)
│       if (!filter_arg(args))  ← 用户态注入的过滤逻辑
│           return 0;            ← 不满足条件，丢弃事件
│
├─ [4] 生成会话 ID
│   session_id = gen_session_id(caller_fp);
│
├─ [5] 存储会话信息 (用于 fexit 关联)
│   sess = {.started = bpf_ktime_get_ns(), ...};
│   bpf_map_update_elem(&bpfsnoop_sess, &session_id, &sess, BPF_ANY);
│
├─ [6] 捕获 LBR (如果配置)
│   if (config->flags & OUTPUT_LBR)
│       bpf_get_branch_snapshot(lbr_data, size, 0);
│
├─ [7] 预留 ringbuf 空间
│   event = bpf_ringbuf_reserve(&bpfsnoop_events, size, 0);
│
├─ [8] 填充事件头
│   event->type = BPFSNOOP_EVENT_TYPE_FUNC_ENTRY;
│   event->session_id = session_id;
│   event->func_ip = config->func_ip;
│   event->kernel_ts = bpf_ktime_get_ns();
│   event->cpu = bpf_get_smp_processor_id();
│   event->pid = bpf_get_current_pid_tgid() >> 32;
│   bpf_get_current_comm(event->comm, sizeof(event->comm));
│
├─ [9] 捕获调用栈 (如果配置)
│   if (config->flags & OUTPUT_STACK)
│       event->func_stack_id = bpf_get_stackid(ctx, &bpfsnoop_stacks, 0);
│
├─ [10] 输出函数参数 (如果配置)
│   if (config->flags & OUTPUT_ARG)
│       output_fn_args(event, args);  ← 用户态注入的输出逻辑
│
├─ [11] 包过滤和输出 (如果配置)
│   if (config->flags & FILTER_PKT)
│       if (!filter_pkt(...))
│           goto discard;
│
└─ [12] 提交事件
    bpf_ringbuf_submit(event, 0);
    return 0;
```

### 2.4 关键技术：会话 ID 机制

**问题**: 如何关联一个函数的进入和退出事件？

**解决方案**: 会话 ID

```c
// 生成会话 ID (bpfsnoop.c:52-57)
static __always_inline __u64 gen_session_id(__u64 fp)
{
    __u32 rnd = bpf_get_prandom_u32();  // 随机数
    return ((__u64) rnd) << 32 | (fp & 0xFFFFFFFF);
    //      高 32 位: 随机数      低 32 位: 调用者帧指针
}
```

**工作流程**:

```
时间轴: ─────────────────────────────────────>

事件 1: fentry 触发
  ├─ 生成 session_id = 0x12345678ABCDEF00
  ├─ 存储到 bpfsnoop_sess[0x12345678ABCDEF00]
  └─ 提交事件 (type=FUNC_ENTRY, session_id=0x12345678ABCDEF00)

... (函数执行中) ...

事件 2: fexit 触发
  ├─ 计算 session_id - 1 = 0x12345678ABCDEFFF
  ├─ 从 bpfsnoop_sess 查找对应的 entry 会话
  ├─ 删除会话并获取数据
  └─ 提交事件 (type=FUNC_EXIT, session_id=0x12345678ABCDEF00)

用户态处理:
  ├─ 收到 FUNC_ENTRY (session_id=0x123...)
  ├─ 收到 FUNC_EXIT (session_id=0x123...)
  └─ 通过 session_id 关联，计算函数执行时长
```

**为什么这样设计？**
- ✅ O(1) 查找效率
- ✅ 支持递归调用 (每次调用都有不同的 session_id)
- ✅ 支持并发调用 (不同 CPU 的随机数几乎不会冲突)
- ✅ BPF 验证器友好 (简单的算术运算)

### 2.5 实践：阅读 BPF 程序

**任务 1**: 打开 `bpf/bpfsnoop.c`，找到以下代码：

```c
// 1. 找到 ringbuf 定义 (约第 20 行)
struct {
    __uint(type, BPF_MAP_TYPE_RINGBUF);
    __uint(max_entries, 64 * 1024 * 1024);  // 64 MB
} bpfsnoop_events SEC(".maps");

// 2. 找到 fentry 程序入口 (约第 60 行)
SEC("fentry")
int BPF_PROG(fentry_bpfsnoop, ...)
{
    // ...
}

// 3. 找到会话 ID 生成函数 (约第 52 行)
static __always_inline __u64 gen_session_id(__u64 fp)
{
    // ...
}
```

**任务 2**: 理解这些 BPF helper 函数的作用：

| Helper 函数 | 作用 | 返回值 |
|------------|------|--------|
| `bpf_get_func_arg(ctx, i, &arg)` | 获取第 i 个函数参数 | 0=成功 |
| `bpf_ringbuf_reserve(&map, size, 0)` | 预留 ringbuf 空间 | 指针或 NULL |
| `bpf_ringbuf_submit(event, 0)` | 提交事件到用户态 | 无 |
| `bpf_get_stackid(ctx, &map, 0)` | 获取调用栈 ID | stack_id |
| `bpf_ktime_get_ns()` | 获取当前纳秒时间戳 | u64 |
| `bpf_get_smp_processor_id()` | 获取当前 CPU ID | u32 |
| `bpf_get_current_pid_tgid()` | 获取 PID/TID | u64 |
| `bpf_get_current_comm(buf, size)` | 获取进程名 | 0=成功 |

---

## 第三阶段：用户态事件处理

### 3.1 事件处理主循环

**位置**: `internal/bpfsnoop/bpfsnoop.go` 第 60+ 行

```
bpfsnoop.go:Run() 主循环
│
├─ [初始化]
│   ├─ 创建 ringbuf 读取器
│   ├─ 初始化会话管理器 (Sessions)
│   ├─ 初始化函数栈管理器 (FnStack)
│   ├─ 初始化 LBR 栈管理器 (LBRStack)
│   └─ 设置信号处理 (Ctrl+C)
│
├─ [主循环] for { ... }
│   │
│   ├─ [1] 从 ringbuf 读取事件
│   │   record, err := reader.Read()
│   │
│   ├─ [2] 解析事件头
│   │   event := (*Event)(unsafe.Pointer(&record.RawSample[0]))
│   │
│   ├─ [3] 根据事件类型分发处理
│   │   switch event.Type {
│   │   case eventTypeInsn:
│   │       ├─ 指令事件处理
│   │       └─ outputInsnEvent(event)
│   │   case eventTypeGraphEntry/Exit:
│   │       ├─ 调用图事件处理
│   │       └─ outputGraphEvent(event)
│   │   case eventTypeFuncEntry/Exit:
│   │       ├─ 函数事件处理
│   │       ├─ 解析参数
│   │       ├─ 格式化输出
│   │       └─ 输出调用栈/LBR (如果启用)
│   │   }
│   │
│   └─ [4] 写入输出
│       writer.Write(output)
│
└─ [清理]
    ├─ 保存火焰图数据
    ├─ 输出直方图统计
    └─ 关闭资源
```

### 3.2 事件结构解析

**位置**: `internal/bpfsnoop/bpfsnoop.go` + `bpf/bpfsnoop_event.h`

```go
// Go 侧事件结构 (与 C 结构一致)
type Event struct {
    Type    uint16     // 事件类型
    Length  uint16     // 后续数据长度
    KernNs  uint32     // 内核纳秒时间戳
    SessID  uint64     // 会话 ID
    FuncIP  uintptr    // 函数地址
    CPU     uint32     // CPU ID
    Pid     uint32     // 进程 ID
    Comm    [16]byte   // 进程名
    StackID int64      // 调用栈 ID
}
// 总大小: 64 字节 (对齐)
```

**内存布局**:

```
ringbuf 中的完整事件:
┌────────────────────────────────────────────────────────────┐
│ [Event 头]  [参数输出]  [包元数据]  [自定义参数数据]       │
│  64 字节     N*8 字节     32 字节      可变长度            │
└────────────────────────────────────────────────────────────┘
   ^            ^            ^            ^
   |            |            |            |
   |            |            |            └─ --output-arg 数据
   |            |            └─ --filter-pkt 或 --output-pkt
   |            └─ 函数参数值 (--output-arg)
   └─ 基本事件信息
```

### 3.3 参数格式化输出

**位置**: `internal/bpfsnoop/output_arg.go` (~400 行)

```go
// 参数格式化逻辑
func formatArg(arg funcArgumentOutput, value uint64, helpers *Helpers) string {
    switch {
    case arg.isStr:
        // 字符串: 读取内核内存，转义输出
        return readKernelString(value)

    case arg.isPtr:
        // 指针: 尝试符号化
        if sym := helpers.Ksyms.find(value); sym != nil {
            return sym.Name  // 例如: "tcp_prot"
        }
        return fmt.Sprintf("0x%x", value)

    case arg.isArray:
        // 数组: 逐元素输出
        return formatArray(arg.typ, value)

    case arg.isStruct:
        // 结构体: 字段级输出
        return formatStruct(arg.typ, value)

    default:
        // 整数: 十进制或十六进制
        if value < 10000 {
            return fmt.Sprintf("%d", value)
        }
        return fmt.Sprintf("0x%x", value)
    }
}
```

**输出示例**:

```
命令: sudo ./bpfsnoop -k tcp_v4_connect

输出:
[12:34:56.123456] tcp_v4_connect(sk=0xffff888012345678)
                                     ^
                                     └── 指针参数，十六进制显示

命令: sudo ./bpfsnoop -k tcp_v4_connect --output-arg 'sk->__sk_common.skc_state'

输出:
[12:34:56.123456] tcp_v4_connect(sk->__sk_common.skc_state=1)
                                                            ^
                                                            └── 整数参数，十进制显示
```

### 3.4 调用栈输出

**位置**: `internal/bpfsnoop/bpfsnoop_func_stack.go`

```
调用栈处理流程:
│
├─ [1] 从 BPF map 读取栈数据
│   stackID := event.StackID
│   stackData := bpfMaps.Stacks.Lookup(stackID)
│   // stackData = [ip1, ip2, ip3, ..., ip127]
│
├─ [2] 符号化每个指令地址
│   for _, ip := range stackData {
│       sym := ksyms.find(ip)     // 查找符号
│       line := addr2line.Get(ip)  // 查找源码行号
│   }
│
└─ [3] 格式化输出
    输出示例:
    [12:34:56.123456] tcp_v4_connect(sk=0xffff...)
        __sys_connect+0x123   (net/socket.c:1234)
        __x64_sys_connect+0x45
        do_syscall_64+0x67
        entry_SYSCALL_64+0x89
```

### 3.5 实践：追踪事件处理流程

**任务 1**: 打开 `internal/bpfsnoop/bpfsnoop.go`，找到 `Run()` 函数

```bash
# 在项目根目录执行
grep -n "func Run" internal/bpfsnoop/bpfsnoop.go
```

**任务 2**: 找到事件读取和分发代码

```go
// 找到类似这样的代码
for {
    record, err := reader.Read()
    if err != nil {
        break
    }

    event := (*Event)(unsafe.Pointer(&record.RawSample[0]))

    switch event.Type {
    case eventTypeFuncEntry:
        // 处理函数进入事件
    case eventTypeFuncExit:
        // 处理函数退出事件
    // ...
    }
}
```

**任务 3**: 运行 bpfsnoop 并观察输出

```bash
# 构建程序
make

# 跟踪 TCP 连接函数
sudo ./bpfsnoop -k tcp_v4_connect

# 在另一个终端触发 TCP 连接
curl http://example.com

# 观察 bpfsnoop 的输出，理解事件的格式
```

---

## 第四阶段：高级特性

### 4.1 C 表达式编译器

**这是 bpfsnoop 最创新的特性！**

**问题**: 如何灵活地过滤内核事件？

**传统方案** (低效):
```
内核事件 → 发送到用户态 → 用户态过滤 → 输出
           ~~~~~~~~~~~~~~~~   ~~~~~~~~~~~~
              大量开销         浪费资源
```

**bpfsnoop 方案** (高效):
```
内核事件 → 内核态过滤 → 发送到用户态 → 输出
           ~~~~~~~~~~
           零往返开销
```

**实现原理**:

```
步骤 1: 用户提供 C 表达式
──────────────────────────────────────────────────
$ sudo ./bpfsnoop -k dev_xdp_install \
    --filter-arg '*prog->type == BPF_PROG_TYPE_XDP'


步骤 2: 用户态编译为 eBPF 指令
──────────────────────────────────────────────────
internal/cc/compiler.go:CompileFilterExpr()
│
├─ 解析表达式 (rsc.io/c2go)
│   "*prog->type == BPF_PROG_TYPE_XDP"
│   └─ AST: BinaryExpr(==, Deref(Field(...)), Const(9))
│
├─ 类型推导 (BTF)
│   prog → struct bpf_prog *
│   prog->type → enum bpf_prog_type
│
├─ 生成 eBPF 指令 (internal/cc/eval.go)
│   R6 = *(u64 *)(R1 + 0)      // R1 是第 1 个参数 (prog)
│   R7 = *(u32 *)(R6 + 4)      // 读取 prog->type (偏移 4)
│   R7 == 9 ?                  // BPF_PROG_TYPE_XDP = 9
│   R0 = 1 : R0 = 0            // 返回 0/1
│   exit
│
└─ 注入到 BPF 程序
    替换 filter_arg() 桩函数


步骤 3: 内核态执行
──────────────────────────────────────────────────
fentry_bpfsnoop() {
    if (!filter_arg(args))  // ← 执行编译后的 eBPF 指令
        return 0;           // 不满足条件，直接丢弃

    // 满足条件，继续处理
    bpf_ringbuf_submit(event);
}
```

**支持的表达式**:

```c
// 指针解引用
*prog
*prog->aux

// 结构体字段访问
prog->type
prog->aux->used_maps[0]->ops->map_lookup_elem

// 比较运算
prog->type == BPF_PROG_TYPE_XDP
*prog->aux != NULL
sk->sk_state < TCP_ESTABLISHED

// 逻辑运算
prog->type == 9 && *prog->aux != NULL

// 内置函数
buf(addr, size)              // 读取内存缓冲区
pkt(addr, size)              // 解析网络包
ip42(addr, offset)           // 提取 IPv4 地址对
sizeof(struct sock)          // 获取类型大小
```

### 4.2 函数调用图跟踪

**位置**: `internal/bpfsnoop/func_graph.go` + `bpf/bpfsnoop_fgraph.c`

**工作原理**:

```
目标: 跟踪 tcp_v4_connect() 的所有子函数调用

步骤 1: 用户指定目标
──────────────────────────────────────────────────
$ sudo ./bpfsnoop -k tcp_v4_connect -g


步骤 2: 发现调用图 (静态分析)
──────────────────────────────────────────────────
tcp_v4_connect
  ├─ inet_hash_connect
  │   ├─ __inet_hash_connect
  │   └─ inet_ehash_insert
  ├─ ip_route_connect
  │   ├─ ip_route_output_flow
  │   └─ __ip_route_output_key
  └─ tcp_connect
      ├─ tcp_connect_init
      └─ tcp_transmit_skb


步骤 3: 为每个函数挂载 fentry/fexit
──────────────────────────────────────────────────
(每个函数都被跟踪)


步骤 4: 输出调用图
──────────────────────────────────────────────────
[12:34:56.123] tcp_v4_connect() {
  [12:34:56.124]   inet_hash_connect() {
    [12:34:56.125]     __inet_hash_connect() { }  // 100 us
    [12:34:56.126]     inet_ehash_insert() { }    // 50 us
  } // 200 us
  [12:34:56.127]   ip_route_connect() { }        // 300 us
  [12:34:56.128]   tcp_connect() { }             // 150 us
} // 800 us
```

**深度限制**: 默认 30 层 (防止栈溢出)

### 4.3 LBR (Last Branch Record) 追踪

**什么是 LBR？**
- CPU 硬件特性，记录最近的分支指令
- 用于追踪代码执行路径

**使用场景**:
```bash
# 追踪函数执行路径
sudo ./bpfsnoop -k tcp_v4_connect --output-lbr

# 输出示例:
[12:34:56.123] tcp_v4_connect(sk=0xffff...)
  LBR:
    0xffffffffc0123456 → 0xffffffffc0123490  tcp_v4_connect+0x00
    0xffffffffc0123490 → 0xffffffffc01234a0  tcp_v4_connect+0x3a
    0xffffffffc01234a0 → 0xffffffffc0555000  inet_hash_connect+0x00
    ...
```

### 4.4 包过滤 (pcap-filter)

**使用场景**: 只关注特定网络流量

```bash
# 只跟踪 ICMP 包
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'icmp'

# 只跟踪 TCP 80/443 端口
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'tcp port 80 or tcp port 443'

# 只跟踪特定 IP
sudo ./bpfsnoop -k __netif_receive_skb_core \
    --filter-pkt 'host 192.168.1.100'
```

**实现原理**:
```
pcap-filter 表达式
    ↓
elibpcap 库编译
    ↓
eBPF 字节码
    ↓
注入到 filter_pkt() 桩函数
    ↓
内核态执行，过滤网络包
```

---

## 调试技巧

### 技巧 1: 启用详细日志

```bash
# -v 标志会输出详细的调试信息
sudo ./bpfsnoop -v -k tcp_v4_connect

# 输出示例:
# [DEBUG] Loading BPF spec...
# [DEBUG] Found function: tcp_v4_connect at 0xffffffffc0123456
# [DEBUG] Attaching fentry program...
# [DEBUG] Ringbuf reader started
```

### 技巧 2: 使用 bpftool 诊断

```bash
# 列出加载的 BPF 程序
sudo bpftool prog list | grep bpfsnoop

# 查看 BPF 程序的详细信息
sudo bpftool prog show id <ID>

# 反汇编 BPF 程序
sudo bpftool prog dump xlated id <ID>

# 查看 BPF maps
sudo bpftool map list
sudo bpftool map dump name bpfsnoop_events
```

### 技巧 3: 查看 BPF 验证器日志

当 BPF 程序加载失败时，Go 代码会自动打印验证器错误:

```
Error: failed to load BPF program: permission denied
Verifier log:
  0: (bf) r6 = r1
  1: (79) r7 = *(u64 *)(r6 +0)
  2: R6=ctx R7=inv(id=0)
  ...
  invalid access to packet, off=0 size=8, R7(id=0,off=0,r=0)
```

### 技巧 4: 测试 C 表达式编译

```bash
# 运行 C 表达式编译器单元测试
make testcc

# 运行 C 表达式集成测试
sudo ./localtest -t t/cc.txt

# 测试特定表达式是否能编译
sudo ./bpfsnoop -k tcp_v4_connect \
    --output-arg 'sk->__sk_common.skc_state'
# 如果表达式错误，会立即报错
```

### 技巧 5: 使用 strace 追踪系统调用

```bash
# 查看 bpfsnoop 的系统调用
sudo strace -e bpf,perf_event_open ./bpfsnoop -k tcp_v4_connect

# 输出示例:
# bpf(BPF_PROG_LOAD, {...}, 128) = 3
# bpf(BPF_LINK_CREATE, {...}, 64) = 4
# perf_event_open({...}, -1, 0, -1, 0) = 5
```

### 技巧 6: 内存和性能分析

```bash
# Go 性能分析
sudo ./bpfsnoop -k tcp_v4_connect -cpuprofile=cpu.prof
go tool pprof cpu.prof

# 内存分析
sudo ./bpfsnoop -k tcp_v4_connect -memprofile=mem.prof
go tool pprof mem.prof
```

---

## 常见问题 (FAQ)

### Q1: BPF 程序加载失败，提示 "permission denied"

**原因**: eBPF 需要 root 权限

**解决**:
```bash
sudo ./bpfsnoop -k tcp_v4_connect
```

### Q2: 找不到函数，提示 "function not found"

**原因**: 函数名拼写错误或内核不支持

**解决**:
```bash
# 检查函数是否存在
sudo cat /proc/kallsyms | grep tcp_v4_connect

# 检查函数是否可跟踪
sudo cat /sys/kernel/debug/tracing/available_filter_functions | grep tcp_v4_connect
```

### Q3: 事件太多，输出刷屏

**解决**:
```bash
# 使用参数过滤
sudo ./bpfsnoop -k tcp_v4_connect --filter-arg '...'

# 或者只跟踪特定进程
sudo ./bpfsnoop -k tcp_v4_connect --pid $(pgrep curl)
```

### Q4: 如何理解 BPF 验证器错误？

**常见错误**:
```
"invalid access to packet" → 访问网络包越界
"unbounded loop" → 循环未展开或无边界
"invalid argument" → 参数类型错误
"stack out of bounds" → 栈空间不足 (>512 字节)
```

**调试方法**:
1. 查看验证器日志 (自动打印)
2. 简化 BPF 程序逻辑
3. 添加 `#pragma unroll` 展开循环
4. 检查内存访问是否越界

---

## 下一步学习方向

### 深入 eBPF 技术
- **书籍**: "Learning eBPF" by Liz Rice
- **文档**: https://ebpf.io/
- **示例**: https://github.com/iovisor/bcc

### 深入内核跟踪
- **ftrace**: 内核函数跟踪器
- **perf**: 性能分析工具
- **bpftrace**: 高级 eBPF 脚本语言

### 贡献到 bpfsnoop
- 修复 bug
- 添加新特性
- 改进文档
- 编写测试用例

---

## 动手实验

完成了理论学习后，是时候动手实践了！

### 两种实践路径

我们提供了两种互补的实践方式，你可以根据需求选择：

#### 1. 实战入门教程（推荐新手优先）

**[实战入门教程](docs/PRACTICAL_GUIDE.md)** - 通过 8 个真实场景学习 bpfsnoop

**特点**:
- ✅ 场景驱动：从真实问题出发（网络慢、ping不通等）
- ✅ 互动性强：每章都有检查点、练习、挑战题
- ✅ 循序渐进：从简单到复杂，平缓的学习曲线
- ✅ 2-4 小时完成

**适合**:
- 完全新手，不了解 eBPF
- 想快速上手实际调试
- 喜欢"边做边学"的学习者

---

#### 2. 动手实验手册（巩固学习）

**[EXPERIMENTS.md](./EXPERIMENTS.md)** - 8 个完整实验

我们为你准备了 **8 个详细的实验**，涵盖从基础到高级的各种场景。每个实验都包含：
- 明确的实验目标
- 详细的步骤说明
- 预期输出示例
- 验证检查清单
- 思考题和扩展挑战
- 故障排查指南

### 实验列表

1. **实验 1: 基础跟踪 - TCP 连接**
   - 理解完整的事件处理流程
   - 观察函数参数和返回值

2. **实验 2: 参数过滤 - BPF 程序加载**
   - 掌握 C 表达式编译器
   - 学习内核态过滤

3. **实验 3: 调用栈分析 - 系统调用追踪**
   - 理解调用栈输出
   - 学习符号化和源码映射

4. **实验 4: 函数调用图 - 网络协议栈**
   - 分析函数调用关系
   - 观察执行时间

5. **实验 5: 网络包过滤 - ICMP 跟踪**
   - 掌握 pcap-filter 语法
   - 分析网络包内容

6. **实验 6: 高级过滤 - 复杂表达式**
   - 指针解引用和结构体访问
   - 内置函数使用

7. **实验 7: 指令级跟踪 - 代码执行路径**
   - 指令级跟踪
   - 结合反汇编分析

8. **实验 8: 自定义 - 修改 BPF 程序**
   - 修改 BPF 程序代码
   - 添加自定义功能

### 开始实验

**阅读实验手册**: [`EXPERIMENTS.md`](./EXPERIMENTS.md)

**实验前准备**:
```bash
# 1. 确保 bpfsnoop 已构建
make

# 2. 验证系统要求
uname -r  # 内核 5.10+

# 3. 准备多终端环境（推荐使用 tmux）
tmux new -s bpfsnoop-lab
```

**建议学习路径**:
- 按顺序完成实验 1-4（基础）
- 根据兴趣选择实验 5-7（进阶）
- 实验 8 适合想深入修改代码的学习者

**预计时间**: 每个实验 20-40 分钟，总计 4-6 小时

---

## 总结

恭喜你完成了 bpfsnoop 的初学者学习路径！现在你应该理解了：

✅ **整体架构**
- 用户态 (Go) 和内核态 (eBPF C) 的协作
- main.go 的主流程
- BPF 程序的加载和挂载

✅ **eBPF 程序**
- fentry/fexit 程序的工作原理
- BPF maps 的作用
- 会话 ID 机制
- 事件提交流程

✅ **用户态处理**
- ringbuf 事件读取
- 事件类型分发
- 参数格式化输出
- 调用栈符号化

✅ **高级特性**
- C 表达式编译器
- 函数调用图跟踪
- LBR 追踪
- 包过滤

**下一步**:
1. **动手实验**: 完成 [`EXPERIMENTS.md`](./EXPERIMENTS.md) 中的 8 个实验
2. **深入源码**: 阅读 `internal/cc/` 模块，理解编译器设计
3. **研究算法**: 学习 `func_graph.go` 中的调用图生成逻辑
4. **自定义功能**: 修改 BPF 程序，添加你自己的跟踪逻辑
5. **运行测试**: 执行完整的测试套件 (`make testcc && sudo make testlocal`)

祝学习愉快！🚀

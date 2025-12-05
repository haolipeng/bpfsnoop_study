[根目录](../CLAUDE.md) > **bpf**

---

# bpf/ 模块文档

> **最后更新**: 2025-12-03 11:12:47
> **模块类型**: eBPF C 程序
> **语言**: C (eBPF)
> **许可证**: GPL-2.0 OR Apache-2.0

---

## 变更记录 (Changelog)

### 2025-12-03 11:12:47
- 初始化模块文档

---

## 模块职责

`bpf/` 目录包含所有运行在内核态的 eBPF C 程序，负责：

1. **内核函数跟踪**
   - fentry/fexit 挂载点
   - kprobe/kretprobe 支持
   - 函数参数捕获（最多 12 个参数）
   - 函数返回值捕获

2. **内核跟踪点**
   - tracepoint 事件订阅
   - 模块 tracepoint 支持

3. **函数调用图跟踪**
   - fgraph（function graph）实现
   - 调用深度控制
   - 递归调用处理

4. **指令级跟踪**
   - 单个函数的指令执行路径
   - 分支跟踪

5. **数据捕获与过滤**
   - 参数值读取（通过 `bpf_get_func_arg`）
   - 网络包过滤（基于 pcap-filter）
   - 参数表达式过滤（通过 internal/cc 生成的代码）
   - 进程过滤（PID）

6. **事件输出**
   - ringbuf 环形缓冲区
   - 事件打包与序列化
   - 调用栈 ID 捕获
   - LBR（Last Branch Record）捕获

---

## 入口与启动

### BPF 程序列表

| 文件 | 程序类型 | 用途 |
|------|---------|------|
| `bpfsnoop.c` | fentry/fexit | 主要的函数跟踪程序 |
| `bpfsnoop_fgraph.c` | fentry_func_graph/fexit_func_graph | 函数调用图跟踪 |
| `bpfsnoop_insn.c` | fentry | 指令级跟踪 |
| `tracepoint.c` | tracepoint | 跟踪点事件 |
| `tracepoint_module.c` | tracepoint | 模块跟踪点 |
| `traceable.c` | kprobe | 检测函数是否可跟踪 |
| `feature.c` | kprobe | 检测内核 BPF 特性 |
| `tailcall.c` | kprobe | 检测 tailcall 问题 |
| `read.c` | fentry | 内核内存读取 |

### 编译流程

```bash
# 通过 bpf2go 编译（在 Makefile 中）
go run github.com/cilium/ebpf/cmd/bpf2go \
    -go-package bpf \
    Bpfsnoop ./bpf/bpfsnoop.c \
    -- -g -D__TARGET_ARCH_x86 \
       -I./bpf -I./bpf/headers -I./lib/libbpf/src

# 生成产物（在 internal/bpf/ 目录）:
# - bpfsnoop_bpfel.o (小端)
# - bpfsnoop_bpfeb.o (大端)
# - bpfsnoop_bpfel.go (Go 加载代码)
# - bpfsnoop_bpfeb.go
```

---

## 对外接口（BPF Maps）

### Maps 定义

```c
// 事件环形缓冲区（主要输出通道）
struct {
    __uint(type, BPF_MAP_TYPE_RINGBUF);
    __uint(max_entries, 256 * 1024 * 1024); // 256 MB
} bpfsnoop_events SEC(".maps");

// 调用栈存储
struct {
    __uint(type, BPF_MAP_TYPE_STACK_TRACE);
    __uint(max_entries, 65536);
    __uint(key_size, sizeof(__u32));
    __uint(value_size, 127 * sizeof(__u64)); // 最多 127 层
} bpfsnoop_stacks SEC(".maps");

// LBR 数据存储
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 65536);
    __type(key, __u64);        // SessID
    __type(value, struct lbr_data);
} bpfsnoop_lbrs SEC(".maps");

// 会话管理（跟踪递归调用）
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 65536);
    __type(key, __u64);        // SessID
    __type(value, struct sess);
} bpfsnoop_sess SEC(".maps");

// 配置参数（用户态写入）
struct {
    __uint(type, BPF_MAP_TYPE_ARRAY);
    __uint(max_entries, 1);
    __type(key, __u32);
    __type(value, struct config);
} bpfsnoop_config SEC(".maps");
```

### 事件类型

```c
enum event_type {
    EVENT_TYPE_UNSPEC = 0,
    EVENT_TYPE_FUNC_ENTRY,      // 函数进入
    EVENT_TYPE_FUNC_EXIT,       // 函数退出
    EVENT_TYPE_INSN,            // 指令执行
    EVENT_TYPE_GRAPH_ENTRY,     // 调用图进入
    EVENT_TYPE_GRAPH_EXIT,      // 调用图退出
};

struct event {
    __u16 type;
    __u16 length;
    __u32 kern_ns;      // 内核时间戳（纳秒）
    __u64 sess_id;      // 会话 ID
    __u64 func_ip;      // 函数指令指针
    __u32 cpu;
    __u32 pid;
    char comm[16];
    __s64 stack_id;
} __attribute__((packed));
```

---

## 关键依赖与配置

### 头文件依赖

```c
#include "vmlinux.h"                // 内核类型定义（自动生成）
#include <bpf/bpf_helpers.h>        // BPF helper 函数
#include <bpf/bpf_tracing.h>        // fentry/fexit 宏
#include <bpf/bpf_core_read.h>      // CO-RE 读取

#include "bpfsnoop.h"               // 项目配置常量
#include "bpfsnoop_event.h"         // 事件定义
#include "bpfsnoop_sess.h"          // 会话管理
#include "bpfsnoop_cfg.h"           // 配置结构
#include "bpfsnoop_arg_filter.h"    // 参数过滤
#include "bpfsnoop_pkt_filter.h"    // 包过滤
// ... 更多头文件
```

### 编译选项

```makefile
-g                          # 生成调试信息
-D__TARGET_ARCH_x86         # 目标架构（x86 或 arm64）
-I./bpf                     # 项目头文件
-I./bpf/headers             # 辅助头文件
-I./lib/libbpf/src          # libbpf 头文件
-Wno-address-of-packed-member  # 忽略特定警告
-Wall                       # 启用所有警告
```

---

## 数据模型

### 会话模型

```c
struct sess {
    __u64 id;           // 会话 ID（基于 CPU + 递归深度）
    __u32 depth;        // 当前递归深度
    __u32 cpu;          // CPU ID
    __u64 enter_ts;     // 进入时间戳
};

// 会话 ID 生成
sess_id = ((u64)cpu << 32) | depth;
```

### 参数捕获

```c
struct func_args {
    __u64 args[MAX_FN_ARGS];  // MAX_FN_ARGS = 12
};

// 捕获函数参数
for (int i = 0; i < n_args; i++) {
    args.args[i] = 0;
    bpf_get_func_arg(ctx, i, &args.args[i]);
}
```

### 包过滤数据

```c
struct pkt_filter {
    __u8 data[128];     // 包头数据（最多 128 字节）
    __u16 len;          // 实际长度
};
```

---

## 测试与质量

### 特性检测程序

- **`feature.c`**: 检测内核是否支持关键 BPF 特性
  - `bpf_get_func_arg` helper
  - fentry/fexit 程序类型
  - BTF 支持

- **`traceable.c`**: 检测函数是否可被跟踪
  - 尝试挂载 kprobe
  - 报告成功/失败

- **`tailcall.c`**: 检测 tailcall 相关问题
  - 验证 tailcall map 操作

### 验证器友好设计

- **循环展开**: 避免使用不定长循环
  ```c
  #pragma unroll
  for (int i = 0; i < MAX_FN_ARGS; i++) { ... }
  ```

- **边界检查**: 所有数组访问都有显式边界检查
  ```c
  if (i >= MAX_FN_ARGS) return;
  args.args[i] = ...;
  ```

- **栈使用限制**: 保持栈使用在 512 字节以内
  - 使用 per-cpu map 存储大数据结构

- **指令数限制**: 保持程序小于 1M 指令（通过 tailcall 分解复杂逻辑）

---

## 常见问题 (FAQ)

### Q1: 为什么需要双许可证（GPL-2.0 OR Apache-2.0）？
A: eBPF 程序需要 GPL 兼容许可证才能使用某些内核 helper 函数。同时提供 Apache-2.0 以保持与项目其余部分的一致性。

### Q2: MAX_FN_ARGS 为什么是 12？
A: 这是基于 x86_64 和 ARM64 调用约定的实际限制。大多数函数参数通过寄存器传递，超过部分通过栈传递，`bpf_get_func_arg` 支持最多 12 个参数。

### Q3: 如何调试 BPF 验证器错误？
A:
1. 查看用户态打印的验证器日志
2. 使用 `bpftool prog load` 手动加载测试
3. 简化程序逻辑（减少循环次数、减少栈使用）
4. 使用 `bpf_printk()` 添加调试日志（注意：性能影响大）

### Q4: ringbuf 大小为什么是 256 MB？
A: 这是一个平衡值：
- 足够大以缓冲高频事件（如网络包）
- 不会占用过多内存
- 可根据需求调整（修改 `bpfsnoop_events` map 定义）

### Q5: 如何添加新的事件类型？
A:
1. 在 `bpfsnoop_event.h` 中定义新的事件类型常量
2. 在相应的 BPF 程序中生成事件
3. 在用户态 `internal/bpfsnoop/bpfsnoop.go` 中处理新事件类型

---

## 相关文件清单

### BPF C 程序

| 文件 | 行数估算 | 用途 |
|------|---------|------|
| `bpfsnoop.c` | ~500 | 主函数跟踪程序 |
| `bpfsnoop_fgraph.c` | ~400 | 函数调用图跟踪 |
| `bpfsnoop_insn.c` | ~200 | 指令级跟踪 |
| `tracepoint.c` | ~150 | 跟踪点事件 |
| `tracepoint_module.c` | ~100 | 模块跟踪点 |
| `traceable.c` | ~50 | 可跟踪性检测 |
| `feature.c` | ~100 | 特性检测 |
| `tailcall.c` | ~80 | Tailcall 检测 |
| `read.c` | ~120 | 内核内存读取 |

### 头文件

| 文件 | 用途 |
|------|------|
| `bpfsnoop.h` | 通用常量定义 |
| `bpfsnoop_event.h` | 事件类型定义 |
| `bpfsnoop_sess.h` | 会话管理 |
| `bpfsnoop_cfg.h` | 配置结构 |
| `bpfsnoop_arg_filter.h` | 参数过滤桩 |
| `bpfsnoop_arg_output.h` | 参数输出桩 |
| `bpfsnoop_pkt_filter.h` | 包过滤桩 |
| `bpfsnoop_pkt.h` | 包数据结构 |
| `bpfsnoop_pkt_output.h` | 包输出 |
| `bpfsnoop_stack.h` | 调用栈 |
| `bpfsnoop_lbr.h` | LBR 数据 |
| `bpfsnoop_fn_args_output.h` | 函数参数输出 |
| `headers/vmlinux.h` | 内核类型（生成） |
| `headers/if_ether.h` | 以太网头 |
| `headers/errno.h` | 错误码 |
| `headers/bpf_cleanup.h` | 资源清理宏 |
| `headers/bpf_map_helpers.h` | Map 操作辅助 |

**总计**: 9 个 C 文件 + 17 个头文件

---

## 架构设计

### 事件处理流程

```
[内核函数被调用]
    ↓
[BPF 程序触发] (fentry/fexit/tracepoint)
    ↓
[捕获参数] (bpf_get_func_arg)
    ↓
[应用过滤] (参数过滤 + 包过滤)
    ↓
[构造事件] (填充 event 结构)
    ↓
[提交到 ringbuf] (bpf_ringbuf_reserve/submit)
    ↓
[用户态读取] (ringbuf.Reader)
```

### 会话管理机制

```
函数 A 第一次调用
  ↓
  SessID = (CPU << 32) | 0
  depth = 0
  存储 sess{id, depth, cpu, enter_ts}
  ↓
  函数 A 递归调用
    ↓
    SessID = (CPU << 32) | 1
    depth = 1
    存储 sess{id, depth, cpu, enter_ts}
    ↓
    函数 A 退出（depth=1）
    删除 sess
  ↓
  函数 A 退出（depth=0）
  删除 sess
```

### Tailcall 机制

```
主 BPF 程序
  ↓
  [条件判断]
  ↓
  需要复杂处理？
  ↓
  是 → bpf_tail_call(tailcall_map, index)
  ↓
  子 BPF 程序执行
  (不会返回主程序)
```

---

## 性能优化

### 减少栈使用

```c
// 不好：在栈上分配大数组
char buf[4096];

// 好：使用 per-cpu map
struct {
    __uint(type, BPF_MAP_TYPE_PERCPU_ARRAY);
    __type(value, char[4096]);
} temp_buf SEC(".maps");
```

### 避免不必要的内存读取

```c
// 不好：每次都读取
for (int i = 0; i < n; i++) {
    u32 val = *(u32*)(addr + i * 4);  // 验证器可能拒绝
}

// 好：批量读取
u32 vals[16];
bpf_probe_read_kernel(vals, sizeof(vals), addr);
```

### 循环展开

```c
// 提示编译器展开循环
#pragma unroll
for (int i = 0; i < MAX_FN_ARGS; i++) {
    // ...
}
```

---

## 扩展指南

### 添加新的 BPF 程序

1. 创建新的 `.c` 文件（如 `new_feature.c`）
2. 在 `makefiles/variables.mk` 中添加编译规则
3. 在 `Makefile` 中添加构建目标
4. 在用户态代码中加载和使用新程序

### 添加新的 Map

1. 在 BPF C 代码中定义 map：
   ```c
   struct {
       __uint(type, BPF_MAP_TYPE_HASH);
       __type(key, __u64);
       __type(value, struct my_data);
       __uint(max_entries, 1024);
   } my_map SEC(".maps");
   ```

2. 在用户态通过 `maps["my_map"]` 访问

### 调试技巧

```c
// 添加调试日志（注意：影响性能）
bpf_printk("Debug: value=%llu\n", value);

// 在用户态查看日志
sudo cat /sys/kernel/debug/tracing/trace_pipe
```

[根目录](../../CLAUDE.md) > [internal](../) > **bpfsnoop**

---

# internal/bpfsnoop 模块文档

> **最后更新**: 2025-12-03 11:12:47
> **模块类型**: 核心业务逻辑
> **语言**: Go

---

## 变更记录 (Changelog)

### 2025-12-03 11:12:47
- 初始化模块文档

---

## 模块职责

`internal/bpfsnoop` 是 bpfsnoop 项目的核心模块，负责：

1. **BPF 程序生命周期管理**
   - 加载 BPF 程序规格（spec）
   - 挂载（attach）BPF 程序到内核函数、跟踪点、BPF 程序
   - 管理 BPF maps（事件环形缓冲区、栈、LBR 等）

2. **内核符号与类型解析**
   - 解析 `/proc/kallsyms` 获取内核符号地址
   - 加载内核 BTF（BPF Type Format）
   - DWARF 调试信息解析（通过 addr2line）
   - KASLR（内核地址空间布局随机化）检测

3. **事件处理与输出**
   - 从 ringbuf 读取 BPF 程序发送的事件
   - 事件类型分发（函数进入/退出、指令、调用图）
   - 函数参数和返回值解析与格式化
   - 调用栈、LBR 栈解析
   - 网络包元数据解析（tuple info）

4. **过滤与匹配**
   - 内核函数模式匹配（glob、正则）
   - 基于 C 表达式的参数过滤（通过 internal/cc）
   - 基于 pcap-filter 的网络包过滤

5. **反汇编与调试**
   - 内核函数反汇编（通过 gapstone）
   - BPF 程序反汇编
   - 指令执行路径跟踪

6. **可视化与分析**
   - 函数调用图生成与输出
   - 火焰图（FlameGraph）数据生成
   - 参数直方图（histogram）
   - T-digest 统计

---

## 入口与启动

### 主要入口函数

1. **`Run(reader *ringbuf.Reader, maps map[string]*ebpf.Map, w io.Writer, helpers *Helpers) error`**
   - 位置: `bpfsnoop.go`
   - 作用: 主事件处理循环
   - 调用者: `main.go`

2. **`ParseFlags() (*Flags, error)`**
   - 位置: `flags.go`
   - 作用: 解析命令行参数
   - 调用者: `main.go`

3. **`DetectBPFFeatures() error`**
   - 位置: `bpf_feature.go`
   - 作用: 检测内核 BPF 特性支持
   - 调用者: `main.go`

4. **`FindKernelFuncs(patterns []string, ksyms *Kallsyms, maxArg int) (KFuncs, error)`**
   - 位置: `kernel_functions.go`
   - 作用: 根据模式匹配内核函数
   - 调用者: `main.go`

---

## 对外接口（主要类型与函数）

### 核心类型

```go
// Flags - 命令行标志集合
type Flags struct {
    kfuncs        []string       // 内核函数模式
    progs         []string       // BPF 程序标识符
    tracepoints   []string       // 跟踪点
    mode          []string       // 跟踪模式 (entry/exit)
    outputStack   bool          // 输出调用栈
    outputLbr     bool          // 输出 LBR
    outputFgraph  bool          // 输出函数调用图
    filterArg     []string       // 参数过滤表达式
    filterPkt     string         // 包过滤表达式
    // ... 更多字段
}

// Event - BPF 程序发送的事件
type Event struct {
    Type    uint16     // 事件类型
    Length  uint16     // 数据长度
    KernNs  uint32     // 内核时间戳
    SessID  uint64     // 会话 ID
    FuncIP  uintptr    // 函数指令指针
    CPU     uint32     // CPU ID
    Pid     uint32     // 进程 ID
    Comm    [16]byte   // 进程名
    StackID int64      // 栈 ID
}

// KFuncs - 内核函数集合
type KFuncs interface {
    Get(name string) (*KFunc, bool)
    Each(f func(*KFunc))
    Len() int
}

// Kallsyms - 内核符号表
type Kallsyms struct {
    // 内部字段
}

// Addr2Line - 地址到行号映射
type Addr2Line struct {
    // 内部字段
}
```

### 关键函数

```go
// 内核符号解析
func NewKallsyms() (*Kallsyms, error)
func (k *Kallsyms) Lookup(name string) (uint64, error)

// BTF 操作
func PrepareKernelBTF() error
func LoadKernelSpec() (*btf.Spec, error)

// 函数匹配
func FindKernelFuncs(patterns []string, ksyms *Kallsyms, maxArg int) (KFuncs, error)
func MatchKernelFuncs(patterns []string, funcs KFuncs) (KFuncs, error)

// 反汇编
func Disasm(flags *Flags)
func DisasmBPFProg(progID int, intelSyntax bool) error

// 函数调用图
func ShowFuncGraphProto(flags *Flags)
func NewFuncGraph(kfuncs KFuncs, opts FuncGraphOptions) (FuncGraph, error)

// 参数过滤
func CompileArgFilter(expr string, params []cc.Param) (*ArgFilter, error)

// 包过滤
func InjectPktFilter(spec *ebpf.CollectionSpec, expr string, skipTunnel bool) error
```

---

## 关键依赖与配置

### 外部依赖

```go
import (
    "github.com/cilium/ebpf"           // eBPF 交互
    "github.com/cilium/ebpf/btf"       // BTF 类型
    "github.com/cilium/ebpf/ringbuf"   // 环形缓冲区
    "github.com/Asphaltt/addr2line"    // 地址行号转换
    "github.com/bpfsnoop/gapstone"     // 反汇编
    "github.com/jschwinger233/elibpcap" // pcap 过滤器
    "github.com/gobwas/glob"           // glob 模式匹配
    "github.com/fatih/color"           // 彩色输出
    "github.com/caio/go-tdigest/v4"    // 统计摘要
)
```

### 内部依赖

- `internal/bpf` - bpf2go 生成的代码
- `internal/cc` - C 表达式编译器
- `internal/assert` - 断言工具
- `internal/btfx` - BTF 扩展

### 配置文件

无独立配置文件，所有配置通过命令行参数传递。

---

## 数据模型

### 主要数据结构

1. **事件流模型**
   ```
   BPF 程序 → ringbuf → 用户态 Event → 类型分发 → 输出处理
   ```

2. **函数跟踪会话**
   - 会话 ID (SessID) 唯一标识一次跟踪
   - 用于关联函数进入/退出事件
   - 用于管理嵌套调用栈

3. **调用栈模型**
   ```go
   type fnStack struct {
       stacks map[uint64]*stack // SessID → stack
   }

   type stack struct {
       items []stackItem
   }

   type stackItem struct {
       funcIP  uintptr
       funcName string
       depth   int
   }
   ```

4. **LBR 栈模型**
   ```go
   type LbrData struct {
       Entries []LbrEntry
   }

   type LbrEntry struct {
       From uint64
       To   uint64
   }
   ```

5. **函数调用图**
   ```go
   type FuncGraph interface {
       Root() *FuncGraphNode
       Find(name string) *FuncGraphNode
       Walk(visitor func(*FuncGraphNode))
   }

   type FuncGraphNode struct {
       Name     string
       Depth    int
       Callees  []*FuncGraphNode
   }
   ```

---

## 测试与质量

### 测试覆盖

- ❌ **单元测试**: 由于依赖真实内核环境，大部分功能无法进行独立单元测试
- ✅ **集成测试**: 通过 `cmd/localtest` 和 `t/*.txt` 进行全面的集成测试
- ✅ **功能验证**: 每个主要功能都有对应的集成测试用例

### 质量保障

- **错误处理**: 使用 `assert.NoErr()` 和 `assert.NoVerifierErr()` 处理致命错误
- **日志**: 详细的 verbose 日志用于调试（`VerboseLog()`）
- **验证器友好**: BPF 程序经过精心设计以通过 BPF 验证器
- **内存安全**: 严格使用 `bpf_probe_read*` helper 读取内核内存

---

## 常见问题 (FAQ)

### Q1: 为什么需要 root 权限？
A: 加载 BPF 程序到内核需要 `CAP_BPF` 或 `CAP_SYS_ADMIN` 能力，通常需要 root 权限。

### Q2: 如何调试 BPF 验证器错误？
A:
1. 启用 verbose 日志：`-v`
2. 查看验证器输出（自动打印）
3. 使用 `bpftool prog load` 手动加载测试
4. 简化 C 表达式或减少跟踪函数数量

### Q3: 内核函数匹配规则？
A:
- 支持精确匹配：`tcp_v4_connect`
- 支持 glob 模式：`tcp_*`, `*_connect`
- 支持带参数类型：`tcp_v4_connect:sk:struct sock *`
- 支持带模式前缀：`(i)tcp_*` 表示指令跟踪

### Q4: 如何过滤特定进程的事件？
A: 使用 `--filter-pid <pid>` 选项。

### Q5: LBR 支持哪些平台？
A: 主要支持 Intel x86_64，需要硬件和内核支持 LBR（Last Branch Record）。

---

## 相关文件清单

### 核心文件（按功能分组）

**BPF 程序管理**
- `bpf_spec.go` - BPF 规格加载
- `bpf_prog.go` - BPF 程序操作
- `bpf_link.go` - BPF 程序挂载
- `bpf_tracing.go` - BPF 跟踪程序
- `bpf_tracing_func.go` - 函数跟踪
- `bpf_tracing_prog.go` - 程序跟踪
- `bpf_tracing_graph.go` - 调用图跟踪
- `bpf_tracing_insn.go` - 指令跟踪
- `bpf_tracepoints.go` - 跟踪点
- `bpf_tracepoints_module.go` - 模块跟踪点
- `bpf_tail_call.go` - 尾调用
- `bpf_feature.go` - 特性检测

**符号与类型解析**
- `kallsyms.go` - 内核符号表
- `kaslr.go` - KASLR 检测
- `kernel_btf.go` - 内核 BTF
- `bpf_btf.go` - BTF 操作
- `addr2line.go` - 地址行号转换
- `addr2line_cache.go` - 地址行号缓存
- `lineinfo.go` - 行信息
- `vmlinux.go` - vmlinux 处理

**函数发现与匹配**
- `kernel_functions.go` - 内核函数发现
- `kernel_functions_match.go` - 函数匹配
- `kernel_functions_max_arg.go` - 最大参数检测
- `bpf_kfuncs.go` - kfunc 处理
- `kernel_tracepoints.go` - 跟踪点发现
- `kernel_sysctl.go` - sysctl 操作

**事件处理**
- `bpfsnoop.go` - 主事件循环
- `bpfsnoop_func.go` - 函数事件
- `bpfsnoop_func_args.go` - 函数参数
- `bpfsnoop_func_stack.go` - 函数栈
- `bpfsnoop_arg.go` - 参数处理
- `bpfsnoop_arg_histogram.go` - 参数直方图
- `bpfsnoop_arg_tdigest.go` - 参数统计摘要
- `bpfsnoop_sess.go` - 会话管理
- `bpfsnoop_insn.go` - 指令事件
- `bpfsnoop_pkt.go` - 包事件
- `bpfsnoop_lbr.go` - LBR 事件
- `bpfsnoop_graph.go` - 调用图事件
- `bpfsnoop_maps.go` - Maps 操作

**输出与格式化**
- `output_arg.go` - 参数输出
- `output_pkt.go` - 包输出
- `dump.go` - 数据转储
- `bytes.go` - 字节处理
- `tty.go` - 终端操作
- `log.go` - 日志

**反汇编**
- `disasm.go` - 反汇编主逻辑
- `bpf_disasm.go` - BPF 反汇编
- `bpf_asm.go` - 汇编工具
- `gapstone.go` - capstone 封装

**函数调用图**
- `func_graph.go` - 调用图
- `func_graph_proto.go` - 调用图原型
- `func_graph_parser.go` - 调用图解析

**过滤**
- `filter_arg.go` - 参数过滤
- `filter_pkt.go` - 包过滤

**其他工具**
- `flags.go` - 命令行标志
- `flags_kfunc.go` - kfunc 标志
- `flags_prog.go` - prog 标志
- `bpfsnoop_config.go` - 配置
- `func_arg.go` - 函数参数
- `func_proto.go` - 函数原型
- `func_insn.go` - 函数指令
- `type_proto.go` - 类型原型
- `lbr_perf_event.go` - LBR perf 事件
- `lbr_perf_event_linux.go` - Linux LBR
- `lbr_perf_event_other.go` - 其他平台 LBR
- `lbr_stack.go` - LBR 栈
- `flamegraph.go` - 火焰图
- `slice.go` - 切片工具
- `time_linux.go` - Linux 时间
- `time_other.go` - 其他平台时间
- `fs.go` - 文件系统
- `error.go` - 错误定义
- `bpf_deny.go` - BPF 拒绝列表
- `bpf_endbr.go` - ENDBR 处理
- `bpf_get_func_arg.go` - 获取函数参数
- `bpf_prog_flag.go` - 程序标志
- `bpf_prog_info.go` - 程序信息
- `bpf_tracing_info.go` - 跟踪信息
- `bpf_read_kernel.go` - 内核读取
- `bpf_read_data.go` - 数据读取

**总计**: 约 90+ 个 Go 文件

---

## 架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        main.go                              │
│  (命令行解析、初始化、信号处理)                                │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   internal/bpfsnoop                         │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ BPF 程序管理  │  │ 符号解析     │  │ 事件处理     │      │
│  │              │  │              │  │              │      │
│  │ • 加载 spec  │  │ • kallsyms   │  │ • ringbuf    │      │
│  │ • 挂载程序   │  │ • BTF        │  │ • 事件分发   │      │
│  │ • 管理 maps  │  │ • addr2line  │  │ • 格式化输出 │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ 过滤与匹配   │  │ 反汇编       │  │ 可视化       │      │
│  │              │  │              │  │              │      │
│  │ • C 表达式   │  │ • gapstone   │  │ • 调用图     │      │
│  │ • pcap-filter│  │ • BPF disasm │  │ • 火焰图     │      │
│  │ • glob 匹配  │  │ • 指令跟踪   │  │ • 直方图     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                    Linux 内核                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ eBPF 子系统   │  │ 跟踪基础设施  │  │ BTF/DWARF    │      │
│  │              │  │              │  │              │      │
│  │ • kprobe     │  │ • fentry     │  │ • /sys/btf   │      │
│  │ • fentry     │  │ • fexit      │  │ • debuginfo  │      │
│  │ • tracepoint │  │ • fgraph     │  │ • kallsyms   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

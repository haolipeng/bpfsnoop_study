# bpfsnoop - AI 上下文文档

> **最后更新**: 2025-12-03 11:12:47
> **项目类型**: eBPF 内核跟踪工具
> **主要语言**: Go (68%), C (30%), Makefiles (2%)

---

## 变更记录 (Changelog)

### 2025-12-03 11:12:47
- 初始化项目 AI 上下文文档
- 建立根级与模块级文档结构
- 生成模块依赖关系图

---

## 项目愿景

bpfsnoop 是一个面向 eBPF 时代的现代化内核函数、内核跟踪点和 BPF 程序跟踪工具。它利用 eBPF 技术提供强大的内核可观测性，支持：

- 内核函数跟踪（kfunc）
- 内核跟踪点（tracepoint）
- BPF 程序跟踪
- 函数调用图分析
- 指令级跟踪
- 网络数据包过滤与分析
- LBR（Last Branch Record）性能事件
- 函数参数与返回值捕获
- 反汇编与调试信息支持

---

## 架构总览

### 核心特性
- **动态跟踪**: 使用 eBPF 实现零侵入式内核函数跟踪
- **多维度分析**: 支持函数调用图、指令执行路径、调用栈、LBR 分析
- **智能过滤**: 基于 C 表达式的参数过滤和 pcap-filter 的网络包过滤
- **符号解析**: 集成 kallsyms、BTF、DWARF 调试信息
- **反汇编支持**: 集成 capstone 反汇编引擎

### 技术栈
- **用户态语言**: Go 1.24+
- **内核态语言**: C（eBPF C）
- **eBPF 库**: cilium/ebpf
- **反汇编**: gapstone (capstone 封装)
- **符号解析**: addr2line, BTF
- **包过滤**: elibpcap (基于 libpcap)
- **构建系统**: Make, bpf2go

---

## 模块结构图

```mermaid
graph TD
    Root["(根) bpfsnoop"] --> Cmd["cmd/"];
    Root --> Internal["internal/"];
    Root --> Bpf["bpf/"];
    Root --> Lib["lib/"];
    Root --> Docs["docs/"];
    Root --> Tests["t/"];

    Cmd --> CmdLocaltest["localtest"];
    Cmd --> CmdXdpcrc["xdpcrc"];

    Internal --> IntBpfsnoop["bpfsnoop"];
    Internal --> IntCc["cc"];
    Internal --> IntAssert["assert"];
    Internal --> IntBtfx["btfx"];
    Internal --> IntBpf["bpf"];

    Bpf --> BpfHeaders["headers/"];

    Lib --> LibCapstone["capstone"];
    Lib --> LibLibbpf["libbpf"];
    Lib --> LibLibpcap["libpcap"];

    click CmdLocaltest "./cmd/localtest/CLAUDE.md" "查看 localtest 模块文档"
    click CmdXdpcrc "./cmd/xdpcrc/CLAUDE.md" "查看 xdpcrc 模块文档"
    click IntBpfsnoop "./internal/bpfsnoop/CLAUDE.md" "查看 bpfsnoop 模块文档"
    click IntCc "./internal/cc/CLAUDE.md" "查看 cc 模块文档"
    click Bpf "./bpf/CLAUDE.md" "查看 bpf 模块文档"
```

---

## 模块索引

| 模块路径 | 职责 | 入口文件 | 测试 |
|---------|------|---------|------|
| `/` (根) | 主程序入口 | `main.go` | ✓ |
| `cmd/localtest/` | 本地集成测试工具 | `main.go` | N/A |
| `cmd/xdpcrc/` | XDP CRC 计算示例工具 | `main.go` | N/A |
| `internal/bpfsnoop/` | 核心 BPF 跟踪逻辑 | `bpfsnoop.go` | ✗ |
| `internal/cc/` | C 表达式编译器（用于参数过滤） | `compiler.go` | ✓ |
| `internal/assert/` | 断言工具库 | `assert.go` | ✗ |
| `internal/btfx/` | BTF 类型扩展 | `types.go` | ✗ |
| `internal/bpf/` | bpf2go 生成代码目录 | (自动生成) | ✗ |
| `bpf/` | eBPF C 程序 | `bpfsnoop.c` | N/A |
| `lib/capstone/` | capstone 反汇编库（git submodule） | - | N/A |
| `lib/libbpf/` | libbpf 库（git submodule） | - | N/A |
| `lib/libpcap/` | libpcap 库（git submodule） | - | N/A |
| `docs/` | 构建文档 | `how_to_build.md` | N/A |
| `t/` | 集成测试用例 | `*.txt` | N/A |

---

## 运行与开发

### 前置依赖
- Go 1.24+
- Clang/LLVM 18+
- Linux 内核 5.10+（推荐 5.15+）
- CMake, autoconf（用于构建依赖库）
- bpftool（用于生成 vmlinux.h）
- root 权限（运行时需要）

### 构建流程
```bash
# 1. 初始化 git 子模块
git submodule update --init --force --recursive

# 2. 构建（自动构建所有依赖）
make

# 3. 可选：构建特定组件
make local_release  # 构建并生成校验和
```

### 构建产物
- `bpfsnoop` - 主程序可执行文件
- `internal/bpf/*_bpfel.o` - eBPF 程序（小端）
- `internal/bpf/*_bpfeb.o` - eBPF 程序（大端）
- `lib/capstone/build/libcapstone.a` - capstone 静态库
- `lib/libpcap/libpcap.a` - libpcap 静态库
- `bpf/headers/vmlinux.h` - 内核类型定义（从 BTF 生成）

### 运行示例
```bash
# 查看帮助
sudo ./bpfsnoop --help

# 跟踪内核函数 tcp_v4_connect
sudo ./bpfsnoop -k tcp_v4_connect

# 跟踪函数并输出调用图
sudo ./bpfsnoop -k tcp_v4_connect -g

# 跟踪网络包（icmp）
sudo ./bpfsnoop -k __netif_receive_skb_core --filter-pkt 'icmp'

# 跟踪 BPF 程序
sudo ./bpfsnoop -p 'id:123'

# 跟踪点跟踪
sudo ./bpfsnoop -t netif_receive_skb
```

### 开发工作流
```bash
# 清理构建产物
make clean

# 运行内部 cc 模块单元测试
make testcc

# 运行集成测试（需要 sudo）
sudo make testlocal
```

---

## 测试策略

### 单元测试
- **模块**: `internal/cc/`
- **位置**: `internal/cc/*_test.go`
- **覆盖**: C 表达式编译器、BTF 操作、内存访问模式
- **运行**: `make testcc`
- **特点**:
  - 使用 Go 标准测试框架
  - 支持 race 检测
  - 生成覆盖率报告

### 集成测试
- **工具**: `cmd/localtest`
- **测试套件**: `t/*.txt`
- **类型**:
  - `cc.txt` - C 表达式编译器测试
  - `kfunc.txt` - 内核函数跟踪测试
  - `tp.txt` - 跟踪点测试
  - `xdp.txt` - XDP 程序测试
  - `fninsn.txt` - 函数指令测试
  - `massive.txt` - 大规模测试
- **运行**: `sudo make testlocal`
- **特点**:
  - 真实内核环境测试
  - 基于 YAML 风格的测试描述文件
  - 支持触发器（trigger）与匹配器（match）
  - 彩色输出与详细日志

### 测试覆盖概览
- ✓ 单元测试：internal/cc 模块
- ✓ 集成测试：所有主要功能
- ✗ 单元测试：internal/bpfsnoop 核心模块（依赖真实内核环境）
- ✗ 性能测试：未发现专门的性能基准测试

---

## 编码规范

### Go 代码规范
- **版本**: Go 1.24+
- **模块路径**: `github.com/bpfsnoop/bpfsnoop`
- **包组织**:
  - `internal/` - 内部实现，不对外暴露
  - `cmd/` - 独立可执行程序
- **导入顺序**: 标准库 → 第三方库 → 本地包
- **错误处理**: 使用 `internal/assert` 进行致命错误断言
- **日志**:
  - `VerboseLog()` - 详细日志（-v 启用）
  - `debugLogIf()` - 调试日志

### eBPF C 代码规范
- **许可证**: GPL-2.0 OR Apache-2.0 双许可
- **头文件**:
  - `vmlinux.h` - 内核类型定义（自动生成）
  - `bpf/*.h` - 项目自定义头文件
  - `lib/libbpf/src` - libbpf helper
- **命名约定**:
  - BPF map: `bpfsnoop_*`
  - 事件类型: `eventType*`
  - 常量: `BPFSNOOP_*`
- **架构支持**: x86_64 (x86), aarch64 (arm64)

### 构建系统规范
- **主 Makefile**: `/Makefile`
- **变量定义**: `makefiles/variables.mk`
- **命令前缀**: `CMD_*`（如 `CMD_CC`, `CMD_GIT`）
- **目录常量**: `DIR_*`（如 `DIR_BPF`, `DIR_BIN`）
- **CGO 配置**: 静态链接 capstone 和 libpcap
- **并行构建**: 使用 `-j $(CPU_CORES)`

---

## AI 使用指引

### 代码理解辅助

1. **eBPF 程序流程**
   - 查看 `bpf/bpfsnoop.c` 了解主 BPF 程序
   - 查看 `bpf/bpfsnoop_*.h` 了解数据结构定义
   - 查看 `internal/bpfsnoop/bpf_*.go` 了解用户态如何加载和操作 BPF 程序

2. **事件处理流程**
   - 入口: `main.go` → `bpfsnoop.Run()`
   - 事件读取: `internal/bpfsnoop/bpfsnoop.go:Run()`
   - 事件类型: `eventTypeFuncEntry`, `eventTypeFuncExit`, `eventTypeInsn`, etc.
   - 输出处理: `internal/bpfsnoop/output_*.go`

3. **C 表达式编译**
   - 编译器入口: `internal/cc/compiler.go`
   - 表达式解析: `internal/cc/expr.go`
   - 生成 BPF 指令: `internal/cc/insn.go`
   - 内存访问模式: `BPF_PROBE_READ`, `BPF_CORE_READ`, `BPF_DIRECT_READ`

### 常见修改场景

1. **添加新的内核函数跟踪支持**
   - 修改: `internal/bpfsnoop/kernel_functions.go`
   - 修改: `internal/bpfsnoop/bpf_tracing_func.go`
   - 可能需要调整 `bpf/bpfsnoop.c` 中的 BPF 程序

2. **扩展 C 表达式语法**
   - 修改: `internal/cc/expr.go` (解析器)
   - 修改: `internal/cc/compiler.go` (代码生成)
   - 添加测试: `internal/cc/*_test.go`
   - 添加集成测试: `t/cc.txt`

3. **添加新的输出格式**
   - 修改: `internal/bpfsnoop/output_*.go`
   - 修改: `internal/bpfsnoop/flags.go` (添加命令行选项)

4. **优化 BPF 程序性能**
   - 修改: `bpf/bpfsnoop.c` 及相关头文件
   - 注意: 需要重新运行 `make` 以重新编译 BPF 程序

### 关键代码路径索引

| 功能 | 关键文件 |
|-----|---------|
| 主程序入口 | `main.go` |
| 命令行解析 | `internal/bpfsnoop/flags.go` |
| BPF 程序加载 | `internal/bpfsnoop/bpf_spec.go`, `bpf_tracing.go` |
| 内核符号解析 | `internal/bpfsnoop/kallsyms.go`, `kernel_btf.go` |
| 事件处理主循环 | `internal/bpfsnoop/bpfsnoop.go:Run()` |
| 反汇编 | `internal/bpfsnoop/disasm.go`, `gapstone.go` |
| C 表达式编译 | `internal/cc/compiler.go` |
| 函数调用图 | `internal/bpfsnoop/func_graph.go`, `bpfsnoop_graph.go` |
| 包过滤 | `internal/bpfsnoop/filter_pkt.go` |
| 参数过滤 | `internal/bpfsnoop/filter_arg.go` |
| LBR 支持 | `internal/bpfsnoop/lbr_*.go` |
| BTF 操作 | `internal/bpfsnoop/bpf_btf.go`, `internal/cc/bpf_btf.go` |

### 调试建议

1. **启用详细日志**
   ```bash
   sudo ./bpfsnoop -v -k <function>
   ```

2. **查看 BPF 验证器日志**
   - 当 BPF 程序加载失败时，Go 代码会打印验证器错误
   - 使用 `internal/assert.NoVerifierErr()` 捕获验证器错误

3. **测试 C 表达式**
   - 使用 `--output-arg` 测试表达式是否正确
   - 使用 `make testcc` 运行编译器单元测试

4. **集成测试单个用例**
   ```bash
   sudo ./localtest --test-file t/cc.txt
   ```

---

## 许可证

- **用户态代码 (Go)**: Apache-2.0
- **内核态代码 (BPF C)**: GPL-2.0 OR Apache-2.0
- **第三方库**:
  - capstone: BSD
  - libbpf: LGPL-2.1 OR BSD-2-Clause
  - libpcap: BSD

---

## 相关资源

- **官方网站**: https://bpfsnoop.com
- **GitHub 仓库**: https://github.com/bpfsnoop/bpfsnoop
- **依赖项目**:
  - cilium/ebpf: https://github.com/cilium/ebpf
  - addr2line: https://github.com/daludaluking/addr2line
  - gapstone: https://github.com/bpfsnoop/gapstone
  - elibpcap: https://github.com/jschwinger233/elibpcap

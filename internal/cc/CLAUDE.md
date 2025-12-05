[根目录](../../CLAUDE.md) > [internal](../) > **cc**

---

# internal/cc 模块文档

> **最后更新**: 2025-12-03 11:12:47
> **模块类型**: C 表达式编译器
> **语言**: Go
> **测试覆盖**: ✅ 单元测试 + 集成测试

---

## 变更记录 (Changelog)

### 2025-12-03 11:12:47
- 初始化模块文档

---

## 模块职责

`internal/cc` 是一个将 C 语言表达式编译为 eBPF 指令的编译器，主要用于：

1. **参数过滤与输出**
   - 将用户提供的 C 表达式（如 `prog->type == BPF_PROG_TYPE_TRACING`）编译为 eBPF 指令
   - 在内核态直接求值表达式，避免将大量数据传递到用户态

2. **内存访问抽象**
   - 支持多种内存读取模式：
     - `BPF_PROBE_READ`: 安全的内核内存读取
     - `BPF_CORE_READ`: CO-RE（Compile Once - Run Everywhere）读取
     - `BPF_DIRECT_READ`: 直接读取（用于特定场景）
   - 自动处理指针解引用、结构体字段访问

3. **类型感知编译**
   - 基于 BTF（BPF Type Format）理解 C 类型
   - 支持指针、结构体、联合、数组、typedef
   - 自动推导表达式类型

4. **内置函数支持**
   - `buf()`: 读取内存缓冲区
   - `pkt()`: 解析网络包
   - `ip42()`: 提取 IPv4 地址对
   - `*()`: 指针解引用
   - `sizeof()`: 获取类型大小
   - 算术、逻辑、位运算符

---

## 入口与启动

### 主要入口函数

```go
// CompileExpr - 编译 C 表达式为 eBPF 指令
func CompileExpr(opts CompileExprOptions) (CompiledExpr, error)

// CompileExprOptions - 编译选项
type CompileExprOptions struct {
    Expr           string             // C 表达式
    Params         []Param            // 表达式参数（变量）
    Spec           *btf.Spec          // BPF 程序的 BTF 规格
    Kernel         *btf.Spec          // 内核 BTF 规格
    LabelExit      string             // 退出标签
    ReservedStack  int                // 保留栈空间
    MemoryReadMode MemoryReadMode     // 内存读取模式
}

// CompiledExpr - 编译结果
type CompiledExpr struct {
    Instructions asm.Instructions   // 生成的 eBPF 指令
    ResultType   btf.Type           // 表达式结果类型
    ResultReg    asm.Register       // 结果寄存器
}
```

### 使用示例

```go
// 编译简单表达式
compiled, err := cc.CompileExpr(cc.CompileExprOptions{
    Expr: "prog->type",
    Params: []cc.Param{
        {Name: "prog", Type: btf.Pointer{Target: progType}},
    },
    Spec:      bpfSpec,
    Kernel:    kernelSpec,
    LabelExit: "exit",
})

// 编译过滤条件
compiled, err := cc.CompileExpr(cc.CompileExprOptions{
    Expr: "prog->type == BPF_PROG_TYPE_TRACING && prog->aux != NULL",
    Params: []cc.Param{
        {Name: "prog", Type: btf.Pointer{Target: progType}},
    },
    Spec:      bpfSpec,
    Kernel:    kernelSpec,
    LabelExit: "exit",
})
```

---

## 对外接口

### 核心类型

```go
// Param - 表达式参数（输入变量）
type Param struct {
    Name string      // 参数名（如 "prog", "skb"）
    Type btf.Type    // 参数类型
}

// MemoryReadMode - 内存读取模式
type MemoryReadMode int

const (
    MemoryReadModeProbe  MemoryReadMode = iota  // bpf_probe_read
    MemoryReadModeCore                          // bpf_core_read
    MemoryReadModeDirect                        // 直接读取
)

// ExprType - 表达式节点类型
type ExprType int

const (
    ExprTypeUnknown ExprType = iota
    ExprTypeIdent          // 标识符（变量）
    ExprTypeNumber         // 数字常量
    ExprTypeString         // 字符串常量
    ExprTypeUnaryOp        // 一元运算符
    ExprTypeBinaryOp       // 二元运算符
    ExprTypeMemberAccess   // 成员访问（.）
    ExprTypePtrAccess      // 指针访问（->）
    ExprTypeDeref          // 指针解引用（*）
    ExprTypeAddrOf         // 取地址（&）
    ExprTypeArrayIndex     // 数组索引（[]）
    ExprTypeFuncCall       // 函数调用
)
```

### 关键函数

```go
// 编译表达式
func CompileExpr(opts CompileExprOptions) (CompiledExpr, error)

// 解析表达式（内部）
func parseExpr(expr string) (*exprNode, error)

// 求值表达式（内部）
func (c *compiler) eval(node *exprNode) (Register, btf.Type, error)

// BTF 工具函数
func ReadBTFType(typ btf.Type, offset int) (btf.Type, error)
func ResolveBTFType(spec *btf.Spec, typ btf.Type) (btf.Type, error)
```

---

## 关键依赖与配置

### 外部依赖

```go
import (
    "github.com/cilium/ebpf/asm"    // eBPF 汇编
    "github.com/cilium/ebpf/btf"    // BTF 类型
    "rsc.io/c2go"                   // C 表达式解析（部分借鉴）
)
```

### 内部依赖

- 无（纯工具库，不依赖其他 internal 包）

### 配置

无配置文件，所有行为由 `CompileExprOptions` 控制。

---

## 数据模型

### 表达式抽象语法树（AST）

```go
type exprNode struct {
    typ      ExprType     // 节点类型
    value    interface{}  // 节点值（如数字、字符串、运算符）
    left     *exprNode    // 左子节点
    right    *exprNode    // 右子节点
    children []*exprNode  // 子节点列表（用于函数调用）
}
```

### 寄存器分配

```go
type RegisterAllocator interface {
    Alloc() (asm.Register, error)       // 分配寄存器
    Free(asm.Register)                  // 释放寄存器
    IsAllocated(asm.Register) bool      // 检查是否已分配
}

// 可用寄存器：R6, R7, R8, R9
// R0-R5: eBPF 调用约定保留
// R10: 栈指针（不可用）
```

### 内存布局

```
高地址
┌───────────────┐
│  用户保留栈    │  (ReservedStack)
├───────────────┤
│  临时变量栈    │  (动态分配)
├───────────────┤
│  寄存器溢出    │  (寄存器不足时)
└───────────────┘
低地址 (R10)
```

---

## 支持的语法

### 运算符

| 类别 | 运算符 | 示例 |
|-----|--------|------|
| 算术 | `+`, `-`, `*`, `/`, `%` | `a + b`, `x * 2` |
| 比较 | `==`, `!=`, `<`, `>`, `<=`, `>=` | `x == 0`, `y > 10` |
| 逻辑 | `&&`, `||`, `!` | `a && b`, `!flag` |
| 位运算 | `&`, `|`, `^`, `~`, `<<`, `>>` | `x & 0xFF`, `y << 3` |
| 成员访问 | `.`, `->` | `st.field`, `ptr->member` |
| 指针 | `*`, `&` | `*ptr`, `&var` |
| 数组 | `[]` | `arr[i]` |

### 内置函数

```c
// buf(addr, size) - 读取内存缓冲区（原始字节）
buf(skb->head, 64)

// buf(addr, size, max) - 限制最大读取长度
buf(skb->cb, 4, 48)

// pkt(addr, size) - 解析网络包（解析为 tuple）
pkt(skb->head + skb->mac_header, 34)

// ip42(addr, offset) - 提取 IPv4 地址对（源 IP + 目标 IP）
ip42(skb->head + skb->network_header, 12)

// sizeof(type) - 获取类型大小
sizeof(struct sk_buff)
```

### 类型支持

- ✅ 基础类型：`int`, `long`, `unsigned`, `char`, `short`
- ✅ 指针类型：`struct sock *`, `void *`
- ✅ 结构体：`struct sk_buff`, `union bpf_attr`
- ✅ 数组：`int arr[10]`, `char buf[]`
- ✅ Typedef：自定义类型别名
- ✅ Const/Volatile：类型修饰符
- ❌ 函数指针：不支持
- ❌ 复杂宏：不支持（只能使用 BTF 中定义的常量）

---

## 测试与质量

### 单元测试

位置: `internal/cc/*_test.go`

**测试文件列表**:
- `bpf_btf_test.go` - BTF 操作测试
- `bpf_core_read_test.go` - CO-RE 读取测试
- `bpf_probe_read_test.go` - probe_read 测试
- `bpf_direct_read_test.go` - 直接读取测试
- `compiler_test.go` - 编译器核心测试
- `eval_test.go` - 表达式求值测试
- `expr_test.go` - 表达式解析测试
- `expr_func_test.go` - 内置函数测试
- `memory_access_test.go` - 内存访问测试
- `number_test.go` - 数字处理测试
- `register_test.go` - 寄存器分配测试
- `variable_test.go` - 变量处理测试

**运行测试**:
```bash
make testcc
```

### 集成测试

位置: `t/cc.txt`

包含真实场景测试：
- 指针解引用
- 结构体字段访问
- 网络包解析
- 缓冲区读取
- 过滤条件

**运行集成测试**:
```bash
sudo ./localtest --test-file t/cc.txt
```

### 覆盖率

- 单元测试覆盖率：通过 `make testcc` 查看
- 集成测试覆盖：所有主要功能

---

## 常见问题 (FAQ)

### Q1: 支持哪些 C 语法？
A: 支持表达式级别的 C 语法（不支持语句、控制流）。包括：
- 算术、逻辑、位运算
- 指针、结构体、数组操作
- 内置函数调用
- 不支持：函数定义、循环、条件语句、宏展开

### Q2: 如何处理未定义的标识符？
A: 编译器会尝试从内核 BTF 中查找常量（如 `BPF_PROG_TYPE_TRACING`）。如果找不到，会返回编译错误。

### Q3: 内存读取模式如何选择？
A:
- `BPF_PROBE_READ`: 默认模式，最安全，适合大多数场景
- `BPF_CORE_READ`: 需要 CO-RE 支持，适合跨内核版本移植
- `BPF_DIRECT_READ`: 仅用于可直接访问的内存（如 BPF 程序参数）

### Q4: 为什么不支持函数指针？
A: eBPF 验证器限制间接调用，且函数指针在内核态语义复杂，暂不支持。

### Q5: 如何调试表达式编译错误？
A:
1. 检查 BTF 类型是否正确：使用 `bpftool btf dump`
2. 简化表达式：逐步验证每个部分
3. 查看生成的 eBPF 指令：使用 `-v` 详细日志
4. 运行单元测试：`make testcc`

---

## 相关文件清单

### 核心文件

| 文件 | 职责 |
|------|------|
| `compiler.go` | 编译器主逻辑 |
| `expr.go` | 表达式解析器 |
| `expr_func.go` | 内置函数实现 |
| `eval.go` | 表达式求值器 |
| `insn.go` | eBPF 指令生成工具 |
| `number.go` | 数字处理 |
| `error.go` | 错误定义 |

### 内存访问

| 文件 | 职责 |
|------|------|
| `bpf_probe_read.go` | bpf_probe_read 实现 |
| `bpf_core_read.go` | bpf_core_read 实现 |
| `bpf_direct_read.go` | 直接读取实现 |

### BTF 操作

| 文件 | 职责 |
|------|------|
| `bpf_btf.go` | BTF 类型工具 |

### 测试文件

| 文件 | 职责 |
|------|------|
| `*_test.go` | 对应模块的单元测试 |

**总计**: 19 个 Go 文件（包含测试）

---

## 架构设计

### 编译流程

```
C 表达式字符串
    ↓
[词法分析] (parseExpr)
    ↓
抽象语法树 (exprNode)
    ↓
[类型检查与推导]
    ↓
[寄存器分配]
    ↓
[指令生成] (eval)
    ↓
eBPF 指令序列 (asm.Instructions)
```

### 示例：编译 `prog->type`

```
输入: "prog->type"
参数: prog (struct bpf_prog *)

1. 解析:
   exprNode{
       typ: ExprTypePtrAccess,
       left: exprNode{typ: ExprTypeIdent, value: "prog"},
       right: exprNode{typ: ExprTypeIdent, value: "type"},
   }

2. 求值:
   - 查找 "prog" 参数 → R1 (struct bpf_prog *)
   - 查找 BTF 类型 "struct bpf_prog"
   - 查找字段 "type" → offset=0, size=4
   - 生成指令:
     mov r6, r1              # 将 prog 指针移到 R6
     add r6, 0               # 加字段偏移（0）
     ldx [r6+0], r6, 4       # 读取 4 字节（int）

3. 输出:
   Instructions: [mov, add, ldx]
   ResultType: int
   ResultReg: R6
```

### 内存读取策略

```
┌─────────────────────────────────────────────────────────┐
│  需要读取内核内存？                                        │
└─────────────┬───────────────────────────────────────────┘
              │
              ▼
       ┌──────┴──────┐
       │   直接访问？  │ (BPF 程序参数、栈变量)
       └──────┬──────┘
              │ NO
              ▼
       ┌──────┴──────┐
       │  支持 CO-RE？ │
       └──────┬──────┘
              │
         ┌────┴────┐
         │ YES     │ NO
         ▼         ▼
   bpf_core_read   bpf_probe_read
```

---

## 扩展指南

### 添加新的内置函数

1. 在 `expr_func.go` 中添加函数实现：
   ```go
   func (c *compiler) compileFuncMyFunc(args []*exprNode) (Register, btf.Type, error) {
       // 1. 求值参数
       // 2. 生成 eBPF 指令
       // 3. 返回结果寄存器和类型
   }
   ```

2. 在 `compiler.go` 中注册函数：
   ```go
   case "myfunc":
       return c.compileFuncMyFunc(node.children)
   ```

3. 添加单元测试到 `expr_func_test.go`

4. 添加集成测试到 `t/cc.txt`

### 支持新的运算符

1. 在 `expr.go` 中更新解析器
2. 在 `eval.go` 中添加求值逻辑
3. 在 `insn.go` 中添加指令生成工具
4. 添加测试

### 优化建议

- **寄存器复用**: 及时释放不再使用的寄存器
- **常量折叠**: 编译时求值常量表达式
- **死代码消除**: 移除无效的指令
- **指令合并**: 合并连续的加法/移位等操作

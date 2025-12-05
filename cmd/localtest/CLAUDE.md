[根目录](../../CLAUDE.md) > [cmd](../) > **localtest**

---

# cmd/localtest 模块文档

> **最后更新**: 2025-12-03 11:12:47
> **模块类型**: 集成测试工具
> **语言**: Go
> **用途**: 本地集成测试

---

## 变更记录 (Changelog)

### 2025-12-03 11:12:47
- 初始化模块文档

---

## 模块职责

`cmd/localtest` 是 bpfsnoop 项目的集成测试工具，负责：

1. **测试用例管理**
   - 解析 YAML 风格的测试定义文件（`t/*.txt`）
   - 支持单个测试文件或整个测试目录
   - 支持测试标签（tag）过滤

2. **测试执行**
   - 执行 bpfsnoop 命令
   - 触发测试事件（trigger）
   - 验证输出匹配（match）
   - 超时控制

3. **结果报告**
   - 彩色输出（通过/失败）
   - 详细错误信息
   - 测试统计（通过/失败/跳过）
   - 执行时间报告

4. **环境管理**
   - 自动清理进程
   - 临时文件管理
   - 错误恢复

---

## 入口与启动

### 命令行用法

```bash
# 运行所有测试
sudo ./localtest --test-dir ./t

# 运行单个测试文件
sudo ./localtest --test-file ./t/cc.txt

# 过滤特定标签
sudo ./localtest --test-dir ./t --filter-tag cc,pkt

# 查看帮助
./localtest --help
```

### 命令行参数

```go
type flags struct {
    testDir    string   // 测试目录（如 ./t）
    testFile   string   // 单个测试文件
    filterTag  []string // 标签过滤
    verbose    bool     // 详细输出
}
```

---

## 对外接口

### 测试定义格式

测试文件使用 YAML 风格的格式（扩展名 `.txt`）：

```yaml
# 测试名称
name: cc::ptr-deref

# 标签（用于过滤）
tag: cc,ptr-deref,xdp

# bpfsnoop 命令参数
test: -k dev_xdp_install --output-arg '*prog' --output-arg '*prog->type'

# 期望输出中包含的字符串
match: "type": BPF_PROG_TYPE_XDP

# 触发测试的命令
trigger: ./xdpcrc -d lo

---

# 下一个测试（使用 --- 分隔）
name: cc::*skb
tag: cc,ptr-deref,pkt,tp
test: -t netif_receive_skb --filter-pkt 'host 127.0.0.1 and icmp'
match: "cb":
trigger: ping -c 1 -s 64 127.0.0.1
```

### 测试定义字段

| 字段 | 必需 | 说明 | 示例 |
|-----|------|------|------|
| `name` | ✓ | 测试名称（唯一标识） | `cc::ptr-deref` |
| `tag` | ✓ | 标签（逗号分隔） | `cc,xdp,ptr-deref` |
| `test` | ✓ | bpfsnoop 参数 | `-k tcp_connect` |
| `match` | ✓ | 期望输出字符串 | `"type": 1` |
| `trigger` | ✓ | 触发命令 | `ping -c 1 127.0.0.1` |

---

## 关键依赖与配置

### 外部依赖

```go
import (
    "os/exec"         // 执行外部命令
    "time"            // 超时控制
    "strings"         // 字符串处理
    "path/filepath"   // 路径处理
)
```

### 内部依赖

- `internal/assert` - 断言工具

### 测试环境要求

- **root 权限**: 运行 bpfsnoop 需要
- **网络接口**: lo（loopback）必须启用
- **外部工具**:
  - `xdpcrc`: XDP 测试工具（由 bpfsnoop 构建）
  - `ping`: ICMP 测试
  - `ip`: 网络配置

---

## 数据模型

### 测试用例结构

```go
type testCase struct {
    name    string      // 测试名称
    tags    []string    // 标签列表
    test    string      // bpfsnoop 参数
    match   string      // 期望匹配字符串
    trigger string      // 触发命令
}
```

### 测试结果

```go
type testResult struct {
    passed  bool        // 是否通过
    skipped bool        // 是否跳过
    output  string      // 实际输出
    error   error       // 错误信息
    duration time.Duration  // 执行时间
}
```

---

## 测试与质量

### 测试套件

| 文件 | 测试数量估算 | 覆盖功能 |
|------|------------|---------|
| `t/cc.txt` | ~20 | C 表达式编译器 |
| `t/kfunc.txt` | ~15 | 内核函数跟踪 |
| `t/tp.txt` | ~10 | 跟踪点 |
| `t/xdp.txt` | ~5 | XDP 程序跟踪 |
| `t/fninsn.txt` | ~5 | 函数指令跟踪 |
| `t/massive.txt` | ~5 | 大规模测试 |

**总计**: 约 60+ 个集成测试用例

### 运行测试

```bash
# 完整测试套件
sudo make testlocal

# 或直接运行
sudo ./localtest --test-dir ./t

# 单个测试文件
sudo ./localtest --test-file t/cc.txt

# 过滤标签
sudo ./localtest --test-dir ./t --filter-tag cc
```

### 输出示例

```
[INFO] Testing file: t/cc.txt
[RUN] cc::ptr-deref
  Command: bpfsnoop -k dev_xdp_install --output-arg '*prog'
  Trigger: ./xdpcrc -d lo
  [PASS] cc::ptr-deref (1.23s)

[RUN] cc::*skb
  Command: bpfsnoop -t netif_receive_skb --filter-pkt 'host 127.0.0.1'
  Trigger: ping -c 1 127.0.0.1
  [PASS] cc::*skb (0.87s)

=== ALL TESTS PASSED ===
Total: 20, Passed: 20, Failed: 0, Skipped: 0
Time: 25.6s
```

---

## 常见问题 (FAQ)

### Q1: 为什么需要 root 权限？
A: bpfsnoop 需要加载 BPF 程序到内核，必须有 root 权限或 `CAP_BPF` 能力。

### Q2: 测试超时如何设置？
A: 默认每个测试 30 秒超时（硬编码）。可以修改 `test.go` 中的超时常量。

### Q3: 如何调试失败的测试？
A:
1. 运行单个测试：`sudo ./localtest --test-file t/cc.txt`
2. 启用详细输出：`--verbose`
3. 手动运行 bpfsnoop 命令（从测试定义中复制）
4. 检查触发命令是否正确执行

### Q4: 如何添加新的测试用例？
A:
1. 选择或创建测试文件（如 `t/myfeature.txt`）
2. 按格式编写测试定义
3. 确保触发命令可靠（如使用 loopback 网络）
4. 运行测试验证

### Q5: 测试标签的作用？
A: 标签用于：
- 组织测试（按功能分类）
- 过滤测试（只运行特定类型）
- 文档说明（说明测试覆盖的功能）

---

## 相关文件清单

### 核心文件

| 文件 | 行数估算 | 职责 |
|------|---------|------|
| `main.go` | ~80 | 主入口、参数解析 |
| `test.go` | ~250 | 测试执行核心逻辑 |
| `file.go` | ~120 | 测试文件解析 |
| `command.go` | ~100 | 命令执行封装 |
| `flag.go` | ~60 | 命令行标志定义 |
| `log.go` | ~80 | 日志输出 |
| `color.go` | ~40 | 彩色输出工具 |

**总计**: 7 个 Go 文件，约 730 行代码

---

## 架构设计

### 测试执行流程

```
解析命令行参数
    ↓
扫描测试文件/目录
    ↓
解析测试定义（YAML 风格）
    ↓
应用标签过滤
    ↓
对每个测试用例：
  ├─ 启动 bpfsnoop 进程
  ├─ 等待 bpfsnoop 就绪
  ├─ 执行触发命令（trigger）
  ├─ 收集 bpfsnoop 输出
  ├─ 检查输出是否包含期望字符串（match）
  ├─ 记录结果（pass/fail）
  └─ 清理进程
    ↓
汇总统计
    ↓
输出报告
```

### 进程管理

```
┌──────────────────────────────────────┐
│  localtest 进程                       │
│  ┌────────────────────────────────┐  │
│  │ 测试循环                        │  │
│  │  ┌──────────────────────────┐  │  │
│  │  │ bpfsnoop 子进程           │  │  │
│  │  │  (stdout → pipe)         │  │  │
│  │  └──────────────────────────┘  │  │
│  │  ┌──────────────────────────┐  │  │
│  │  │ trigger 子进程            │  │  │
│  │  │  (如 ping, xdpcrc)       │  │  │
│  │  └──────────────────────────┘  │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
```

### 错误处理

```go
// 测试失败不中断
for _, tc := range testCases {
    result := runTest(tc)
    if !result.passed {
        logError("Test failed: %s", tc.name)
        // 继续下一个测试
        continue
    }
}

// 最终根据失败数量决定退出码
if failedCount > 0 {
    os.Exit(1)
}
```

---

## 扩展指南

### 添加新的测试文件

1. 在 `t/` 目录创建 `.txt` 文件
2. 按格式编写测试用例
3. 运行 `sudo ./localtest --test-file t/newfile.txt` 验证

### 添加新的触发器类型

某些测试可能需要特殊的触发逻辑（如等待文件创建）：

1. 修改 `command.go` 添加触发器类型识别
2. 在 `test.go` 中添加对应的执行逻辑

### 改进输出格式

可以添加：
- JUnit XML 输出（用于 CI/CD）
- JSON 格式报告
- 覆盖率统计

示例：
```go
// 在 test.go 中添加
type reporter interface {
    ReportStart(tc testCase)
    ReportResult(tc testCase, result testResult)
    ReportSummary(stats testStats)
}
```

---

## 最佳实践

### 编写可靠的测试

1. **使用 loopback 网络**
   ```yaml
   trigger: ping -c 1 127.0.0.1  # 不依赖外部网络
   ```

2. **避免竞态条件**
   ```yaml
   # 不好：bpfsnoop 可能还没准备好
   trigger: ping -c 1 127.0.0.1

   # 好：等待 bpfsnoop 就绪（localtest 自动处理）
   ```

3. **精确的匹配字符串**
   ```yaml
   # 不好：可能误匹配
   match: type

   # 好：更具体的匹配
   match: "type": BPF_PROG_TYPE_XDP
   ```

4. **清理资源**
   - localtest 自动清理子进程
   - 确保触发命令不会遗留后台进程

### 组织测试

按功能分组：
- `cc.txt` - C 编译器相关
- `kfunc.txt` - 内核函数跟踪
- `tp.txt` - 跟踪点
- `xdp.txt` - XDP 相关
- `integration.txt` - 综合测试

### 标签命名规范

- 功能标签：`cc`, `kfunc`, `tp`, `xdp`, `pkt`
- 特性标签：`ptr-deref`, `struct-access`, `filter`
- 平台标签：`x86`, `arm64`（如需要）

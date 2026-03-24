# NtKexec 架构设计 v4

> 参考来源：
> - WinKexec (2008, stump/winkexec) — 骨架
> - Linux kexec_core.c / machine_kexec_64.c — 关键机制借鉴
>
> 代码融合来源：
> - ObMaster — RTCore64 内核 R/W 后端、EPROCESS walker
> - DKTM — BCD 操作、WinPE trampoline
> - cygctl — Go CLI 框架、SYSTEM/TrustedInstaller token
> - WST (Windows Subsystem for TTY) — 终端前端、IPC 控制层

---

## 从 Linux kexec 学到的关键改进

| 机制 | WinKexec 做法 | Linux kexec 做法 | NtKexec 采用 |
|------|--------------|-----------------|-------------|
| 内核内存布局 | bootcode 里实时 reassemble 散页 | segments 模型：预先指定每段的目标物理地址 | **segments 模型**，用户态预写连续物理内存 |
| 多 CPU 停止 | fork-bomb（PsCreateSystemThread + IRQL + HLT）| IPI INIT 信号让 AP 进入 wait-for-SIPI | **INIT IPI 广播**（via LAPIC，RTCore64 写 ICR）|
| 完整性验证 | 无 | Purgatory（跳转前跑 SHA256 校验）| **Purgatory 阶段**（bootcode 里先校验再跳）|
| 设备静默 | 无，直接跳 | `device_shutdown()` + `syscore_shutdown()` | **借助 Windows 自身关机流程**：hook 在 HalReturnToFirmware，让 Windows 先完成设备关机再接管 |
| 进度标记 | 无 | `kexec_in_progress = true` | **UEFI 变量哨兵**（见守护机制）|

---

## 完整执行链

### Phase 0：预检（Preflight）

```
ntkexec load <bzImage> [--initrd <path>] [--cmdline "..."]

├─ 打开 RTCore64
├─ SHA256 校验 bzImage / initrd
├─ NtQuerySystemInformation(SystemFirmwareTableInformation)
│    获取 EFI 内存图（替代 BIOS int 0x15 e820）
├─ 找空闲连续物理内存（扫描 EFI 内存图中 EfiConventionalMemory 区域）
├─ RTCore64 写入物理内存：
│    [0x00008000]  bootcode flat binary（NtKexec x64 版）
│    [0x00009000]  purgatory（SHA256 验证器 + 跳转 stub）
│    [target_phys] kernel image（连续，按 segments 模型放好）
│    [target_phys + kernel_size + align] initrd
│    bootinfo struct（size / SHA256 / 物理地址 / cmdline）
├─ 回读校验（验证写入无误）
└─ 保存加载状态到状态文件
```

### Phase 1：守护机制启动（Guardian Arm）

```
ntkexec execute

├─ [Layer 2] 通过 RTCore64 编程 LAPIC Timer（NMI delivery mode，超时 30 秒）
│    超时时 NMI 触发 → 守护 handler（预注入）恢复原始 IAT，正常 Windows 重启
├─ [Layer 3] 写 UEFI 变量 "NtKexecAttempt=1"（via SetFirmwareEnvironmentVariable）
└─ 继续 Phase 2
```

### Phase 2：IAT Hook + 触发

```
├─ ZwQuerySystemInformation(SystemModuleInformation=11) 找 ntoskrnl 基址
├─ 解析 ntoskrnl PE → 定位 IAT → 找 HalReturnToFirmware 条目
├─ RTCore64：MmGetPhysicalAddress(IAT 条目 VA) → 得到物理地址
├─ RTCore64：物理地址写入 → IAT 条目 = purgatory 入口（0x00009000）
│    （而非直接指向 bootcode，加一层 purgatory 完整性校验）
└─ NtShutdownSystem(ShutdownReboot)
     └─ Windows 正常关机流程（设备静默、DMA 停止）
     └─ 最终调用 HalReturnToFirmware(HalRebootRoutine)
     └─ 被 patch 的 IAT → purgatory → 校验通过 → bootcode
```

### Phase 3：Purgatory（0x00009000，64-bit）

```
Linux kexec 的 purgatory 思路：跳转前最后一道防线

├─ SHA256 重新校验 kernel image（对比 bootinfo 里记录的 hash）
├─ SHA256 校验 initrd
├─ 校验通过 → JMP bootcode（0x00008000）
└─ 校验失败 → [守护路径]
     ├─ 恢复原始 IAT 条目（bootinfo 里备份了原始值）
     └─ HalReturnToFirmware(HalRebootRoutine) → 正常重启 Windows
```

### Phase 4：Bootcode（0x00008000，x64 重写版）

```
参考 WinKexec bootcode.asm，改写为 x64 long mode 开始：

├─ [多 CPU 停止] 通过 LAPIC ICR 广播 INIT IPI → 所有 AP 进 wait-for-SIPI
│    比 WinKexec fork-bomb 更干净可靠
├─ CLI（关中断）
├─ 关 long mode：CR0.PG=0 → CR4.PAE=0 → EFER.LME=0
├─ 降回 32-bit protected mode（参考 WinKexec protToReal 链路）
├─ 屏蔽 8259 PIC + 关 LAPIC
├─ 设置 Linux x64 boot protocol 所需寄存器/内存布局
│    （kernel 已连续放好，无需 reassemble，比 WinKexec 省掉最复杂一步）
└─ JMP Linux startup_32（或 startup_64，取决于 EFI handoff 模式）
```

---

## 守护机制（三层）

```
                    ┌─────────────────────────────────────┐
                    │         Guardian（守护）             │
                    ├─────────────────────────────────────┤
Layer 1  预检       │ Phase 0：SHA256 校验 + 回读验证      │
         Preflight  │ 出错 → load 阶段直接返回错误，不继续  │
                    ├─────────────────────────────────────┤
Layer 2  APIC NMI   │ execute 开始：LAPIC Timer NMI 30s   │
         Watchdog   │ 超时 → NMI handler 恢复 IAT          │
                    │       → 正常 Windows 重启            │
                    │ 成功 → 新内核启动后应 disarm timer   │
                    ├─────────────────────────────────────┤
Layer 3  UEFI 哨兵  │ execute 开始：写 UEFI 变量            │
         Sentinel   │   NtKexecAttempt = 1                 │
                    │ 新内核启动后应清除此变量              │
                    │ 若 Windows 重启后仍存在 = kexec 失败  │
                    │   → 弹出错误报告 + 收集诊断信息       │
                    └─────────────────────────────────────┘
```

**Layer 2 APIC NMI Watchdog 详解**：

NMI 在 CLI 之后仍可触发（Non-Maskable = 关中断也拦不住），这是关键优势。

```
execute 开始时（通过 RTCore64）：
  1. 读 APIC base（IA32_APIC_BASE MSR 物理地址）
  2. 写 APIC LVT Timer 寄存器：
       - Delivery Mode = NMI（100b）
       - 设置初始计数 = 30s × APIC 频率
  3. 在物理内存某处预注入 NMI handler：
       - 恢复原始 IAT 条目（从 bootinfo 备份）
       - IRET 回 Windows NMI dispatcher

如果 kexec 成功：
  新 Linux 内核初始化时会重置 APIC，自动 disarm
如果 kexec 失败/卡住：
  30 秒后 NMI 触发 → handler 恢复 IAT → Windows 照常重启
```

---

## 项目结构

```
NtKexec/
├── src/
│   ├── driver/          ← ObMaster
│   │   ├── IDriverBackend.h
│   │   ├── RTCore64Backend.h/.cpp
│   │   └── kutil.h/.cpp
│   ├── loader/
│   │   ├── efi_mmap.h/.cpp       EFI 内存图
│   │   ├── phys_write.h/.cpp     物理内存写入（segments）
│   │   └── iat_hook.h/.cpp       ntoskrnl IAT patch
│   ├── guardian/
│   │   ├── preflight.h/.cpp      Layer 1：SHA256 预检
│   │   ├── watchdog.h/.cpp       Layer 2：LAPIC NMI timer
│   │   └── sentinel.h/.cpp       Layer 3：UEFI 变量哨兵
│   ├── boot/
│   │   ├── bootinfo.h            共享 struct
│   │   ├── purgatory.asm         SHA256 校验 + 跳转（64-bit）
│   │   └── bootcode.asm          x64→32-bit→Linux 跳转
│   ├── transition/
│   │   ├── winpe.h/.cpp          ← DKTM，降级路径
│   │   └── bcd_writer.h/.cpp     ← DKTM
│   └── cli/
│       └── main.go               ← cygctl 风格
├── build/
│   └── build.bat
├── docs/
│   └── arch.md
└── test/
```

---

## Windows → Windows Direct 模式（新增）

> 参考：Quibble（maharmstone/quibble）— 开源 Windows bootloader，完整实现 LOADER_PARAMETER_BLOCK 构建
> 核心洞察：**跳过 winload，直接构建 LOADER_PARAMETER_BLOCK 跳 ntoskrnl**

### 关键洞察

winload.efi 的工作：读磁盘 → 构建 `LOADER_PARAMETER_BLOCK` → 跳 ntoskrnl。

我们有 RTCore64 可以直接从运行中的内核读这些信息，**自己构建 `LOADER_PARAMETER_BLOCK` 跳 ntoskrnl，完全绕开 winload.efi**，也绕开 winload 的 Secure Boot / integrity check。

```
传统路径：UEFI → bootmgr → winload.efi → [构建 LOADER_PARAMETER_BLOCK] → ntoskrnl
NtKexec：               RTCore64 直接构建 LOADER_PARAMETER_BLOCK          → ntoskrnl
```

### LOADER_PARAMETER_BLOCK_WIN10（x64，来自 Quibble win.h，已验证偏移）

```c
// sizeof = 0x160
+0x00  OsMajorVersion              = 10
+0x04  OsMinorVersion              = 0
+0x08  Size                        = sizeof(struct)
+0x0c  OsLoaderSecurityVersion
+0x10  LoadOrderListHead           ← 已加载模块链表（ntoskrnl、hal、drivers）
+0x20  MemoryDescriptorListHead    ← EFI 内存图
+0x30  BootDriverListHead          ← boot-start 驱动
+0x40  EarlyLaunchListHead
+0x50  CoreDriverListHead
+0x60  CoreExtensionsDriverListHead
+0x70  TpmCoreDriverListHead
+0x80  KernelStack                 ← bootstrap 栈（bootcode 里分配）
+0x88  Prcb                        ← bootstrap PRCB（bootcode 里分配）
+0x90  Process                     ← bootstrap EPROCESS
+0x98  Thread                      ← bootstrap ETHREAD
+0xa0  KernelStackSize
+0xa4  RegistryLength
+0xa8  RegistryBase                ← SYSTEM hive 加载到物理内存
+0xb0  ConfigurationRoot
+0xb8  ArcBootDeviceName
+0xc0  ArcHalDeviceName
+0xc8  NtBootPathName              = "\Windows\"
+0xd0  NtHalPathName               = "hal.dll"
+0xd8  LoadOptions                 ← boot options 字符串
+0xe0  NlsData                     ← NLS 文件
+0xe8  ArcDiskInformation
+0xf0  Extension                   ← LOADER_PARAMETER_EXTENSION
+0xf8  u.I386
+0x108 FirmwareInformation         ← EFI 系统表、EFI Runtime Services VA
+0x148 OsBootstatPathName
+0x150 ArcOSDataDeviceName
+0x158 ArcWindowsSysPartName
```

### 各字段捕获来源

| 字段 | 来源 | 方法 |
|------|------|------|
| `LoadOrderListHead` | 运行中内核 | RTCore64 读 `PsLoadedModuleList`（导出符号），直接复用当前链表 |
| `MemoryDescriptorListHead` | EFI 内存图 | `NtQuerySystemInformation(SystemFirmwareTableInformation)` |
| `BootDriverListHead` | 注册表 | `HKLM\SYSTEM\CurrentControlSet\Services`（Start=0 的驱动）|
| `RegistryBase` / `RegistryLength` | 磁盘 | 读 `C:\Windows\System32\config\SYSTEM` hive 写入物理内存 |
| `FirmwareInformation` | 运行中内核 | RTCore64 读 `EfiSystemTable` 全局变量 + EFI Runtime Services VA |
| `NtBootPathName` | 已知值 | `"\Windows\"` |
| `LoadOptions` | 注册表 / 用户指定 | BCD `osloadoptions` 值 |
| `KernelStack` / `Prcb` / `Process` / `Thread` | bootcode | 在物理内存分配 bootstrap 结构 |
| `NlsData` | 磁盘 | 读 `C:\Windows\System32\` 下三个 NLS 文件 |

### 执行链

```
Phase 0（用户态）：构建 LOADER_PARAMETER_BLOCK
  ├─ RTCore64 读 PsLoadedModuleList → LoadOrderListHead
  ├─ NtQuerySystemInformation → EFI 内存图 → MemoryDescriptorListHead
  ├─ 读注册表 → BootDriverListHead
  ├─ 读 SYSTEM hive 文件 → RegistryBase（物理内存）
  ├─ 读 NLS 文件 → NlsData（物理内存）
  ├─ RTCore64 读 EfiSystemTable 指针 → FirmwareInformation
  └─ LOADER_PARAMETER_BLOCK 写入物理内存，记录物理地址

Phase 1（bootcode，0x00008000）：
  ├─ INIT IPI 广播 → 所有 AP 进 wait-for-SIPI
  ├─ CLI，切换页表到 identity map（保持 long mode）
  ├─ 在物理内存分配 bootstrap KernelStack / Prcb / Process / Thread
  ├─ 填写 LOADER_PARAMETER_BLOCK 剩余 bootstrap 字段
  ├─ RCX = &LOADER_PARAMETER_BLOCK
  └─ JMP ntoskrnl!KiSystemStartup
       └─ ntoskrnl 直接初始化，热重启完成，不经固件/bootmgr/winload
```

### 与 Linux 路径对比

| | Windows → Linux | Windows → Windows |
|-|----------------|-------------------|
| 目标入口 | `startup_32` / `startup_64` | `ntoskrnl!KiSystemStartup` |
| 传参方式 | 寄存器（boot params 指针）| RCX = LOADER_PARAMETER_BLOCK 指针 |
| 需要降回实模式 | 是（Linux 32-bit setup）| 否（保持 long mode）|
| 最复杂部分 | bootcode x64 重写 | RegistryBase（SYSTEM hive 加载）|
| 参考项目 | WinKexec bootcode.asm | Quibble win.h + boot.cpp |

---

## CLI 接口

```
ntkexec load <bzImage> [--initrd <path>] [--cmdline "..."] [--watchdog-timeout 30]
ntkexec load --windows [--capture-bapb]   # Windows → Windows 模式
ntkexec execute [--mode=direct|winpe]
ntkexec status          # 显示加载状态、物理地址、SHA256、watchdog 状态
ntkexec unload          # 释放物理内存，恢复 IAT，disarm watchdog
ntkexec check-sentinel  # 检查 UEFI 哨兵变量（上次 kexec 是否成功）
```

---

## WST 集成（终端前端 + IPC 控制层）

WST（Windows Subsystem for TTY）是独立的 Rust 项目，作为 NtKexec 的终端 UI 层和外部控制接口。

### 架构位置

```
┌──────────────────────────────────────────────┐
│             WST（Rust daemon）                │
│  wst-daemon ← Named Pipe IPC ← 外部工具/脚本 │
│      │                                        │
│  wst-session → BackendKind::NtKexec           │
│      │              │                         │
│      │         spawn ntkexec.exe              │
│      │              │                         │
│  wst-ui (终端窗口)  │ stdout/stderr           │
│  Ctrl+Alt+Space ────┘                         │
└──────────────────────────────────────────────┘
         ↓
   ntkexec.exe（Go CLI + C++ core）
   ├─ load <bzImage>
   └─ execute
```

### 集成点

**1. 新增 BackendKind::NtKexec**

`wst-protocol` 加入 `BackendKind::NtKexec`，`wst-backend` 实现对应 backend：
- `spawn_session()` → 打开 ntkexec.exe 子进程
- `exec()` → 向子进程写命令行（`load`、`execute`、`status`）
- `poll_events()` → 读 stdout/stderr，转为 `SessionEvent::Output`
- OEM 编码处理（已有，复用现有 `decode_oem_line`）

**2. IPC 消息扩展**

`wst-daemon::IpcMessage` 新增：
```rust
PrepareKexec { kernel_path: String, initrd: Option<String>, cmdline: Option<String> },
ExecuteKexec { mode: String },   // "direct" | "winpe"
KexecStatus,                     // 查询当前加载状态
UnloadKexec,
CheckSentinel,                   // 查询上次 kexec 是否成功
```
外部脚本或快捷键直接通过 Named Pipe 触发，无需打开终端窗口。

**3. 热键控制台入口**

`Ctrl+Alt+Space` 呼出 WST 窗口，默认会话为 NtKexec backend，
直接输入 `load bzImage` / `execute`，类 Linux kexec 操作体验。

**4. guardian 预检集成**

WST daemon 的 `lifecycle::initialize()` 阶段调用 `check-sentinel`：
检测上次 kexec 是否失败（UEFI 变量 `NtKexecAttempt=1` 残留），
若失败则弹出诊断信息并记录日志，再正常启动 daemon。

### WST 项目结构（与 NtKexec 相关部分）

```
WST/
├── crates/
│   ├── wst-protocol/    BackendKind::NtKexec + PrepareKexec 等 IPC 消息
│   ├── wst-backend/     NtKexecBackend（spawn + stream）
│   ├── wst-session/     会话管理，NtKexec 会话持久化
│   └── wst-daemon/      IPC 服务端 + lifecycle::check_sentinel()
└── apps/
    └── wst-ui/          终端窗口，NtKexec 控制台入口
```

---

## 代码融合映射

| NtKexec 模块 | 代码来源 | 说明 |
|-------------|---------|------|
| `driver/RTCore64Backend` | ObMaster | 直接用 |
| `driver/IDriverBackend.h` | ObMaster | 直接用 |
| `loader/efi_mmap.cpp` | 新 | EFI 内存图解析，替代 BIOS e820 |
| `loader/phys_write.cpp` | 新 | RTCore64 写连续物理内存（segments 模型）|
| `loader/iat_hook.cpp` | 新（参考 WinKexec reboot.c）| 用户态 IAT patch via RTCore64 |
| `guardian/preflight.cpp` | 新 | SHA256 预检 + 回读验证 |
| `guardian/watchdog.cpp` | 新 | LAPIC NMI timer 编程 + NMI handler 注入 |
| `guardian/sentinel.cpp` | 新 | UEFI 变量哨兵 读/写/检查 |
| `boot/bootcode.asm` | WinKexec 改写（x64）| protToReal 链路复用，IPI 广播 AP |
| `boot/purgatory.asm` | 新（参考 Linux purgatory）| SHA256 校验 + 跳转/回滚 |
| `boot/bootinfo.h` | WinKexec 扩展 | 加 SHA256 字段 + 原始 IAT 备份 |
| `transition/winpe.cpp` | DKTM 重写 | 降级路径 |
| `transition/bcd_writer.cpp` | DKTM 重写 | REG_OPTION_BACKUP_RESTORE |
| `cli/main.go` | cygctl 风格 | 命令入口，cgo 调 C++ C ABI |
| `wst-backend/NtKexecBackend` | WST 扩展 | 终端集成，IPC 控制 |

---

## 语言 & 构建

| 语言 | 组件 | 工具链 |
|------|------|--------|
| **C++17** | driver / loader / guardian / transition | MSVC |
| **x64 ASM** | boot/purgatory.asm + boot/bootcode.asm | NASM / ml64 |
| **Go** | cli/main.go（cgo 调 C++ 导出的 C ABI） | gc + cgo |
| **Rust** | WST 全部（daemon / backend / ui） | cargo |

构建链：
```
MSVC (cl.exe)  → ntkexec_core.lib  (C++ 静态库，导出 C ABI)
ml64.exe       → bootcode.obj, purgatory.obj
Go + cgo       → ntkexec.exe       (链接 ntkexec_core.lib)
cargo          → wst.exe + wst-daemon.exe
```

# NtKexec

> Windows NT 上的 kexec：不经固件，直接从运行中的内核跳转到新内核。

ObMaster + DKTM + cygctl 三项目代码融合。

---

## 融合来源

| 代码模块 | 来自 | 融合内容 |
|----------|------|----------|
| 内核 R/W 后端 | ObMaster | RTCore64 驱动接口、EPROCESS walker、IDriverBackend |
| 物理内存操作 | ObMaster | 任意物理地址读写原语 |
| BCD 操作 | DKTM | `RegCreateKeyExW(REG_OPTION_BACKUP_RESTORE)` BCD 绕过写入 |
| WinPE trampoline | DKTM | WinPE 构建、startnet.cmd 注入、bootsequence 写入 |
| CLI 接口 | cygctl | Go 命令框架、stdout/stderr 桥接、`makeCmdLine` |
| 提权 / token | cygctl `su` | SYSTEM / TrustedInstaller token 获取 |

---

## 工作原理

```
ntkexec load <kernel-image>
    ├─ RTCore64 打开内核 R/W 通道（ObMaster 代码）
    ├─ 物理页分配 + 写入目标内核镜像
    └─ 构建 trampoline stub（x64 裸汇编）写入物理内存

ntkexec execute
    ├─ 构建最小 WinPE + 注入跳转 startnet.cmd（DKTM 代码）
    ├─ BCD bootsequence 写入（DKTM REG_OPTION_BACKUP_RESTORE 绕过）
    └─ reboot → WinPE → 跳转到已加载内核物理入口
```

---

## 项目结构

```
NtKexec/
├── src/
│   ├── driver/              [来自 ObMaster] RTCore64 内核 R/W 后端
│   │   ├── IDriverBackend.h
│   │   ├── RTCore64Backend.cpp/.h
│   │   └── kutil.cpp/.h
│   ├── loader/              物理内存加载器（新代码）
│   │   ├── phys_alloc.cpp
│   │   ├── kernel_map.cpp
│   │   └── trampoline.asm
│   ├── bcd/                 [来自 DKTM] BCD 操作层
│   │   ├── bcd_writer.cpp   platform_windows.py → C++ 重写
│   │   └── winpe_build.cpp  build_pe.py → C++ 重写
│   ├── transition/          转换执行器（新代码）
│   │   └── executor.cpp
│   └── cli/                 [来自 cygctl] Go 命令接口
│       └── main.go
├── docs/
├── build/
│   └── build.bat
└── test/
```

---

## 快速开始

```bash
ntkexec load bzImage
ntkexec execute
```

---

## 要求

- Windows 10 x64（22H2）
- Administrator 权限
- RTCore64.sys

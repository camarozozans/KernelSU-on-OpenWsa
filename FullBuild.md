# WSA KernelSU LKM 构建

## 1. 背景

- 目标：在 WSA（Windows Subsystem for Android）6.6.162 内核上构建 KernelSU LKM（`kernelsu.ko`）
- 内核源码：[OpenWsa-Kernel](https://github.com/camarozozans/OpenWsa-Kernel)
- KernelSU：`tiann/KernelSU` @ `4fa3fc72`
- 构建环境：WSL2 Ubuntu，GCC 13.3.0，内核树本地构建（非交叉编译）
- 仓库状态：内核树含"导出符号"补丁；KernelSU 保持原样

## 2. 问题：modpost 未导出符号

首次构建 `kernelsu.ko` 时 modpost 报大量 undefined 符号。原因是这些符号在内核中有定义，但没有 `EXPORT_SYMBOL` / `EXPORT_SYMBOL_GPL`，外部模块无法引用。

典型报错：

```
ERROR: modpost: "kallsyms_lookup_name" [KernelSU/kernel/kernelsu.ko] undefined!
ERROR: modpost: "current_is_single_threaded" [KernelSU/kernel/kernelsu.ko] undefined!
ERROR: modpost: "sidtab_destroy" [KernelSU/kernel/kernelsu.ko] undefined!
...
```

## 3. 未导出符号列表

共 60 个符号，全部需要为 KernelSU LKM 导出（详见 [reports/exported-symbols.txt](reports/exported-symbols.txt)）：

### 生成方法

先构建出模块的未链接对象 `kernelsu.o`。注意：在应用导出符号补丁之前，`modpost` 会因未导出符号失败，**`.ko` 不会生成**，因此不能从 `.ko` 提取，需从 `kernelsu.o` 提取：

```bash
KSU_DIR=/path/to/KernelSU
KERNEL_DIR=/path/to/OpenWsa-Kernel
REPORT_DIR=/path/to/reports

# 1. 编译模块（此时 modpost 会失败，但 kernelsu.o 已生成）
make -C "$KERNEL_DIR" M="$KSU_DIR/kernel" src="$KSU_DIR/kernel" \
     modules CONFIG_KSU=m CONFIG_KSU_X86_PATCH_SYSCALL_DISPATCHER=y

# 2. 提取模块所需符号
nm -u "$KSU_DIR/kernel/kernelsu.o" | awk '{print $NF}' | sort -u > "$REPORT_DIR/required.txt"

# 3. 提取内核已导出符号（Module.symvers 第 2 列为符号名）
awk '{print $2}' "$KERNEL_DIR/Module.symvers" | sort -u > "$REPORT_DIR/exported.txt"

# 4. 差集即未导出符号
comm -23 "$REPORT_DIR/required.txt" "$REPORT_DIR/exported.txt" > "$REPORT_DIR/unexported.txt"
```

`__this_module` 等模块自身符号会出现在 `required.txt` 中，按实际结果人工过滤；`__x64_sys_*` 等 syscall 表项按需导出。

## 4. 导出符号补丁

- 全部使用 `EXPORT_SYMBOL_GPL`（tracepoint 用 `EXPORT_TRACEPOINT_SYMBOL_GPL`）
- 补丁文件：`reports/kernel-export-symbols.patch`（相对 `824580839...` 生成）
- 应用方式：

```bash
cd OpenWsa-Kernel
git apply ../reports/kernel-export-symbols.patch
```

- 原则：只增加导出语句，不修改任何内核逻辑。

## 5. 编译内核

```bash
# 源码
git fetch --depth 1 https://android.googlesource.com/kernel/common 824580839cbc0d47e64dd2bbdef66590a57ef92d

# .config 从 WSA 运行时实例提取后放入内核树根目录
# 应用导出符号补丁（见第 4 节）
# 保持与 WSA 内核一致的版本字符串：
#   CONFIG_LOCALVERSION="-openwsa"  （或 make LOCALVERSION=-openwsa）

make -j3
# 产物：vmlinux、arch/x86/boot/bzImage、Module.symvers
```

## 6. 编译 KernelSU 模块

```bash
cd KernelSU/kernel
make -C ../../OpenWsa-Kernel \
  M=$PWD src=$PWD \
  modules CONFIG_KSU=m CONFIG_KSU_X86_PATCH_SYSCALL_DISPATCHER=y -j$(nproc)
```

- `CONFIG_KSU_X86_PATCH_SYSCALL_DISPATCHER=y`：x86_64 上 KernelSU 3.3+ 的运行时 syscall dispatcher patch 方案（否则 `init.c` 会因 `X86_FEATURE_INDIRECT_SAFE` 缺失而 `#error`）
- 模块 vermagic 必须与内核一致：`6.6.162-openwsa+ SMP preempt mod_unload modversions`

## 7. 最终你会获得

```
KernelSU/kernel/kernelsu.ko
```

## 8. 已知问题

`/dev/tty` 的 SELinux 标签在启动后停留为 `tmpfs`，导致 shell 域无法打开控制终端（`No controlling tty`）。

- 对照实验表明：OpenWsa 原版 boot、自编译 boot、自编译+导出符号 boot 均正常；仅 root 方案 patch（KernelSU / OpenWsa Magisk）后出现
- 推测根因：patch root 方案在 init 早期替换/修改 SELinux policy，导致 ueventd 早期 setxattr 失败
- 详细现象、日志与分析见 [tty-issue.md](reports/tty-issue.md)

## 9. 对照表
| boot.img状态  | `/dev/tty`'s chmod | `SELinux` 标签 | shell状态 |
|---|---|---|---|
| OpenWsa 原版 boot | rw-rw-rw- | u:object_r:owntty_device:s0 | 正常 |
| 自编译([OpenWsa-Kernel](https://github.com/camarozozans/OpenWsa-Kernel)) boot | rw-rw-rw- | u:object_r:owntty_device:s0 | 正常 |
| 自编译+导出符号([OpenWsa-Kernel-Exported](OpenWsa-Kernel-Exported)) boot | rw-rw-rw- | u:object_r:owntty_device:s0e | 正常 |
| 自编译+导出符号+KSU patch | rw-r--r-- | u:object_r:tmpfs:s0 | 异常 |
| OpenWsa Magisk patched boot | rw-r--r-- | u:object_r:tmpfs:s0 | 异常 |

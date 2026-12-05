# WSA KernelSU LKM 构建记录

## 1. 背景

- 目标：在 WSA（Windows Subsystem for Android）6.6.162 内核上构建 KernelSU LKM（`kernelsu.ko`）
- 内核源码：`https://android.googlesource.com/kernel/common`，`fetch --depth 1 824580839cbc0d47e64dd2bbdef66590a57ef92d`（android15-6.6-lts）
- 内核配置：从 WSA 运行时实例提取的 `.config`（随源码一同提供）
- KernelSU：`tiann/KernelSU` @ `4fa3fc72`
- 构建环境：WSL2 Ubuntu，GCC 13.3.0，内核树本地构建（非交叉编译）
- 仓库状态：内核树含"导出符号"补丁（32 文件）；KernelSU 保持原样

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

共 60 个符号，全部需要为 KernelSU LKM 导出（详见 `reports/exported-symbols.txt`）：

| 符号 | 来源文件 |
|---|---|
| `native_set_fixmap` | arch/x86/mm/pgtable.c |
| `anon_inode_getfile_secure` | fs/anon_inodes.c |
| `ext4_unregister_sysfs` | fs/ext4/sysfs.c |
| `set_fs_pwd` | fs/fs_struct.c |
| `mntns_operations` | fs/namespace.c |
| `path_mount` | fs/namespace.c |
| `path_umount` | fs/namespace.c |
| `ns_get_path` | fs/nsfs.c |
| `__x64_sys_close` | fs/open.c |
| `set_cred_ucounts` | kernel/cred.c |
| `__tracepoint_sys_enter` | kernel/entry/common.c |
| `__x64_sys_unshare` | kernel/fork.c |
| `kallsyms_lookup` | kernel/kallsyms.c |
| `kallsyms_lookup_name` | kernel/kallsyms.c |
| `kallsyms_lookup_size_offset` | kernel/kallsyms.c |
| `kallsyms_on_each_symbol` | kernel/kallsyms.c |
| `__x64_sys_setns` | kernel/nsproxy.c |
| `change_pid` | kernel/pid.c |
| `seccomp_filter_release` | kernel/seccomp.c |
| `task_work_add` | kernel/task_work.c |
| `alloc_uid` | kernel/user.c |
| `current_is_single_threaded` | lib/is_single_threaded.c |
| `init_mm` | mm/init-mm.c |
| `copy_to_kernel_nofault` | mm/maccess.c |
| `strncpy_from_user_nofault` | mm/maccess.c |
| `avc_has_perm` | security/selinux/avc.c |
| `avc_ss_reset` | security/selinux/avc.c |
| `selinux_blob_sizes` | security/selinux/hooks.c |
| `selinux_state` | security/selinux/hooks.c |
| `selnl_notify_policyload` | security/selinux/netlink.c |
| `avtab_alloc` | security/selinux/ss/avtab.c |
| `avtab_destroy` | security/selinux/ss/avtab.c |
| `avtab_insert_nonunique` | security/selinux/ss/avtab.c |
| `avtab_search_node` | security/selinux/ss/avtab.c |
| `avtab_search_node_next` | security/selinux/ss/avtab.c |
| `cond_compute_av` | security/selinux/ss/conditional.c |
| `ebitmap_cmp` | security/selinux/ss/ebitmap.c |
| `ebitmap_contains` | security/selinux/ss/ebitmap.c |
| `ebitmap_destroy` | security/selinux/ss/ebitmap.c |
| `ebitmap_get_bit` | security/selinux/ss/ebitmap.c |
| `ebitmap_set_bit` | security/selinux/ss/ebitmap.c |
| `__hashtab_insert` | security/selinux/ss/hashtab.c |
| `mls_compute_context_len` | security/selinux/ss/mls.c |
| `mls_context_to_sid` | security/selinux/ss/mls.c |
| `mls_sid_to_context` | security/selinux/ss/mls.c |
| `policydb_context_isvalid` | security/selinux/ss/policydb.c |
| `policydb_destroy` | security/selinux/ss/policydb.c |
| `policydb_filenametr_search` | security/selinux/ss/policydb.c |
| `policydb_load_isids` | security/selinux/ss/policydb.c |
| `policydb_read` | security/selinux/ss/policydb.c |
| `policydb_write` | security/selinux/ss/policydb.c |
| `security_bounded_transition` | security/selinux/ss/services.c |
| `sidtab_context_to_sid` | security/selinux/ss/sidtab.c |
| `sidtab_destroy` | security/selinux/ss/sidtab.c |
| `sidtab_search_entry` | security/selinux/ss/sidtab.c |
| `sidtab_sid2str_get` | security/selinux/ss/sidtab.c |
| `sidtab_sid2str_put` | security/selinux/ss/sidtab.c |
| `symtab_insert` | security/selinux/ss/symtab.c |
| `symtab_search` | security/selinux/ss/symtab.c |
| `selinux_status_update_policyload` | security/selinux/status.c |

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

- 32 个文件，60 个符号，全部使用 `EXPORT_SYMBOL_GPL`（tracepoint 用 `EXPORT_TRACEPOINT_SYMBOL_GPL`）
- 补丁文件：`reports/kernel-export-symbols.patch`（相对 `824580839...` 生成）
- 应用方式：

```bash
cd OpenWsa-Kernel
git apply ../reports/kernel-export-symbols.patch
```

- 原则：只增加导出语句，不修改任何内核逻辑。

## 5. 编译内核

```bash
# 源码（与 WSA 内核同基线）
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
  modules CONFIG_KSU=m CONFIG_KSU_X86_PATCH_SYSCALL_DISPATCHER=y -j2
```

- `CONFIG_KSU_X86_PATCH_SYSCALL_DISPATCHER=y`：x86_64 上 KernelSU 3.3+ 的运行时 syscall dispatcher patch 方案（否则 `init.c` 会因 `X86_FEATURE_INDIRECT_SAFE` 缺失而 `#error`）
- 模块 vermagic 必须与内核一致：`6.6.162-openwsa+ SMP preempt mod_unload modversions`

## 7. 最终产物

```
KernelSU/kernel/kernelsu.ko
```

## 8. 已知问题

`/dev/tty` 的 SELinux 标签在启动后停留为 `tmpfs`，导致 shell 域无法打开控制终端（`No controlling tty`）。

- 对照实验表明：官方原版 boot、自编译 boot、自编译+导出符号 boot 均正常；仅 root 方案 patch（KernelSU / 官方 Magisk）后出现
- 推测根因：root 方案在 init 早期替换/修改 SELinux policy，导致 ueventd 早期 setxattr 失败
- 详细现象、日志与分析见 `reports/tty-issue.md`

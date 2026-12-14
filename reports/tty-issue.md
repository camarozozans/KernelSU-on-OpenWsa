# [WSA] /dev/tty 的 SELinux 标签停留为 tmpfs，导致 shell 无控制终端

## 环境

| 项目 | 值 |
|---|---|
| 平台 | WSA（Windows Subsystem for Android），Android 15 GSI |
| 内核 | `6.6.162-openwsa+`（android15-6.6-lts @ `824580839cbc0d47e64dd2bbdef66590a57ef92d`） |
| 内核配置 | WSA 运行时实例提取的 `.config` |
| 复现方案 | KernelSU LKM（本仓库构建的 `kernelsu.ko`）；OpenWsa Magisk 构建同样复现 |
| adb | Windows `adb` via WSA adb（`127.0.0.1:58526`） |

## 对照表

| boot.img状态  | `/dev/tty`'s chmod | `SELinux` 标签 | shell状态 |
|---|---|---|---|
| OpenWsa 原版 boot(`Bootloader Locked`) | ?? | ?? | ?? |
| OpenWsa 原版 boot(`Bootloader Unlocked`下同) | rw-rw-rw- | u:object_r:owntty_device:s0 | 正常 |
| 自编译([OpenWsa-Kernel](https://github.com/camarozozans/OpenWsa-Kernel)) boot | rw-rw-rw- | u:object_r:owntty_device:s0 | 正常 |
| 自编译+导出符号([OpenWsa-Kernel-Exported](OpenWsa-Kernel-Exported)) boot | rw-rw-rw- | u:object_r:owntty_device:s0e | 正常 |
| 自编译+导出符号+KSU patch | rw-r--r-- | u:object_r:tmpfs:s0 | 异常 |
| OpenWsa Magisk patched boot | rw-r--r-- | u:object_r:tmpfs:s0 | 异常 |

> 尝试在root shell下chmod 666后回退到shell也会被拒绝
> bootloader locked 状态下无法弹出 adb 授权，未能采集该状态数据。

对照结论：内核本身（含导出符号补丁）与问题无关；异常仅出现在 root 方案 patch 后的 boot 上，KernelSU 与 OpenWsa Magisk 均可复现。

## 现象

1. `adb shell` 进入交互终端时报错：

```
/system/bin/sh: No controlling tty: open /dev/tty: Permission denied
/system/bin/sh: warning: won't have full job control
```

2. `/dev/tty` 的 SELinux 标签错误（正常应为 `u:object_r:owntty_device:s0`）：

```
crw-r--r-- 1 root root u:object_r:tmpfs:s0 5, 0 2026-12-05 20:56 /dev/tty
```

3. OpenWsa Magisk 的 root 交互终端（MT 管理器）同样没有控制终端：

```
bash: cannot set terminal process group (5614): Inappropriate ioctl for device
bash: no job control in this shell
```

## 复现步骤

1. 将带 KernelSU LKM（或OpenWsa Magisk）的 `boot.img` 刷入 WSA（bootloader Unlocked）；
2. 启动后执行 `adb shell` 进入交互终端；
3. 观察 `No controlling tty` 报错，`ls -lZ /dev/tty` 显示 `tmpfs:s0`。

## 日志证据（dmesg）

```
ueventd: Cannot set 'u:object_r:owntty_device:s0' SELinux label on '/dev/tty' device: Permission denied
selinux: SELinux: Could not set context for /dev/tty: Permission denied
init: Command 'restorecon_recursive /dev' action=post-fs-data ... failed: selinux_android_restorecon() failed: Permission denied
type=1400 audit(...): avc: denied { relabelfrom } for ... name="u:object_r:restorecon_prop:s0" ... scontext=u:r:init:s0
```

## 分析

1. 对照实验表明：官方原版 boot、自编译 boot、自编译+导出符号 boot 均正常，**内核与导出符号补丁无关**；
2. 问题仅在 root 方案 patch 后出现（KernelSU 与官方 Magisk 均可复现）；
3. 两种 patch 的共性：在 init 启动早期修改/替换 SELinux policy
   - KernelSU：`ksuinit` 加载 `kernelsu.ko`，在 init second_stage 的 execve 钩子里调用 `apply_kernelsu_rules()` 替换 policy；
   - Magisk：`magiskpolicy` 在 init 阶段修改 policy；
4. 修改后，ueventd 启动早期给 `/dev` 节点设置标签的 setxattr 被拒（EACCES），`/dev/tty` 停留在 `tmpfs` 默认标签；
5. init 域对 `owntty_device` 没有 relabel 权限（policy 中为 `allow init owntty_device:chr_file { read open }`），后续 restorecon 无法兜底；
6. 普通 shell 域访问 `tmpfs:chr_file` 被 SELinux 拒绝，mksh 无法打开控制终端。

## 影响

- `adb shell` 无 job control、无法读取 `/dev/tty`；
- 依赖控制终端的交互程序（含 root 终端）行为异常。


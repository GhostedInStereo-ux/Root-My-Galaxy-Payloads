# SM-A366B A366BXXSCCZH1 target record

## Firmware identity

```text
model: SM-A366B
device: a36xq
display build: BP4A.251205.006.A366BXXSCCZH1
fingerprint: samsung/a36xqnaxx/a36xq:16/BP4A.251205.006/A366BXXSCCZH1:user/release-keys
kernel: 6.6.98-android15-8-33419078-abogkiA366BXXSCCZH1-4k
security patch: 2026-08-05
SDK: 36
ABI: arm64-v8a
page size: 4096
```

Firmware `A366BXXSCCZH1` was pulled from Samsung FUS (`SM-A366B`, `EUX`) and
the kernel extracted from `boot.img.lz4`. Kernel SHA-256:

```text
66438bf13e8033684b7fd9a60e62f0aa7d62487b6ff8ec6d6565483068c7d8ac
```

## GhostLock patch status

`remove_waiter()` was disassembled from the recovered `vmlinux.elf`:

```text
ldr x24, [x0, #0x10]
mrs x20, SP_EL0
add x21, x20, #0x90c
```

The old `current`-based dequeue means the ZH1 build is still vulnerable to
CVE-2026-43499. The later `A366BXXSDDZK4` build (6.6.118, security patch
2026-11-05) instead loads `waiter->task`:

```text
ldr x20, [x23, #0x50]
```

and is therefore not covered by this profile.

## Derived constants

```text
KIMAGE_TEXT_BASE: 0xffffffc080000000
P0_PAGE_OFFSET:   0xffffff8000000000
P0_PHYS_OFFSET:   0x80000000
P0_KERNEL_PHYS_LOAD: 0xa8000000   (uefi.elf "Kernel" AddMem reservation)
sched_blocked_reason tracepoint id: 109
worker_thread post-schedule caller offset: 0x000d98e4
pselect waiter word shift: 0 (waiter at futex_q + 0x58 == core_sys_select fd-set base)
```

BTF-derived layout values match the A366W profile: `file_operations` 0x108,
`unlocked_ioctl` 0x48, `compat_ioctl` 0x50, `mmap` 0x58, `open` 0x68,
`release` 0x78, `splice_read` 0xb8, `show_fdinfo` 0xd8; `task_struct`
`pi_lock` 0x90c, `pi_waiters` 0x920, `pi_top_task` 0x930,
`pi_blocked_on` 0x938; `rt_mutex_waiter` `task` 0x50, `lock` 0x58,
`wake_state` 0x60, `ww_ctx` 0x68.

## Build and audit

```sh
make TARGET=a36xq-A366BXXSCCZH1 ANDROID_NDK_HOME=/path/to/android-ndk release
```

The KernelSU module is built from KernelSU v3.2.5 with
`KernelSU-v3.2.5-samsung-kdp-rkp-defex.patch`, DDK `android15-6.6-20260828`,
`CONFIG_KSU_SAMSUNG_NO_PATCH_TEXT=y`, and the literal target release.

`kernel/check_symbol` against the recovered ZH1 `vmlinux.elf` resolved every
undefined import with zero missing symbols and zero CRC mismatches. The module
reports:

```text
vermagic: 6.6.98-android15-8-33419078-abogkiA366BXXSCCZH1-4k SMP preempt mod_unload modversions aarch64
__versions size: 0
```

## Published artifacts

```text
artifacts/a36xq-A366BXXSCCZH1/cve-2026-43499-app.so  104128 bytes
kernelsu/android15-6.6_kernelsu-A366BXXSCCZH1-kdp.ko  325848 bytes
kernelsu/ksud-A366BXXSCCZH1-kdp                      4764288 bytes
```

Hardware execution is pending on an `SM-A366B`.

## Related build

`A366BXXSBCZG1` ships the same 6.6.98 layout and is covered by the separate
`a36xq-A366BXXSBCZG1` profile, which differs only in
`SLIDE_NFULNL_LOGGER_NAME_OFF` (`0x0174a916`; ZH1 uses `0x0174a88c`).

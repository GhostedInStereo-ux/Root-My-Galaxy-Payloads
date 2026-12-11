# a36xq-A366BXXSCCZH1

Target profile for the international Galaxy A36 5G:

```text
model: SM-A366B
device: a36xq
firmware: A366BXXSCCZH1
display build: BP4A.251205.006.A366BXXSCCZH1
security patch: 2026-08-05
fingerprint: samsung/a36xqnaxx/a36xq:16/BP4A.251205.006/A366BXXSCCZH1:user/release-keys
kernel: 6.6.98-android15-8-33419078-abogkiA366BXXSCCZH1-4k
page size: 4096
```

Kernel `remove_waiter()` is the vulnerable pre-GhostLock shape here: the
2026-08-05 patch level did not backport `waiter::task`, unlike the later
`A366BXXSDDZK4` 6.6.118 build.

All offsets and the P0 fingerprint table are derived from the exact ZH1
kernel. `futex_wait_requeue_pi` places the waiter at `sp + 0x90`, which is the
same address as the `core_sys_select` fd-set copy base, so the pselect word
shift is zero. The target uses the same `mrs x20, SP_EL0` `remove_waiter`
layout and a 109 `sched_blocked_reason` event id as the A366W profile.

Build with Android NDK r29:

```sh
make TARGET=a36xq-A366BXXSCCZH1 ANDROID_NDK_HOME=/path/to/android-ndk
```

Release payload:

```sh
make TARGET=a36xq-A366BXXSCCZH1 ANDROID_NDK_HOME=/path/to/android-ndk release
```

The hardware validation is recorded in
[`docs/SM-A366B-A366BXXSCCZH1.md`](../../../docs/SM-A366B-A366BXXSCCZH1.md).

# SM-A366B A366BXXSBCZG1 target record

## Firmware identity

```text
model: SM-A366B
device: a36xq
display build: BP4A.251205.006.A366BXXSBCZG1
fingerprint: samsung/a36xqnaxx/a36xq:16/BP4A.251205.006/A366BXXSBCZG1:user/release-keys
kernel: 6.6.98-android15-8-33419078-abogkiA366BXXSBCZG1-4k
security patch: 2026-07-05
SDK: 36
page size: 4096
```

Kernel SHA-256:

```text
1ba0cd4d4c13717bb8af3a4973a13823752a62aa4772233070066f43aa598979
```

## Patch status and relation to ZH1

`remove_waiter()` still dequeues through `current` (`mrs x20, SP_EL0`), so this
build is vulnerable. It is the same 6.6.98 sublevel and kernel size as
`A366BXXSCCZH1`; `__event_sched_blocked_reason`, `worker_thread`,
`futex_wait_requeue_pi`, `core_sys_select`, all exploit symbols, the
`task_struct`/`file_operations`/`rt_mutex_waiter` layouts, the boot-id
sysctl slot, `selinux_state`, and the 32-row P0 fingerprint table are
identical.

The only differing exploit constant is `SLIDE_NFULNL_LOGGER_NAME_OFF`:

```text
ZH1: 0x0174a88c
ZG1: 0x0174a916
```

## Artifacts

```text
artifacts/a36xq-A366BXXSBCZG1/cve-2026-43499-app.so  104128 bytes
kernelsu/android15-6.6_kernelsu-A366BXXSBCZG1-kdp.ko 304672 bytes
kernelsu/ksud-A366BXXSBCZG1-kdp                      4756224 bytes
```

The module is built the same way as ZH1 with the literal ZG1 release. The
manual-relocation audit against the recovered ZG1 `vmlinux.elf` reports 214
undefined imports, zero missing, and zero CRC mismatches. Hardware execution
is pending.

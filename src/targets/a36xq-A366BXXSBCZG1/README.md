# a36xq-A366BXXSBCZG1

Target profile for `SM-A366B` firmware `A366BXXSBCZG1` (kernel `6.6.98`,
security patch `2026-07-05`). This build is still vulnerable to
CVE-2026-43499.

```text
model: SM-A366B
device: a36xq
display build: BP4A.251205.006.A366BXXSBCZG1
fingerprint: samsung/a36xqnaxx/a36xq:16/BP4A.251205.006/A366BXXSBCZG1:user/release-keys
kernel: 6.6.98-android15-8-33419078-abogkiA366BXXSBCZG1-4k
page size: 4096
```

Offsets match `a36xq-A366BXXSCCZH1` because both firmwares ship the same
6.6.98 kernel layout. The only differing constant is the `nfnetlink_log`
name-string offset (`0x0174a916`); the P0 fingerprint table is identical.

Build with Android NDK r29:

```sh
make TARGET=a36xq-A366BXXSBCZG1 ANDROID_NDK_HOME=/path/to/android-ndk release
```

Record: [`docs/SM-A366B-A366BXXSBCZG1.md`](../../../docs/SM-A366B-A366BXXSBCZG1.md).

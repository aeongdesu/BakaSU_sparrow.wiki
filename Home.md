# BakaSU sparrow

Fork of BakaSU on the `sparrow` branch. This fork carries the PICO 4 Ultra
kernel workarounds and the ksud change NestLock depends on.

## Kernel changes

The sparrow branch patches the LKM for this vendor kernel:

- `track_throne` is skipped; it crashes on the synthetic late-load cred
- `ksu_observer_init` is skipped; fsnotify setup hangs here
- `setup_ksu_cred` does not install the init session keyring
- direct syscall hooks are installed instead of tracepoint hooks
- the LSM magic hook is not installed

These are workarounds, not cleanups. Do not remove them without testing on the
device.

## ksud change: --run-stages

Late load skips `ksu_ksud_init`, so init never runs `post-fs-data`, `services`,
or `boot-completed`. Module scripts therefore do not start on a cold boot.

`ksud insmod` accepts `--run-stages`. After loading the LKM, the same process
runs the three stage handlers. That process is in `u:r:ksu:s0`, which is the
only context that can still execute ksud after enforcement.

Two details matter:

1. The driver cache must be reset after insmod. Before the load, ksud caches
   "no driver / UAPI 0"; without the reset, every stage exits with a UAPI
   mismatch.
2. The stages are guarded by `/data/adb/.ghostlock_stage_boot`. A second
   `post-fs-data` would start a second `zygiskd`.

## Build ksud

Nightly Rust is required; `main.rs` uses `#![feature(decl_macro)]`.

```sh
cd userspace/ksud
cargo build --target aarch64-linux-android --release
```

A target linker is required. Either set one in `.cargo/config.toml` or pass
`CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER`.

## Build the LKM

The module must be built against the device's kheaders, with vermagic matching
`uname -r`. A DDK/GKI module has the wrong vermagic and the wrong
`task_struct` offsets.

Headers and `.config` are not committed. They are carved out of the vendor OTA,
which embeds both in the kernel image (`CONFIG_IKHEADERS`/`CONFIG_IKCONFIG`).
`payload.bin` is STORED in the OTA zip, so only the boot partition's span is
fetched (~16 MiB, not ~6 GB).

```sh
bash kernel/kheaders/build-lkm.sh
```

Set `OTA_ZIP=/path/to/ota.zip` for offline builds, or `OTA_URL` to override the
vendor URL. `OTA_URL` is mutable, so the script pins the SHA-256 of the boot
image, kernel, kheaders and config, and fails if the vendor rotates the build.

The build is reproducible for a given commit: `-ffile-prefix-map` plus stripping
the build-id note makes the module byte-identical regardless of checkout path.
It is not reproducible across commits, because the KSU version code is derived
from the git commit count — so the module hash changes with every commit and
cannot be pinned in the workflow.

Integrity and provenance live at the release: the artifacts are attested with
`actions/attest-build-provenance` (stored by GitHub, no bundle file shipped),
and NestLock's `payloads/manifest.json` pins the hashes. Update the pin from a
verified download, never from a local build.

## Release assets

Publish as release assets:

- `ksud`
- `bakasu-sparrow-targetcfg.ko`

NestLock fetches those files and verifies the hashes at build time. Do not
commit them to NestLock.

The release tag is `sparrow-<commit>`, so publishing again creates a new tag
instead of overwriting the previous one. NestLock uses
`/releases/latest/download`, so it does not need editing per rebuild.

Verify a download with:

```sh
gh attestation verify ./bakasu-sparrow-targetcfg.ko \
  --repo aeongdesu/BakaSU_sparrow
```

This checks the file's digest against the signed provenance attestation, so it
fails if the asset was replaced after publishing — which a checksums file in the
same release could not detect. Requires `gh` with the `attestation` command
(2.50+).

The manager APK is not rebuilt. The LKM checks its signing certificate, so a
re-signed manager is not recognised unless `manager_sign.h` is updated and the
LKM rebuilt.

## Notes

`ANDROID_NDK_HOME` is required for the NDK pieces.

Generated files are ignored and should not be committed:

```text
kernel/compat/syscall_no.h
kernel/tools/code_generation/syscall_no/syscall_no
.lkm-work/
```

# mksols build record — linux-msft-wsl-6.18.64.1 + OpenZFS 2.4.1 (Surface 9 workstation)

This branch records how the WSL2 kernel that runs on the mksols Surface 9 workstation was built. **The kernel source is stock**: tag `linux-msft-wsl-6.18.64.1` (commit `4ee82e228f384c4335f6b2048af72d6956f74c21`). There are no patches and no intentional config changes. There is nothing here to send upstream. The branch exists so that the build can be reproduced and its artifacts verified.

This build replaces the 6.18.35.2 build on branch `mksols/linux-msft-wsl-6.18.35.2-zfs-build`. The procedure is the same.

## Why a custom build

Ubuntu 26.04 under WSL2 runs on an encrypted OpenZFS 2.4.1 pool for the home directory and for each service dataset. OpenZFS modules must be built against the exact kernel release and symbol versions of the running kernel. The stock Microsoft kernel has no matching `zfs.ko` or `spl.ko`. Thus the kernel is built from this tag with the Microsoft config, and OpenZFS is built against that tree with DKMS. The canonical mksols runbook is `docs/001_surface9-clean-room-and-encrypted-zfs-home.md`.

## Host toolchain (2026-12-05)

| tool | version |
|---|---|
| gcc | gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0 |
| binutils | GNU ld (GNU Binutils for Ubuntu) 2.46 |
| pahole | v1.31 |
| dkms | dkms-3.2.2 |
| zfs-dkms / zfsutils-linux | 2.4.1-1ubuntu5.1 |

## Build

```bash
git clone --branch linux-msft-wsl-6.18.64.1 --depth 1 \
  https://github.com/microsoft/WSL2-Linux-Kernel.git WSL2-Linux-Kernel-6.18.64.1
cd WSL2-Linux-Kernel-6.18.64.1
make -j"$(nproc)" KCONFIG_CONFIG=Microsoft/config-wsl
KERNEL_RELEASE="$(make -s KCONFIG_CONFIG=Microsoft/config-wsl kernelrelease)"   # 6.18.64.1-microsoft-standard-WSL2+
make KCONFIG_CONFIG=Microsoft/config-wsl INSTALL_MOD_PATH="$PWD/modules" modules_install
sudo dkms build --force -j "$(nproc)" -m zfs -v 2.4.1 -k "$KERNEL_RELEASE" --kernelsourcedir "$PWD"
sudo dkms install --force -m zfs -v 2.4.1 -k "$KERNEL_RELEASE" --kernelsourcedir "$PWD" \
  --installtree "$PWD/modules/lib/modules" --no-depmod
depmod -b "$PWD/modules" "$KERNEL_RELEASE"
```

## Config delta against `arch/x86/configs/config-wsl`

`config-wsl.diffconfig` is the output of `scripts/diffconfig`. It has 19 lines. All of them come from the toolchain: `CC_HAS_*` and version symbols from gcc 15 and binutils 2.46, `CC_OPT_INLINE_MEMSET`, and `GCC_PLUGINS`, `KSTACK_ERASE`, and `RANDSTRUCT_*`, which drop out because gcc plugins are not available on the host. No option was changed by hand.

The stock config itself changed much between 6.18.35.2 and 6.18.64.1. Starting with 6.18.40.1, Microsoft removed drivers for physical hardware that WSL never shows to a guest. These include SCSI HBAs, NICs, Xen, sound, and USB host controllers. Of the 48 modules that were loaded on the 6.18.35.2 kernel, only `intel_rapl_common` and `intel_rapl_msr` are not in this build (`CONFIG_POWERCAP` is off). Nothing used them. `k3s check-config` gives `STATUS: pass` with the same two optional options missing as on 6.18.35.2.

## Artifacts

| artifact | sha256 |
|---|---|
| `arch/x86/configs/config-wsl` (stock) | `d15183962a88a409637d6f7bd831182c15c795274fc30e92b5a5a23fdb0ff090` |
| `Microsoft/config-wsl` (expanded, as built) | `6e046fe80ddc421768abde59fd955246388191ec25ad9e7337a560691be1e730` |
| `arch/x86/boot/bzImage` (16,012,288 bytes) | `14a83961213c379db54f79122d0b7803cc60e52adb42c5062931b6b8b70f9ab5` |
| `modules-6.18.64.1-microsoft-standard-WSL2+.tar.gz` (staging tree, 360 MB, not committed) | `8750618c62d01be1e5d8711e71fc41f47bbab9a3c8c9f78e7097fc687c63d2e6` |

The OpenZFS modules in the staging tree are `updates/dkms/spl.ko` and `updates/dkms/zfs.ko`, version `2.4.1-1ubuntu5.1`, vermagic `6.18.64.1-microsoft-standard-WSL2+ SMP preempt mod_unload modversions`. `zfs.ko` depends on `spl`.

The ZFS migration regression gate passed: in `mm/migrate.c`, `fallback_migrate_folio` returns `-EBUSY` for a dirty folio and does not call `->writepage`.

## Deployment

`bzImage`, the module tarball, and the checksum file are at `D:\wsl\kernels\6.18.64.1` on the Windows host. `%UserProfile%\.wslconfig` and `D:\wsl\.wslconfig` point at that file (`kernel=D:\wsl\kernels\6.18.64.1\bzImage`). The modules were copied into `/lib/modules/6.18.64.1-microsoft-standard-WSL2+` in the distro. After the restart on 2026-12-05, `uname -r` gave `6.18.64.1-microsoft-standard-WSL2+`, the pool was healthy, and the platform health check passed. The 6.18.35.2 files stay in `D:\wsl\kernels\6.18.35.2` for rollback.

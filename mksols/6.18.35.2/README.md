# mksols build record — linux-msft-wsl-6.18.35.2 + OpenZFS 2.4.1 (Surface 9 workstation)

This branch records how the WSL2 kernel running on the mksols Surface 9
workstation was built. **The kernel source is stock**: tag
`linux-msft-wsl-6.18.35.2` (commit `1bd4ed3d4ada93738eef3fc2a66b674c640dc326`),
no patches, no intentional config changes. There is nothing here to send
upstream; the branch exists so the build can be reproduced and its
artifacts verified.

## Why a custom build at all

Ubuntu 26.04 under WSL2 runs on an encrypted OpenZFS 2.4.1 pool for the home
directory and every service dataset. OpenZFS modules must be built against the
exact kernel release and symbol versions of the running kernel, and the stock
Microsoft kernel ships no matching `zfs.ko`/`spl.ko`. So the kernel is built
from this tag with Microsoft's own config, and OpenZFS is built against that
tree with DKMS. The procedure is the canonical mksols runbook
`docs/001_surface9-clean-room-and-encrypted-zfs-home.md`.

## Host toolchain (2026-07-20/21)

| tool | version |
|---|---|
| gcc | gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0 |
| binutils | GNU ld (GNU Binutils for Ubuntu) 2.46 |
| pahole | v1.31 |
| dkms | dkms-3.2.2 |
| zfs-dkms / zfsutils-linux | 2.4.1-1ubuntu5.1 |

## Build

```bash
git clone --branch linux-msft-wsl-6.18.35.2 --depth 1 \
  https://github.com/microsoft/WSL2-Linux-Kernel.git WSL2-Linux-Kernel-6.18.35.2
cd WSL2-Linux-Kernel-6.18.35.2
sudo apt install build-essential flex bison dwarves libssl-dev libelf-dev cpio qemu-utils
make -j"$(nproc)" KCONFIG_CONFIG=Microsoft/config-wsl
KERNEL_RELEASE="$(make -s kernelrelease)"          # 6.18.35.2-microsoft-standard-WSL2+
make INSTALL_MOD_PATH="$PWD/modules" modules_install
sudo dkms build --force -j "$(nproc)" -m zfs -v 2.4.1 -k "$KERNEL_RELEASE" --kernelsourcedir "$PWD"
sudo dkms install --force -m zfs -v 2.4.1 -k "$KERNEL_RELEASE" --kernelsourcedir "$PWD" \
  --installtree "$PWD/modules/lib/modules" --no-depmod
sudo depmod -b "$PWD/modules" "$KERNEL_RELEASE"
```

Note: `Microsoft/config-wsl` is a symlink to `arch/x86/configs/config-wsl` in
the tree. `make KCONFIG_CONFIG=Microsoft/config-wsl` replaces that symlink with
the expanded `.config` and leaves the symlink behind as `config-wsl.old`. The
expanded file is what `config-wsl.expanded` here is a copy of.

## Config delta against `arch/x86/configs/config-wsl`

`config-wsl.diffconfig` is `scripts/diffconfig` output: 18 lines, all
toolchain-derived — `CC_HAS_*`/version symbols from gcc 15 and binutils 2.46,
and `GCC_PLUGINS`/`KSTACK_ERASE`/`RANDSTRUCT_*` dropping out because gcc plugins
are not available on the host. No option was changed by hand.

## Artifacts

| artifact | sha256 |
|---|---|
| `Microsoft/config-wsl` (expanded, as built) | `5c1b9c6b28915f1d225c344ea1433b89f43a1b39325e1527085fe96ef3234ea8` |
| `arch/x86/boot/bzImage` | `61e0912eac2333259e0524307eaeb44d4c50ef8bdf9405887833661cb1236e5c` |
| `modules-6.18.35.2-microsoft-standard-WSL2+.tar.gz` (staging tree, 884 MB, not committed) | `844fe08617f2b2ce368a810bf3e1f10b1563997e01319b30a0a43da382da8160` |

OpenZFS modules in the staging tree: `updates/dkms/spl.ko` and
`updates/dkms/zfs.ko`, version `2.4.1-1ubuntu5`,
vermagic `6.18.35.2-microsoft-standard-WSL2+ SMP preempt mod_unload modversions`.

## Deployment

`bzImage` and the checksum file live at `D:\wsl\kernels\6.18.35.2` on the
Windows host and `%UserProfile%\.wslconfig` points at it
(`kernel=D:\\wsl\\kernels\\6.18.35.2\\bzImage`). The modules were copied into
the distro's `/lib/modules/6.18.35.2-microsoft-standard-WSL2+`. Running kernel:
`uname -r` = `6.18.35.2-microsoft-standard-WSL2+`.

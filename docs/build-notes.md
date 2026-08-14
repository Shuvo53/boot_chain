# Build Notes

## Kernel
- Source: Linux 6.6 (https://cdn.kernel.org)
- Config: arm64 defconfig (see kernel/kernel.config)
- Built inside Ubuntu 22.04 container (Colima, native ARM64)
- Command: `make defconfig && make -j$(nproc)`
- Output: arch/arm64/boot/Image

## Initramfs
- BusyBox 1.36.1, compiled from source with CONFIG_STATIC=y
- Custom /init script (mounts /proc, /sys, drops to shell)
- Packed as newc-format cpio, gzip compressed

## Known bug hit + fixed
BusyBox symlinks were initially created with absolute host paths
(/root/initramfs/bin/busybox) instead of relative ones. This worked
fine inside the build container but broke at actual boot, since that
absolute path doesn't exist once initramfs becomes the real root fs.
Symptom: "Kernel panic - not syncing: No working init found" even
though /init existed and was executable — the shebang #!/bin/sh
couldn't resolve because /bin/sh was a dangling symlink.
Fix: recreate symlinks as relative (`ln -sf busybox sh` instead of
`ln -sf /full/path/busybox sh`).

## Boot command
qemu-system-aarch64 -M virt -cpu host -accel hvf -m 512 \
  -kernel kernel/Image -initrd kernel/initramfs.cpio.gz \
  -append "console=ttyAMA0" -nographic

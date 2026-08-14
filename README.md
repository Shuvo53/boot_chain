# Mini Linux Boot Chain (ARM64)

A minimal Linux system built from scratch — custom-compiled kernel + hand-built
initramfs — booted in QEMU on Apple Silicon. Built to deeply understand the
boot process (firmware → kernel → initramfs → PID 1) rather than just
describe it.

## What this demonstrates
- Compiling a Linux kernel from source (6.6, ARM64)
- Building a minimal root filesystem (initramfs) by hand with BusyBox
- Understanding the Linux boot sequence end-to-end
- Real debugging: hit and fixed two independent boot failures, documented below

## Stack
- Host: MacBook Air M1 (ARM64)
- Build environment: Colima (lightweight Docker runtime) running Ubuntu 22.04
- Emulator: QEMU (`qemu-system-aarch64`) with Apple Hypervisor Framework (HVF) acceleration
- Kernel: Linux 6.6, arm64 defconfig
- Initramfs: BusyBox 1.36.1 (statically linked) + custom `/init`

## How it boots
Power on
-> QEMU 'virt' machine starts
-> Kernel image loaded directly (Image)
-> Kernel initializes hardware, mounts initramfs as temporary root
-> Kernel runs /init (PID 1)
-> /init mounts /proc and /sys, prints banner, execs into a shell
## Reproduce it

Build environment:
```bash
brew install qemu colima docker
colima start --cpu 2 --memory 3
```

Kernel (inside an Ubuntu container):
```bash
apt install -y build-essential libncurses-dev bison flex libssl-dev libelf-dev bc wget
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.6.tar.xz
tar -xf linux-6.6.tar.xz && cd linux-6.6
make defconfig
make -j$(nproc)
# output: arch/arm64/boot/Image
```

Initramfs:
```bash
wget https://busybox.net/downloads/busybox-1.36.1.tar.bz2
tar -xjf busybox-1.36.1.tar.bz2 && cd busybox-1.36.1
make defconfig
sed -i 's/^# CONFIG_STATIC is not set/CONFIG_STATIC=y/' .config
make -j$(nproc)
```
See `docs/build-notes.md` for the full initramfs assembly + packaging steps.

Boot:
```bash
qemu-system-aarch64 -M virt -cpu host -accel hvf -m 512 \
  -kernel kernel/Image -initrd kernel/initramfs.cpio.gz \
  -append "console=ttyAMA0" -nographic
```

## Troubleshooting log (deliberately broken + fixed)

### 1. Absolute-path symlinks (the real bug I hit)
**Symptom:** `Kernel panic - not syncing: No working init found`, even though
`/init` existed and was executable.
**Root cause:** BusyBox's applet symlinks (`sh`, `ls`, `mount`, etc.) were
created with `ln -s /root/initramfs/bin/busybox <name>` — an absolute path
that only existed inside the build container. Once the initramfs became the
actual root filesystem in QEMU, that path didn't exist, so `/bin/sh` was a
dangling symlink and `/init`'s `#!/bin/sh` shebang couldn't resolve.
**Diagnosis:** unpacked the cpio archive and inspected the symlinks directly
(`cpio -itv`) rather than guessing — found every symlink pointing to a
host-only path.
**Fix:** recreated symlinks relative to their own directory
(`ln -sf busybox <name>`), so they resolve correctly regardless of where the
initramfs is mounted.

### 2. Corrupted initramfs
**Test:** overwrote the first 10KB of `initramfs.cpio.gz` with random bytes.
**Symptom:** [fill in what you saw — decompression error / panic]
**Takeaway:** matches real-world scenarios of a corrupted download or
disk error preventing the initramfs from unpacking.

### 3. Wrong console device
**Test:** booted with `console=ttyS0` instead of the correct `console=ttyAMA0`.
**Symptom:** QEMU produced no output at all — system appeared hung/dead.
**Takeaway:** the kernel was actually booting fine; it just had nowhere to
print its output. Mirrors real "server is unresponsive" tickets that turn out
to be a console/serial misconfiguration, not an actual hang — the first thing
to check before assuming hardware failure.

### 4. Non-executable /init
**Test:** `chmod -x init`, repacked, booted.
**Symptom:** identical panic to bug #1 — "No working init found" — but this
time confirmed the exact cause: the kernel requires `/init` to be marked
executable; permission bits alone (not just file existence) determine whether
it can run.

## What I'd add next
- Full UEFI + GRUB boot chain (currently using QEMU's direct kernel boot,
  which skips firmware/bootloader — a good v2 addition)
- A real root filesystem on disk instead of initramfs-only
- Trimmed kernel config (currently using defconfig, which includes far more
  drivers than this minimal system needs)

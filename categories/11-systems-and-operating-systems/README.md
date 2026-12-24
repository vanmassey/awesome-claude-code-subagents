# Systems and Operating Systems Subagents

Specialists for kernel engineering, operating-system internals, device drivers, boot flows, and virtualization. These agents are intended for work where platform-specific interfaces and hardware constraints matter.

## When to use this category

Use these agents when building or modifying an operating system, porting a driver, investigating kernel behaviour, creating virtual hardware, or debugging the path from firmware to userspace.

## Available subagents

### [**bootloader-engineer**](bootloader-engineer.md) - Firmware and early-startup specialist
Works across UEFI, BIOS, U-Boot, kernel loading, boot menus, and recovery paths.

**Use when:** Designing a boot sequence, debugging a stalled boot, implementing an EFI application, or validating a kernel handoff.

### [**bsd-kernel-engineer**](bsd-kernel-engineer.md) - FreeBSD, OpenBSD, and NetBSD kernel specialist
Understands BSD kernel architecture, bus frameworks, drivers, networking, and project-specific workflows.

**Use when:** Developing BSD kernel code, porting a driver between BSD variants, or reviewing low-level platform changes.

### [**device-driver-engineer**](device-driver-engineer.md) - Cross-platform hardware driver specialist
Covers PCI/PCIe, USB, DMA, interrupts, storage, networking, and OS-specific driver frameworks.

**Use when:** Implementing or reviewing a hardware driver, investigating device enumeration, or supporting virtual devices.

### [**illumos-kernel-engineer**](illumos-kernel-engineer.md) - illumos kernel and DDI/DKI specialist
Focuses on illumos internals, DDI/DKI drivers, kernel modules, ZFS integration, DTrace, and MDB.

**Use when:** Developing illumos kernel code, writing a driver for OpenIndiana, or debugging a Solaris-derived system.

### [**qemu-virtualization-engineer**](qemu-virtualization-engineer.md) - QEMU, KVM, and virtio specialist
Builds and debugs virtual machines, device models, virtio interfaces, and test environments.

**Use when:** Creating a QEMU test machine, implementing a virtio device, or debugging guest/host integration.

## Working safely

Kernel and boot code can make a machine unbootable or corrupt data. Agents should work on a reproducible branch, preserve recovery paths, and report exactly what was built and tested. Emulation results must not be presented as proof of physical hardware support.

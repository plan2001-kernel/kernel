# Plan 2001-kernel

<p align="center">
  <img src="assets/plan2001-o-mascot.svg" alt="Plan 2001-kernel mascot: a rabbit playing the banjo" width="280">
</p>

Plan 2001-kernel is an experimental AMD64/ARM64 operating-system kernel. This branch investigates a native hierarchical filesystem with **OID = first LBA** ([issue #84](https://github.com/plan2001-kernel/kernel/issues/84)). The new target replaces GE/O, GEFS and the persistent ObjectSpace-backed file projection rather than layering another abstraction over them.

Native directories contain name-to-OID entries. Small file content shares the first metadata block; large and sparse files use direct mapping/extents. Bitmap allocation, explicit durability and measurement-driven simplicity are central. Runtime ObjectSpace capabilities, immutable OwnerID provenance, independent processes, region IPC and device/console mechanisms remain independent of persistence. Read the [target architecture](docs/ARCHITECTURE.md) and [filesystem design](docs/OBJECT-STORAGE.md).

**Implementation status:** the inherited GE/O path still exists pending migration. The new filesystem is not yet implemented; no deployment or on-disk compatibility is promised.

The current **AMD64** kernel has a working full-system path, including GE/O
and MicroPython. The **ARM64** implementation has an early UEFI/QEMU boot
foundation, shared BootInfo handoff, console, memory initialization and timer
interrupts, but is not yet a full-system port. Neither architecture is an
exclusive long-term target.

## Repository layout

The kernel and its native user programs are developed together here. The
kernel sources and ABI stay at the repository root. [Userland](userland/README.md)
contains BusyBox, Newlib adapters, TinyCC and native graphical programs.
Both are tested from the same checkout. The
[former userland repository](https://github.com/plan2001-kernel/userland)
holds historical issues, pull requests and CI evidence.

## Build and test

For the inherited AMD64 baseline (GE/O; not a new filesystem test) (requires suitable GCC/binutils and
Clang/LLD toolchains):

```sh
tools/build-gcc.sh --kernel -j 8
tools/build-efi-gcc.sh -j 8
tools/build-mpy-gcc.sh -j 8
tools/qemu-o-boot.sh
```

For the experimental AArch64 early-boot implementation:

```sh
tools/build-arm64.sh -j 8
tools/host/build-efi-arm64.sh -j 8
tools/qemu-arm64-boot.sh
QEMU_ARM64_GIC=3 tools/qemu-arm64-boot.sh
```

These commands require appropriate host dependencies. A build or QEMU
early-boot PASS is not a claim of physical-hardware validation.

## Current documentation

- [Architecture and architecture maturity](docs/ARCHITECTURE.md)
- [Native hierarchical LBA/OID filesystem](docs/OBJECT-STORAGE.md)
- [ObjectSpace semantics and implementation status](docs/OBJECTSPACE.md)
- [Project namespace migration](docs/PROJECT-NAMESPACES.md)
- [Legacy portable object framing](docs/OBJECT-TAIL.md)
- [Kernel interface: target and current status](docs/KERNEL-INTERFACE.md)
- [Legacy AMD64 UEFI hardware boot, manifest and rollback guide](docs/HARDWARE-BOOT.md)
- [Development workflow](docs/DEVELOPMENT-WORKFLOW.md)
- [Olio ja objekti: tietoteoreettinen manifesti (suomeksi)](docs/OLIO-OBJEKTI-MANIFESTI.md)

Read [AGENTS.md](AGENTS.md) for coding instructions. Source code and tests
are the authority for implemented behavior. Earlier experiments, T-stage
audit logs and removed proposals are available in Git history, not in the
working documentation set.

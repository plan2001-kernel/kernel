# Userland architecture

**Experiment target:** [native hierarchical OID=LBA filesystem](../../docs/OBJECT-STORAGE.md), issue #84. The existing BusyBox/Newlib proof of concept uses GE/O-backed projections; it must migrate to native files.

## Boundary

- Kernel: native directory/file operations, explicit capabilities, storage mapping and allocation, runtime ObjectSpace, independent processes, region IPC and devices.
- Userland: POSIX adapters, descriptors, path conveniences and current-directory state where appropriate. Native clients use authorized filesystem Handles directly. No duplicate persistent namespace or GE/O adapter.

## Native paths and metadata

Directory names are unique within a directory; lookup walks authorized native directories. A path or raw OID does not grant authority. Root capabilities constrain traversal and rights; do not allow escape via parent traversal. Ordinary files expose raw byte streams, metadata is filesystem-owned. Keep OwnerID provenance independent of access authority. Implement and test POSIX translation for partial I/O, offset, append, rename, truncate, unlink, link lifetime and synchronization. Any application metadata framing is optional, not a universal storage contract.

## Processes, streams and console

Native SPAWN/RFORKEX and process Handle observation are not automatically full POSIX fork/exec/wait semantics. Early applets should avoid these dependencies. Later shell execution must explicitly delegate capabilities and descriptor state, preserving applet `argv[0]`.

Native IPC uses memory-publication regions with one RW publisher, RO observers and WAIT/WAKE. Future POSIX pipes may be constructed in userland with explicit stream buffering, EOF, backpressure and lifetime semantics. Do not restore a kernel pipe.

Console input/output must respect the native session/device authority model.

## Persistence boundary

The native filesystem owns directory mutations, allocation, commits and recovery. Remove persistent ObjectSpace/GE/O and UXFS projections when native operations replace them. The old userland integration and boot fixtures remain baseline evidence until migrated. No second persistent namespace.

## First Unix init and F5 shell handoff

The stage-3 AMD64 boot-manifest F5 ELF enters the userland `p2001_unix_init`
function after validating native stdin/stdout/stderr region grants. Init
constructs a fresh, process-local volatile PVD with cwd `/`, and passes it
to a statically linked small shell builtin entry. The console prompt reflects
the current projected path. There is no Unix init-process ancestry or
separate shell process yet; no arbitrary ObjectSpace root or GE/O authority
is created by this memory-only directory tree. See [UNIX-INIT](UNIX-INIT.md).

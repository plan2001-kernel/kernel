# Native hierarchical LBA/OID filesystem

**Authoritative experimental target**, issue [#84](https://github.com/plan2001-kernel/kernel/issues/84). This is a new design, not an implemented disk format. GE/O and GEFS are rejected as persistent backends for this branch. Their earlier designs remain in Git history.

## Minimal storage model

An NVMe namespace exposes a finite linear array of logical blocks. Its block size and capacity are discovered, not inferred from NAND geometry. Use 4096 bytes as the first image-backed prototype configuration. Other block sizes and metadata sizes are research variables. The block interface supports checked reads and writes of contiguous ranges, synchronization and device-specific durability semantics. Independent operations may be issued concurrently using NVMe queues and DMA after native integration.

Each allocated object has a first block. **OID = the namespace LBA of that first block** (volume-relative implementations must specify the partition base and conversion). No OID lookup tree, database, or global indirection table is required. The object's live OID remains fixed during growth, truncation and rename. Identity is volume-scoped; generation and lifetime rules must prevent stale capabilities from reaching reused blocks. Knowing an address never grants authority.

A versioned superblock identifies the root, bitmap and recovery metadata. A bitmap accounts for every reserved and allocated block. Allocation prefers contiguous ranges where useful but must reuse fragmented free space without mandatory defragmentation.

The first block includes type, logical length, provenance/attributes, generation and mapping information. Small files keep content inline when possible. Larger files use direct pointers or logical-offset extents with bounded indexed overflow. A random logical offset must not require reading preceding file data. Sparse unallocated ranges read as zeros. Define all byte order, bounds, overflow checks and versioning explicitly before freezing any format. Do not store a mandatory application framing footer or CBOR record in every file.

## Native namespace

A root directory and native directory objects contain name-to-OID records, with generation/type information as required. Names are unique within each directory; directories do not form cycles. Files are byte streams, not opaque database values projected as files. The namespace supports lookup, listing, mkdir, create, read/write at offset, truncate, rename and unlink. Names belong to directory entries, not duplicated authoritative file metadata. Define hard-link rules, open-handle lifetimes, directory-parent invariants and reclaim only after references are no longer live.

Keep directory data in simple sequential records initially; cache parsed directories or use an in-memory hash index if useful. No persistent B-tree or global catalog by default. Measure cold and warm lookup/list cost for large directories before selecting any additional persistent index. Native directory/volume capabilities, explicit root delegation and rights attenuation protect traversal; a path, OID or OwnerID alone never authorizes operations. Runtime ObjectSpace graphs are separate from storage.

## Consistency and recovery

Specify a minimal explicit commit mechanism for allocation, directory updates, growth and reclamation. Atomic rename, bounds checks, invalid-format rejection and recovery from interrupted writes are required before production. Query actual device atomic-write and flush/FUA guarantees; do not assume arbitrary multi-block writes are atomic. An initial image-only prototype may be non-durable if clearly labeled. Never use a real disk or existing GE/O volume for that prototype. Reject foreign formats; never reformat automatically.

## Evidence and integration

See [Linux workload profiler](LINUX-FS-WORKLOAD-PROFILER.md). Separate static size distribution, access frequency, transfer sizes, cache behavior, physical I/O and operation latency. The measured workload includes nested databases and virtual disks; do not mistake their implementation overhead for intrinsic application requirements.

First deliver a standalone C core and deterministic disposable-image correctness/benchmark tests with Actions. Record block I/O counts, allocation overhead, large-directory and arbitrary-offset behavior; separate host-cache timings from native NVMe measurements. Then integrate the native provider, boot, loaders, MicroPython and userland. Remove superseded GE/O, persistent graph filesystem projection, associated ABI, tools, fixtures and documentation as replacements land. No permanent compatibility layer or deployment without approval.

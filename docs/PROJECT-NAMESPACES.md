# Native project and directory namespaces

The new target is a native hierarchy defined in [OBJECT-STORAGE.md](OBJECT-STORAGE.md). Projects, rooms and packages can use ordinary directories. Each directory has unique names mapping to file/directory OIDs; traversal through explicit root/directory capabilities attenuates rights. Runtime ObjectSpace graphs are independent. There is no separate persistent project graph or global binding-reference database in the target. Specify link, rename, open lifetime, reclamation and recovery semantics in the new filesystem. The old GE/O project provider is inherited code to remove as migration proceeds, not an alternative backend.

[Historical GE/O project format and ABI](https://github.com/plan2001-kernel/kernel/blob/c7935b85fb9bd26d5d029fdf5abced8ad060ec31/docs/PROJECT-NAMESPACES.md). No compatibility requirement; issue #84 governs migration.

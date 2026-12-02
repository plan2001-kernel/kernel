# Portable object framing: historical application format

The old mandatory GE/O payload footer is **not part of the new filesystem format**. The native filesystem exposes unmodified file bytes and stores filesystem metadata in its own object header or associated filesystem metadata blocks. Applications may use any content format, including the earlier footer voluntarily, but storage and ordinary file operations must not require it. Migrate inherited executable/manifest producers and loaders to native file access; do not retain obligatory framing solely for GE/O compatibility.

See [native storage](OBJECT-STORAGE.md) and [historical framing specification](https://github.com/plan2001-kernel/kernel/blob/c7935b85fb9bd26d5d029fdf5abced8ad060ec31/docs/OBJECT-TAIL.md). Existing code still uses the inherited contract until migrated.

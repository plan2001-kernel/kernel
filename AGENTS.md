# Plan 2001-kernel: agent instructions

## Target architecture and mandatory deletion

This branch is the OID=LBA filesystem experiment (issue #84). Read [ARCHITECTURE.md](docs/ARCHITECTURE.md) and [OBJECT-STORAGE.md](docs/OBJECT-STORAGE.md) first. Native persistent hierarchy, not GE/O or a projected durable graph, is the target. Remove GE/O/GEFS, persistent graph filesystem adapters and obsolete ABI/tools/tests/docs as replacements land. A working inherited baseline may remain during bounded migration, but no permanent dual backend or compatibility mode is permitted.

Runtime ObjectSpace remains a separate volatile capability graph. Preserve immutable OwnerID provenance, explicit attenuated/revocable Handle rights, independent processes, provider safety and device isolation. Knowing an OID, pathname or owner is not authority. No historical disk or syscall compatibility is required.

**Do not redesign IPC.** The current memory-publication regions, one RW
publisher, RO observers and WAIT/WAKE are retained. Data received through
that mechanism belongs to the recipient as a data value; the original
publisher-owned object is unchanged. Do not introduce generic kernel
message queues, send/receive system calls, FIFO, Pipe, copy transport
or new user programs as part of this storage experiment.
Current capability ABI, generic revocation and cross-owner delegation are
implemented. Do not treat the historical OwnerID-only phase as a constraint.

Whenever a phase replaces a mechanism, **remove** its obsolete code, public
ABI, wrappers/adapters, dormant providers, fixtures, tests and docs. List
exact deleted paths in the phase PR. Do not preserve old syscall numbers,
compatibility aliases, shims, dual paths or feature toggles solely for
rejected behavior. Every phase PR states Added, Deleted, Tests actually run,
NOT RUN and Remaining obsolete code. Physical deletion includes dead code;
compatibility retention is not the default.

The previous arch-reset/ownerid phases are historical and merged to main.
Keep bounded reviewable PRs, including stacked PRs during dependent phases;
do not merge without explicit approval.

This is an experimental AMD64/ARM64 operating-system kernel. AMD64 currently
has the functional full-system path; ARM64 has a verified early-boot foundation,
not an equivalent full kernel. Do not narrow the project's intended target to
AMD64 or claim that ARM64 userspace and drivers already work.

## Scope

- Persistent storage: native hierarchy with volume-scoped OID equal to the first block LBA, inline small files, direct/extent mapping, sparse support, bitmap and explicit recovery. Start with disposable disk-image tests; never format real or legacy media.
- Native directory operations and authorized root traversal are explicitly required. Do not interpret older prohibitions on paths or directories as constraints on this experiment. POSIX adapters may remain in userland; no unrelated Unix or Plan 9 syscall emulation is required.
- ObjectSpace runtime graph, explicit capability attenuation and revocation, OwnerID provenance, region IPC/WAIT/WAKE, process independence and device/console safety remain native. No new generic IPC transport, kernel tag/query language or unrelated product.
- First milestone: standalone C core, deterministic tests and Actions; inventory dependencies and report deletion/migration plan. Keep builds working. Then migrate boot, loaders, MicroPython and userland, and physically delete replaced storage paths.
- Do not install missing dependencies without owner approval. Do not touch production or main; commit only to the experiment branch or a review branch based on it. No merge to main without explicit authorization.
- Measure before adding indexes, layers or optimizations. Document untested behavior and distinguish image-backed tests from native NVMe evidence.

## Local-only work records (mandatory)

Keep all **individual task and experiment documentation** only in the agent's
own local working directory, preferably `/.agent-work/<task>/` inside the
checkout. This includes plans, reasoning notes, run logs, test outputs,
verification summaries, screenshots, intermediate results and generated reports.
The entire `/.agent-work/` directory is ignored by Git. An equivalent
directory outside the repository is also acceptable.

**Never commit or open a PR containing task-specific documentation or test
reports**, regardless of filename or directory; in particular, do not recreate
`docs/T*` reports, audit ledgers, one-off roadmaps or verification dumps. Do
not bypass the ignore rule with `git add -f`. Review staged files before each
commit and remove local reports from the staging area.

Tracked GitHub documentation is limited to **durable project-wide architecture,
interfaces, principles, goals and development instructions**. Edit those only
when an enduring requirement genuinely changes and the task calls for that
change. A test run is not by itself a reason to update repository docs.
Summarize results and checks briefly in the PR description instead. Necessary
test source code and reusable test fixtures are allowed as implementation,
but their per-run logs and reports remain local.

## Working method

Use the GitHub repository `plan2001-kernel/kernel` as canonical source; work on `experiment/lba-oid-fs` for issue #84.
There is no mandatory development host, source mirror, external MCP server,
or agent scheduler. Use the current source and only relevant documentation:
[architecture](docs/ARCHITECTURE.md),
[storage](docs/OBJECT-STORAGE.md),
[kernel interface](docs/KERNEL-INTERFACE.md), and
[workflow](docs/DEVELOPMENT-WORKFLOW.md).

Implement one bounded request. Validate actual behavior with available build
and test tools; label unavailable verification **NOT RUN**, never PASS.
Create a focused PR for review; do not merge without explicit authorization.
Do not recreate deleted test reports, roadmap stages, or speculative
documentation as background context. Historical evidence remains in Git
history and may be consulted only for a concrete need.

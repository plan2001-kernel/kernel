# ObjectSpace: native capability graph

**Target on the LBA/OID experiment branch:** ObjectSpace is a volatile runtime capability graph, not the persistent filesystem. Native directories are defined by [OBJECT-STORAGE.md](OBJECT-STORAGE.md). The inherited durable graph implementation is being removed (issue #84). No old ABI or disk compatibility is required.

## Normative concepts

- `ObjectID`: identity only. Volatile ID = `(incarnation, scope, oid)`.
  Persistent file identity is separate: volume-scoped first-block LBA plus lifetime/generation validation.
- `OwnerID`: immutable provenance and object lifecycle responsibility.
  Trusted boot may use it to issue initial capabilities; knowing the owner
  is not itself an all-access token.
- `Capability`: unforgeable, revocable, typed object reference with reduced
  rights; represented by a generation-checked process-local Handle.
- `ObjectSpace`: independent kernel object containing a multigraph of
  labeled, typed bindings. It can refer to data, processes, devices,
  regions, services and other ObjectSpaces.
- `Binding`: stable BindingID, local label, target identity/reference,
  rights ceiling, relation type, flags and generation.
- `Context`: explicitly delegated roots/capabilities used by one execution
  context. Runtime ObjectSpace has no mandatory parent tree; filesystem root and directory capabilities are separate.

Graph semantics:

```
ObjectSpace -(BindingID, label, rights, relation)-> arbitrary kernel object
```

The same object may have many bindings in one or more spaces. The same
label may name several objects: BindingID selects a particular edge.
Labels are opaque local strings, never a pathname. Space membership does
not confer ownership. Unbind removes the relation, not the object's
identity or another already opened capability. `contains`, `names`,
`uses` and `imports` are metadata: arbitrary semantics belong to
user space. Runtime graph views may represent projects, containers or modules. Native filesystem directories are distinct storage objects with unique names and hierarchical traversal.

## Authorization

The authority rules below remain applicable; GE/O-specific examples refer to inherited providers only and must migrate to native filesystem Handles.

```
allowed = valid_capability && required_rights_subset &&
          !revoked && provider_safety_conditions
```

OwnerID-equality checks have now been replaced by explicit Handle
admission for data, GE/O, region writer mapping, devices and process control.
OwnerID is immutable provenance, not a bypass or a veto for authorized access.
Creation assigns it atomically; later cross-owner writes retain the original
stored owner. Trusted boot/installer authority remains separate: untrusted
code cannot open a GE/O Space merely by guessing `init`, register privileged
program identities, or forge a process owner. No OID, label or persisted
metadata grants power without an authorized capability.

Handle copies now create explicit, bounded derivation lineages. A source Handle
with Vdelegate can call `cap_revoke(source)` to revoke **all previously
derived descendants** of that exact capability while preserving the source
and its siblings. The caller can derive new descendants afterwards.
Revocation differs from unbind, object deletion and the existing provider-
specific `obj_revoke` (e.g. permanently disabling new region mappings).
A child checks all ancestor generations on each Handle admission, so closing
the source Handle does not erase its revocation authority while it has
descendants; pinned lineage nodes outlive the original Handle.

Implemented as `ObjOpCapRevoke=57` and MicroPython `plan9.cap_revoke(h)`.
The derivation chain has a bounded depth of 128. This is an **initial generic
Handle-lineage revocation mechanism**; provider-specific OS authorizers still
need migration. In-flight calls admitted before revocation may complete;
future Handle admissions are rejected. Existing MMU mappings survive until
explicit unmap/exit and are not silently torn down.

ObjectSpace bindings derive their own capability node from the bound source.
Resolving the binding derives from that node, not directly from an object
pointer. Revoking the bound source therefore makes the binding and every
resolved Handle unusable, while unrelated source grants remain valid.
Enumeration sets the `ObjSpaceFlagRevoked` bit when a binding's lineage has
been revoked. Unbinding releases the graph edge but does **not** revoke
already resolved Handles. ObjectSpace-to-ObjectSpace edges remain weak for
object lifetime, but their *capability lineage* is pinned.

## Implemented runtime v1

The following implementation description is inherited baseline evidence. Any durable project or boot-graph behavior is superseded by the new filesystem target.

Native kind: `VkindObjectSpace=19`. Create with
`OBJCREATE(ObjKindObjectSpace=5)`. Existing object syscall family is
used rather than adding per-provider syscalls. The current universal object
ABI is **v3** (`OBJ_ABI_VERSION=3`); v2 is obsolete.

| Operation | Required capability | Result |
|---|---|---|
| `ObjOpSpaceBind=53` | space Vcontrol, target Vdelegate | BindingID |
| `ObjOpSpaceUnbind=54` | space Vcontrol | remove one BindingID |
| `ObjOpSpaceResolve=55` | space Vread | attenuated target Handle |
| `ObjOpSpaceEnumerate=56` | space Vmeta | paged edge metadata + epoch |

C layouts: `runtime/abi/objectspace.h`. Names contain at most 255 bytes plus NUL; entries grow dynamically. Enumeration
returns up to eight entries per page. Each binding
increments a generation counter. Enumeration with a previous epoch
rejects concurrent modifications, avoiding mixed snapshots.

Cycles between volatile ObjectSpaces are supported. **Caveat:** v1
space-to-space edges are weak to avoid strong-reference cycles. A target
space's independent owner must keep a Handle open. A dead target is
reported as STALE; resolve rejects it. Nonspace edges pin their target
resources until unbound. This is a deliberately incomplete lifetime
policy, not a claim of general graph garbage collection.

The graph is process-independent and can be explicitly delegated at
launch through the existing Handle inheritance mechanism. Trusted boot can
restore a single durable project selected by `obootgraph=<OID>` and install
its Handle in the bootstrap process. This does **not** create a mandatory
`ExecutionContext` root field: other processes need explicit Handle grants.
Legacy Pgrp/OContext namespace roles remain until their migration.

MicroPython API:

```python
import plan9 as p
root = p.space_new()
other = p.space_new()
data = p.obj_create(b'payload')
a = p.space_bind(root, 'src', data, p.VREAD|p.VMETA)
b = p.space_bind(root, 'project', other, p.VREAD|p.VMETA)
rows, next_cursor, epoch = p.space_list(root)
reader = p.space_resolve(root, a, p.VREAD)
p.space_unbind(root, a)
# reader retains its capability: unlink is not revoke.
```

## Persistent storage migration

The native hierarchical filesystem replaces the old durable ObjectSpace project provider. Do not implement persistent filesystem traversal as graph traversal or retain duplicate durable graph storage. Runtime graphs can refer to authorized filesystem Handles without controlling storage layout. Explicitly delegated directory roots, not graph persistence, form filesystem authority boundaries.

## Execution and IPC

Keep independent processes, capability lineage, region publication, WAIT/WAKE, and provider safety. No new IPC transport is required. The earlier GE/O-specific migration stages are historical and superseded by issue #84. Baseline implementation evidence below describes inherited code only, not the new filesystem.

## Capability lineage phase: current status

The new `Vcap` records form a tree of *grant derivations*, NOT a hierarchy
of objects or ObjectSpaces. One object can have many independent cap roots.
Every installed derived Handle retains its ancestors' lineage nodes; none of
those nodes grants access merely by being an object identifier. Revocation
increments the source node's epoch, invalidating prior descendants without
scanning other processes or graph spaces. Descendants can be closed after
revocation. Later derivation from the same source is allowed.

Full-system acceptance is in `tools/host/capability/` with its own
GitHub Actions workflow. The earlier ObjectSpace-v1 acceptance remains
required. OwnerID-equality checks have been removed after auditing the current
GE/O, device and process Handle entry points. Cross-owner authority is now
tested, including that OwnerID alone is insufficient. The trusted initial
device catalog and boot-volume setup still deliberately require their
existing bootstrap/administration gates. The volatile Handle graph does not
serialize authority on disk or automatically cancel in-flight provider work.
Independent testing of timing races, hardware device control and revocation
during active I/O is still necessary.

## Current OwnerID-independent authorization proof

`tools/host/capability/run-owner-authority.sh` boots a real AMD64 guest
with two registered nonroot OwnerIDs. The test checks positive and negative
capability admission, object-level GE/O read/write and commit, immutable
Kowner preservation, cross-owner process termination and region writer
mapping, and absence of ambient Space or program-registration authority.
The prior OwnerID fixtures retain their corruption/reboot coverage but
now test that delegated Space authority overrides owner equality.
`ObjOpOwnerInfo` and `owner_info` report provenance only.

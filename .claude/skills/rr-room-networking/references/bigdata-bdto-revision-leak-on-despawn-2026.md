# BigData `bdto` revision property leaks on despawn (2026)

> Why a room keeps requesting BigData for objects that no longer exist: when a shape container /
> BigData object is despawned, the client **never nulls its `bdto` revision room-property**, so the
> key persists in server state, and later joiners build their `RpcRequestPlayerData*` set from that
> persisted room data — requesting dead guids and blocking spawn on empty replies until the ~34 s
> BigData timeout fires.

Derived **2026-12-07** from build `20260323.14` (recflare-2026 carve); cross-checked identical on
`20250718.01`. Anchors re-verified: `0x8BACEE0 → LiteNetLibTransport$$StartClient` (2026),
`0x77E0950 → BestHTTP.HTTPManager$$SendRequest` (2025).

## The subsystem

`RecRoom.Core.Creation.BigDataTrackedObject` is the per-object revision tracker; each concrete
BigData manager (`ShapeManager`, `CircuitGroupManager`, `UGCNavMeshManager`, `AnimationGizmoManager`)
derives `BaseBigDataNetworkingManager` and exposes the paired
`RpcRequestPlayerData<Manager>` / `RpcDataResponse<Manager>` RPCs. Class and `Rpc*` names are
**unobfuscated** on both builds; use them to re-pin after any upgrade.

2026 RVAs:
- `BigDataTrackedObject`: Awake `0x1b73680`, OnDestroy `0x1b73ad0`, MasterIncrementDataRevision
  `0x1b73a10`, AuthorityIncrementDataRevision `0x1b73570`, SetDeserializedRevision `0x1b73e20`,
  get_CurrentLocalRevision `0x1b742c0`, get_CurrentRemoteRevision `0x1b74330`,
  get_DiffersFromRoomData `0x1b74380`, get_NextRevision `0x1b74480`
- `BaseBigDataNetworkingManager`: Awake `0x1b6a750`, Cancel `0x1b6a830`, OnDestroy `0x1b6a980`,
  RunAllDataRetrieval `0x1b6aa00`
- `ShapeManager`: RpcRequestPlayerDataShapeManager `0x1e99010`, RpcDataResponseShapeManager `0x1e98fa0`

2025 counterparts (for reference): BigDataTrackedObject Awake `0x1a44670` / OnDestroy `0x1a44cf0`;
ShapeManager request `0x1d65f40` / response `0x1d65ed0`.

## The revision IS a room property

Registered in `BigDataTrackedObject.Awake` under the field-name literal **`"bdto"`** (2026 literal ref
at `0x1b73771`; 2025 at `0x1a44711`). Value type **`short`** (`get_CurrentLocalRevision` /
`get_CurrentRemoteRevision` / `get_NextRevision` / `SetDeserializedRevision` all `short`).

Every writer gates on `RRNetworkView.get_IsMine` then goes through the generic-shared SynchronizedField
write trampoline — i.e. `bdto` is a genuine **view-scoped networked SynchronizedField / room property**,
not local state. (2026: confirmed in `MasterIncrementDataRevision` 0x1b73a10 →
`RRNetworkView.get_IsMine` 0x9acd230. 2025: same shape via trampoline 0x52738d0.) So its on-wire key
follows the same `<view>`-namespaced SynchronizedField scheme as the other room properties
(see [synchronized-field-room-property-batching-2026]).

### Exact wire key (2026)

Same **op-102/103 SynchronizedField system** as `SD_ICA`/`P5.HEALTH` — **not** a separate dynamic-state
event code (the `OnDynamicStateDidInitialize` wiring in `Awake` is re-registration timing, not a distinct
channel). `Awake`'s generic register wrapper (`0x8028130`) calls the manager
`RecRoom.Networking.SynchronizedFields.QPOMEWQYEQO$$HABPSKKWKPO` (`0x9adedf0`), which builds the key as
**`String.Concat(<ownerPrefix>, ".", "bdto")`** (`"."` at `0x9adee15`, final `Concat` tail-jump at
`0x9adee9c`). `<ownerPrefix>` is a per-owner-type virtual call on the owner (resolved `0x9adee6d` →
`call r8`); the player sibling `SOOMCABFMPG` (`0x9adf8a0`) uses `"P{0}.{1}"`, a networked view supplies
its own view-scoped prefix. So the key is **`<viewPrefix>.bdto`** and *would* contain ASCII `62 64 74 6f`.
Value stored as a `short` at object `+0x48` (`JHHRIVYTJMP` 0x1b73910: `movzx edi,dx; mov [rbx+0x48],di`)
→ generic setter `0x65a7880`.

> ⚠️ **Unresolved, gates the server fix — confirm by capture.** A live dev-trace grep (property-write
> hex heads, 4 accounts) found **zero** `62 64 74 6f`. Two possibilities, not statically disambiguated:
> (1) those captures simply had no revision bump (op-102 sends full ASCII keys, so `<id>.bdto` *would*
> show if written) — most likely; or (2) the `short` is folded into the object's serialized
> **dynamic-state blob** (the `+0x40` JToken + `SetDeserializedRevision` 0x1b73e20) instead of a
> standalone op-102 delta — the generic setter `0x65a7880` is generic-shared with 0 literal refs, so it
> couldn't be bound to standalone-flush vs object-state-serialize. **If (2), there is no standalone
> `<id>.bdto` key to drop** — the revision dies with the instantiate and the real leak is the cached
> `RpcData`/BigData payload or the manager's persisted request source, not a property key. Disambiguate:
> in a capture where shapes were created/edited, grep room properties for `90104.bdto` (known 9xxxx view
> ids). Present → case 1, build the key-drop. Absent → case 2. (Also pins the `<viewPrefix>` spelling —
> decimal view id vs hash — which the static trace left open.)

## ⭐ OnDestroy does NOT clear it — the leak

`BigDataTrackedObject.OnDestroy` (2026 `0x1b73ad0`) does **exactly three things** and touches no room
state:
1. base `RRNetworkBehavior.OnDestroy`,
2. one **in-memory** manager-collection `Remove` (pulls `this` out of the live registered set),
3. `Dispose` of its local JToken field (`@0x40` on 2026, `@0x38` on 2025).

**No `SetProperties`, no null write, no room-scope call.** 2025 `OnDestroy` (`0x1a44cf0`) is byte-for-byte
the same shape. So `RpcMasterDespawn` (executed by master) or a maker-pen delete leaves the `bdto`
revision entry **orphaned in server-persisted room state**. No room-reset / master-change cleanup path
nulls it either (production: an inheriting master in @Far1nite's Dorm answered 525 empty requests;
real Photon presumably GC'd owner-scoped props for free, which a self-hosted relay does not).

## Why joiners request dead guids (request set is room-data-driven)

The despawn removes the **instantiate events from the room cache** (production: cache-6 removals drop
the cached instantiates, count fell 127→67). A later joiner therefore **never instantiates** those
objects, so their `BigDataTrackedObject.Awake` never runs and they are **never in the live registered
collection** — yet joiners still request those ~40 guids. Conclusion: the `RpcRequestPlayerData*` set
is built from **persisted room data (the leaked `bdto` entries)**, not the live/instantiated set. A
`bdto` key for a never-instantiated / despawned view still gets requested and **blocks spawn** on the
reply.

Honest limit: the literal enumeration instruction is behind async + interface dispatch — 2025
`RunAllDataRetrieval` → `<...>MoveNext` (marker `"BigData Data Retrieval"`) → an interface-dispatched
provider (`GDDFOMHBNHP` on 2025), which the static tools can't bind to a concrete loop. The
"room-data-driven" conclusion rests on the cache/registration logic above + the OnDestroy result,
not on reading the loop source.

## Empty reply + retry (secondary, partly inferred)

`RpcDataResponse<Manager>` with payload `[guid, [0]]` (empty) is the owner answering "no live object
for that guid" — exactly the leaked-key case (owner destroyed it locally). `BigDataTrackedObject`
carries static consts **`REREQUEST_DATA_INTERVAL`** and **`WAITING_FOR_RPC_DATA_TIMEOUT`**, consistent
with: the requester **re-requests on an interval until the ~34 s timeout**, treating an empty reply as
"not ready, retry," not "give up." Retry-vs-terminal is inferred from the const names, **not**
disassembly-confirmed.

## Instantiate code → server mapping

Runtime shape containers ride **per-container code-29 `RR_NetworkInstantiate`**, not code-31 bulk
(production: 74 individual cached instantiates for view ids 90104–90221, removed by 76 cache-6 removals,
one per id — a bulk would be 1–2 bulk ids). Creation RPCs:
`ShapeCreationContext.RpcMasterRequestNewShapeContainer` `0x1bf6870` /
`RpcOnNewShapeContainerRequestResult` `0x1bf6950` (the result handler is the success callback, not the
instantiate — the actual instantiate is the standard ObjectModel path). Identity **key 8 = the
instantiation/view id (int)**, builder `DGCCBGOLMZP.ZJUWMZTPQXS` `0x9ABBED0`
(see [room-cache-removal-semantics-2026]). So the server maps **code-29 removal → key 8 = container
view id → drop `<view id>.bdto`**.

## Server fix

When a cache-6 removal / instantiate removal drops a BigData object's view, **also drop that view's
`bdto` (`short`) revision room-property** (write/treat it as null), keyed off the code-29 removal's key-8
view id. The client never nulls it, so this one cleanup removes both the leak and the reason later
joiners request the dead guid. **Gate on the capture check above** — if the `<id>.bdto` key never
appears in room properties (case 2), drop the cached `RpcData`/BigData payload for that view instead.

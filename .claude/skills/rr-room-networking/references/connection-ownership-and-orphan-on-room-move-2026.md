# Connection ownership, and how a room move orphans the previous connection (2026)

> Why a client that moved from one voice-server address to another kept the **old** connection alive
> for 45 minutes — sending event 28, answering pings — and closed it only at process quit, with no op
> 106. **Each room/voice connection is a fully isolated `HVFCFCFDHNM` object that owns its own NGO
> `INetworkManager` + `LiteNetLibTransport` + peer.** A move spins up a *new* connection and makes it
> the facade's "current" one; the old `HVFCFCFDHNM` is never handed to `Disconnect()`, becomes
> unreferenced by the facade, and its NetworkManager keeps running on its own update loop until
> application teardown. Nothing sweeps orphans. **Because the connections are isolated, the server can
> safely drop a stale peer at the transport level without affecting the room the player moved to.**

Derived **2026-12-09** from build `20260323.14` (recflare-2026 carve) for Tachyon request #24 (the
Q4 follow-up to [departure-handover-master-not-adopted-2026](departure-handover-master-not-adopted-2026.md)).
Anchor re-verified `0x8BACEE0 → LiteNetLibTransport$$StartClient`.

## The connection object — `RecRoom.Networking.HVFCFCFDHNM` (typedef #59471, 14 fields)

```
+0x10  Unity.Netcode.INetworkManager   DPVLSGASONR  (k__BackingField)  <- its OWN NGO manager
+0x18  RecRoom.Networking.ClientState  IRPAJSSHDOP                     <- 9 = Joined
+0x20  System.Diagnostics.Stopwatch    QCQRAWCKWYF
+0x28  int                             DKRFIKQXANV
+0x40  RecRoom.Networking.DGGDXSNNWDX  CXYEGXOMRFD
+0x48  RecRoom.Networking.XVNVAXEZCRZ  MJJONTTKONL                     <- the peer/connection (Disconnect checks !=0)
+0x58  System.Exception                VJABYNBBHYL  (last error)
```

`PXCIBBOTYOG()` returns the `LiteNetLibTransport` for this connection; `TXXUJRYYWVI()` the
`ClientState`. **Every connection carries its own `INetworkManager` at +0x10** — RR does *not* use one
global NGO singleton; it runs a separate `NetworkManager` + transport per connection. So two
connections (e.g. unit 7779 and unit 7776) are two independent `HVFCFCFDHNM` objects with independent
transports, independent room caches, and independent per-connection message handlers.

`ClientState` values seen on the wire paths: **9 = Joined**, plus `0xd`/`0xe`/`0xf` transitional
states checked in `Connect`/`Disconnect`.

## Q1 — ownership and lifecycle

- **The active connection is an `HVFCFCFDHNM`** holding `INetworkManager` (+0x10), its
  `LiteNetLibTransport` (via `PXCIBBOTYOG`), and the peer (+0x48). Room op dispatch, the event queue
  ([departure-handover-master-not-adopted-2026]), and event-28 production all run off *this* object's
  NetworkManager.
- **The facade `RecRoom.Networking.PEJBWBFHLBI` is static** (`static void Disconnect()`, etc.) and
  routes through a manager singleton it holds in a static field; that manager tracks a **single
  "current" connection**. `PEJBWBFHLBI.Disconnect` `0x9A90150` reads the singleton → `[+0x20]`
  (current connection) and disconnects **only that one**. There is no facade-level registry of every
  live connection.
- **Connections are created through the UJect DI container**, not a direct `new` — `HVFCFCFDHNM..ctor`
  `0x9A99F70` and `Connect` `0x9A94F50` both have **0 direct callers** (instantiated/invoked via DI +
  the NGO transport-event interface). `Connect` also tears down WebRTC/voice (`DelegateNativeOnClose`)
  as part of (re)connect, i.e. **voice rides the same per-connection object**.
- **How many at once:** no hard limit — the manager keeps one *current* reference; any number of
  previously-current connections can still be alive but unreferenced (orphaned). Production showed 2.
- **`Connect` does not close a previous connection.** `0x9A94F50` operates entirely on its own `this`
  (checks `this.ClientState` at +0x18, tears down `this`'s WebRTC, starts `this`'s transport). It has
  no reference to, and never disconnects, a prior connection.

## Q2 — why the move skipped `Disconnect()` on the previous connection

A move to a different server address creates a **new** `HVFCFCFDHNM` (new NetworkManager + transport)
and makes it the manager's **current** connection. `Disconnect()` (and therefore op 106) is only
invoked on the **current** connection. So:

- The **abandoned Dorm attempts** each *were* the current connection while active, so when the client
  gave up on them `HVFCFCFDHNM.Disconnect()` ran normally → **op 106 then transport close** (exactly
  what clients 57 and 525 did).
- The **original WinterCenter (7779) connection stopped being current** the moment the Dorm connection
  was made current. From then on, nothing pointed `Disconnect()` at it. It was never left at the room
  level.

⚠️ **Inferred (not pinned to the exact go-to-room method):** the go-to-room / Dorm-"opening in
progress" path swapped the current-connection reference to the new connection **without first calling
`Disconnect()` on the old one** (or the old leave was skipped because its state was no longer the
expected `Joined`). This is the single mechanism consistent with every observation; the specific
orchestrator method that should have left 7779 was not located (the leave is driven through the NGO
transport-event interface, so `Disconnect` has no direct caller to trace). The candidate "attempt-1
overwrote the current reference before closing the old" from the request matches this exactly.

## Q3 — client-side orphan expiry: there is none

Each connection's `INetworkManager` runs its **own** update loop, so an orphaned connection keeps
pumping: it sends event 28 (its own avatar sync), answers pings, and maintains its LiteNetLib peer —
**independently of whether it is the facade's current connection.** No orphan sweep, no "not my room"
gate on inbound traffic, and no "room no longer current" timer was found: inbound on the orphan's
transport is handled by the orphan's own per-connection dispatcher in isolation. **An orphaned
NetworkManager lives until something calls `Shutdown` on it — which, for a connection the facade no
longer references, is application teardown.** ⇒ The client will **not** clean up a stale connection on
its own; the server should.

## Q4 — safe server-side teardown (the key answer)

**Dropping the stale 7779 peer cannot knock the player out of the 7776 room, because the two
connections are separate `NetworkManager`/transport/room-state objects.** A transport-level LiteNetLib
disconnect of the stale peer fires **only that orphaned NetworkManager's** disconnect callbacks; the
current connection (a different `HVFCFCFDHNM` at the facade's `[+0x20]`) is untouched. This is the
recommended teardown: **disconnect the stale peer at the transport level** as soon as the account is
approved into another instance.

- **Transport disconnect vs room-level notice:** prefer the **transport disconnect**. There is no
  kick/evict opcode (see [room-opcode-permissions-and-master-election-2026]); `105` is "a *remote*
  player left", not "you are kicked", and it would be processed by the **orphan's own** dispatcher
  anyway. A transport close is the clean way to end that specific peer. A room-level notice buys
  nothing and risks being handled on the wrong object.
- ⚠️ **One residual risk to verify by test:** confirm no *game-level* disconnect subscriber is bound
  to the orphaned connection's NetworkManager in a way that routes to a global "return to menu / voice
  timeout". The facade tracks only the current connection, so a detached orphan's disconnect *should*
  stay local — but because this depends on who subscribed to that specific NetworkManager's
  `OnClientDisconnect`, do one controlled drop of a known-stale peer and confirm the player stays in
  their moved-to room before dropping them at scale. Expectation from the structure: safe.

## Q5 — the quit close (transport disconnect, no op 106)

op 106 `RR_Leave` is emitted **only** by `HVFCFCFDHNM.PNWWEBAIAPC` `0x9A97770` (writes `0x6a`), called
from `HVFCFCFDHNM.Disconnect` `0x9A95650` **only while `ClientState == Joined` with a live peer**. The
19:45:55 close with no 106 is the orphan's `NetworkManager.Shutdown` / `DisconnectLocalClient`
(`LiteNetLibTransport.Shutdown` `0x8BACE70` / `DisconnectLocalClient` `0x8BABFF0`) firing at
**application teardown** (or `DisconnectAll` on quit), which closes the transport **without** going
through the op-106 branch. So: an orphaned connection that never received `HVFCFCFDHNM.Disconnect()`
can only end by a transport-level stop — exactly a raw disconnect packet with no 106, whenever the
process finally stops its NetworkManagers.

## Summary for the server

- Connections are isolated per-`NetworkManager`; closing the stale one is **safe** for the current
  room (verify once by test).
- The client will **not** reap an orphaned connection before quit — **the server must** proactively
  disconnect stale peers (transport-level), ideally the moment the account is approved elsewhere.
- Do not expect op 106 from a moved-away connection; absence of 106 + a late transport close is the
  normal signature of an orphaned connection dying at quit.

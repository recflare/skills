# Departure-handover master is never adopted, and the handed-over master serves nothing (2026)

> Why a client made master by a server **departure handover** answered zero spawn requests for 90
> minutes and nobody re-elected: **the client adopts a new master ONLY from a server→client `102`
> whose mask includes `MasterClient` (mask 1).** A master change stuffed into the **`105 RR_RemotePlayerLeft`** notice
> is *not* applied — op 105's leave handler (`OnPhotonPlayerDisconnected`) never sets the master from
> the payload. And client-side re-election on a peer's departure is **master-only**, so when the master
> itself leaves, every remaining (non-master) client bails and waits for the server's `102` mask-1.
> If the server never sends `102` mask-1, the room is stranded permanently.

Derived **2026-12-08** from build `20260323.14` (recflare-2026 carve) for Tachyon request #23. Anchor
re-verified: `0x8BACEE0 → LiteNetLibTransport$$StartClient`. Extends
[room-opcode-permissions-and-master-election-2026](room-opcode-permissions-and-master-election-2026.md)
and [player-spawn-handshake-212-450-2026](player-spawn-handshake-212-450-2026.md).

## The server→client op is enqueued, then dispatched to a PUN callback

`HVFCFCFDHNM.UTXSJFMIQSN(senderClientId, FastBufferReader)` `0x9A98870` requires `senderClientId==0`
and switches on the op byte. Each accepted op (`7,101,102,103,104,105`) routes to a **per-op reader
trampoline** that deserializes the payload and then calls the common producer
`HVFCFCFDHNM.RVUFECEGSGI` `0x9A97EC0`, which packages `{opCode @+0x10, flag @+0x14, payload @+0x18}`
into an event object and **enqueues it under a `Monitor` lock** on `[this+0x30]`. The main-thread
consumer drains the queue and raises the PUN-layer callbacks.

**The four readers are distinct generic instantiations — the key fact:**

| op | reader trampoline | payload type |
|---|---|---|
| 101 `RR_JoinResponse` | `0x3b30e40` | (join response) |
| 102 `RR_RoomUpdate` | `0x3b30c80` | `NetworkedRoomData` — **carries the `RoomDataFields` mask + `masterClientId` + `previousMasterClientId`** |
| 103/104 `RR_PlayerUpdate`/`RemotePlayerJoined` | `0x3b30ba0` (shared) | `NetworkedPlayerData` |
| **105 `RR_RemotePlayerLeft`** | **`0x3b30d60`** | its **own leave struct — NOT `NetworkedRoomData`, NOT `NetworkedPlayerData`** |

➡️ Because op 105 uses a reader **different from op 102**, it does **not** deserialize a
`NetworkedRoomData`, so a `[u8 mask=9][u64 newMaster][u64 previousMaster]` triple appended to a `105`
is **not parsed as a `MasterClientChange`**. Trailing bytes beyond the leave struct are read against
the leave struct's own fields or ignored; there is no mask-9 master-change path on op 105.

## Q1 — the client adopts a master ONLY via `102` mask-1

The op-105 consumer is **`PUNNetworkManager.OnPhotonPlayerDisconnected` `0x15DF930`** (join side =
`OnPhotonPlayerConnected` `0x15DF920`). Walking it end-to-end: it reads the departed player, runs a
**gated re-election**, and issues the per-player RecNet disconnect REST call. **It never calls
`OnMasterClientSwitched` and never sets the master from the op-105 payload.**

The *only* path that sets the believed master is `PUNNetworkManager.OnMasterClientSwitched`
`0x15DF0A0`, driven by a server→client `102` whose mask includes `MasterClient` (see the prior
election note). So:

- A departure handover announced **only** inside op 105 ⇒ **no client ever updates its believed
  master.** They keep whatever the last `102` mask-1 told them (here: the departed 716).
- The fix is not client-side. **The server must announce every master change with `102` mask
  `MasterClient` (mask 1)** — the compare-and-set/announce channel the client actually consumes.
  Embedding master fields in `105`/`104`/`106` is silently dropped.

## Q3 — re-election on a peer departure is MASTER-ONLY (so a master-leave strands the room)

`OnPhotonPlayerDisconnected`'s very first gate is the **master-authority predicate**
`PEJBWBFHLBI.UDLRDKXWCRK` `0x9A92510`:

```
0x15df973  call 0x9a92510 (UDLRDKXWCRK)   ; local client holds master authority?
0x15df97a  je   0x15dfb01                 ; NOT master -> skip EVERYTHING, minimal cleanup only
           ... (master-only block) ...
0x15dfa7d  call 0x15dcac0 CalculateBestCandidatePlayer ; je skip
0x15dfa91  call 0x15dd7e0 LQVIUHRNORB      ; perform the switch (-> SetMasterClient / 102 mask 9)
0x15dfaf7  call 0x94fcdc0 RecNet.Matchmaking RFWLFXRXQKX ; REST disconnect for the departed
```

`UDLRDKXWCRK` reads the networking singleton → `[+0x20]` (room/session) → `[+0x80]` (the master-client
ref), null-checks it, and compares it against a static (the local player): a master-client check.
(The exact obfuscated identity is a master-authority predicate, not byte-proven to be literally
`get_IsMasterClient`, but it gates both this block and the spawn handler below — both master-only.)

Consequence: **only the current master reacts to a peer leaving.** When the *master itself* leaves,
every remaining client is a non-master, so all of them **bail at gate 1 and never self-elect.** They
wait for the server to assign and **announce** a new master via `102` mask-1. This is the
server-authoritative / departure-handover model: the server picks the successor; the clients adopt it
only on the `102` mask-1. (There is a separate `SessionManager.MasterTryForceSwitchToNewBestMaster`
force-switch path for an unhealthy/leaving master per the election note; it did **not** fire for the
remaining clients here — consistent with a room that defers master assignment to the server. Exact
trigger not fully traced; ⚠️.) The 90-minute silence with zero `SetMasterClient` is the expected
outcome of a handover announced on the wrong op, not a client bug.

## Q2 — why the handed-over master answered no spawn requests

`RecRoomSceneManager.RpcMasterRequestPlayerSpawn(byte requestId, RPCInfo)` `0x260CB10` (the 212
handler on the master) is gated on the **same** `UDLRDKXWCRK` master-authority predicate:

```
0x260cb5b  call 0x9a92510 (UDLRDKXWCRK)  ; am I the master?
0x260cb62  je   0x260cb89               ; NO -> return, no spawn, no 450
0x260cb84  call 0x277a5b0 SceneSpawnManager.MWGUQHEKJXD ; YES -> pick spawn point, send 450
```

So the master's spawn reply is `SceneSpawnManager.MWGUQHEKJXD` `0x277A5B0` → **450
`RpcSpawnNewPlayer`** (see the spawn-handshake note). A client that the **server treats as master**
but that **does not itself believe it is master** (because it never got `102` mask-1) fails
`UDLRDKXWCRK` and **silently drops every forwarded 212** — it does not even attempt a spawn point.
That is exactly the observed "master forwarded 243 requests, answered none."

**Silent-master detection, server-side:** the master is healthy if it emits **450 `RpcSpawnNewPlayer`**
(the spawn reply) in response to forwarded **212**s. A master that receives 212s and emits no 450 for
them is not holding authority — almost always because it was never sent `102` mask-1 naming it.

## Q4 — connection lifetime across a room change (partly traced)

- **op 106 `RR_Leave` is the graceful-leave signal.** `HVFCFCFDHNM.PNWWEBAIAPC` `0x9A97770` writes
  `0x6a` (=106) into a FastBufferWriter and sends it on the control plane (nType 5). It is called from
  `HVFCFCFDHNM.Disconnect` `0x9A95650` **only when** `ClientState ∈ {9 Joined, 14}` **and** a
  connection exists (`[this+0x48]≠0`).
- Therefore **no op 106 ⇒ `Disconnect()` was not called on that connection while Joined.** The move to
  the second voice-server address (7779→7776) did **not** orderly-leave 7779; the old connection
  lingered and was finally torn down by the **LiteNetLib transport** itself (the raw disconnect packet
  the server saw ~45 min later), not by an RR leave.
- The two simultaneous source ports from one process indicate the client ran a **separate
  transport/NetManager per server address** and spun up the new one without tearing the old one down.
  `LiteNetLibTransport` exposes `DisconnectLocalClient` `0x8BABFF0` / `Shutdown` `0x8BACE70` for the
  transport-level close. ⚠️ **Not traced:** which room-change orchestrator is supposed to call
  `Disconnect`/`Shutdown` on the old connection (`Disconnect` has 0 direct callers — invoked via the
  NGO transport-event interface), and why it didn't here. Expect op 106 before an *orderly* leave;
  do **not** rely on it — a backgrounded/failed-leave path closes with only a transport disconnect.

## Q5 — event 28 confirmation

`28 RR_NetworkSynchronization` is the per-frame avatar pose stream, produced **per networked view**
and sent **per connection** (the master kept emitting it on 7779 while its 7776 join was failing).
Full anatomy in [avatar-movement-stream-event-28-2026](avatar-movement-stream-event-28-2026.md): a
bit-packed `BitPacker` stream of 4 `NetworkTransform` sub-poses, not a 100-byte opaque array — the
~100 bytes is the framed bit-stream. It is **not** tied to master authority and keeps flowing
regardless of the master mess.

## Server fix (actionable)

1. **Announce every master change with `102` mask `MasterClient` (mask 1)** carrying the authoritative
   `masterClientId`. Do this on a departure handover too — **in addition to** (not instead of) the
   `105` leave notice. Without it, no client adopts the new master and the handed-over master won't
   serve. (The `105` can still carry the departed id; just don't expect the master fields on it to do
   anything.)
2. On a **master departure**, pick the successor and send `102` mask-1 immediately — clients will not
   self-elect (re-election is master-only), so the server is solely responsible for the announcement.
3. **Detect a silent master**: forwarded `212` with no `450` reply ⇒ that client isn't holding
   authority; re-send it `102` mask-1 (or hand off again) rather than continuing to forward 212s.
4. Treat a connection that closes with a **raw transport disconnect and no `106`** as an ungraceful
   drop (backgrounding / room-change without leave); don't wait for a `106` that may never come.

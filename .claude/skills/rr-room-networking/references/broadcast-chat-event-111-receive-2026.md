# Event 111 `RR_BroadcastChatData` — receive path & sender-actor handling (2026)

> Build `20260323.14`. Derived **2026-12-02** from the metadump2026 carve. Resolves the
> "not yet derived" 111 row in
> [room-opcode-permissions-and-master-election-2026](room-opcode-permissions-and-master-election-2026.md).
>
> **The 111 receive path NEVER reads the transport sender actor number.** The speaker's identity is
> taken entirely from the **`AccountId` field inside `BroadcastMessageData`**. The server may forward
> 111 with sender actor = the real actor, `0`, or `-1`; it is ignored. There is **no "sender must be
> in the room player list" gate** — an unknown account falls back to `LocalPlayer` and still renders.

## Inbound dispatch chain

| step | method | RVA | what it does |
|---|---|---|---|
| 1 | `BroadcastingManager.PRNEQBDRQEI(VZZVUJOFUEN evt)` | `0x1098370` | the registered event handler. Reads the **event code** off the event via an interface slot; `cmp al, 0x6f` (**111**) — anything else returns. Pulls the **payload** (interface slot 2), type-checks it is `RecRoom.Networking.BroadcastMessageData` (`cmp [payload.type+0x28], typeof(BroadcastMessageData)`; mismatch → cast throw). Copies the 32-byte struct and calls MQSSYPIEWDT. **No sender read.** |
| 2 | `BroadcastingManager.MQSSYPIEWDT(this, BroadcastMessageData*)` | `0x1097520` | resolves the speaker and the target `PlayerChat`. **No sender read.** |
| 3 | `PlayerChat.ReceiveBroadcastRoomChat(...)` | `0x1527810` | builds the chat record and calls `ReceiveRoomChat` `0x15279c0`. |

Send side (for reference): `BroadcastingManager.JHUCTDAUVKQ` `0x1096fb0` builds the struct from
`Player.LocalPlayer` `get_PlayerAccountId` / `get_PlayerName`, wraps it in event container
`BJJNNDTQGRE` `0x9ad40b0`, and raises 111.

## How MQSSYPIEWDT picks the speaker (the important part)

```
; --- top state gate (local BroadcastingManager state; NOT per-sender) ---
0x1097598 cmp byte [this+0x5e],0        ; je return     (+0x5e set on Connect by TABKYURXSIN)
0x10975a2 ... [this+0x5f] / [this+0x60]                 ; proceed iff +0x5e!=0 AND (+0x5f==0 OR +0x60!=0)

; --- resolve speaker by ACCOUNT ID from the payload ---
0x10975e7 movd ecx, <struct+8 = AccountId>
0x10975ed call PEJBWBFHLBI.LFTZYTJFMLB(accountId,1,0)   ; search networked-player registry [mgr+0x80]
0x10975f2 test rax,rax / je -> rbx=null                 ; NOT FOUND -> null
          ... WOTYDRVUOHK(rax) -> Player rbx
0x1097625 op_Inequality(rbx,null)                       ; found & alive?
0x109763c   get_NetworkedPlayer(rbx)
0x1097659   sub_2350(slot 6, netPlayer)  je return      ; comms-restriction check (found path only)
0x1097683 op_Equality(rbx,null)                         ; NOT found ->
0x10976a3   rbx = Player.LocalPlayer                    ; *** FALLBACK TO LOCAL PLAYER ***
0x10976b4 rcx = [rbx+0x1c0]  (PlayerChat)
0x10976fb call ReceiveBroadcastRoomChat
```

- **Found** (account present in the receiving instance): line is attributed to that player's
  `PlayerChat`, after a comms-restriction check.
- **Not found**: falls back to `Player.LocalPlayer`'s `PlayerChat`. The static path reaches the chat
  buffer/feed insert, **but a 3-instance live test (2026-12-03) proves the fallback line is NOT
  visibly rendered** — chat from an account not resolvable in the receiving instance never appears.
  So **a resolved speaker is required in practice.** (Correcting the earlier claim that the fallback
  renders.)

### Resolution requires a roster identity AND a spawned Player

`LFTZYTJFMLB(accountId, 1, 0)` `0x9a90e90` searches the networking player manager
`PEJBWBFHLBI`'s registry `GIWROPIUCYR` (`[mgr+0x80]`, interface slot 12) by **account id**, returning
a `JNIVCIZIPSX` player identity. `MQSSYPIEWDT` then calls `FEDRAUEFCIA.WOTYDRVUOHK(JNIVCIZIPSX)`
`0x218db00`, which fetches the **spawned `Player`** via interface slot 10 and `as Player` — returning
**null if there is no spawned Player**. Either miss (no identity, or identity without a spawned
Player) routes to the LocalPlayer fallback, which does not visibly render. So the minimum for a
cross-instance line to display is: the sender's **account resolvable in the receiving instance's
player registry _with a spawned `Player`/avatar_** — a roster-only "ghost" without an instantiated
Player is not enough. This is why only the mirrored broadcaster's lines show, and no listener's do.

⚠️ The exact point at which the fallback line is suppressed (self-attribution in the room-chat-log UI
binding vs the `OnlineRestrictions.ORLRJHORXFE` MessageType-0 gate reading the local player's
restrictions) is **not statically pinned** — the chat-log UI binding and `ORLRJHORXFE` are
generic/inlined past what these tools follow. The observable rule stands: **no resolved speaker → no
display.**

### `PlayerChat.ReceiveBroadcastRoomChat` gate

`HNPNWPEGLKF(this, MessageType, 0)` `0x1526160` switches on **MessageType** (0/1/2/3) and calls
`RecRoom.OnlineRestrictions.HFISIFUYFYG` comms-permission checks (MessageType 0 → `ORLRJHORXFE`
`0x9d73320`). Returns false → the line is dropped. This is a **local comms-permission** gate, not a
sender/roster gate. There is also an emote-bubble sub-branch gated on `isLocal==false && Emote==-1 &&
Message!=""`.

## State fields on `BroadcastingManager` — the top gate (fully pinned)

| off | meaning | source |
|---|---|---|
| `+0x5c` | `IsBroadcasting` (bool) — **broadcaster=1 / listener=0** | `Connect(bool)` 0x1095c50: `sete` on `arg==1` |
| `+0x5d` | `IsConnected` (bool) — 1 for both roles | `Connect` 0x1095f2a |
| `+0x5e` | game-config flag **`BroadcastManager.IsRoomChatBroadcastSupported`** (global) | `Connect`→`TABKYURXSIN` 0x1098bc0 (end of Connect, both roles) |
| `+0x5f`,`+0x60` | `SqlByte` of **`PlayerEvent.SupportMultiInstanceRoomChat`** (`+0x5f`=`m_fNotNull`, `+0x60`=`m_value`) | `Connect` 0x109633c + `IIXJTWPCUIP` 0x1096eb0, written **only when** `PlayerEvent.IsMultiInstance`(+0x78)==true **and** `PlayerEvent.PlayerEventId`(+0x10) == local `RoomInstance.EventId` (`Matchmaking.HBIPLOLFBGY()`→`RoomInstance`+0x38) |

Gate proceeds iff: `+0x5d (IsConnected) && +0x5e (IsRoomChatBroadcastSupported) && ( +0x5f==0
(no record) || +0x60!=0 (SupportMultiInstanceRoomChat) )`.

⚠️ **This gate is SYMMETRIC and is NOT the broadcaster-vs-listener discriminator.** Three facts kill
that theory:
1. **`RoomInstance.EventId`** matches `PlayerEventId` for **every** instance of the event, so the
   record applies on both the broadcaster's and the listener's instance (`+0x5f`=1 on both), with the
   same `SupportMultiInstanceRoomChat` value (same `PlayerEvent`). Both evaluate the gate identically.
2. The **send path `JHUCTDAUVKQ` 0x1096fb0 has the byte-identical gate** (`0x1097008`–`0x1097059`).
   Since the broadcaster demonstrably **sent** 111 (listener displayed it), the broadcaster **passes
   the gate** — therefore it also passes the identical receive gate.
3. On the receive side, an unknown `AccountId` falls back to `LocalPlayer`, and in `ReceiveRoomChat`
   the `this.Player == LocalPlayer` branch (0x1527aed) **skips** the remote-speaker comms gate and
   reaches the buffer insert — i.e. the fallback statically **does** render into the chat buffer.

So the line IS delivered to the broadcaster's chat buffer. The broadcaster "shows nothing" because
**visible attribution needs the sender's account to resolve to a present (mirrored) player** — the
listener (account 205) is not mirrored into the broadcaster's instance, so there is no avatar to
carry the speech bubble; the fallback attributes it to `LocalPlayer` instead. The reverse direction
works because the broadcaster **is** mirrored into the listener instance (`IsBroadcasted`), so
`LFTZYTJFMLB` resolves it and the bubble lands on the mirrored avatar. Remaining un-pinned (delegate
indirection, 0 direct refs): whether `PRNEQBDRQEI` is subscribed on both connections, and the
`OnlineRestrictions.ORLRJHORXFE` MessageType-0 result on each client.

## `RecRoom.Networking.BroadcastMessageData` (typedef #60562) — serialization order

`SerializedType` tag = **61 `0x3d`** (`BroadcastChatData`, see
[serialized-type-codec-and-forwarded-frame-crash-2026](serialized-type-codec-and-forwarded-frame-crash-2026.md)).
Body in declaration order (confirmed against the live payload):

| # | field | CLR | wire | live sample |
|---|---|---|---|---|
| 1 | `Emote` | short | i16 | `ff ff` = **-1** (no emote) |
| 2 | `MessageType` | int | i32 | `00 00 00 00` = 0 |
| 3 | `AccountId` | int | i32 | `cd 00 00 00` = **205** |
| 4 | `PlayerName` | string | i32 len + UTF-16LE | `06 00 00 00` + "devin1" |
| 5 | `Message` | string | i32 len + UTF-16LE | `06 00 00 00` + "global" |

The leading **`02 00 00 00`** in the capture is **not** part of `BroadcastMessageData` — it belongs to
the outer RR event container (`VZZVUJOFUEN`), which the handler unwraps via interface slots before the
typed value (`3d …`) is read. It is the event's param/entry count, not chat data.

## Answers / server guidance

1. **Sender actor number required by the client: none.** It is never read on the 111 receive path.
   Forward with the real actor; do not synthesize `0`/`-1`. The observed "actor 4 not in the
   broadcaster's roster" is **not** why that direction shows nothing.
2. **Identity is the payload `AccountId`/`PlayerName`.** To attribute a line to a real mirrored
   avatar, the sender's **account** (not actor) must exist in the receiving instance's player
   registry — otherwise the client renders it against `LocalPlayer`.
3. **The asymmetry is receiver-side broadcast state, not the roster.** The direction that works
   (into the listener instance) is the subscriber role; the direction that fails (into the broadcaster
   instance) differs only in the top state gate (`+0x5e/+0x5f/+0x60`), driven by the
   `RecNet.Matchmaking` per-instance broadcast **authorization**, which the server controls — not by
   any room-event message.
4. **Fix for "everyone in every instance sees everyone's chat":** mirror **every** instance's members
   into **every** other instance's roster (symmetric mirroring, same `IsBroadcasted` entry shape that
   already mirrors the broadcaster), **and** make the per-instance broadcast authorization state
   non-denying for every participating instance so the receiver top-gate passes. Keep forwarding the
   111 payload **verbatim** — do not rewrite its length prefixes (a mismatch desyncs every receiver,
   see the codec-crash note).

⚠️ Confidence: the sender-actor-ignored finding and the `LocalPlayer` fallback are **read directly**
from the handlers (definitive). The top-gate (`+0x5e/+0x5f/+0x60`) being the live discriminator for
the broadcaster-side drop is **inferred** from the field sources; confirm by capturing those three
bytes on each client, or simply test symmetric mirroring + authorization live.

---

## 2026-12-07 follow-up — the SEND side, MessageType, and the "no system-chat" result

Driven by new captures (two runs): a **non-broadcasting** member sends its chat line as **event 111
only** (no RPC 80); a **broadcasting** member sends **both** `RpcChatMessage` (RPC 80) on its own view
**and** 111. Server forwards 111 to the event's other instances; a listener's 111 in another instance
never displays (speaker not spawned there).

### Two independent send paths (`RecRoom.Players.PlayerChat`)

Submit entry `LocalSendChatMessage(message, MessageType, canned?, playAudioForLocal, reactionMeta)`
`0x1526b70` → `FRVETTZLTPF` `0x1525ce0` → coroutine `PJINAAMCFCG` `0x1526f10` → worker
**`TRADAOZKQWQ` `0x1528600`**. Two sends exist and they are **separate**:

1. **Local-instance send = RPC 80 `RpcChatMessage(string message, MessageType, RPCInfo)`** — receive
   handler `PlayerChat$$RpcChatMessage` `0x1527fe0`, sent on the local player's **own view**. Normal
   room chat. Requires the sender to be a **spawned view owner** (the receiver reads the speaker from
   `RPCInfo.sender`). This is the gated local send inside `XLJUGMRFVJD` `0x1528ca0`
   (→ `HNPNWPEGLKF` comms gate → `IsNullOrWhiteSpace` → the view `RPC(...)` send).
2. **Cross-instance send = event 111** via **`BroadcastingManager$$JHUCTDAUVKQ(Emote, string,
   Nullable<CannedChatConfigEnum>, MessageType)` `0x1096fb0`**, raised through
   `PEJBWBFHLBI$$WDVHFRRPINS` `0x9a92820`. Its payload `AccountId`/`PlayerName` are built from
   **`Player.LocalPlayer`** (`get_PlayerAccountId` + `get_PlayerName`) — always the local sender.

**`JHUCTDAUVKQ`'s only gate is the multi-instance gate** (`[+0x5d]` IsConnected && `[+0x5e]`
IsRoomChatBroadcastSupported && SqlByte(`SupportMultiInstanceRoomChat`) `[+0x5f]/[+0x60]`), **NOT
`IsBroadcasting`** — so **both** broadcaster and listener raise 111 whenever the gate passes, matching
the capture. ⚠️ **`JHUCTDAUVKQ` does NOT self-render** — it contains no local `ReceiveRoomChat`/
`ReceiveBroadcastRoomChat` call, only the raise. So the sender does **not** show its own 111 line at
send time; it depends on the **echo**.

⚠️ **Not fully pinned:** the exact branch that **suppresses RPC 80 for a non-broadcasting member**.
In `TRADAOZKQWQ` the worker gates both sub-sends on a bool read from two getters on `PlayerChat[+0x130]`
(generic-shared, unnamed in `methods.pkl`), and `JHUCTDAUVKQ` is invoked through the broadcasting
interface (`BroadcastingManager.TQVOJXVTDTU()` → `IYPGBWATDND`), so neither 111-send nor
`ReceiveBroadcastRoomChat` has a rip-relative ref (`mxref` = 0 on both). The **role split is taken
from the capture**, not read from the branch. The 111 half (gate-driven, both roles) **is** read
directly from `JHUCTDAUVKQ`.

**Consequence for the server (the actionable part):** because a listener sends **111 only** and does
**not** self-render, its own line reaches **its own instance only if the server delivers 111 back to
the sender's own instance** (to the others there, and to the sender too since there is no self-render
and no local RPC 80). recflare forwarding 111 "to other instances only" therefore drops a listener's
line **everywhere** — including its own room. Fix: route a 111 to **all instances of the event,
including the originating one**, and make the speaker a **spawned Player** in each instance that
should display it.

### `RecRoom.Core.UI.RoomChat.MessageType` (typedef #16960) and the `HNPNWPEGLKF` gate

Enum: **`Default 0, Canned 1, System 2, Reaction 3`**. `PlayerChat$$HNPNWPEGLKF(MessageType)`
`0x1526160` switches and calls the **local** player's `OnlineRestrictions` (`[this+0xd0]`):
`0 Default` → `ORLRJHORXFE 0x9d73320` / `ZUTOKEOINAI 0x9d74220`; `1 Canned` → branch `0x1526325`;
`2 System` → `ZUTOKEOINAI`; `3 Reaction` → `BCINBKOHQUS 0x9d72a00`; **`>3` → returns true**. It is a
**local comms-permission** gate, **speaker-independent** — the same result on the local player's
PlayerChat regardless of who spoke. **No MessageType bypasses the `MQSSYPIEWDT` speaker lookup**;
even `System (2)` is attributed to the resolved/`LocalPlayer`-fallback Player. There is **no
system/announcement MessageType that renders from `PlayerName` with no Player object.**

### Q4 re-pinned: the broadcast-receive methods do NOT drop the fallback

`ReceiveBroadcastRoomChat(int playerId, string playerName, Emote, string message, MessageType)`
`0x1527810` takes the name **as an argument**, runs `HNPNWPEGLKF` (local comms), builds the entry
from the **payload** fields, and **always** calls `ReceiveRoomChat` `0x15279c0`, which runs
`HNPNWPEGLKF` again plus the Canned/`IsNullOrEmpty`/`BIXSUILCOFQ` sub-filters and then reaches the
**chat-buffer/log insert at `0x1527c9a` → `0x6abb7e0`** (generic chat-log-model add). This happens in
**both** the resolved-speaker and the `LocalPlayer`-fallback cases. There is **no** payload-vs-owner
AccountId/name compare, **no** "is-local → already shown" drop, **no** per-speaker rate limiter and
**no** distance check in `PlayerChat` that drops the fallback; the `op_Inequality(owner, LocalPlayer)`
at `0x1527aed` routes local-owner vs remote-owner but **both** reach the insert.

➡️ So statically the fallback DOES insert "`<payloadName>: text`" into `LocalPlayer`'s PlayerChat
buffer. Because the 3-instance test proves it never displays, the visible suppression is **downstream
of `PlayerChat`**, in the chat-log feed / speech-bubble UI that consumes the per-Player buffers: it
surfaces lines per **spawned remote Player** (bubbles attach to the speaker's avatar transform), so a
line attributed to `LocalPlayer`'s PlayerChat that the local player did not actually send is not
surfaced. That exact feed-aggregation line is generic/inlined past these tools. **The fallback WOULD
render as "`<PlayerName>: text`" iff the speaker's accountId resolves to a spawned Player
(`WOTYDRVUOHK` non-null) in the receiving instance** — i.e. the only display path is a spawned
speaker; roster-only is still insufficient.

### ⭐ Name/AccountId are SEPARATE — the "anchor spoof" (2026-12-07)

The 111 payload resolves the speaker **by `AccountId` only** (`MQSSYPIEWDT`: `movd ecx,xmm1` =
AccountId → `LFTZYTJFMLB`), but the displayed **`PlayerName` and `Message` are separate payload
strings carried verbatim** into the chat line. `MQSSYPIEWDT` passes the payload's `PlayerName`/
`Message` to `ReceiveBroadcastRoomChat`, which builds the entry with the **raw**
`.VMMESFOUJNY..ctor(int playerId, string name, string message, Sprite, FontStyles, float, MessageType)`
(#14133: `playerId`@0x10, `name`@0x18, `message`@0x20, `MessageType`@0x3c) — **not** the `Player`/
`JNIVCIZIPSX` ctors, so **nothing re-derives the name from the resolved Player**. `VMMESFOUJNY.
DVZTLZIVRCL(RecNet.Account)` (which would overwrite the name from an account lookup) has **0 refs** and
is not in the receive path.

➡️ **Consequence:** `AccountId` is only the *display gate + avatar/bubble anchor*; the *name text* is
free. A 111 with **`AccountId` = any player spawned in the receiving instance** (e.g. the broadcaster)
**+ `PlayerName` = the real author + `Message` = the real text** displays as "`<real author>: text`"
in that instance. This is a usable **server-side workaround for the listener-invisibility bug**: the
relay re-emits every cross-instance line as a 111 anchored to a universally-spawned player, instead of
mirroring every listener into every instance. Caveats: (1) the speech **bubble pops over the anchor's
avatar** (text triggers `HXPTZPKRMOZ` when `emote==-1 && message!=""`), not the author's — anchoring
to a dedicated always-spawned system bot avoids a bubble over a real user; (2) tapping the name opens
the **anchor's** profile (interactions use `playerId` = payload AccountId, not the name string);
(3) the recipient's block/mute of the real author is **not** applied (`HNPNWPEGLKF` checks only the
local viewer's OnlineRestrictions, speaker-independent). Read directly from the handlers — definitive.

### Q5: there is no server-synthesisable "name: text" room-chat line

The room chat log/buffer is fed by exactly two sources — **RPC 80 `RpcChatMessage`** (view owner) and
**event 111 `ReceiveBroadcastRoomChat`** — both producing a Player attribution. No
system-chat/announcement/`RpcShowNotification` path injects an arbitrary "name: text" into the room
feed. "Room Announcement" / "system message" / Club-announcement strings are **separate notification
UI** (toasts / Community Board), not the chat feed. The server (actor 0) **cannot** inject a chat-log
line as a player without a spawned Player.

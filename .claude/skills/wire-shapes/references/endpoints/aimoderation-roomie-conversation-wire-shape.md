# `POST aimoderation/roomie/conversation` — no response shape (2026)

> **There is no response shape.** The route is sent with the **non-generic `Task`** helper
> (`RGBOOBRDHEB::JEYAQXBXMRA`), so the client reads **no value at all** from the response — the body
> is discarded unparsed.
> **Return `204 No Content`.** Any 2xx is accepted identically; any non-2xx throws
> `RecNet.RecNetWebException: HTTP Error <code>` into the caller.

Derived **2026-12-02** from build `20260323.14` via the 2026 carve
(`C:\Games\recnet-patcher\il2cpp-2026\`). See
[2026-send-helper-tiers](../conventions/2026-send-helper-tiers.md) for why the non-generic `Task` is
the tell. Not re-read on `20250718.01` — on that build the no-response tier expects
`{"Success":true,…}` instead, so do not carry the `204` answer back without checking.

## Route

| | |
|---|---|
| facade | `RecNet.Moderation.WMHEJTBCFED(string a) -> Task` `0x942F260` |
| route literal | `aimoderation/roomie/conversation` `0xFC0D140` |
| verb | **POST** — `mov rdi, [statics + 0x20]` at `0x942F303` |
| service | **18 Moderation** — `mov r8d, 0x12` at `0x942F31A` ⇒ `moderation.<host>` |
| request-builder action | `null` (`mov qword ptr [rsp+0x20], 0` at `0x942F323`) — no cache TTL, no JSON body |
| send | tail `jmp 0x9537A00` `RGBOOBRDHEB::JEYAQXBXMRA` at `0x942F37B` ⇒ **no response value** |

## Request

One parameter, added by `RGBOOBRDHEB.NJPEKLKCVCG("conversation", a)` at `0x942F35A`:

```
conversation=<string>
```

Because the verb is POST, this is an **`application/x-www-form-urlencoded` body**, not a query
string ([elhkhfjehlm-verb-dependent-params](../conventions/elhkhfjehlm-verb-dependent-params.md)).

## Caller

The only direct caller is **`<FlushLogText>d__2$$MoveNext`** `0x9697210` (call at `0x969729A`), a
state machine that also touches `RecRoom.AI.OpenAI.Realtime.QGUJEPXBKDQ` and takes a `SemaphoreSlim`.
So `conversation` is the buffered Roomie (realtime AI) conversation log text, flushed to the server
for moderation. The awaited result is nothing but completion-or-throw.

*(Inference from the state-machine name and neighbouring types; the exact text format of the string
was not derived.)*

## Sibling

`aimoderation/roomie/enabledForPlayer` — `RecNet.Moderation.KHPNTNYJZJT(bool, ct) -> Task<bool>`,
a bare `bool` body (listed in `tools/il2cpp/nonobject-responses.txt` for 2025).

# `POST roomieai/user/processconversation` — BARE `RoomieUserFactsDTO`

> **POST** (svc **0 AI**), **JSON body** `RecNet.AI.ConversationDTO`, **no query params**.
> Response is **BARE — no envelope**: the facade's builder is
> `AsyncTaskMethodBuilder<RecNet.AI.RoomieUserFactsDTO>` and the send awaiter deserializes straight
> into that DTO (no `Value`/`Success` collapse). **Do not wrap it.**
> Payload is the SAME 2-key `RoomieUserFactsDTO` the GET `roomieai/user/facts` reader returns:
> `{ "UserFacts": [ {Id, Predicate, Object, Emotion, CreatedAt} ], "UserContext": "…" }`.
> This is the **writer** that mines facts out of a conversation and returns the resulting fact set.
> `{"UserFacts":[],"UserContext":""}` is a safe empty response.

Derived **2026-12-01** from `C:\Games\recflare-2026` (build `20260323.14`) via the metadump2026
carve ([recflare-2026-static-index]). Anchor confirmed: `0x8BACEE0` =
`LiteNetLibTransport$$StartClient`.

## Route

Client state machine **`<ProcessConversationForFacts>d__51$$MoveNext`** `0x9459970` (facade is the
AI-facade method `ProcessConversationForFacts`, same class as `SearchRooms`, `TranscribeAudio`,
`UpdateRoomieAISessionSpend`). Route literal **`'roomieai/user/processconversation'`** `0xFD53460`
(2 refs, both in this method).

| what | value | evidence |
|---|---|---|
| path | `roomieai/user/processconversation` | whole-path literal `0xFD53460`, into `Entry$$.ctor` `0x8BBF9E0` at `0x9459ad2` |
| verb | **POST** | HttpMethod statics read `mov rax,[rip…]`(HttpMethod klass) → `mov rcx,[rax+0x20]`(statics) → `mov rdi,[rcx+0x20]` at `0x9459aa0`-`0x9459aaa` — **`+0x20` = POST** |
| service | **0 = AI** | `xor r8d, r8d` at `0x9459ac9`, into `Entry$$.ctor` |
| body | **JSON `RecNet.AI.ConversationDTO`** | `RGBOOBRDHEB::FZNGWUAGAIN<T>(T)` (JSON body setter) at `0x9459b20`, `ConversationDTO` TypeInfo loaded at `0x9459ad7` |
| params | **none** | no `NJPEKLKCVCG`/query-param adder in the method |
| client cache | **none** | no `ORUUDATDRUN` |

## Response — BARE, no envelope

Send helper `RGBOOBRDHEB::ZWUODKCINOA<T>` at `0x9459b2e` (generic-shared). The builder and the
`Task`1`/`TaskAwaiter`1` at the await site all carry **generic inst `class=3224`**, which resolves
(`ginst.py inst 3224`) to a single type arg **`RecNet.AI.RoomieUserFactsDTO`**. SetResult at
`0x9459ba2` sets that T directly — there is **no `FQWUEPYTLAQ` collapse call** after the await
(contrast [roomearningsdistributions](roomearningsdistributions-wire-shape.md), which has one and is
therefore enveloped). So the HTTP body deserializes **straight into the bare DTO**.

```json
{
  "UserFacts": [
    { "Id": "f1", "Predicate": "likes", "Object": "paintball", "Emotion": "excited", "CreatedAt": "2026-12-01T00:00:00Z" }
  ],
  "UserContext": "Plays most evenings; prefers co-op."
}
```

### `RecNet.AI.RoomieUserFactsDTO` — 2 keys (typedef #46797)

| # | key | CLR | notes |
|---|---|---|---|
| 1 | `UserFacts` | `List<RecNet.AI.UserFactDTO>` 0x10 | serve `[]`, never `null` |
| 2 | `UserContext` | string 0x18 | free-text blob |

### `RecNet.AI.UserFactDTO` — 5 keys (typedef #46798)

| # | key | CLR | notes |
|---|---|---|---|
| 1 | `Id` | string 0x10 | |
| 2 | `Predicate` | string 0x18 | |
| 3 | `Object` | string 0x20 | |
| 4 | `Emotion` | string 0x28 | |
| 5 | `CreatedAt` | `System.DateTime` 0x30 | Utf8Json DateTime → ISO-8601 string |

Keys are **property-name literals, no `[DataMember]` renames** (each of `UserFacts`, `UserContext`,
`Predicate`, `Emotion`, `CreatedAt` appears exactly once in `stringliteral.json`). **No
post-deserialize hook** on either DTO — `msig` lists only getter/setter pairs + `.ctor` (5 methods
for the outer, 11 for `UserFactDTO`), so nothing validates the payload. A bare `{}` body is **not**
safe on 2026 (`{}` → null → Malformed Response); serve both keys.

This is the subject-predicate-object triple store with the subject implied (the user), identical in
shape to the 2025 `roomieai/user/facts` reader
([roomieai-user-facts](roomieai-user-facts-wire-shape.md)) — `UserFactDTO` ≙ 2025 `ELLDOKHIDOP`,
`RoomieUserFactsDTO` ≙ 2025 `JPLLGHHHFIE`. The config keys
`RoomieAI.IncludeUserKnowledgeInInstructions` / `RoomieAI.UserKnowledgeUpdateInterval` gate and pace
how these facts fold into Roomie's system instructions.

## Request — `RecNet.AI.ConversationDTO` (JSON)

1 key: `ConversationItems` = `List<RecNet.AI.ConversationMessageDTO>`. (Distinct from the unrelated
`RecRoom.AI.OpenAI.Realtime.ConversationDTO`.) The server reads the conversation, extracts facts, and
returns the updated `RoomieUserFactsDTO`. The server may legitimately return the **same facts
unchanged**, or an empty set, if nothing new was learned.

## Siblings on the AI service (svc 0)

`roomieai/user/facts` (GET, reader — same response DTO), `roomieai/user/access`
([roomieai-user-access](roomieai-user-access-wire-shape.md)), `roomieai/session/spend`
([roomieai-session-spend](roomieai-session-spend-wire-shape.md)), `roomieai/chat`,
`roomieai/describeimage`, `roomieai/describeimagefile`.

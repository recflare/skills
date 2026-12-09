# `POST roomieai/describeimagefile` — ENVELOPED `DescribeImageResponseDTO` (2026)

> **POST** (svc **0 AI**), **multipart** request (image file + two form fields).
> Response is **ENVELOPED**: the body deserializes into
> `RecNetResultObject<RecNet.AI.DescribeImageResponseDTO>` and the client unwraps `Value` itself.
> `{"Value":{"AIResponse":["…"],"Cost":0},"Success":true,"Error":null,"error_id":null}`.
> `Success != true` throws `RecNet.RecNetFailedResultException`.

Derived **2026-12-02** from build `20260323.14` via the 2026 carve
(`C:\Games\recnet-patcher\il2cpp-2026\`). Not re-read on `20250718.01`.

## Route

State machine **`<DescribeImage_RoomieAI>d__64$$MoveNext`** `0x9452F30`; facade
`RecNet.BVIXCNIZYIX.DICXJMXCMJG(string model, string a, byte[] b, ct)
-> Task<DescribeImageResponseDTO>` (the `byte[]` overload; the `string` overload is the sibling
`roomieai/describeimage`).

| what | value | evidence |
|---|---|---|
| path | `roomieai/describeimagefile` | literal `0xFD523C0`, into `Entry$$.ctor` at `0x94530AE` |
| verb | **POST** | `mov rcx,[klass+0x20]` → `mov rsi,[rcx+0x20]` at `0x9453082`-`0x9453086` |
| service | **0 = AI** | `xor r8d, r8d` at `0x94530A5` |
| send | `RGBOOBRDHEB::ZWUODKCINOA<T>`, `T` = generic inst #22921 = **`RecNetResultObject<DescribeImageResponseDTO>`** | `ginst.py inst 22921` |

## Request — multipart form

| part | name | value | call |
|---|---|---|---|
| file | **`file`**, filename **`file.bin`**, `RecNet.MimeType` 0 = `ImageJpg` | the image `byte[]` | `RGBOOBRDHEB.WOGHBITUUOI(name, bytes, mime, filename)` at `0x94530DE` |
| field | **`request.Prompt`** | string | `NJPEKLKCVCG` at `0x9453107` |
| field | **`request.Model`** | string | `NJPEKLKCVCG` at `0x9453130` |

The dotted names are ASP.NET model-binding prefixes for a `request` parameter
(`RecNet.AI.DescribeImageFileRequestDTO`, which derives `ChatRequestDTO` and adds no members).
Verb is POST, so the two fields are body fields, not query params. *(Exact multipart framing was read
from the builder calls, not from a capture.)*

## Response — enveloped

The awaiter is `TaskAwaiter<RecNetResultObject<DescribeImageResponseDTO>>`; the state machine then
tests `Success` through the `RecNet.ZBIGKCZRHCL` interface, throws `RecNetFailedResultException`
(`0x94532D6`) on failure, and otherwise `SetResult(result.Value)` (`RecNetResult<T>::get_Value`,
inst #3140). So the unwrap is in the facade, and the wire body is the envelope.

```json
{
  "Value": { "AIResponse": ["A red cube on a wooden table."], "Cost": 0 },
  "Success": true,
  "Error": null,
  "error_id": null
}
```

### `RecNet.AI.DescribeImageResponseDTO` (typedef #46768)

Declares **no members of its own** — it derives **`RecNet.AI.ChatResponseDTO`** (typedef #46776) and
inherits both keys:

| # | key | CLR | notes |
|---|---|---|---|
| 1 | `AIResponse` | `List<string>` 0x10 | the description text; literal `0xFC0D340` |
| 2 | `Cost` | `System.Decimal` 0x18 | JSON number; `0` is fine |

How the caller consumes `AIResponse` (first element vs joined) and whether a `null`/empty list is
tolerated was **not** traced — serve a one-element array.

## Siblings

- `POST roomieai/describeimage` (`<DescribeImage_RoomieAI>d__63` `0x9452B10`) — same envelope and
  response DTO (inst #22921), but a **JSON body** `RecNet.AI.DescribeImageRequestDTO`
  (`Model`, `Prompt`, `ImageName`, `Temperature`; key order not verified).
- `gameai/describeimage` / `gameai/describeimagefile` (`<DescribeImage_GameAI>d__65`/`d__66`) — not
  derived here.

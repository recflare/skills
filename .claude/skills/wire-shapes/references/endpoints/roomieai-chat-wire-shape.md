# `POST roomieai/chat` — ENVELOPED `ChatResponseDTO` (2026)

> **POST** (svc **0 AI**), **JSON body** `RecNet.AI.ChatRequestDTO` `{Model, Prompt}`, no params.
> Response is **ENVELOPED**: the body deserializes into `RecNetResultObject<RecNet.AI.ChatResponseDTO>`
> and the client unwraps `Value` itself.
> `{"Value":{"AIResponse":["…"],"Cost":0},"Success":true,"Error":null,"error_id":null}`.
> `Success != true` throws `RecNet.RecNetFailedResultException`.

Derived **2026-12-02** from build `20260323.14` via the 2026 carve
(`C:\Games\recnet-patcher\il2cpp-2026\`). Not re-read on `20250718.01`.

## Route

State machine **`<Chat>d__72$$MoveNext`** `0x9450800`; facade
`RecNet.BVIXCNIZYIX.Chat(string model, string prompt, ct) -> Task<ChatResponseDTO>`
(interface `RecNet.VHQGUMFBXCA.Chat`).

| what | value | evidence |
|---|---|---|
| path | `roomieai/chat` | literal `0xFD51D18`, into `Entry$$.ctor` at `0x9450965` |
| verb | **POST** | `mov rcx,[klass+0x20]` → `mov rdi,[rcx+0x20]` at `0x9450935`-`0x9450939` |
| service | **0 = AI** | `xor r8d, r8d` at `0x945095C` |
| request-builder action | `null` (`mov qword ptr [rsp+0x20], 0` at `0x945094C`) | no cache TTL |
| body | JSON `ChatRequestDTO` | `RGBOOBRDHEB::FZNGWUAGAIN<T>(T)` at `0x94509C4`; DTO built inline at `0x945097E` |
| send | `RGBOOBRDHEB::ZWUODKCINOA<T>`, `T` = generic inst #22906 = **`RecNetResultObject<ChatResponseDTO>`** | `ginst.py inst 22906` |

## Request — `RecNet.AI.ChatRequestDTO` (typedef #46775)

| # | key | CLR | source |
|---|---|---|---|
| 1 | `Model` | string 0x10 | facade arg `model` (`[sm+0x20]`) |
| 2 | `Prompt` | string 0x18 | facade arg `prompt` (`[sm+0x28]`) |

```json
{ "Model": "…", "Prompt": "…" }
```

## Response — enveloped

The awaiter is `TaskAwaiter<RecNetResultObject<ChatResponseDTO>>`; the state machine tests `Success`
through the `RecNet.ZBIGKCZRHCL` interface, throws `RecNetFailedResultException` (`0x9450B61`) on
failure, and otherwise `SetResult(result.Value)` (`RecNetResult<T>::get_Value`, inst #3127).

```json
{
  "Value": { "AIResponse": ["Hello!"], "Cost": 0 },
  "Success": true,
  "Error": null,
  "error_id": null
}
```

### `RecNet.AI.ChatResponseDTO` (typedef #46776)

| # | key | CLR | notes |
|---|---|---|---|
| 1 | `AIResponse` | `List<string>` 0x10 | the completion text; literal `0xFC0D340` |
| 2 | `Cost` | `System.Decimal` 0x18 | JSON number; `0` is fine |

Callers of `Chat` and how they consume `AIResponse` (first element vs joined; null/empty tolerance)
were **not** traced — serve a one-element array.

## Siblings

Same envelope + same two response keys: [roomieai-describeimagefile](roomieai-describeimagefile-wire-shape.md)
and `roomieai/describeimage` (`DescribeImageResponseDTO` derives `ChatResponseDTO`).

# `GET gameai/room/{roomId}/spendsummary` wire shape (2026 build)

> `GET ai.<host>/gameai/room/{roomId}/spendsummary` (svc **0 AI**) — the room's Game AI
> access/balance summary. **This is the gate that decides whether the in-room "use Roomie" / Game AI
> button appears.** Response is the value-envelope `RecNetResultObject<GameAIRoomSpendSummaryDTO>`.
> **Response-CACHED** — relaunch between server-side attempts.

Derived **2026-11-30** from build `20260323.14`, while diagnosing a missing "use Roomie" button.

Facade `GetGameAIRoomSpendSummary`, state machine `<GetGameAIRoomSpendSummary>d__55$$MoveNext`
`0x9456df0`, route literal `'gameai/room/{0}/spendsummary'` (`0xFC9AE20`), svc **0 AI**, **GET**
(read/summary; route + DTO + caching confirmed directly, HttpMethod byte not re-read). Send
`RGBOOBRDHEB.ZWUODKCINOA` (response-required) wrapped in **`RGBOOBRDHEB.ORUUDATDRUN(TimeSpan, bool)` →
`RecNet.Cache`** (`0x9456fad`) — so repeat clicks replay the cached outcome; relaunch between attempts.

## Why it gates the Roomie button

The only caller is **`RRUI.Data.RoomModel.CacheGameAIRoomSpendSummary(bool forceRefresh)`**
(`0x2817...`, async lambda `b__759_0` `0x2835...`), which runs on room entry and sets, from the DTO:

- **`CanAccessGameAI`** (bool) — false ⇒ `GameAIWarningMessage = "No Game AI access"`
- **`HasSufficientAIBalance`** (bool) — false ⇒ `GameAIWarningMessage = "Not enough Game AI credits."`
- `AvailableBalance` (long?), `BalanceStyle`, plus the display strings
  (`GetGameAIAvailableBalanceString` / `…AmountSpentString` / `…AmountSpentSinceString`).

The in-room Roomie / "use Roomie" button binds to `CanAccessGameAI` / `HasSufficientAIBalance`. A 404,
timeout, or malformed body leaves `CanAccessGameAI=false` ⇒ **button hidden**. *(Mapping of
`GameAIStatus.Success → CanAccessGameAI` and `AvailableBalance/PromoBalanceStatus →
HasSufficientAIBalance` is high-confidence inference from the property surface + the two warning
strings, not a byte-trace of each setter.)*

⚠️ **Distinct from the realtime-session gate.** This route decides whether the button *appears*. The
`"Looks like RoomieAI has not started yet"` message is a *later* gate — the realtime session failing
to connect after the button is pressed (`RoomieAIController.Connect`). Both must be satisfied.

## Response — `RecNetResultObject<GameAIRoomSpendSummaryDTO>` (value-envelope)

Outer envelope `{Value, Success, Error, error_id}`. `Value` = `RecNet.AI.GameAIRoomSpendSummaryDTO`
(typedef #46793), 5 fields:

| key | CLR | notes |
|---|---|---|
| `GameAIStatus` | `RecNet.RecNetResult` = `{Success bool, Error string?, error_id string?}` | nested "is Game AI enabled/accessible for this room" status (`ErrorId`→`error_id` on the wire) |
| `PromoBalanceStatus` | `AIBalanceStatus` enum, **numeric** | `Empty 0`, `Low 1`, `Good 2` |
| `AmountSpent` | `System.Nullable<long>` | energy spent |
| `AmountSpentSince` | `System.Nullable<DateTime>` | ISO string or null |
| `AvailableBalance` | `System.Nullable<long>` | remaining balance |

```json
{
  "Value": {
    "GameAIStatus":      { "Success": true, "Error": null, "error_id": null },
    "PromoBalanceStatus": 2,
    "AmountSpent":        0,
    "AmountSpentSince":   null,
    "AvailableBalance":   1000
  },
  "Success": true, "Error": null, "error_id": null
}
```

## To make the button appear, return

- **200** with the full outer envelope (`Success:true`, `Value` populated). `404` → `RecNetWebException`;
  empty/`{}` → `Malformed Response` (required enveloped response; 2026 `{}`→null rule). Both leave
  `CanAccessGameAI=false`.
- **`GameAIStatus.Success: true`** (else "No Game AI access").
- **`PromoBalanceStatus` `1`/`2`** (not `0`) and **`AvailableBalance` > 0** (else "Not enough Game AI credits.").

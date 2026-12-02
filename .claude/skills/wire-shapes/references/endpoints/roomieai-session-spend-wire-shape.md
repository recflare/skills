# `PUT roomieai/session/spend` wire shape (2026 build)

> `PUT ai.<host>/roomieai/session/spend` (svc **0 AI**) — the Roomie AI energy-spend / cost report.
> Request `UpdateRoomieSessionSpendRequestDTO`; response is the **value-envelope**
> `IAHBKPCLGPS<RoomieEnergyDTO>` = `{Success, Error, error_id, Value:{MaxEnergyFromSubscriptions,
> EnergyLeft, OutputAudioEnabled}}`. The client reads **`Value.EnergyLeft`** as remaining energy.

Derived **2026-11-30** from build `20260323.14`. Asked by the recflare-31/ai-worker session.

Facade **`RecNet.BVIXCNIZYIX.GCFHKMCNUPU`** `0x9440f70` = **`UpdateRoomieAISessionSpend`** (from the
builder's generic inst **#66355 = `<UpdateRoomieAISessionSpend>d__50`**, state machine `0x945ac00`).
Return type resolved from the `AsyncTaskMethodBuilder` generic inst **#2886 =
`RecNet.IAHBKPCLGPS<RecNet.AI.RoomieEnergyDTO>`** — authoritative, no guessing from the deserialize
path. Route literal `'roomieai/session/spend'` (`0x945acf2`), svc **0 AI**.

⚠️ `BVIXCNIZYIX` (Maker AI / Roomie) is the same class whose sibling
[makerai-checkfreetrialeligibility](makerai-checkfreetrialeligibility-wire-shape.md) threw a
**Utf8Json** formatter in a live trace — so this facade uses the standard RecNet Utf8Json send/
deserialize, and the 2026 `{}`→null→Malformed-Response rule
([empty-json-object-deserializes-to-null](../conventions/empty-json-object-deserializes-to-null.md))
applies. (The `Newtonsoft.JsonConvert.DeserializeObject<GenerateSpeechEventDTO>` that sits a few
hundred bytes later in the image is the **GenerateSpeech SSE** method, NOT this route — a
`slots2025` over-read boundary, do not re-attribute it here.)

## Request — `RecNet.AI.UpdateRoomieSessionSpendRequestDTO` (typedef #46763)

It **inherits** `RecNet.AI.UpdateUserSessionSpendRequestDTO` (#46762) and adds one field. Per the
derived-before-base Utf8Json rule the **derived member serializes first**, which is why the observed
body leads with `RoomieEnergyMode`:

| # | key | CLR | notes |
|---|---|---|---|
| 1 | `RoomieEnergyMode` | enum `RecRoom.AI.RoomieAI.RoomieEnergyMode`, **byte-backed**, on the wire a **number** | `Undefined = -1`, `LowEnergy = 0`, `HighEnergy = 1` |
| 2 | `SpendSessionId` | `System.Guid` (string) | base |
| 3 | `RoomId` | `long` | base |
| 4 | `RoomInstanceId` | `long` | base |
| 5 | `Spend` | `System.Decimal` | base |

```json
{ "RoomieEnergyMode": 0, "SpendSessionId": "<guid>", "RoomId": 78, "RoomInstanceId": 2039719, "Spend": 0.065330451 }
```

The facade signature is `GCFHKMCNUPU(Guid, long, long, decimal, byte, ct)` =
`(SpendSessionId, RoomId, RoomInstanceId, Spend, RoomieEnergyMode)` — an exact 1:1 with the body.

## Response — value-envelope `IAHBKPCLGPS<RoomieEnergyDTO>`

The standard RecNet value-envelope (same layout as everywhere on 2026, `error_id` lowercase with
underscore — `ErrorId` is not a literal in the binary):

| # | key | CLR |
|---|---|---|
| 1 | `Success` | bool |
| 2 | `Error` | string\|null |
| 3 | `error_id` | string\|null |
| 4 | `Value` | `RoomieEnergyDTO` |

`Value` = **`RecNet.AI.RoomieEnergyDTO`** (typedef #46756) — 3 fields, keys = property names (all
three are plain string literals ⇒ **no `[DataMember]` renames**), none nullable:

| # | key | CLR |
|---|---|---|
| 1 | `MaxEnergyFromSubscriptions` | long |
| 2 | `EnergyLeft` | long |
| 3 | `OutputAudioEnabled` | bool |

Same DTO as [roomieai-user-access](roomieai-user-access-wire-shape.md).

```json
{ "Success": true, "Error": null, "error_id": null,
  "Value": { "MaxEnergyFromSubscriptions": 1000, "EnergyLeft": 935, "OutputAudioEnabled": false } }
```

## What the client does with the reply

Consumer is **`RecRoom.AI.RoomieAI.RoomieEnergyManagerSystem`**:

- **Success** → `ProcessEnergyAndFeatureStateChanges(RoomieEnergyDTO)`:
  `EnergyLeft` → `TrackEnergyChange(float)` → sets `RoomieCurrentEnergy`, raises `RoomieEnergyUpdated`,
  logs telemetry `roomie_ai_energy_updated`; `MaxEnergyFromSubscriptions` → `RoomieMaxEnergy`;
  `OutputAudioEnabled` → an audio feature-state toggle. **All three `Value` fields are consumed.**
- **`Success:false`** (valid JSON) → `NotifyEnergyUpdateFailed(Error, error_id)` fires
  `RoomieEnergyCostFailedToUpdateEvent<string,string>`. This is the *designed* failure path — it does
  **not** end the conversation and does **not** read as out-of-energy.

### Empty / non-200 / unparseable

- An **empty body** or **`{}`** deserializes to null for object DTOs on this build →
  `Deserialization returned null` → **`Malformed Response`**. A **non-200** → `RecNetWebException`.
  Unparseable → Utf8Json parse error → `Malformed Response`. All **throw from the await**.
- These are **not** interpreted as "out of energy." Out-of-energy is a *state* derived from
  `EnergyLeft` parsed out of a **success** reply (→ `RoomieCurrentEnergy`, which the Low/No-energy
  modes key off together with `RoomieEnergyMode`). A thrown reply leaves energy unchanged; the
  accumulated cost stays in `RoomieAICostMonitor` and is re-sent next tick. The live session is
  governed separately by `RoomieAIController.StartOrStopAISession`, which a failed spend report does
  not tear down. *(Observed: the success/fail event architecture. Inferred: that a thrown empty/
  non-200 routes to the same FailedToUpdate path rather than bubbling — the caller's try/catch sits
  behind interface/async dispatch and was not traced.)*

## `Spend` semantics (derived 2026-11-30)

The `Spend` decimal is a **time-metered energy delta**, not dollars and not a session total.

- **Unit = energy** (same unit as `EnergyLeft`/`MaxEnergyFromSubscriptions`). The client has **no
  dollar↔energy conversion** anywhere in this path. Any `$1 = 1000 energy` mapping is server/econ-side.
- **How it accrues — wall-clock TIME, not tokens.** `RoomieAICostMonitor.CalculateCostSinceLastUpdate`
  computes `(Time.realtimeSinceStartup − lastUpdateTime[+0x7c]) × rate`, casts to `Decimal`, and calls
  `AddCost` on the accumulator `RecRoom.AI.UBRZPNQSBLR`. Log literal: `"Adding Time based Energy Cost
  for Roomie: {0} : time = {1}"`. The rate is a pair of **baked float constants** (`movss`/`mulss`
  from rip-relative data at `0x14a6f23`/`0x14a6f50`) — **not** OpenAI Realtime token/usage events and
  **not** a gameconfig key (no `PerToken`/rate string literals exist). `AddCost(decimal)` is a generic
  primitive but its only feeder is the time calc. Cost ∝ how long Roomie is active, independent of
  token volume. `StartTrackingTimeAsCost`/`StopTrackingTimeAsCost` bracket the active windows.
- **Delta, not total.** `Spend` is the energy accrued **since the last successful report**. Evidence:
  the `…SinceLastUpdate` naming, a sibling `TrySyncLatestCostInfoIfChanged` (sync only when changed),
  the accumulator's separate pending vs total `Decimal` fields (`+0x10`/`+0x40`/`+0x60`), and the tiny
  observed magnitude (`0.065330451`). *(High-confidence inference: I did not byte-trace the exact
  field→`Spend` assignment or the post-success subtract.)*
- **`SpendSessionId`** (a Guid fixed for the accumulator instance, `UBRZPNQSBLR +0x30`) scopes one
  Roomie session; a new session/reconnect gets a fresh id.
- **Cadence:** periodic while active — `RoomieAICostMonitor.RunPeriodicMonitorSideEffect` fires on a
  scheduled interval (TimeSpan field `UBRZPNQSBLR +0x8`; exact seconds not extracted), each tick
  accruing time cost and calling `TrySyncLatestCostInfo` → `UpdateRoomieAISessionSpend`; plus a likely
  final sync on `StopTrackingTimeAsCost`.
- **Display:** `EnergyLeft`/`MaxEnergyFromSubscriptions` render as a **bar** —
  `RoomieEnergyMeter.OnModelChanged` `0x27b8790` sets `UnityEngine.UI.Slider.normalizedValue =
  RoomieCurrentEnergy / RoomieMaxEnergy` (0..1 fill, not a number/percent). Read-only
  (`OnSliderValueChanged` is the `0xD0A4C0` stub), gated by a `show_credits_meter` feature flag
  (`HideIfRoomieEnergyMeterHidden`). Values come from `RRUI.Data.RoomieAIModel`, set only by
  `RoomieEnergyManagerSystem.TrackEnergyChange` — i.e. **only when a server reply lands**. The bar does
  **not** locally subtract pending cost between reports; it is server-authoritative and steps down per
  successful report.

⇒ **Server:** keep a running debit **per `SpendSessionId`**, subtract each `Spend` delta, and return
the true remaining `EnergyLeft` every time (the client overwrites its local energy with your value).

## Server recipe

Return 200 with the full envelope and a populated `Value`. To signal out-of-energy, send
`Success:true` with `EnergyLeft:0` — **not** an error and **not** an empty/`{}` body (either throws
`Malformed Response`).

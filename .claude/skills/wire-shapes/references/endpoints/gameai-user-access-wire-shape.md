# `GET gameai/user/access` wire shape (2026 build)

> `GET ai.<host>/gameai/user/access?roomId={roomId}` (svc **0 AI**) — the user/account-level Game AI
> access check. Returns the **VALUELESS envelope only** `RecNetResult` = `{Success, Error, error_id}`,
> **no `Value`**. **Response-CACHED** — relaunch between server-side attempts.

Derived **2026-11-30** from build `20260323.14`.

Facade = **`CheckAccessToGameAI`** = `RecNet.BVIXCNIZYIX.ZNDNLGMMJMX(long roomId, ct)` `0x94440b0`,
state machine `<CheckAccessToGameAI>d__54$$MoveNext` `0x9450c10`, route literal `'gameai/user/access'`
(`0xFC9B810`), svc **0 AI**, **GET** (read-only access check, same shape as `makerai/user/access` /
`roomieai/user/access`; route + type + caching confirmed directly, HttpMethod byte not re-read).
Send `RGBOOBRDHEB.ZWUODKCINOA` (response-required, inst #3201) wrapped in
**`RGBOOBRDHEB.ORUUDATDRUN(TimeSpan, bool)` → `RecNet.Cache`** — repeat calls replay the cached
outcome; relaunch between attempts.

## Request

- Path `gameai/user/access` (no path segments).
- **`roomId`** added as a parameter (verb-dependent helper → query string on GET):
  `GET gameai/user/access?roomId=78`.

## Response — the valueless envelope, 3 keys

Declared return `Task<RecNet.ZBIGKCZRHCL>` (the tier where **the envelope IS `T`** — no `Value`
member), deserialized as **`RecNet.RecNetResult`** (send inst #3201):

| # | key | CLR |
|---|---|---|
| 1 | `Success` | bool |
| 2 | `Error` | string\|null |
| 3 | **`error_id`** | string\|null (`ErrorId` CLR field, `error_id` wire key) |

```json
{ "Success": true, "Error": null, "error_id": null }
```

**Grant** = the object above. **Deny** = `{"Success": false, "Error": "No Game AI access",
"error_id": null}`. ⚠️ **Not a boolean route** — a bare `true`/`false` throws `Malformed Response`
(same as [makerai-checkfreetrialeligibility](makerai-checkfreetrialeligibility-wire-shape.md)). Serve
all three keys; avoid `{}`.

## What it gates

The user/account-level Game AI access check (keyed by `roomId`); a sibling of
[gameai-room-spendsummary](gameai-room-spendsummary-wire-shape.md). The valueless envelope carries
only pass/fail, so the client reads nothing but `Success`. ⚠️ The facade is invoked via interface
dispatch (`VHQGUMFBXCA`), so it has **0 direct xrefs and the exact consumer is not byte-traced** — it
is **not** confirmed to set `RoomModel.CanAccessGameAI`. The **confirmed** driver of
`CanAccessGameAI` / `HasSufficientAIBalance` / the in-room "use Roomie" button is the room-level
`gameai/room/{roomId}/spendsummary`. Treat `gameai/user/access` as a separate account-level gate:
grant it (a `Success:false` denies Game AI access), but `spendsummary` is the pinned button gate.

## Case-sensitivity of these RecNet envelopes

Deserialized by Utf8Json generated formatters, whose `____keyMapping` registers **three casings per
key**: Original (PascalCase), camelCase, and **all-lowercase**. So lowercase `success`/`error`/`value`
are accepted, as is the already-lowercase `error_id`. It is **not** general case-insensitivity — only
those three exact casings match; any other casing is silently dropped and the field takes its default
(`Success`→false, `Value`→null). The valueless envelopes (this route, `checkfreetrialeligibility`)
have **no `Value` key** at all, so a sent `value` is ignored.

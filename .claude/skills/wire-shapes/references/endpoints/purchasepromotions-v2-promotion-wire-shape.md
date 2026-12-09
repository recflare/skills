# `GET api/purchasePromotions/v2/promotion` wire shape

> svc **28 Econ**, GET with query params, **bare** `PurchasePromotionDTO` — 5 keys: `Type` plus one
> nullable sub-object per promotion kind. Sent with the nullable-response helper (`dl = 1`), so a
> literal `null` body means "no promotion"; `{}` is not valid (deserializes to null and throws).

Derived **2026-12-03** from build `20260323.14`.

| | |
|---|---|
| facade | `RecNet.RecNetPurchasePromotion$$NXQUNAYZEAU(PurchaseItemRequestDTO, CurrencyType, CancellationToken)` `0x9539160` → `Task<PurchasePromotionDTO>` |
| state machine | `<GetPromotionInternal>d__4$$MoveNext` `0x954B480` |
| path literal | `'api/purchasePromotions/v2/promotion'` `0xFC639B0` |
| verb | `HttpMethod` statics `+0x8` = **GET** |
| service | `mov dword [rdi+0x18], 0x1c` (`0x954B644`) = **Econ** |
| send | `RGBOOBRDHEB.LIRIDCJIGGA<PurchasePromotionDTO>` (inst 3194), `mov dl,1` at `0x954B853` = null allowed |
| callers | `<SetPurchasePromotionDiscountForItems>d__376` `0x24A0A90` (avatar checkout), `<TryGetPurchasePromotion>d__49` `0x299A740` |

## Query params (added via `NJPEKLKCVCG`, in this order)

`ItemPurchaseMethodId.Type` (`UnifiedItemType` — sent by **name**, e.g. `CustomAvatarItem`),
`ItemPurchaseMethodId.NumberId` *or* `ItemPurchaseMethodId.Guid` (whichever the id kind has),
`RequestedPrice`, `currencyType` (`CurrencyType` by name, e.g. `RecCenterTokens`).

## Shape

`PurchasePromotionDTO` — formatter `XNHFXZIFCNP` `.ctor 0x8E25540`, typedef #46422:

| key | CLR | offset |
|---|---|---|
| `Type` | `PurchasePromotionType`: `StarterPack 0`, `FreeItemsWithRRPlus 1`, `LimitedTimeDiscount 2`, `PurchaseCampaign 3` | 0x10 |
| `StarterPackPromotion` | object / null | 0x18 |
| `FreeItemsWithRRPlusPromotion` | object / null | 0x20 |
| `LimitedTimeDiscountPromotion` | object / null | 0x28 |
| `PurchaseCampaignPromotion` | object / null | 0x30 |

Sub-objects (formatter → keys):

- `StarterPackPromotionDTO` (`SBOZPYQRNJE`): `PurchaseReminderId` int, `BonusItemIds` list
- `FreeItemsWithRRPlusPromotionDTO` (`NDWIEJLUSLU`): `RRPlusSignUpBonusId` int, `BonusItemIds` list
- `LimitedTimeDiscountPromotionDTO` (`FVBWLTYGWPO`): `Type` (`PercentOff 0`, `SetPrice 1`),
  `PercentOff` nullable (24-byte slot @0x18 — decimal-sized), `SetPrice` nullable @0x30,
  `DurationInMinutes` int @0x38, `EndsAt` nullable @0x40
- `PurchaseCampaignPromotionDTO` (`MHCKVBZKDAT`): `PurchaseCampaignId` int,
  `BonusSelectableGrantableIds` list

List element types and the exact nullable primitives were not resolved.

## How to apply

No promotion → respond `200` with body `null`. Do not send `{}` or `[]`. A discount example:

```json
{ "Type": 2, "StarterPackPromotion": null, "FreeItemsWithRRPlusPromotion": null,
  "LimitedTimeDiscountPromotion": { "Type": 0, "PercentOff": 25, "SetPrice": null,
                                    "DurationInMinutes": 60, "EndsAt": null },
  "PurchaseCampaignPromotion": null }
```

⚠️ The `null`-body acceptance is read from the `dl = 1` flag only; not yet confirmed against a live
client.

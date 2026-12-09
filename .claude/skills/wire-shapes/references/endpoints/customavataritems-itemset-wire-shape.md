# `GET api/customAvatarItems/v1/{customAvatarItemId}/itemset` wire shape

> svc **2 API**, GET, **bare** `CustomAvatarItemSet` — 3 keys `{Name, CreatorAccountId,
> CustomAvatarItems[]}`. Sent with the nullable-response helper (`dl = 1`), so a literal `null` body
> is accepted for "this item is in no set"; `{}` is not (it deserializes to null and throws).

Derived **2026-12-03** from build `20260323.14`.

| | |
|---|---|
| facade | `RecNet.CustomAvatarItems$$GetItemSetContainingCustomAvatarItem(Guid customAvatarItemId, CancellationToken)` `0x9403AD0` → `Task<CustomAvatarItemSet>` |
| state machine | `<GetItemSetContainingCustomAvatarItem>d__77$$MoveNext` `0x94367A0` |
| path | `String.Format('{0}/v1/{1}/itemset' 0xFCD54F0, 'api/customAvatarItems', guid)` |
| verb | `HttpMethod` statics `+0x8` = **GET** (`0x94369F1`) |
| service | `mov r8d, 2` (`0x9436A46`) = **API** |
| send | `RGBOOBRDHEB.LIRIDCJIGGA<CustomAvatarItemSet>` (inst 3139), `mov dl,1` at `0x9436AA9` = null allowed |
| caller | `RRUI.Data.StoreItemSetListModel$$FetchCustomAvatarItemSet` `0x2960C50` (store item-set panel) |

## Shape

Formatter `Utf8Json.Formatters.RecNet.DLNEOTYVMVF` `.ctor 0x92421E0`; fields typedef #46378.

| key | CLR | offset |
|---|---|---|
| `Name` | string | 0x10 |
| `CreatorAccountId` | long | 0x18 |
| `CustomAvatarItems` | `List<CustomAvatarItem>` | 0x20 |

`CustomAvatarItem` on this build (formatter `FMGMCYIBLIB` `.ctor 0x92451F0`) has **21 keys**, in
order: `CustomAvatarItemId`, `CreatorAccountId`, `Name`, `Description`, `Price`, `Accessibility`,
`ForceCannotPublish`, `IsFeatured`, `IsRecRoomApproved`, `BaseAvatarItemId`, `BaseAvatarItemColor`,
`DesignFilename`, `ThumbnailImageFilename`, `CreatedAt`, `ModifiedAt`, `PreviewOrientation`,
`RankingContext`, `OutfitType`, `Tags`, `CurrentSaves`, `PurchaseInfo` — element details in
[customavataritems-routes](customavataritems-routes-wire-shapes.md) (derived on 2025, 20 keys).

```json
{ "Name": "Set name", "CreatorAccountId": 1,
  "CustomAvatarItems": [ { "CustomAvatarItemId": "2047fc46-d9ce-49d1-8956-2d96b7b09b69", … } ] }
```

The result is post-processed by `CustomAvatarItems$$JDLHUCJUVXL` (`0x9436B21`) — not read; send the
same full `CustomAvatarItem` rows `/v1/bulk` returns, including the requested item itself.

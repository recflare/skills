# Buying a hair color NREs in `CPEHURHZYKG.NKXMPOCHTDJ` — the Watch storefront has no matching HairDye item

> Pressing **Buy** in the avatar editor with an unowned (trial) hair color throws a
> `NullReferenceException` in `RecRoom.Storefronts.CPEHURHZYKG.NKXMPOCHTDJ(BRRULFGEELR, out
> SerializedCustomAvatarItemId)` from `AvatarCustomizationModel.HandleTrialItemsInternal`. The store-item
> list holds a **null element**: the hair color's `PurchasableGiftDrop` was never linked, because
> **`GET api/storefronts/v3/giftdropstore/3` (the `Watch` storefront) did not contain a HairDye
> StoreItem for that color**. No route fails and nothing is malformed — it is a content gap.

Derived **2026-12-02** from build `20260323.14`, from a live `Player.log` failure.

# ✅ ACTUAL CAUSE ON THE LIVE SERVER — the link step never ran, not a missing store item

The Watch storefront **did** carry all 22 dyes. The dyes still had no gift drop because
`<GetStorefront>d__209` awaits `OutfitManager$$VNJZYGOIMMZ(GiftDropStorefront)` (`0x159BF50`)
**before** `LinkDyesToStorefront`, and that await faulted at boot:

```
JsonParsingException: expected:'Number Token', actual:'null', at offset:18227
  at Utf8Json.Formatters.RecNet.NUDRRVZPCEK.Deserialize        <- the 10-key locked-item DTO
Malformed Response: '[{"AvatarItemDesc":"f28aa59c-…,UjSxxUK7z0GGdjvI_NsJ3Q","AvatarItemType":0,…
[Platform.BootSequence] RecRoom.Async.ErroredPromiseException: An error occurred
  at RecRoom.Avatars.Outfit.OutfitManager.VNJZYGOIMMZ (RecNet.GiftDropStorefront a)
```

The locked-items lookup for the storefront's avatar items
([avatar-lockeditems-bulk](avatar-lockeditems-bulk-wire-shape.md)) returned rows with
**`"AvatarItemId": null`** (31 of 92 in the logged body, e.g. `Baseball Hat (QuinnXCII)`).
`AvatarItemId` is a non-nullable `int`, so the whole array fails to deserialize. The one-shot latch
(`[OutfitManager+0x170]`) is set **before** the await, so the link is skipped for the rest of the
session: every dye keeps a null gift drop, the colors still render, and Buy NREs.

➡️ **Diagnostic lesson:** before auditing the storefront payload, grep `Player.log` for
`OutfitManager.VNJZYGOIMMZ`. If it appears in an exception, the dye link never ran and no
storefront change can help. Fix: never emit `null` for `AvatarItemId` (send `0` or omit the key).

The rest of this note is the mechanism that failure feeds.
Storefront shape: [giftdropstore-v3](giftdropstore-v3-wire-shape.md). Sibling trial-item chain:
[avatar-trial-item-pricing-chain-2026](avatar-trial-item-pricing-chain-2026.md).

## The symptom

```
NullReferenceException: Object reference not set to an instance of an object.
RecRoom.Storefronts.CPEHURHZYKG.NKXMPOCHTDJ (RecNet.BRRULFGEELR a, SerializedCustomAvatarItemId& b)
RRUI.Data.AvatarCustomizationModel.HandleTrialItemsInternal (…)
RRUI.Data.AvatarCustomizationModel.HandleTrialItems (…)
RRUI.Data.AvatarCustomizationModel.BuyAll (System.Action FuncAfterCheckoutDialogDismissed)
```

## Where the null comes from

| step | method | RVA | what happens |
|---|---|---|---|
| throw | `CPEHURHZYKG$$NKXMPOCHTDJ` | `0xFFD8B0` | `test rbx,rbx; je 0xffd9fc` → NRE helper. **`a` (the store item) itself is null** — the first thing it does |
| caller | `<HandleTrialItemsInternal>d__369$$MoveNext` | `0x249F510` | awaits `EJGLZIQDEVD.LQEQRPAKIBB()` (`List<BRRULFGEELR>`, inst 1089), `Any()`, then walks it **backwards** calling `list[i]` → `NKXMPOCHTDJ` (`0x249F9F1`) then `CAWCQLUBHUS` (`0x249FA24`) with no null check |
| list build | `<GetStoreItemsInternal>d__19$$MoveNext` | `0x10316E0` | hair-color loop at `0x1031BC0`–`0x1031CB0` |
| link | `HairColorVault$$LinkDyesToStorefront(GiftDropStorefront)` | `0x158B120` | the only writer of the hair color's gift drop |
| trigger | `<GetStorefront>d__209$$MoveNext` | `0x15C3960` | calls the link at `0x15C3BC1` |

### `GetStoreItemsInternal` adds the gift drop unchecked

```
0x1031c3d  OutfitManager$$FindHairColor(colorId)        -> NGTSSGUNRRF (hair color entry)
0x1031c4d  NGTSSGUNRRF$$JSGIPYLAFHN(entry, null)        ; operator != null
0x1031c54  jne 0x1031c8e                                ; entry found -> add
0x1031c7d  "Trial Item Set - Couldn't find purchasable item for hair color"   ; only when the ENTRY is null
0x1031cab  mov rdx,[rsi+0x20] ; List.Add                ; adds entry.PurchasableGiftDrop — NO null check
```

`NGTSSGUNRRF` fields: `0x10 ColorToGuidSerializable`, `0x18 bool`, **`0x20 PurchasableGiftDrop`**.
The log literal guards the wrong thing: a known color with an unlinked gift drop logs **nothing** and
puts `null` in the list. (`ANIDAXYBRZA$$REPOOSPDQUL` `0xA1B17D0`, the id-order zip for avatar items,
is *not* the source — on a miss it logs `'{0}, id {1}'` and skips.)

### `LinkDyesToStorefront` — the match conditions

For every dye in the vault (`[this+0x38]`) it scans `store.StoreItems` (`[store+0x38]`) and assigns
the first item passing **all** of these — **or `null` if none does** (`mov [rsi+0x20], r14` at
`0x158B408` is unconditional):

| check | site | wire meaning |
|---|---|---|
| `[item+0x14] == 0` | `0x158B317` | StoreItem **`Type` = 0** (`PurchasableItemType.GiftDrop`) |
| `[item+0x68] != null` | `0x158B31D` | **`GiftDrop`** object present |
| `[giftDrop+0xC8] == 6` | `0x158B328` | derived `Content` = `GiftBoxContents.HairDye` (not a wire key — set by the post-deserialize hook) |
| `FIBQUSSVGKW$$CAWCQLUBHUS` `0xFFFD80`: `[giftDrop+0xA0]` HasValue and `== 1` | `0xFFFDF1` | **`AvatarItemType` = 1** (`HairDye`) |
| … `!IsNullOrEmpty([giftDrop+0x70])` | `0xFFFE13` | **`AvatarItemDesc`** non-empty |
| … parsed through `KJSSLRVSDKB` (ColorId resolver) and compared (`HairPatternId$$JSGIPYLAFHN` = generic id `!=`) with `dye.ColorToGuid.colorId` (`+0x58`) | `0x158B392` | `AvatarItemDesc` must be **that color's guid** (`ColorToGuidSerializable.GuidString`) |

A desc that will not parse logs `'GetHairDyeColor failed to find colorId for {0} when it was expected.'`
(`FIBQUSSVGKW$$HNRHMRAQGDP` `0xFFFEC0`) — grep `Player.log` for it to tell "item present, wrong desc"
from "item absent".

### Only the Watch storefront links, and only once

```
0x15c3b2e  cmp dword [rbx+0x20], 3 ; jne skip      ; StorefrontTypes.Watch == 3
0x15c3b41  cmp byte [OutfitManager+0x170], 0 ; jne skip
0x15c3b4a  mov byte [OutfitManager+0x170], 1       ; one-shot latch
0x15c3bc1  HairColorVault$$LinkDyesToStorefront([OutfitManager+0x118], storefront)
```

The avatar editor requests it itself (`AvatarCustomizationModel.<RefreshInternal>b__361_0`
`0x24A4D40`: `mov edx,3; call OutfitManager$$GetStorefront`). HairDye items in any other storefront
(`RecCenter` 2, pop-up shops …) are **never** linked.

⚠️ **The latch means a server fix needs a client relaunch** — the first Watch storefront the session
saw is the one the dyes stay linked to.

## How to apply

Serve, in `GET api/storefronts/v3/giftdropstore/3`, one StoreItem per purchasable hair color:

```json
{ "PurchasableItemId": 12345, "Type": 0, "Prices": [ … ], …,
  "GiftDrop": { "GiftDropId": 678, "FriendlyName": "…", "AvatarItemType": 1,
                "AvatarItemDesc": "<the color's guid>", … } }
```

Then relaunch the client. A color with no such item can be *tried on* but pressing Buy NREs — the
stock client has no guard, so the server must carry every dye color the editor exposes (the
`ColorsResourcesConfig.DyeHairColors` set baked into the client).

## The 22 permanent dye colors shipped in `20260323.14`

Recovered 2026-12-02 by LZ4-decompressing every bundle under `StreamingAssets/aa/StandaloneWindows64`
and searching for a known color id. Each dye is a named object in
`85515de19d04f3c4dfe704e6f02046e3.bundle` carrying two 22-char base64url ids (= 16-byte guid,
`Guid.ToByteArray()` order): first the dye object's own id, then the **color id**. The color guids
also appear as a 28-entry string list (6 non-dye colors first, then these 22 in this order) in
`2b731967c40860818dbeadf308b851f5.bundle`. A live storefront item for PVPeach used the base64 form
`0RUmjv2bL0ydbKU61dlqlg` as its asset id.

| dye | color id (base64) | color id (guid) | dye object id (base64) |
|---|---|---|---|
| Cauldron Crimson | `XCwNFMT1i0i9Q9gJYTLPUQ` | `140d2c5c-f5c4-488b-bd43-d8096132cf51` | `3R1bzI35fkChoFFRFbponQ` |
| Recreational Raspberry | `yejur5BbR0mevbH-rzgXYA` | `afeee8c9-5b90-4947-9ebd-b1feaf381760` | `eJh_BQ5y4UWwiMJzBKcwMQ` |
| KREQ Red | `xyHGGFKNWEOTnXloDFahPQ` | `18c621c7-8d52-4358-939d-79680c56a13d` | `P1kCuPlRc0-NAg6JUlEH_g` |
| Rebel Rose | `aziIarpSREmcT6vihduPwA` | `6a88386b-52ba-4944-9c4f-abe285db8fc0` | `STFKahjHJ0SQJPfoDe4S1g` |
| Mousebot Magenta | `8k_gZA_lrEyJxI19GrcAZg` | `64e04ff2-e50f-4cac-89c4-8d7d1ab70066` | `vXL0rrAk70SFxJlaJk0uqQ` |
| Maker Mauve | `G129V_kVXkSLN2OG8EjSqQ` | `57bd5d1b-15f9-445e-8b37-6386f048d2a9` | `s2pxukIEt0uDeGVJmZayOw` |
| Bucket Orange | `1I8AD333gku-iOQlS6WWlw` | `0f008fd4-f77d-4b82-be88-e4254ba59697` | `xr45B5QC4EyKXThtwZto_A` |
| PVPeach | `0RUmjv2bL0ydbKU61dlqlg` | `8e2615d1-9bfd-4c2f-9d6c-a53ad5d96a96` | `AQTYAh1it0GIGdgGO5sUHQ` |
| Pirate Gold | `pQNfh-3DsEGWfiIls6Qf6g` | `875f03a5-c3ed-41b0-967e-2225b3a41fea` | `o0hG5O_eaUO0R8vPyW-Hvg` |
| Standee Sandy | `H65ddsxAY0m2sccMrF48Aw` | `765dae1f-40cc-4963-b6b1-c70cac5e3c03` | `inIuPzhhOEmz1RI8mZtSLg` |
| Frontier Forest | `LBz3a9520kiOOMMOwsTExg` | `6bf71c2c-76de-48d2-8e38-c30ec2c4c4c6` | `YaVzcoefhk6zjbNDELLx8A` |
| Jungle Jade | `Sc8S3QiTIUuXNJZD6geY1Q` | `dd12cf49-9308-4b21-9734-9643ea0798d5` | `5Ugg8k19n0WH8GPFCDWTCQ` |
| EDM Emerald | `wXJZbYCkZE-NMbPVf2YuFA` | `6d5972c1-a480-4f64-8d31-b3d57f662e14` | `4L3JoaqkAUa1kz98nciPXw` |
| Goblin Green | `TylV8M6zjUaadhxHPWAS-w` | `f055294f-b3ce-468d-9a76-1c473d6012fb` | `jA3zzS31zEitBxtRCk7oew` |
| Ranger Roy-Al Blue | `3ksu_FLaukeJ-YE90jb4Ow` | `fc2e4bde-da52-47ba-89f9-813dd236f83b` | `8vlVslaWaUyFS-iDHhxW9g` |
| Butterfly Blue | `yTdx1nVVtECU8Vh7EC8dGA` | `d67137c9-5575-40b4-94f1-587b102f1d18` | `JwJeh15cjkOc9WWaGRibDQ` |
| Circuit Cerulean | `W5E2gDCKY0SXaKytP89-OA` | `8036915b-8a30-4463-9768-acad3fcf7e38` | `x9ntSHto50GpNWPwYCLUEg` |
| Paula's Periwinkle | `_2QGtfHzuUSq0eyI84rImw` | `b50664ff-f3f1-44b9-aad1-ec88f38ac89b` | `UAOH6ccEbEmehJg8XW_D8w` |
| H2Oasis Blue | `Bjsgo9ddeUCk3zW1-DdJbw` | `a3203b06-5dd7-4079-a4df-35b5f837496f` | `P7HixsdkskmzgFMdFJ-WdA` |
| Gizmo Grape | `QmgjYhH_L0q58eF5SWeDhQ` | `62236842-ff11-4a2f-b9f1-e17949678385` | `iEtWDLmv7ES87J4NE_TGJQ` |
| Propulsion Purple | `53y1prYATU2drZDS-jpaqg` | `a6b57ce7-00b6-4d4d-9dad-90d2fa3a5aaa` | `xRtKWR-D40GUW43R0EFpNg` |
| Lounge Lavender | `qp_vRXZQPU2rlx_IU1Vr8Q` | `45ef9faa-5076-4d3d-ab97-1fc853556bf1` | `Hh_O_RejGE-_PubyM8xHaw` |

`PurchasableItemId` / `GiftDropId` are **not** in the client — they are server-assigned rows; any
unique ints work as long as the purchase route resolves the same ids.

After the null is gone, the same loop goes on to `GiftManager$$TryGetGiftPackageContainingHairDye`
(`0x20382A0`) / `ShowTrialItemsCheckoutDialog` and the bulk purchase — see the pricing-chain note.

Find the existing content closest to your change and use the same helpers.

| Task | Where to look |
| --- | --- |
| Register a command, click, or button handler | [EventPredef.kt](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/predef/EventPredef.kt) and [Events](Events) |
| Read common properties such as `world` or `RIGHTS_PLAYER` | [PropertiesPredef.kt](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/predef/PropertiesPredef.kt) |
| Store per-player state | [Attr.kt](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/attr/Attr.kt). Use `persist(...)` with a unique save key when the value needs to survive logout. |
| Define and open a shop | [Varrock Swordshop](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/npc/spawn/varrock/shopKeeper.kts) uses `ShopHandler.create`. |
| Define loot or rewards | [DropTableHandler.kt](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/drops/DropTableHandler.kt) and [CrystalChestDropTable.kt](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/content/crystalChest/CrystalChestDropTable.kt). The caller handles delivery of rolled items. |

#### Interactions

```
RSNpc rsn = Npcs.query().names("Cow").actions("Attack").results().nearestToMouse();
if (rsn != null) rsn.interactWithMouse("Attack");

RSPlayer rsp = Players.query().names("Zezima").equipment(1337).results().first();
if (rsp != null) rsp.interact("Attack");

RSObject rso = Objects.query().types(RSObject.Type.WALL).names("Door").actions("Open").results().nearestToPlayer();
if (rso != null) rso.interactWithMouse("Open");

RSLoot rsl = Loot.query().minPrice(25000).results().first();
if (rsl != null) rsl.interact();

RSItem rsi = Items.query().types(RSItem.Type.EQUIPMENT, RSItem.Type.INVENTORY).names("Rune scimitar").results().first();
if (rsi != null) rsi.interact();
```
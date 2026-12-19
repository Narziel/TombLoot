# Changelog

## 1.4.5

- Treasure of the Nordic and Solstheim barrows: less silver ore, more jewelry. All the small change of the tombs used to become silver ore: one ordinary chest in two held some. The 20 coins of an ordinary chest now give something in one chest in three (silver ring, silver necklace, gold ring, sometimes ore); ruin urns 1 in 10 instead of 1 in 5 (silver ring, necklace or ore); draugr, corpses and loose change half as often (silver ring or ore). The small change is worth a little less than the septims it replaces.
- Boss chest treasure: no more heaps of 3 or 5 silver ingots from level 11 (one time in two from level 21). Gold necklaces, gold rings, silver rings set with garnet, amethyst or ruby, gems and gold of about the same value.
- Septims placed by hand: silver ore for 1 to 9 septims, a silver ring for 10 to 29, ore, rings or necklaces from 30; no more silver ingots. Dwemer ruins are unchanged.
- Ancient Nord Stalhrim: its weapons and arrows join the chests of Solstheim's barrows from level 38, one weapon in four, drawn from the draugr's ebony lists where the mod puts them. Dragonborn's enchanted stalhrim weapons stay out with it; stalhrim armor stays, since the mod has none. Without the mod, nothing changes.

## 1.4.4

- The extra septims of the Golden Touch perk and of the Imperials' luck (1 to 9 coins in each ruin urn, barrow chest and alcove corpse, and on draugr) become silver ore of the same average value, like the rest of the tombs' change; the perk's larger gold in barrow chests (20 to 100 coins) becomes silver ore, a silver ingot or gold ore. Still only for a player who has the perk or the race: a created list can take the chance of another list, its global included (`"chance_from"`), and hold another created list (`"@name"`). Everywhere else these septims are unchanged.
- Gear, septims and coin purses placed in tombs by a plain `.esp` (Dungeons Revisited: an iron helmet and a purse on an altar of Bleak Falls Barrow) were never replaced: the game makes the objects of such plugins at launch, before TombLoot has its lists. They are now looked at just before they are shown, with the same rules. Pieces tied to a quest alias, an enable parent or a linked reference stay.
- Leveled placed objects (XLIB) whose list is a generic list the family replaces in its chests are drawn from the era list, as in the chests: the `LItemWeaponDagger` on a table of Angarvunde gave a steel dagger (a mod's, put in the list by Reforging), kept since there is no Ancient Nord dagger; it now gives what a barrow chest gives, an Ancient Nord sword or war axe. If the era list gives nothing at the player's level, the list is drawn as is. The log shows the era list (`leveled base … -> …`).
- Placed objects: a location with a type of its own under a tomb is no longer taken for the tomb. The nearest location with a type decides: a crypt's sub-locations without one still count as the crypt, but a Falmer hive or a mine under a crypt (Forgotten Dungeons' Darkside Cave and Unknown Mine, under Forgotten River Tomb) keeps its gear and septims. Generic types (`LocTypeDungeon`, `LocTypeClearable`, `LocTypeHabitation`) do not count.
- Draugr Weaponry: its five ancient Nord shields join the tombs' shield list (levels 1 to 18), Solstheim's too. Without the mod, they are skipped.

## 1.4.3

- Fix: the game could hang on the loading screen at launch, before the main menu (1.4.1 and 1.4.2). Looking for coin purses, TombLoot walked every harvest list of the load order without remembering the lists it had already seen; with nested harvest lists shared by many flora, the walk never ended. Each list is now read once.
- The lists are applied again before a save loads instead of after (`kPreLoadGame`), while no cell is loading yet, and the placed objects' hook never waits on them: a reference that loads during an application is left as it is that time. The walk up parent locations stops after 32 steps, and drawing a purse's gold after 1000.

## 1.4.2

- Fix: gear placed by hand in a tomb could become an era piece far above the player's level. When no era piece of its kind was available at that level, the lowest one of the list was taken anyway: without Ancient Nord Armoury or MorrowLoot, the only ancient shield is the ebony shield (level 38), so the iron shield at the entrance of Bleak Falls Barrow became ebony at level 3. Now the piece stays as it is until an era piece of its kind is within the player's level, and the log says so (`no era piece of this kind at the player's level yet, stays`). Chests and leveled lists were not affected.

## 1.4.1

- Septims placed by hand and coin purses in tombs (by Bethesda or a mod): a pile on an altar, coins on the floor, the purse by a skeleton become treasure of the same value as they load. The pile's size picks a tier (1 to 24 septims: silver ore; 25 to 99: silver ore, gold ore, silver ingot, silver and gold rings, silver necklace; 100 and more: gold ingot, gems, gold necklace, gem-set silver rings; stalhrim too on Solstheim; Dwemer cogs, scrap metal, ingots and gems in Dwemer ruins), the reference picks one treasure the pile is worth, as many as its value allows, the remainder one more by chance. A pile that gives nothing is hidden. The same every time, nothing in the save. A purse's gold is drawn from its own list; purses already taken are left alone. Owned and quest coins stay. `"coins"` in each family's `"placed"`; off with `"treasure": false` or when C.O.I.N. is loaded.

## 1.4.0

- Gear placed by other mods: a weapon or armor piece placed by hand by a mod's dungeon (or one defined by a mod and placed anywhere) in Nordic barrows, dragon priest lairs, Solstheim's barrows and Dwemer ruins becomes a base game era piece of the same kind (weapon type or armor slot), never of a higher material: iron and steel become Ancient Nord, and in Dwemer ruins only Dwarven gear or better becomes Dwarven. Always a Skyrim, Update or DLC piece, since a mod's ground model can sit badly on a rack. Enchanted pieces, artifacts, pieces already of the era (`"ancient_plugins"`, `"ancient_items"`, era keywords and the era lists' own pieces) and pieces of unknown material stay, and so do pieces with no base game era equivalent of their kind (maces and daggers in barrows).
- Leveled placed objects: a reference with a dummy base and a leveled list (XLIB, as in Hammet's dungeons) is drawn by TombLoot when it loads in a tomb, from the same list, at the player's level, the same every time, then judged like any placed piece. Bethesda's own references of this kind are covered too.
- Ancient Nord armor counts as iron for this: Bethesda tagged it `ArmorMaterialDaedric`.
- The log says why each piece placed by a mod stays, and lists the base game era pieces available to each family at launch.

## 1.3.0

- Gear laid out by hand: the iron helmet on a barrow altar, the gauntlets on the floor of a Dwemer ruin. Weapons and armor placed by Bethesda (Skyrim, Update, Dawnguard, HearthFires, Dragonborn) in Nordic barrows, dragon priest lairs, Solstheim's barrows and Dwemer ruins become an era piece of the same kind as they load, through the family's replacements: a helmet for a helmet, a sword for a sword, enchanted only if the original was, within the player's level. The piece depends on the object, so it is the same every time; nothing goes in the save, and removing TombLoot brings the original back. Persistent (quest) objects, owned objects and pieces enchanted on their own are left alone, and so are pieces with no era equivalent of their kind. `"placed"` in each family of the config; remove it to turn it off.
- Nordic boss chests: their 10 % chance of an enchanted mage robe (`LootEnchRobes10`) now gives an enchanted piece of the era instead (`@ancient_robes`).
- Addresses checked against SE 1.5.97 and AE 1.6.353 to 1.6.1179 and the 2026 update (1.7.99).

## 1.2.2

- Ruin urns: their loose change (1 to 9 septims, in `LootUrnSmallTreasure30`) becomes silver ore of the same average value. Swapped only inside the urn list: the same gold list stays in burnt corpses and spider cocoons.

## 1.2.1

- C.O.I.N. - Coins of Interesting Nature: when `C.O.I.N.esp` is loaded, the treasure replacements are skipped and tomb gold is left to its ancient coins (`"treasure_unless"`). Era gear is still replaced.
- `"treasure": false` at the top of the config keeps septims in tombs; the gold replacements are marked `"treasure": true`.
- Roleplaying in Skyrim - Loot Overhaul: its barrow and Dwemer chest gold lists (`rr_Loot_Gold_Draugr`, `rr_Loot_Gold_Dwarven`) are tomb lists, so their septims become treasure too. Skipped when it is not loaded.

## 1.2.0

- Treasure instead of septims: the gold of Nordic barrows (boss chests, dragon priests, draugr, the 20 coins of ordinary chests, loose change in chests and alcove corpses) and of Dwemer ruins becomes silver and gold ingots, ore and gems (Dwarven metal in the ruins) of the same average value, at the same levels. Solstheim's boss chests can give stalhrim. To keep septims, remove the gold replacements in the config.
- Barrow chests draw their arrows from `LootDraugrArrows15` / `LootDraugrArrows100`, missed since 1.0: they now give draugr arrows instead of iron and steel ones.
- Solstheim's Dwemer ruins (Dragonborn's `DLC2LootDwarven*` lists) are covered by the Dwemer family.
- Created lists accept treasure (misc items), a count per piece, and `"pick": "highest"` (one piece among the highest level reached, like Bethesda's boss gold).

## 1.1.0

- Ancient Nord and Dwarven weapons that a mod puts in the generic lists (Reforging - To the Masses does) now stay in tombs: weapons with an era material keyword found in the replaced lists are added to the era list (a copy made at launch; the era list carried by draugr is not changed). `"era_keywords"` in each family of the config; `[]` turns it off.
- Checked against the Address Library databases of SE 1.5.97 and 1.7.99: every address the plugin uses exists there.

## 1.0.0

First release.

- Nordic barrows: generic weapons, armor, arrows, enchanted gear and special loot become Ancient Nord (Bethesda's draugr lists, Ancient Nord armor lists made at launch, enchanted draugr boss weapons). Nordic carved gear is removed; stalhrim outside Solstheim becomes the draugr lords' gear.
- Solstheim's barrows: the same, plus stalhrim at level 38.
- Dwemer ruins: generic gear becomes Dwarven, enchanted gear becomes enchanted Dwarven gear.
- Ebony at level 38 in Skyrim's barrows, skipped when Open World Loot or MorrowLoot Ultimate is loaded (they ban random ebony).
- Supports Ancient Nord Armoury EXTREME (its pieces and enchanted pieces are used; its mixed lists are replaced in tombs only), MorrowLoot Ultimate (Ancient Nord Hero shield), Prvti's Dragon Cult Weapons (sub-lists found by themselves).
- Chests and mod sub-lists used only by tombs are found by themselves; lists shared with the rest of the world are never touched.
- Short report in the log; detailed survey with `"survey": "full"`.

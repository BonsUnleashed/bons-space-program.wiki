Lunarians are Ad Astra's villagers. This mod gives them new trades for suit parts and oxygen gear, and they buy planet stones and nickel. A Lunarian gets a new trade only when it reaches that level after the mod was added.

| Profession | Level | Trade | Uses before restock |
| --- | --- | --- | --- |
| `minecraft:armorer` | 2 | sells 1 x `cosmos:steel_suit_helmet` for 8 emeralds | 4 |
| `minecraft:armorer` | 2 | sells 1 x `cosmos:steel_suit_boots` for 7 emeralds | 4 |
| `minecraft:armorer` | 3 | sells 1 x `cosmos:steel_suit_chestplate` for 12 emeralds | 3 |
| `minecraft:armorer` | 3 | sells 1 x `cosmos:steel_suit_leggings` for 10 emeralds | 3 |
| `minecraft:armorer` | 4 | sells 1 x `cosmos:titanium_suit_helmet` for 16 emeralds | 3 |
| `minecraft:armorer` | 4 | sells 1 x `cosmos:titanium_suit_chestplate` for 22 emeralds | 3 |
| `minecraft:armorer` | 5 | sells 1 x `cosmos:titanium_suit_leggings` for 20 emeralds | 3 |
| `minecraft:armorer` | 5 | sells 1 x `cosmos:titanium_suit_boots` for 16 emeralds | 3 |
| `minecraft:cleric` | 1 | sells 1 x `ad_astra:oxygen_bucket` for 3 emeralds | 8 |
| `minecraft:cleric` | 2 | sells 1 x `ad_astra:gas_tank` for 4 emeralds | 6 |
| `minecraft:cleric` | 3 | sells 1 x `ad_astra:oxygen_gear` for 6 emeralds | 6 |
| `minecraft:cleric` | 4 | sells 1 x `ad_astra:large_gas_tank` for 9 emeralds | 4 |
| `minecraft:mason` | 1 | buys 20 x `ad_astra:moon_stone` for 1 emerald | 16 |
| `minecraft:mason` | 2 | buys 16 x `ad_astra:mars_stone` for 1 emerald | 16 |
| `minecraft:mason` | 3 | buys 14 x `ad_astra:venus_stone` for 1 emerald | 16 |
| `minecraft:mason` | 3 | buys 14 x `ad_astra:mercury_stone` for 1 emerald | 16 |
| `minecraft:mason` | 4 | buys 12 x `ad_astra:glacio_stone` for 1 emerald | 16 |
| `minecraft:toolsmith` | 2 | buys 8 x `cosmos:raw_nickle` for 1 emerald | 16 |
| `minecraft:toolsmith` | 3 | buys 4 x `cosmos:nickle_ingot` for 1 emerald | 12 |
| `minecraft:weaponsmith` | 3 | buys 8 x `cosmos:raw_nickle` for 1 emerald | 16 |

## The Lunar Survey Map

Lunarian cartographers sell a map to the nearest Moon dungeon at level 2. The same map can turn up in the chests of the Lunarian village. Its name in the game is "Lunar Survey Map".

## More about Lunarians

- A corrupted Lunarian under Weakness can be cured with a golden apple, like a zombie villager.
- Ad Astra's Lunarian wandering trader visits more often when you stand near an Ad Astra launch pad.
- The Lunarian village has three more rooms: a cartographer's room, an oxygen garden and a suit workshop.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `lunarian_new_trades` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Adds Lunarian trades for suit parts and oxygen gear, and buys planet stones and nickel. Only Lunarians that reach a level afterwards get them. Read at start-up. |
| `lunarian_cartographer_map` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Lunarian cartographers sell a map to the nearest Moon dungeon at level 2. Only Lunarians that reach level 2 afterwards get the trade. Read at start-up. |
| `lunarian_cure` | `config/bons_space_program-common.toml` | `[compat]` | `true` | A corrupted Lunarian under Weakness can be cured with a golden apple, like a zombie villager. |
| `lunarian_trader_at_launch_pads` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Ad Astra's Lunarian wandering trader visits more often when a player stands within 48 blocks of an Ad Astra launch pad. |

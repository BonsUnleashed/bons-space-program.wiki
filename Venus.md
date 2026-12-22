Venus has a sulphur forest, a shield volcano 1,400 blocks across with a caldera, coronae ringed by cliffs, acid seas and acid rain. Fire does not hurt its native animals, and neither does the acid.

| Fact | Value |
| --- | --- |
| Star system | Sol |
| Dimension | `cosmos:venuslands` |
| Air | none |
| Temperature | 464 °C |
| Gravity | 90.4 % of Earth's (Cosmic Horizons' value) |
| Ad Astra rocket tier | 3 |
| Ad Astra solar panel | 8 FE per tick |
| Build height | y -64 to 735 |

## The ground

Venus has deep acid basins, islands and winding channels below banded plateau cliffs. Pancake domes stand alone or in chains. A 16 km survey around the origin found acid at sea level over about 10% of the area.

Traveller's coordinates, x, z: the great shield at (-1300, 900), with dark flows and lava pools in its caldera; the ringed corona at (1100, -800); the folded massif at (-300, -2700), climbing to about y 300 with metal frost on its highest ridges.

A great shield volcano 1,400 blocks across carries a level caldera at its top. Coronae ring the plains with cliffs.

## Weather

| Event | Default timing |
| --- | --- |
| Storm | clear for 10 min to 30 min, then a storm of 2 min to 6 min |
| Lightning in a storm | a bolt every 3 s to 10 s, seen only by you, no damage |

The timings are the defaults of the server settings. See [Weather](Weather).

## Biomes

| Biome | Name | Biome of |
| --- | --- | --- |
| `ad_astra:infernal_venus_barrens` |   | Ad Astra |
| `ad_astra:venus_wastelands` |   | Ad Astra |
| `cosmos:ashed_lands` |   | Cosmic Horizons |
| `cosmos:scorching_lands` |   | Cosmic Horizons |

## Creatures

| Creature | Biomes | Weight | Group size | Condition |
| --- | --- | --- | --- | --- |
| [Acid Skimmer](Creatures-of-Venus#acid-skimmer) | `infernal_venus_barrens`, `venus_wastelands`, `ashed_lands`, `scorching_lands` | 6 | 3 |   |
| `ad_astra:sulfur_creeper` | `infernal_venus_barrens`, `ashed_lands`, `scorching_lands` | 100 | 1 to 3 |   |
| `ad_astra:zombified_pygro` | `infernal_venus_barrens`, `ashed_lands`, `scorching_lands` | 100 | 1 to 2 |   |
| [Bastion Maw](Creatures-of-Venus#bastion-maw) | `infernal_venus_barrens`, `venus_wastelands`, `ashed_lands`, `scorching_lands` | 4 | 1 |   |
| [Choir Spindle](Creatures-of-Venus#choir-spindle) | `infernal_venus_barrens`, `venus_wastelands`, `ashed_lands`, `scorching_lands` | 3 | 1 |   |
| `friendsandfoes:wildfire` | `ashed_lands`, `scorching_lands`, `venus_wastelands`, `infernal_venus_barrens` | 2 | 1 | with Friends and Foes |
| [Fumarole Boar](Creatures-of-Venus#fumarole-boar) | `infernal_venus_barrens`, `venus_wastelands`, `ashed_lands`, `scorching_lands` | 100 | 1 to 3 |   |
| [Ossuary Duelist](Creatures-of-Venus#ossuary-duelist) | `infernal_venus_barrens`, `venus_wastelands`, `ashed_lands`, `scorching_lands` | 2 | 1 |   |
| [Thornback Strider](Creatures-of-Venus#thornback-strider) | `ashed_lands` | 5 | 3 to 5 |   |

The table lists the spawn rows that this mod's data adds. Weight is the usual Minecraft spawn weight inside a biome's list. Creatures of other mods that are not listed here follow their own mods.

Herds placed around players by default (`herd_director_herds`): Thornback Strider (groups of 3 to 5), Choir Spindle (groups of 2).

## Structures and sites

| Site | Id | What it is | Spacing / separation in chunks | Condition | Chest loot tables |
| --- | --- | --- | --- | --- | --- |
| Burning arena | `bons_space_program:venus_burning_arena` | The burning arena of Cataclysm | 120 / 48 | with Cataclysm |   |
| Gauntlet arena | `bons_space_program:planet_gauntlet_arena` | The gauntlet arena of Bosses of Mass Destruction | 120 / 48 | with Bosses of Mass Destruction |   |
| Pygro tower | `ad_astra:pygro_tower` | Ad Astra's tower | set by its own mod |   |   |
| Pygro village | `ad_astra:pygro_village` | Ad Astra's village | set by its own mod |   |   |
| Rain Still | `bons_space_program:watch_rain_still` | A station of [the night post](The-night-post) | 52 / 20 |   | `bons_space_program:chests/last_shift/venus` |
| Rocket crash site | `bons_space_program:rocket_crash_site` | A crashed rocket with a chest | 98 / 40 |   | `bons_space_program:chests/wreck/nickel`, `bons_space_program:chests/wreck/steel`, `bons_space_program:chests/wreck/titanium` |
| Venus haven | `bons_space_program:venus_outpost` | A sealed station | 178 / 71 |   | `ad_astra_more_structures:chests/common_venus` |
| Venus launch site | `bons_space_program:venus_launch_site` | A launch site | 77 / 31 |   | `ad_astra_more_structures:chests/common_venus` |
| Venus planet tree | `bons_space_program:venus_tree` | A planet tree that guards a chest | 77 / 31 |   | `ad_astra_more_structures:chests/rare_venus` |
| Venus probe wreck | `bons_space_program:venus_probe_wreck` | A probe wreck | 105 / 42 |   | `bons_space_program:chests/wreck/venus_probe` |
| Venus tree dungeon | `ad_astra_more_structures:venus_tree_dungeon` | A dungeon of Ad Astra: More Structures | set by its own mod | with Ad Astra: More Structures | `ad_astra_more_structures:chests/rare_venus` |

See [Structures and sites](Structures-and-sites) for how to read the columns and [Loot tables](Loot-tables) for the chests.

## Plants, minerals and terrain blocks

Blocks of this mod that world generation places here. More about them on [Plants and minerals](Plants-and-minerals).

| Block | Id | Condition |
| --- | --- | --- |
| Ash Lichen | `bons_space_program:ash_lichen` |   |
| Ash Pitcher Cap | `bons_space_program:ash_pitcher_cap` |   |
| Ash Pitcher Pod | `bons_space_program:ash_pitcher_pod` |   |
| Ash Pitcher Stalk | `bons_space_program:ash_pitcher_stem` |   |
| Cinder Pitcher | `bons_space_program:cinder_pitcher` |   |
| Ember Cap | `bons_space_program:ember_cap` |   |
| Green Acid Crust | `bons_space_program:acid_crust_green` |   |
| Metal Frost | `bons_space_program:metal_frost` |   |
| Pitcher Rim | `bons_space_program:pitcher_rim` |   |
| Sulphur Crystal | `bons_space_program:sulphur_crystal` |   |
| Sulphur Sprout | `bons_space_program:sulphur_sprout` |   |
| Violet Acid Crust | `bons_space_program:acid_crust_violet` |   |
| Yellow Acid Crust | `bons_space_program:acid_crust_yellow` |   |

## Ores and underground deposits

Features that this mod adds to the underground of these biomes, with the blocks they place.

| Feature | Blocks, or the feature of another mod that it places | Condition |
| --- | --- | --- |
| `bons_space_program:venus_stone_blob` | `ad_astra:venus_stone` |   |
| `bons_space_program:venus_sand_blob` | `ad_astra:venus_sand` |   |
| `bons_space_program:ore/venus_coal_ore` | feature `ad_astra:venus_coal_ore` |   |
| `bons_space_program:ore/venus_diamond_ore` | feature `ad_astra:venus_diamond_ore` |   |
| `bons_space_program:ore/venus_gold_ore` | feature `ad_astra:venus_gold_ore` |   |
| `bons_space_program:ore/mekanism/venus_ore_fluorite_buried` | feature `mekanismaaa:ore_fluorite_buried` | with Mekanism: Ad Astra Ores, with Mekanism |
| `bons_space_program:ore/mekanism/venus_ore_fluorite_normal` | feature `mekanismaaa:ore_fluorite_normal` | with Mekanism: Ad Astra Ores, with Mekanism |
| `bons_space_program:ore/mekanism/venus_ore_lead_normal` | feature `mekanismaaa:ore_lead_normal` | with Mekanism: Ad Astra Ores, with Mekanism |
| `bons_space_program:ore/mekanism/venus_ore_uranium_buried` | feature `mekanismaaa:ore_uranium_buried` | with Mekanism: Ad Astra Ores, with Mekanism |
| `bons_space_program:ore/mekanism/venus_ore_uranium_small` | feature `mekanismaaa:ore_uranium_small` | with Mekanism: Ad Astra Ores, with Mekanism |
| `bons_space_program:venus_calorite_ore` | `ad_astra:venus_calorite_ore` |   |

## Hazards

- No air, and the hottest world on the table. Bring a heat-proof suit.
- Acid rain during a storm. A roof keeps it off, and so does the roof of a ship.
- Acid seas. Cosmic Horizons' sulphuric acid eats neighbouring blocks on Venus.
- Hostile creatures. The table above names them.

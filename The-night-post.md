The night post is a route of six stations, one each on [the Moon](The-Moon), [Mars](Mars), [Venus](Venus), [Mercury](Mercury), [Glacio](Glacio) and [Pluto](Pluto). The game also calls it the night route. Every station holds a field book, signs and a barrel of lost property. Four of them, on [Mars](Mars), [Venus](Venus), [Mercury](Mercury) and [Glacio](Glacio), also hold a named keeper. The route ends at a counter on Pluto, where you choose what happens to the letters.

The Explorers' Manual has no entry for the night post. This page is built from the stations' own books and signs, the advancements and the loot tables. It lists what those say. It does not reprint the field books, and it leaves out what only the mod's code decides.

## The stations

| Station | World | Biomes | Spacing / separation in chunks | Structure id |
| --- | --- | --- | --- | --- |
| Half Dish | [The Moon](The-Moon) | `bons_space_program:lunar_maria`, `cosmos:earth_moon_land` | 48 / 20 | `bons_space_program:watch_half_dish` |
| Red Cut | [Mars](Mars) | `bons_space_program:martian_lowlands`, `cosmos:martianlands` | 56 / 20 | `bons_space_program:watch_red_cut` |
| Rain Still | [Venus](Venus) | `cosmos:ashed_lands`, `cosmos:scorching_lands` | 52 / 20 | `bons_space_program:watch_rain_still` |
| Sun Foundry | [Mercury](Mercury) | `cosmos:cobbled_wastelands` | 54 / 20 | `bons_space_program:watch_sun_foundry` |
| Glass Belfry | [Glacio](Glacio) | `cosmos:snowywastelands` | 51 / 20 | `bons_space_program:watch_glass_belfry` |
| Dead Letter Office | [Pluto](Pluto) | `bons_space_program:pluto_nitrogen_plains`, `bons_space_program:pluto_tholin_highlands`, `cosmos:plutolands` | 48 / 20 | `bons_space_program:watch_dead_letter_office` |

A station generates in new chunks only, like every structure. [Structures and sites](Structures-and-sites#all-structures-of-this-mod) explains spacing and separation.

## What a station holds

| Station | Field book | Signs | Named barrels |
| --- | --- | --- | --- |
| Half Dish | "Receiver 09" by Edda Venn, 4 pages | HALF DISH / Receiver 09 / NIGHT POST / Open tray | "Half Dish / Dispatch": `minecraft:bread`, `minecraft:copper_ingot`, `minecraft:paper`, `minecraft:written_book`<br>"Lost property": loot table `bons_space_program:chests/last_shift/moon` |
| Red Cut | "A Short Measure" by Ivo Pell, 4 pages | RED CUT / Incoming / I RED / Watch the dust | "Red Cut / Dispatch": `minecraft:bread`, `minecraft:copper_ingot`, `minecraft:paper`, `minecraft:written_book`<br>"Lost property": loot table `bons_space_program:chests/last_shift/mars` |
| Rain Still | "The Condensate" by Nell Pell, 4 pages | RAIN STILL / Filter bank B / II LIME / Eyes down | "Rain Still / Dispatch": `minecraft:bread`, `minecraft:copper_ingot`, `minecraft:paper`, `minecraft:written_book`<br>"Lost property": loot table `bons_space_program:chests/last_shift/venus` |
| Sun Foundry | "Annealing Notes" by Rook Sen, 4 pages | SUN FOUNDRY / Quench line / III ORANGE / Clear the ring | "Sun Foundry / Dispatch": `minecraft:bread`, `minecraft:copper_ingot`, `minecraft:paper`, `minecraft:written_book`<br>"Lost property": loot table `bons_space_program:chests/last_shift/mercury` |
| Glass Belfry | "The Tuning Fork" by Ada Lis, 4 pages | GLASS BELFRY / Choir / IV PALE BLUE / Mind the frost | "Glass Belfry / Dispatch": `minecraft:bread`, `minecraft:copper_ingot`, `minecraft:paper`, `minecraft:written_book`<br>"Lost property": loot table `bons_space_program:chests/last_shift/glacio` |
| Dead Letter Office | "Unclaimed Voices" by Edda Venn, 4 pages | LIGHT BLUE / Use paper<br>ORANGE / Use paper<br>RED / Use paper<br>LIME / Use paper<br>LIGHT BLUE<br>ORANGE<br>RED<br>DEAD LETTERS / Collect paper / Read the book / Then choose<br>LIME | "Dead Letter Office / Dispatch": `minecraft:bread`, `minecraft:copper_ingot`, `minecraft:paper`, `minecraft:written_book`<br>"Lost property": loot table `bons_space_program:chests/last_shift/pluto` |

The barrel of lost property is filled from the station's loot table. The contents are on [Loot tables](Loot-tables#chests).

## Finding the route

The mod adds a piece to the Ad Astra building piece `ad_astra:oil`, which belongs to this structure: Oil well (in biomes outside the worlds of this wiki: `#minecraft:has_structure/ocean_monument`, `#minecraft:is_ocean`, `#c:ocean`). The barrel of the added piece holds the book "Gauge Four", which says: "Look for Half Dish on the Moon."

The field book at Half Dish gives the order of the route: "Read the yards in order. Mars. Venus. Mercury. Glacio." It ends with: "Take a sheet of paper to the post office on Pluto."

15 loot tables can hold an explorer map to a station. The table lists them by station, with the structures whose chests use each table.

| The map leads to | Chests that use the table | Loot table | Chance |
| --- | --- | --- | --- |
| Half Dish | Moon dungeon ([The Moon](The-Moon)) | `ad_astra:chests/dungeon/moon/large_dungeon_chest` | 40% chance |
| Half Dish | Moon launch site ([The Moon](The-Moon)); Moon haven ([The Moon](The-Moon)) | `ad_astra_more_structures:chests/common_moon` | 40% chance |
| Half Dish | Moon tower dungeon ([The Moon](The-Moon)), with Ad Astra: More Structures; Moon planet tree ([The Moon](The-Moon)) | `ad_astra_more_structures:chests/rare_moon` | no chance condition |
| Half Dish | Lunarian village ([The Moon](The-Moon)) | `bons_space_program:chests/lunarian/cartographer` | no chance condition |
| Red Cut | Mars temple ([Mars](Mars)) | `ad_astra:chests/temple/mars/temple` | no chance condition |
| Red Cut | Mars tower dungeon ([Mars](Mars)), with Ad Astra: More Structures; Mars launch site ([Mars](Mars)); Mars haven ([Mars](Mars)) | `ad_astra_more_structures:chests/common_mars` | 40% chance |
| Red Cut | Mars tower dungeon ([Mars](Mars)), with Ad Astra: More Structures; Mars planet tree ([Mars](Mars)), which does not generate in this build: it has no placement | `ad_astra_more_structures:chests/rare_mars` | no chance condition |
| Rain Still | Venus launch site ([Venus](Venus)); Venus haven ([Venus](Venus)) | `ad_astra_more_structures:chests/common_venus` | 40% chance |
| Rain Still | Venus tree dungeon ([Venus](Venus)), with Ad Astra: More Structures; Venus planet tree ([Venus](Venus)) | `ad_astra_more_structures:chests/rare_venus` | no chance condition |
| Rain Still | Pygro tower ([Venus](Venus)); Pygro village ([Venus](Venus)) | `bons_space_program:chests/venus/pygro_supplies` | 40% chance |
| Sun Foundry | Mercury launch site ([Mercury](Mercury)); Mercury haven ([Mercury](Mercury)) | `ad_astra_more_structures:chests/common_mercury` | 40% chance |
| Sun Foundry | Mercury arena dungeon ([Mercury](Mercury)), with Ad Astra: More Structures; Mercury planet tree ([Mercury](Mercury)) | `ad_astra_more_structures:chests/rare_mercury` | no chance condition |
| Glass Belfry | Glacio tower dungeon ([Glacio](Glacio)), with Ad Astra: More Structures; Glacio launch site ([Glacio](Glacio)); Glacio haven ([Glacio](Glacio)) | `ad_astra_more_structures:chests/common_glacio` | 40% chance |
| Glass Belfry | Glacio tower dungeon ([Glacio](Glacio)), with Ad Astra: More Structures; Glacio planet tree ([Glacio](Glacio)) | `ad_astra_more_structures:chests/rare_glacio` | no chance condition |
| Dead Letter Office | Pluto probe site ([Pluto](Pluto)) | `bons_space_program:chests/s9/pluto_probe` | no chance condition |

"Chance" is the chance that the chest rolls the map at all. The id of a loot table does not say whose chests use it: several tables with the name of Ad Astra: More Structures in their id fill chests of this mod's own structures, as the table shows. Every station has a map in a chest that needs no optional mod.

## The keepers

The mod's files put one named mob into each of these stations.

| Keeper | Station | Kind of mob | Health points | Armour points | Drops | Drop table |
| --- | --- | --- | --- | --- | --- | --- |
| The Red Surveyor | Red Cut | `ad_astra:martian_raptor` | 145 | 7 | `minecraft:spyglass` (named "Lens of the Surveyor")<br>`ad_astra:ostrum_ingot` x3-6<br>`minecraft:experience_bottle` x4-9<br>one of `minecraft:golden_apple` (weight 1 of 3); `minecraft:ender_pearl` (weight 1 of 3); `minecraft:diamond` (weight 1 of 3) | `bons_space_program:entities/last_shift/mars` |
| The Rain Taster | Rain Still | `ad_astra:pygro_brute` | 175 | 7 | `minecraft:honey_bottle` (named "Condensate No. 11")<br>`ad_astra:calorite_ingot` x3-6<br>`minecraft:experience_bottle` x4-9<br>one of `minecraft:golden_apple` (weight 1 of 3); `minecraft:ender_pearl` (weight 1 of 3); `minecraft:diamond` (weight 1 of 3) | `bons_space_program:entities/last_shift/venus` |
| Brass Foreman | Sun Foundry | `minecraft:blaze` | 155 | 7 | `minecraft:fire_charge` (named "Embossing Head")<br>`ad_astra:calorite_ingot` x3-6<br>`minecraft:experience_bottle` x4-9<br>one of `minecraft:golden_apple` (weight 1 of 3); `minecraft:ender_pearl` (weight 1 of 3); `minecraft:diamond` (weight 1 of 3) | `bons_space_program:entities/last_shift/mercury` |
| The Last Ringer | Glass Belfry | `minecraft:stray` | 165 | 7 | `minecraft:bell` (named "The Cracked Bell")<br>`ad_astra:steel_ingot` x3-6<br>`minecraft:experience_bottle` x4-9<br>one of `minecraft:golden_apple` (weight 1 of 3); `minecraft:ender_pearl` (weight 1 of 3); `minecraft:diamond` (weight 1 of 3) | `bons_space_program:entities/last_shift/glacio` |

Each of these stations has a line about its keeper in its field book:

- Red Cut: "Run across the line before it closes."
- Rain Still: "When the taster marks the floor, leave the ring."
- Sun Foundry: "Move diagonally off the cross. The black vanes break its sight."
- Glass Belfry: "Keep off the ringer's patch of frost. Leave the diamond by its edge."

The language file holds one warning line for each of these worlds:

| World | Station | Keeper there | Line |
| --- | --- | --- | --- |
| [The Moon](The-Moon) | Half Dish | none in the files | Vacuum seal  /  Break the circle before the guard hardens |
| [Mars](Mars) | Red Cut | The Red Surveyor | Dust mark  /  Leave the ring or lose your strength |
| [Venus](Venus) | Rain Still | The Rain Taster | Acid mist  /  Step out before it blinds you |
| [Mercury](Mercury) | Sun Foundry | Brass Foreman | Hot stamp  /  Move diagonally off the cross |
| [Glacio](Glacio) | Glass Belfry | The Last Ringer | Cold peal  /  Get outside the ice diamond |

The data files do not say when a line is shown. They hold a line for the Moon, but they put no keeper into Half Dish.

## The counter on Pluto

The field book at the Dead Letter Office gives the instructions:

- "Use PAPER on the four glazed keys within a minute."
- "Read the ink marks from Mars, Venus, Mercury, then Glacio."
- "The keys have labels at their feet."
- "On the last key, stand to send the letters or crouch to seal them here."
- "Paper is in the tray by this book."

The ink marks are on the signs of the four stations that the book names: a number and a colour each, as the table above shows. The signs at the Dead Letter Office name four colours. The sign at Glass Belfry says pale blue, while its field book and the sign on Pluto say light blue.

The language file holds these lines for the keys:

- The die slips. Start the strip again.
- I   /   Red ink
- II   /   The paper smells of rain
- III   /   Stand to send. Crouch to seal on the last key.

## The two endings

The mod's files hold two markers for the endings. A marker is an advancement without a title or an icon, so the advancement screen never shows it. No criterion earns it: the mod gives it itself.

| Marker | Message in the language file | Reward |
| --- | --- | --- |
| `bons_space_program:last_shift/held` | You seal the voices. For the first time in six years, the sorting room is quiet. | `minecraft:written_book` (titled "Quiet Hours" by Night Post); `minecraft:recovery_compass` (named "Return Address") |
| `bons_space_program:last_shift/sent` | A laugh from the kitchen. All down the street the doors begin to open. | `minecraft:written_book` (titled "A Door Opens" by Night Post); `minecraft:echo_shard` (named "A Knock at the Door") |

The book at the counter says: "The choice is yours alone. The sorter remembers."

## Advancements

| Advancement | Text | Earned by | Reward | Condition | Id |
| --- | --- | --- | --- | --- | --- |
| Half Dish | Find the half dish on the Moon. Read the dispatch tray. | Being inside Half Dish | 10 experience |   | `bons_space_program:last_shift/moon` |
| Red Cut | Read the night post at Red Cut on Mars. | Being inside Red Cut | 10 experience |   | `bons_space_program:last_shift/mars` |
| Rain Still | Read the night post at Rain Still on Venus. | Being inside Rain Still | 10 experience |   | `bons_space_program:last_shift/venus` |
| Sun Foundry | Read the night post at Sun Foundry on Mercury. | Being inside Sun Foundry | 10 experience |   | `bons_space_program:last_shift/mercury` |
| Glass Belfry | Read the night post at Glass Belfry on Glacio. | Being inside Glass Belfry | 10 experience |   | `bons_space_program:last_shift/glacio` |
| Dead Letter Office | Read the night post at Dead Letter Office on Pluto. | Being inside Dead Letter Office | 10 experience |   | `bons_space_program:last_shift/pluto` |
| Signed for at Last (hidden) | Choose the fate of the night post at the Pluto counter. | No criterion a player can meet: the mod gives it itself | 75 experience |   | `bons_space_program:last_shift/dispatch` |
| Five Missing Bags (hidden) | Trace the lost mail through all five More Structures dungeons. | Being inside Moon tower dungeon, Mars tower dungeon, Mercury arena dungeon, Venus tree dungeon and Glacio tower dungeon | 75 experience, `minecraft:written_book` (titled "The Fifth Knock" by Nell Pell); `minecraft:music_disc_5` (named "The Fifth Knock") | with Ad Astra: More Structures | `bons_space_program:last_shift/lost_bags` |
| Clocked Out (hidden) | Defeat the Surveyor, Taster, Foreman and Ringer. | Killing The Red Surveyor, The Rain Taster, Brass Foreman and The Last Ringer | 75 experience, `minecraft:music_disc_otherside` (named "Clocking Out") |   | `bons_space_program:last_shift/off_duty` |
| Six Postmarks (hidden) | Visit every station on the night route. | Being inside Half Dish, Red Cut, Rain Still, Sun Foundry, Glass Belfry and Dead Letter Office | 75 experience |   | `bons_space_program:last_shift/round` |

A title marked "(hidden)" stays out of the advancement screen until you earn it. The station advancements ask you to read the night post, but their criterion is being inside the station.

## More field books

The mod adds pieces with a book or a sign to building pieces of Ad Astra and of Ad Astra: More Structures. An added piece appears only where its building piece generates. The table says where that is, read from what the structures and their room lists place. Three of the 23 building pieces in the table do not generate in this build, so the book or sign added to them cannot be found. The table says which.

| Added to the building piece | Where that piece generates | Book | Sign |
| --- | --- | --- | --- |
| `ad_astra:crimson_room_4` | Pygro village ([Venus](Venus)) | "A Small Trade" by Kiln Clerk, 2 pages |   |
| `ad_astra:dungeon/moon/boss_room` | Moon dungeon ([The Moon](The-Moon)) | "The Last Lock" by Orr, 2 pages |   |
| `ad_astra:dungeon/moon/library` | Moon dungeon ([The Moon](The-Moon)) | "Borrower 614" by Archivist Yen, 2 pages |   |
| `ad_astra:dungeon/moon/main` | Moon dungeon ([The Moon](The-Moon)) | "Below the Mast" by Orr, 2 pages |   |
| `ad_astra:dungeon/moon/prison` | Moon dungeon ([The Moon](The-Moon)) | "Under the Door" by Cell 8, 2 pages |   |
| `ad_astra:dungeon/moon/storage` | Moon dungeon ([The Moon](The-Moon)) | "Store 12" by Jax, 2 pages |   |
| `ad_astra:oil` | Oil well (in biomes outside the worlds of this wiki: `#minecraft:has_structure/ocean_monument`, `#minecraft:is_ocean`, `#c:ocean`) | "Gauge Four" by A. Sato, 2 pages | GAUGE 4 / KEEP CLEAR / Post / Luna |
| `ad_astra:temple/mars/mars_temple` | Mars temple ([Mars](Mars)) | "Pigment Study" by Nell Pell, 2 pages |   |
| `ad_astra:venus_tower` | Pygro tower ([Venus](Venus)) |   | NIGHT POST / II LIME / Rain Still / Pluto / paper |
| `ad_astra:venus_tower` | Pygro tower ([Venus](Venus)) | "Rain Gauge" by The Watch, 2 pages |   |
| `ad_astra:village/moon/lunar_tower` | Lunar tower ([The Moon](The-Moon)) |   | NIGHT POST / HALF DISH / Half Dish / Pluto / paper |
| `ad_astra:village/moon/lunar_tower` | Lunar tower ([The Moon](The-Moon)) | "A Lamp Left On" by Keeper Orr, 2 pages |   |
| `ad_astra:village/moon/lunarian_village/cooking` | Lunarian village ([The Moon](The-Moon)) | "Soup for Two" by Toma, 2 pages |   |
| `ad_astra:village/moon/lunarian_village/entrance` | Lunarian village ([The Moon](The-Moon)) | "Parcel for No. 9" by Toma, 2 pages |   |
| `ad_astra:village/moon/lunarian_village/metalworks_1` | Lunarian village ([The Moon](The-Moon)) | "Punch Test" by Venn, 2 pages |   |
| `ad_astra:village/moon/lunarian_village/metalworks_2` | Lunarian village ([The Moon](The-Moon)) | "Tool Return" by Jax, 2 pages |   |
| `ad_astra:warped_watch_tower` | Pygro village ([Venus](Venus)) |   | NIGHT POST / II LIME / Rain Still / Pluto / paper |
| `ad_astra:warped_watch_tower` | Pygro village ([Venus](Venus)) | "Barter Receipt" by Kiln Clerk, 2 pages |   |
| `ad_astra_more_structures:abandoned_base` | Does not generate in this build: Abandoned base has an empty biome list. | "Rover Keys" by Jax, 2 pages |   |
| `ad_astra_more_structures:glacio_tower_dungeon` | Glacio tower dungeon ([Glacio](Glacio)), with Ad Astra: More Structures |   | NIGHT POST / IV LIGHT BLUE / Glass Belfry / Pluto / paper |
| `ad_astra_more_structures:glacio_tower_dungeon` | Glacio tower dungeon ([Glacio](Glacio)), with Ad Astra: More Structures | "Ice Negative" by Ada Lis, 2 pages |   |
| `ad_astra_more_structures:mars_tower_dungeon` | Mars tower dungeon ([Mars](Mars)), with Ad Astra: More Structures |   | NIGHT POST / I RED / Red Cut / Pluto / paper |
| `ad_astra_more_structures:mars_tower_dungeon` | Mars tower dungeon ([Mars](Mars)), with Ad Astra: More Structures | "Track Cast" by Nell Pell, 2 pages |   |
| `ad_astra_more_structures:mercury_arena_dungeon` | Mercury arena dungeon ([Mercury](Mercury)), with Ad Astra: More Structures |   | NIGHT POST / III ORANGE / Sun Foundry / Pluto / paper |
| `ad_astra_more_structures:mercury_arena_dungeon` | Mercury arena dungeon ([Mercury](Mercury)), with Ad Astra: More Structures | "Trial by Heat" by Rook Sen, 2 pages |   |
| `ad_astra_more_structures:moon_tower_dungeon` | Moon tower dungeon ([The Moon](The-Moon)), with Ad Astra: More Structures |   | NIGHT POST / HALF DISH / Half Dish / Pluto / paper |
| `ad_astra_more_structures:moon_tower_dungeon` | Moon tower dungeon ([The Moon](The-Moon)), with Ad Astra: More Structures | "The Fifth Knock" by Orr, 2 pages |   |
| `ad_astra_more_structures:mystical_tree` | Does not generate in this build: Mystical tree has an empty biome list. | "Grain" by Ada Lis, 2 pages |   |
| `ad_astra_more_structures:rocket_launch_t1` | Does not generate in this build: Rocket launch site has an empty biome list. | "Ground Copy" by Dispatcher, 2 pages |   |
| `ad_astra_more_structures:venus_tree_dungeon` | Venus tree dungeon ([Venus](Venus)), with Ad Astra: More Structures |   | NIGHT POST / II LIME / Rain Still / Pluto / paper |
| `ad_astra_more_structures:venus_tree_dungeon` | Venus tree dungeon ([Venus](Venus)), with Ad Astra: More Structures | "Twin Signatures" by The Watch, 2 pages |   |

This mod also carries a building piece under an Ad Astra id, and that piece holds a book:

| Building piece | Book | Where that piece generates |
| --- | --- | --- |
| `ad_astra:venus_bullet` | "Dead Reckoning" by Ivo Pell, 2 pages | Does not generate in this build: Venus bullet has an empty biome list. |

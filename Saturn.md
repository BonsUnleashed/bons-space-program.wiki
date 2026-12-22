Saturn has five cloud tiers under the rings and a six-sided storm far in the north. The Sky Leviathan passes overhead.

| Fact | Value |
| --- | --- |
| Star system | Sol |
| Dimension | `cosmos:saturn_lands` |
| Air | none |
| Temperature | -178 °C |
| Gravity | 106.4 % of Earth's (Cosmic Horizons' value) |
| Ad Astra rocket tier | 4 |
| Ad Astra solar panel | 0 FE per tick |
| Build height | y -64 to 735 |

## The ground

Saturn has five cloud tiers, thinning upward. Their centres lie near y 24, 104, 208, 280 and 344; the bands lift and lower them. Fine gas streaks cross the decks, and round skylights pierce all five tiers at once.

For the hexagon, travel north to x 0, z -6500. Six cloud walls, each about 600 blocks long, surround a pit through every tier. Blue ice covers its floor far below. Dark blue fog marks the hexagon; belts have their own darker haze.

**Boron streaks.** Look among the hydrogen and fluorine for boron. Point a powered [Gas Scoop](Gas-scoop) directly into it. If the tank contains another fluid, drain it before switching. Two full cycles at the standard rate supply enough for steel.

## Weather

| Event | Default timing |
| --- | --- |
| Squall | clear for 20 min to 50 min, then a squall of 80 s to 3 min |
| Lightning in the clouds | a bolt every 15 s to 45 s, seen only by you, no damage |

The timings are the defaults of the server settings. See [Weather](Weather).

## Biomes

| Biome | Name | Biome of |
| --- | --- | --- |
| `bons_space_program:saturn_belt` |   | this mod |
| `bons_space_program:saturn_storm` |   | this mod |
| `cosmos:saturn_gas_lands` |   | Cosmic Horizons |

## Creatures

| Creature | Biomes | Weight | Group size | Condition |
| --- | --- | --- | --- | --- |
| [Cathedral Ray](Creatures-of-the-gas-giants#cathedral-ray) | `saturn_gas_lands`, `saturn_belt`, `saturn_storm` | 2 | 1 |   |
| [Crescent Gullet](Creatures-of-the-gas-giants#crescent-gullet) | `saturn_gas_lands`, `saturn_belt`, `saturn_storm` | 2 | 1 |   |
| [Isobar Kite](Creatures-of-the-gas-giants#isobar-kite) | `saturn_gas_lands`, `saturn_belt`, `saturn_storm` | 4 | 1 to 2 |   |
| `minecraft:ghast` | `saturn_gas_lands`, `saturn_belt`, `saturn_storm` | 15 | 1 |   |
| `minecraft:phantom` | `saturn_gas_lands`, `saturn_belt`, `saturn_storm` | 25 | 1 to 3 |   |
| [Rain Bladder](Creatures-of-the-gas-giants#rain-bladder) | `saturn_gas_lands`, `saturn_belt`, `saturn_storm` | 4 | 1 to 2 |   |
| [Spindrift](Creatures-of-the-gas-giants#spindrift) | `saturn_gas_lands`, `saturn_belt`, `saturn_storm` | 8 | 1 to 2 |   |

The table lists the spawn rows that this mod's data adds. Weight is the usual Minecraft spawn weight inside a biome's list. Creatures of other mods that are not listed here follow their own mods.

Herds placed around players by default (`herd_director_herds`): Cathedral Ray (groups of 3).

[Sky Leviathan](Creatures-of-the-gas-giants#sky-leviathan) also lives here. The mod places Sky Leviathans on Saturn and Neptune by its own grid, one per grid cell near a player (`cellBlocks` on the Configuration page), not through a biome's spawn list.

## Structures and sites

| Site | Id | What it is | Spacing / separation in chunks | Condition | Chest loot tables |
| --- | --- | --- | --- | --- | --- |
| Fuel deck | `bons_space_program:s9_fuel_deck_saturn` | A fuel deck on a gas giant | 111 / 45 |   | `bons_space_program:chests/s9/fuel_deck_saturn` |
| Skimmer wreck | `bons_space_program:s9_cloud_skimmer_saturn` | A skimmer wreck in the cloud band, with a log, salvage and a chart to the nearest fuel deck | 55 / 22 |   | `bons_space_program:chests/s9/cloud_skimmer_saturn`, `bons_space_program:chests/s9/cloud_stores` |
| Skrythe arena | `bons_space_program:skrythe_arena` | An arena of Monster Expansion | 60 / 20 | with Monster Expansion |   |
| Storm temple | `bons_space_program:storm_temple` | The cloudy temple of Legendary Monsters | 96 / 40 | with Legendary Monsters |   |

See [Structures and sites](Structures-and-sites) for how to read the columns and [Loot tables](Loot-tables) for the chests.

## Plants, minerals and terrain blocks

Blocks of this mod that world generation places here. More about them on [Plants and minerals](Plants-and-minerals).

| Block | Id | Condition |
| --- | --- | --- |
| Bladder | `bons_space_program:bladder` |   |
| Bladder Stalk | `bons_space_program:bladder_stalk` |   |
| Drift Tassel | `bons_space_program:drift_tassel` |   |
| Saturn Cloud | `bons_space_program:saturn_cloud` |   |
| Saturn Deep Cloud | `bons_space_program:saturn_deep_cloud` |   |
| Saturn Reef | `bons_space_program:saturn_reef` |   |
| Saturn Storm Cloud | `bons_space_program:saturn_storm_cloud` |   |
| Silver Deep Glow | `bons_space_program:deep_glow_silver` |   |
| Spore Colony | `bons_space_program:spore_colony` |   |
| Tassel Strand | `bons_space_program:tassel_strand` |   |
| Tassel Strand Tip | `bons_space_program:tassel_strand_tip` |   |

## Hazards

- No air.
- Gaps and skylights through all five tiers.
- Isobar Kites are hostile. Ghasts and phantoms spawn here too.
- Squalls and lightning are fog, flash and thunder only.

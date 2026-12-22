Neptune has deep-blue decks, jet streaks and the Great Dark Spot, an opening through the decks.

| Fact | Value |
| --- | --- |
| Star system | Sol |
| Dimension | `cosmos:neptune_lands` |
| Air | none |
| Temperature | -200 °C |
| Gravity | 113.7 % of Earth's (Cosmic Horizons' value) |
| Ad Astra rocket tier | 4 |
| Ad Astra solar panel | 0 FE per tick |
| Build height | y -64 to 735 |

## The ground

Neptune has three marbled gas decks: vapour below, methane in the middle and ammonia above. Darker belts cross the cloud country. Its Great Dark Spot is a fixed opening through the decks, ringed by thicker cloud.

Find the Great Dark Spot at x 2200, z 1400. The opening is about 580 by 400 blocks, down to an ammonia floor. Three pale companion streaks curve above its southern rim, near y 284, 304 and 324. Near-black fog marks the spot.

## Weather

| Event | Default timing |
| --- | --- |
| Storm | clear for 8 min to 25 min, then a storm of 3 min to 8 min |
| Lightning in the clouds | a bolt every 10 s to 30 s, seen only by you, no damage |

The timings are the defaults of the server settings. See [Weather](Weather).

## Biomes

| Biome | Name | Biome of |
| --- | --- | --- |
| `bons_space_program:neptune_belt` |   | this mod |
| `bons_space_program:neptune_storm` |   | this mod |
| `cosmos:neptune_gas_lands` |   | Cosmic Horizons |

## Creatures

| Creature | Biomes | Weight | Group size | Condition |
| --- | --- | --- | --- | --- |
| [Crescent Gullet](Creatures-of-the-gas-giants#crescent-gullet) | `neptune_gas_lands`, `neptune_belt`, `neptune_storm` | 2 | 1 |   |
| [Glass Harrier](Creatures-of-the-gas-giants#glass-harrier) | `neptune_gas_lands`, `neptune_belt`, `neptune_storm` | 3 | 1 to 2 |   |
| [Haze Comb](Creatures-of-the-gas-giants#haze-comb) | `neptune_gas_lands`, `neptune_belt`, `neptune_storm` | 4 | 4 to 7 |   |
| [Isobar Kite](Creatures-of-the-gas-giants#isobar-kite) | `neptune_gas_lands`, `neptune_belt`, `neptune_storm` | 4 | 1 to 2 |   |
| `minecraft:ghast` | `neptune_gas_lands`, `neptune_belt`, `neptune_storm` | 15 | 1 |   |
| `minecraft:phantom` | `neptune_gas_lands`, `neptune_belt`, `neptune_storm` | 25 | 1 to 3 |   |
| [Rain Bladder](Creatures-of-the-gas-giants#rain-bladder) | `neptune_gas_lands`, `neptune_belt`, `neptune_storm` | 4 | 1 to 2 |   |
| [Spindrift](Creatures-of-the-gas-giants#spindrift) | `neptune_gas_lands`, `neptune_belt`, `neptune_storm` | 8 | 1 to 2 |   |

The table lists the spawn rows that this mod's data adds. Weight is the usual Minecraft spawn weight inside a biome's list. Creatures of other mods that are not listed here follow their own mods.

Herds placed around players by default (`herd_director_herds`): Haze Comb (groups of 4 to 6), Glass Harrier (groups of 3 to 4).

[Sky Leviathan](Creatures-of-the-gas-giants#sky-leviathan) also lives here. The mod places Sky Leviathans on Saturn and Neptune by its own grid, one per grid cell near a player (`cellBlocks` on the Configuration page), not through a biome's spawn list.

## Structures and sites

| Site | Id | What it is | Spacing / separation in chunks | Condition | Chest loot tables |
| --- | --- | --- | --- | --- | --- |
| Fuel deck | `bons_space_program:s9_fuel_deck_neptune` | A fuel deck on a gas giant | 111 / 45 |   | `bons_space_program:chests/s9/fuel_deck_neptune` |
| Skimmer wreck | `bons_space_program:s9_cloud_skimmer_neptune` | A skimmer wreck in the cloud band, with a log, salvage and a chart to the nearest fuel deck | 55 / 22 |   | `bons_space_program:chests/s9/cloud_skimmer_neptune`, `bons_space_program:chests/s9/cloud_stores` |
| Skrythe arena | `bons_space_program:skrythe_arena` | An arena of Monster Expansion | 60 / 20 | with Monster Expansion |   |
| Storm temple | `bons_space_program:storm_temple` | The cloudy temple of Legendary Monsters | 96 / 40 | with Legendary Monsters |   |

See [Structures and sites](Structures-and-sites) for how to read the columns and [Loot tables](Loot-tables) for the chests.

## Plants, minerals and terrain blocks

Blocks of this mod that world generation places here. More about them on [Plants and minerals](Plants-and-minerals).

| Block | Id | Condition |
| --- | --- | --- |
| Bladder | `bons_space_program:bladder` |   |
| Bladder Stalk | `bons_space_program:bladder_stalk` |   |
| Blue Deep Glow | `bons_space_program:deep_glow_blue` |   |
| Drift Tassel | `bons_space_program:drift_tassel` |   |
| Neptune Cloud | `bons_space_program:neptune_cloud` |   |
| Neptune Deep Cloud | `bons_space_program:neptune_deep_cloud` |   |
| Neptune Reef | `bons_space_program:neptune_reef` |   |
| Neptune Storm Cloud | `bons_space_program:neptune_storm_cloud` |   |
| Spore Colony | `bons_space_program:spore_colony` |   |
| Tassel Strand | `bons_space_program:tassel_strand` |   |
| Tassel Strand Tip | `bons_space_program:tassel_strand_tip` |   |

## Hazards

- No air.
- The Great Dark Spot is a drop through every deck.
- Storms of diamond rain.
- Isobar Kites are hostile. Ghasts and phantoms spawn here too.

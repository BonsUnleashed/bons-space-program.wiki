Jupiter has cloud decks in belts and zones, thunderhead towers, the Great Red Spot with walls 150 blocks high around a calm eye, and a shining sea far below. You stand on decks of solid gas.

| Fact | Value |
| --- | --- |
| Star system | Sol |
| Dimension | `cosmos:jupiterlands` |
| Air | none |
| Temperature | -145 °C |
| Gravity | 238 % of Earth's (Cosmic Horizons' value) |
| Ad Astra rocket tier | 3 |
| Ad Astra solar panel | 0 FE per tick |
| Build height | y -64 to 735 |

## The ground

Jupiter has three decks of solid gas, marbled with other gases. Thunderhead columns rise from the middle deck into broad anvils above the top one. Travel north or south to cross darker, ragged belts and fuller cloud zones.

The Great Red Spot is centred at x 2400, z -1800. Its oval spans about 3,000 by 1,600 blocks. Spiral cloud walls rise around an eye about 480 blocks across, open to the deep. Red-brown fog marks the storm's country.

## Weather

| Event | Default timing |
| --- | --- |
| Squall | clear for 15 min to 40 min, then a squall of 80 s to 3 min |
| Lightning in the clouds | a bolt every 5 s to 20 s, seen only by you, no damage |

The timings are the defaults of the server settings. See [Weather](Weather).

## Biomes

| Biome | Name | Biome of |
| --- | --- | --- |
| `bons_space_program:jupiter_belt` |   | this mod |
| `bons_space_program:jupiter_storm` |   | this mod |
| `cosmos:jupiter_gas_lands` |   | Cosmic Horizons |

## Creatures

| Creature | Biomes | Weight | Group size | Condition |
| --- | --- | --- | --- | --- |
| [Isobar Kite](Creatures-of-the-gas-giants#isobar-kite) | `jupiter_gas_lands`, `jupiter_belt`, `jupiter_storm` | 4 | 1 to 2 |   |
| [Jovian Bell](Creatures-of-the-gas-giants#jovian-bell) | `jupiter_gas_lands`, `jupiter_belt`, `jupiter_storm` | 1 | 1 |   |
| `minecraft:ghast` | `jupiter_gas_lands`, `jupiter_belt`, `jupiter_storm` | 15 | 1 |   |
| `minecraft:phantom` | `jupiter_gas_lands`, `jupiter_belt`, `jupiter_storm` | 25 | 1 to 3 |   |
| [Spindrift](Creatures-of-the-gas-giants#spindrift) | `jupiter_gas_lands`, `jupiter_belt`, `jupiter_storm` | 8 | 1 to 2 |   |

The table lists the spawn rows that this mod's data adds. Weight is the usual Minecraft spawn weight inside a biome's list. Creatures of other mods that are not listed here follow their own mods.

Herds placed around players by default (`herd_director_herds`): Jovian Bell (groups of 3).

## Structures and sites

| Site | Id | What it is | Spacing / separation in chunks | Condition | Chest loot tables |
| --- | --- | --- | --- | --- | --- |
| Fuel deck | `bons_space_program:s9_fuel_deck_jupiter` | A fuel deck on a gas giant | 111 / 45 |   | `bons_space_program:chests/s9/fuel_deck_jupiter` |
| Research balloon | `bons_space_program:s9_cloud_balloon_jupiter` | A research balloon in the cloud band, with a log, salvage and a chart to the nearest fuel deck | 55 / 22 |   | `bons_space_program:chests/s9/cloud_balloon_jupiter`, `bons_space_program:chests/s9/cloud_stores` |
| Storm temple | `bons_space_program:storm_temple` | The cloudy temple of Legendary Monsters | 96 / 40 | with Legendary Monsters |   |

See [Structures and sites](Structures-and-sites) for how to read the columns and [Loot tables](Loot-tables) for the chests.

## Plants, minerals and terrain blocks

Blocks of this mod that world generation places here. More about them on [Plants and minerals](Plants-and-minerals).

| Block | Id | Condition |
| --- | --- | --- |
| Bladder | `bons_space_program:bladder` |   |
| Bladder Stalk | `bons_space_program:bladder_stalk` |   |
| Drift Tassel | `bons_space_program:drift_tassel` |   |
| Jupiter Cloud | `bons_space_program:jupiter_cloud` |   |
| Jupiter Deep Cloud | `bons_space_program:jupiter_deep_cloud` |   |
| Jupiter Reef | `bons_space_program:jupiter_reef` |   |
| Jupiter Storm Cloud | `bons_space_program:jupiter_storm_cloud` |   |
| Silver Deep Glow | `bons_space_program:deep_glow_silver` |   |
| Spore Colony | `bons_space_program:spore_colony` |   |
| Tassel Strand | `bons_space_program:tassel_strand` |   |
| Tassel Strand Tip | `bons_space_program:tassel_strand_tip` |   |

## Hazards

- No air.
- More than twice Earth's gravity, and gaps between the decks.
- The Jovian Bell strikes anything within 12 blocks with lightning.
- Isobar Kites are hostile. Ghasts and phantoms spawn here too.
- The lightning in the clouds and in squalls is a flash and thunder only.

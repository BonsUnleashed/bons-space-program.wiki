Space stations are Ad Astra's stations, built in orbit around a planet you choose in a Cosmic Horizons star system.

## Building one

Open Ad Astra's planet menu and use the "+" next to a planet. The station is built on a ring around that planet. You need the station's materials with you:

| Star system | Dimension | Materials |
| --- | --- | --- |
| Alpha System Space | `cosmos:alpha_system` | 32 x `#ad_astra:steel_plates`, 32 x `#ad_astra:desh_ingots`, 32 x `#ad_astra:ostrum_plates`, 32 x `#ad_astra:calorite_plates` |
| B-1400 Centauri Space | `cosmos:b_1400_centauri` | 32 x `#ad_astra:steel_plates`, 32 x `#ad_astra:desh_ingots`, 32 x `#ad_astra:ostrum_plates`, 32 x `#ad_astra:calorite_plates` |
| Sol Space | `cosmos:solar_system` | 64 x `#ad_astra:iron_plates`, 32 x `#ad_astra:steel_ingots`, 32 x `#ad_astra:desh_ingots`, 32 x `#ad_astra:desh_plates` |

A star system without a row has no station recipe in this build.

Gaia BH-1 has no row in that table when this build has no station recipe for it.

A station is never built into a parked ship, and never inside the zone around a planet that ships use for landing. A station that cannot be built says why. These are the messages:

- Space station "..." built at ... ... .... Landing on its hub.
- That star system is not loaded on this server.
- No space station recipe for this star system.
- You do not carry the station's materials.
- The station template is missing.
- No free station slot near that planet.
- Space stations are switched off on this server.
- Bons Space Program cannot find that planet in its star system, so it has no station slots.
- The station height set in the config (y ...) does not fit this star system (build height ... to ...).
- No orbit within 20,000 blocks of that planet keeps ... blocks from every planet.
- Every station slot around that planet is taken, built over, blocked by a ship or too close to another station.

## Using one

- A new station has an Ad Astra launch pad by default, so rockets can launch from it.
- A lander sent to a station starts close above it.
- Stations are at a fixed height in the star system (`station_y`). Ships reach them like any other place in space.

## Settings

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `enabled` | `config/bons_space_program-common.toml` | `[stations]` | `true` | Space stations in the Cosmic Horizons star systems: the planet menu's "+" builds Ad Astra's station on a ring around the chosen planet. |
| `station_y` | `config/bons_space_program-common.toml` | `[stations]` | `500` | Height of the lowest layer of a station in the star system. |
| `clearance_blocks` | `config/bons_space_program-common.toml` | `[stations]` | `300` | Least distance between any station corner and any planet of the system. |
| `slot_spacing` | `config/bons_space_program-common.toml` | `[stations]` | `64` | Distance between neighbouring station slots on a planet's ring. |
| `launch_pad` | `config/bons_space_program-common.toml` | `[stations]` | `true` | Puts an Ad Astra launch pad on a new station. |
| `low_drop_over_stations` | `config/bons_space_program-common.toml` | `[stations]` | `true` | A lander sent to one of these stations starts 14 blocks above it, not at y 600. |
| `orbit_rewrites` | `config/bons_space_program-common.toml` | `[stations]` | `["minecraft:overworld=cosmos:solar_system"]` | Gives Ad Astra planet records a new orbit dimension, as "planet=orbit". The default sends Earth's stations to Sol's star system. |
| `hide_unbuildable_station_button` | `config/bons_space_program-common.toml` | `[stations]` | `true` | Client. The planet menu hides the station "+" where no station can be built. |

## For operators

`/spaceprogram station <planet> [owner]` builds a station without rocket or materials. `/spaceprogram status` counts the stations. See [Commands](Commands).

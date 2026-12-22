A ship changes world in two places: at the top of a planet's atmosphere, and close to a planet in space.

## Leaving a planet

Fly up. A ship leaves the Overworld at y 1,000 and arrives in the space of Sol. On the other worlds the edge of the atmosphere is lower: each world page gives the height where this build's data states it.

Everyone standing on the ship goes with it, and so does the cabin air. See [Air and temperature](Air-and-temperature#air-on-a-ship).

Before you leave a world that has air, the game warns you if you wear no full suit with oxygen:

> No full space suit with oxygen: you will freeze and suffocate in space!

## Landing

In space, fly close to a planet to land on it. A ship comes down where it last launched from on that planet; the first time, about 2,000 blocks from the middle of that world.

Near a planet a line on the screen says how far you are from entering it. The setting `show_entering_planet_hint` turns that line off.

The server setting `ship_landing_mode` decides where a ship comes down:

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `ship_landing_mode` | `serverconfig/bons_space_program-server.toml` | `[ships.Landing]` | `HISTORY` | How a ship lands on a planet. `HISTORY`: where it last launched from that planet, and the first time a spot at `ship_first_landing_spawn_range` from 0, 0. `PLAYER_MENU`: the nearest player aboard picks the spot in Cosmic Horizons' landing menu. `AUTO_HISTORY`: the menu when a player is aboard, otherwise history. |
| `ship_landing_accuracy` | `serverconfig/bons_space_program-server.toml` | `[ships.Landing]` | `0` | How far from the remembered spot a ship may come down, in chunks. |
| `ship_first_landing_spawn_range` | `serverconfig/bons_space_program-server.toml` | `[ships.Landing]` | `128` | First landing on a planet in `HISTORY` mode: distance from 0, 0 in chunks. |

With a landing menu, closing the menu cancels the landing. The game then tells you to fly away from the planet and back to choose a spot again.

## What the ship does for its crew

- **The landing site loads first.** The ship waits at the edge of the atmosphere while the ground below loads or generates. Message: "Waiting at the edge of the atmosphere while the landing site on ... loads"
- **The ship waits for its crew.** After a jump the ship holds still until everyone aboard is back in the game. Message: "Ship held for its crew: waiting for ..."
- **Nobody is hurt while loading.** A player who arrives in a world cannot be hurt or targeted until the game is back in play there.
- **Ships do not arrive inside each other.** A jumping ship never arrives inside a parked one.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `landing_site_prep_seconds` | `serverconfig/bons_space_program-server.toml` | `[ships.Landing]` | `30` | Before a ship comes down, the landing site is loaded or generated while the ship waits at the edge of the atmosphere, at most this many seconds. 0 turns it off. |
| `arrival_hold_seconds` | `serverconfig/bons_space_program-server.toml` | `[ships.Landing]` | `20` | After a jump with players aboard, the ship stays where it arrived until every player aboard is playing in the new world, at most this many seconds. 0 turns it off. |
| `player_landing_prep_seconds` | `serverconfig/bons_space_program-server.toml` | `[ships.Landing]` | `30` | The same for a player whom Cosmic Horizons lands on a planet: the landing menu stays open while the spot loads. 0 turns it off. |
| `player_landing_clearance` | `serverconfig/bons_space_program-server.toml` | `[ships.Landing]` | `64` | A Cosmic Horizons landing starts at least this many blocks above the highest ground around the spot. 0 uses Cosmic Horizons' own fixed height. |
| `arrival_shield_seconds` | `config/bons_space_program-common.toml` | `[life_support.arrivals]` | `90` | After a player arrives in a world, nothing can hurt or target them until their game is back in play there, then 3 seconds more, at most this many seconds. The void and /kill still apply. 0 turns it off. |

## When a ship does not fit

A ship keeps every block when it changes world. Worlds differ in build height, so a tall ship, or one built very high or very low, may not fit into the next world. The jump is then refused and the ship stays where it is, with this message:

> ... stays here: ... only holds blocks from y ... to ..., and this ship's blocks sit at y ... to ... in its shipyard, so the jump would cut some of them off

The [Bridge Console](Bridge-Console) shows before the crossing whether the ship fits. The build height of each world is on its page.

## Other star systems

The pilot can take the whole ship to another star with Cosmic Horizons' planet selector. Message: "Your ship jumped to ..."

A ship that is static cannot jump. A server can turn all ship travel between worlds off with `disable_teleport`.

## Round planets

Planets are drawn round, and you enter a planet when you touch its round surface.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `sphere_collision` | `config/bons_space_program-common.toml` | `[planets]` | `true` | You enter a planet when you touch the round planet, not a cube around it. Use the same value on the server and every client. |
| `sphere_planet_collision` | `serverconfig/bons_space_program-server.toml` | `[ships.Landing]` | `true` | Measures a ship's distance to a planet to its round surface. False uses a cube. |
| `round_planets` | `config/bons_space_program-client.toml` | `[planets]` | `true` | Draws Cosmic Horizons' planets, moons, suns, clouds and atmospheres as spheres. |

## Known issues

- CC:Tweaked computers on a ship restart when the ship changes world.
- Create Crafts & Additions accumulators on a ship can crash the server when the ship changes world.

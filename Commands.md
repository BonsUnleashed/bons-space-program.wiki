The mod has two commands: `/spaceprogram` and `/companion`. Every word in the tables below was checked against the command code of this build.

## For every player

| Command | What it does |
| --- | --- |
| `/spaceprogram survey` | Lists the steps of the two expeditions, The Last Dive on Europa and The Other Side of the Disc: your note for a step you have found, and a hint for one you have not. |
| `/spaceprogram cargo` | Lists your shipments in pages, those that need attention first. Click an id for its details. Operators see every shipment. |
| `/spaceprogram cargo <shipment id>` | Shows one shipment: its route, state, where it was last seen and what to do next. |
| `/spaceprogram cargo unread` | Shows the cargo notices you have not read yet. |
| `/spaceprogram cargo page <number>` | Opens another page of the shipment list. |
| `/spaceprogram cargo attention [page], active [page], done [page]` | Lists only the shipments that need attention, that are under way, or that are finished. |
| `/spaceprogram cargo name <name>` | Names the cargo pad you are looking at, within 6 blocks. Cards, notices and the shipment list then use the name. |
| `/spaceprogram cargo unname` | Removes the name of the cargo pad you are looking at. |
| `/spaceprogram air` | Reports the air and temperature where you stand, whether you are in an oxygen bubble, and whether a ship's roof shelters you from acid rain. |
| `/companion <order> nearby` | Gives an order to all your companions within 32 blocks. The orders are follow, stay, guard, sethome, home, close, comfortable, loose, usual, source, destination, work, ability and status. |
| `/companion <order> <uuid>` | Gives the order to one companion of yours. The order screen and the status lines send this form for you. |

## For operators

These need permission level 2.

| Command | What it does |
| --- | --- |
| `/spaceprogram air <target>` | The same report for another entity. |
| `/spaceprogram status` | Shows how the star systems are set up, the stations built, active cargo chunk tickets and the main switches. |
| `/spaceprogram station <planet> [owner]` | Builds a space station near that planet as the planet menu would, without rocket, materials or landing. With an owner it appears in that player's planet menu. |
| `/spaceprogram ships reloadgravity` | Applies ship gravity again in every world. |
| `/spaceprogram ships info [name]` | Lists every loaded ship, or the ships with that name: world, position, speed and the box its blocks fill in its shipyard. |
| `/spaceprogram ships assemble <from> <to> [name]` | Assembles every block in a box into a ship, with the rocket assembler's limits. |
| `/spaceprogram ships assemble-async <from> <to> [name]` | The same, one tick later. |
| `/spaceprogram ships delete <ships>` | Deletes ships, as Valkyrien Skies' own delete command does. |
| `/spaceprogram weather` | Shows the weather state of every planet. |
| `/spaceprogram weather <dimension>` | Shows the weather state of one world. |
| `/spaceprogram weather <dimension> storm [ticks], clear [ticks]` | Starts or ends that world's storm, optionally for a number of ticks. |
| `/spaceprogram weather <dimension> front [progress] [yaw]` | Starts the storm front now, or holds it at a progress from 0 to 1. |
| `/spaceprogram weather <dimension> shower [ticks]` | Starts a meteor shower. |
| `/spaceprogram weather <dimension> impact [x z]` | Shows one low meteor impact near a player or at x, z. |
| `/spaceprogram weather <dimension> quake` | Starts a quake. |
| `/spaceprogram weather <dimension> devil <x> <z>` | Places a dust devil at x, z. |
| `/spaceprogram gravity at <dimension> <pos>` | Reports whether a position is inside a gravity bubble. |
| `/spaceprogram gravity entity <target>` | Reports the gravity that an entity feels. |
| `/spaceprogram fauna cycle <dimension> <pos> [force]` | Runs one round of the star system creature spawner around a point. |
| `/spaceprogram fauna census <dimension> <pos> <radius>` | Counts that spawner's creatures around a point. |
| `/spaceprogram fauna despawn <dimension> <pos>` | Removes that spawner's creatures around a point. |
| `/spaceprogram fauna spawnrules <dimension>` | Shows the spawn rules in force in a world. |
| `/spaceprogram worlds gaia status` | Says whether this world has the derelict observatory at Gaia BH-1, and where. |
| `/spaceprogram worlds gaia place [force]` | Places the observatory now if it is missing. With force, places another one at the next free spot. |
| `/spaceprogram worlds meteors near` | Shows the nearest meteor field planned around you. |
| `/spaceprogram worlds meteors list <range>` | Lists every meteor field planned within that many blocks. |
| `/spaceprogram worlds meteors stats` | Shows how many fields were started in this run. |



## Key bindings

| Key binding (name in Controls) | Translation key |
| --- | --- |
| Companion orders (look at your companion) | `key.bons_space_program.companions` |
| Mount: Bite / Rake (Veilwing) | `key.bons_space_program.mount_attack` |
| Mount: Descend | `key.bons_space_program.mount_descend` |
| Toggle Magnet Boots | `key.bons_space_program.toggle_magnet_boot` |
| Unlock Head Rotation | `key.bons_space_program.unlock_head_rotation` |

## Related vanilla command

`/weather`, run inside one of the Cosmic Horizons worlds, sets that world's own storm. See [Weather](Weather).

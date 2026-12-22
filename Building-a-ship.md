Any Valkyrien Skies ship can be a spacecraft. The Rocket Assembler turns the blocks in front of it into a ship.

## Rocket Assembler

Build your ship on the green front face of the assembler, then give the assembler a redstone pulse on any other side. Everything connected to the block on its front becomes a Valkyrien Skies ship, machines and their contents included.

The side lamp shows the result. Green: done. Yellow: try again (chunk not loaded, not enough energy, another assembler at work). Red: fix the build (nothing on the front, the ship touches the assembler, too big, or a block that may not be assembled). With Jade, look at it to read the reason.

- Crafting: 4 x `#forge:plates/steel`, `ad_astra:etrionic_capacitor`, 2 x `ad_astra:steel_cable`, `ad_astra:launch_pad`, `ad_astra:engine_frame`. Gives Rocket Assembler. Always.
- Crafting: 4 x `#forge:plates/steel`, `#forge:circuits/advanced`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing`, `#mekanism:alloys/reinforced`. Gives Rocket Assembler. Only with Mekanism.
- Crafting: 4 x `#forge:plates/steel`, `create:precision_mechanism`, 2 x `create:electron_tube`, `create:brass_casing`, `create:mechanical_bearing`. Gives Rocket Assembler. Only with Create.

## What the assembler reports

With Jade, look at the assembler to read the last result. These are the messages:

- Ready: no failed assembly
- Assembling...
- Last assembly failed: the structure touches the assembler away from its green face
- Last assembly failed: part of the structure was in an unloaded chunk
- Last assembly failed: nothing on the green face
- Last assembly failed: not enough energy (... FE per assembly)
- Last assembly failed: another assembler was working on these blocks
- Last assembly failed: longer than 4,096 blocks along an axis
- Last assembly failed: more than ... blocks
- Last assembly failed: a blacklisted block, or Valkyrien Skies could not assemble it

## Limits

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `max_assemble_blocks` | `serverconfig/bons_space_program-server.toml` | `[ships.RocketAssembler]` | `589824` | Most blocks the rocket assembler assembles. |
| `assemble_blacklist` | `serverconfig/bons_space_program-server.toml` | `[ships.RocketAssembler]` | `["minecraft:barrier", "minecraft:bedrock", "minecraft:command_block"]` | Assembly is cancelled if it includes any of these blocks. |
| `energy_consumption` | `serverconfig/bons_space_program-server.toml` | `[ships.RocketAssembler]` | `0` | Energy one assembly costs, in FE. |

A ship can be at most 4,096 blocks long along one axis.

## What to put on a ship

- Thrust: see [Thrusters](Thrusters) and [Nuclear thrusters](Nuclear-thrusters).
- Steering and stopping: see [Steering and docking](Steering-and-docking).
- Air: an Ad Astra oxygen distributor keeps the air in a sealed cabin, and the cabin air travels with the ship between worlds. See [Air and temperature](Air-and-temperature).
- A [Bridge Console](Bridge-Console) to check a crossing before you make it. Use it on an assembled ship and it answers in four lines: the crossing, the fit, the crew and the landing point. Then it says "Your suit protects you in vacuum." or "Your suit cannot sustain you in vacuum." A console that is not on a ship says "Fit the console to a loaded ship." in place of the four lines.
- A cargo pad, if rockets should deliver to the ship. See [Cargo rockets](Cargo-rockets).

## Height matters

A ship keeps every block when it lands on another world. A jump that would cut blocks off is refused with a message that names the heights. See [Travel between worlds](Travel-between-worlds#when-a-ship-does-not-fit).

## Other ways to make a ship

- Cosmic Horizons' platform key places the held block as a new one-block ship when `enable_place_ship_platform` is on.
- Operators can assemble a box of blocks with `/spaceprogram ships assemble`. See [Commands](Commands).

## Ponder and tooltips

With Create, Ponder scenes explain these subjects: Collecting gas on Saturn, Drag inducer, Rocket Assembler, Thruster Modes, Thruster Power and Thrusters.

With Jade, tooltips show: Creatures: wild or tame, role, how to tame, Gas scoop status, Gyro Mode Details, Rocket Assembler Last Result and Thruster Mode and Power.

With CC:Tweaked, thrusters, gyroscopes, drag inducers, magnets and the Rocket Assembler are peripherals. This wiki does not document their methods.

Thrust comes from five blocks: the Air Thruster, the Powerful Thruster, the two [nuclear thrusters](Nuclear-thrusters) and the Creative Thruster.

## How thrusters work

Thrusters push only while they get a redstone signal; a stronger signal gives more thrust. Each kind also needs its own fuel. A Gyroscope draws up to 256 FE per tick (server settings); any Forge Energy source works.

The Air Thruster needs 32 FE per tick and air. In thin air and in space it takes water instead, up to 4 mB per tick.

The Powerful Thruster needs no energy: it burns oxygen, 10 mB per tick at full signal, and twice as much hydrogen. Pipe both in.

The Nuclear Thrusters run on steam from a fission reactor and give it back as water.

No generator aboard? Put a [Thruster Fuel Injector](Thrusters#thruster-fuel-injector) next to the air thrusters and gyros and pipe liquid fuel into it. It turns the fuel into energy for every block it touches. Each thruster shows its force and what it uses in its tooltip.

## Air Thruster

A propeller thruster for flying in air: 7.5 kN at full signal for 32 FE per tick. In thin air and in space it takes water instead, up to 4 mB per tick, so keep a tank of water aboard.

- Crafting: `ad_astra:fan`, 3 x `#forge:plates/iron`, `ad_astra:steel_rod`. Gives Air thruster. Always.
- Crafting: `create:propeller`, 2 x `create:andesite_alloy`, `create:andesite_casing`, `create:shaft`. Gives Air thruster. Only with Create.
- Crafting: `#forge:circuits/basic`, 2 x `#mekanism:alloys/infused`, 2 x `#forge:ingots/osmium`. Gives Air thruster. Only with Mekanism.

## Powerful Thruster

La crème de la crème: the strongest one-block thruster. Only the Heavy Nuclear Thruster, a 3×3×3 engine on steam, pushes harder.

450 kN at full signal. It needs no energy: it burns oxygen, 10 mB per tick at full signal, and twice as much hydrogen. Pipe both in.

- Crafting: 4 x `#forge:plates/titanium`, `ad_astra:steel_engine`, 2 x `ad_astra:gas_tank`, `minecraft:iron_block`, `ad_astra:etrionic_capacitor`. Gives Powerful thruster. Always.
- Crafting: 4 x `#forge:plates/titanium`, `#forge:circuits/advanced`, 2 x `mekanism:basic_chemical_tank`, `minecraft:iron_block`, `#forge:circuits/basic`. Gives Powerful thruster. Only with Mekanism.
- Crafting: 4 x `#forge:plates/titanium`, `create:precision_mechanism`, 2 x `create:fluid_tank`, `minecraft:iron_block`, `create:electron_tube`. Gives Powerful thruster. Only with Create.

## Creative Thruster

Tooltip: "100-500 kN for nothing (sneak + wrench sets it)".

- Creative thruster: no recipe in this build.

## Thruster Fuel Injector

Pipe liquid fuel into it (4,000 mB tank). It burns up to 20 mB per tick into a 32,000 FE store and pushes up to 8,192 FE per tick into every block it touches: air thrusters and gyros first, then other machines.

Energy per mB: cryo fuel 2,048, rocket fuel 1,126, crude oil 205, hydrogen 80, and the fuels of other mods. An air thruster at full signal burns about 0.03 mB of rocket fuel per tick, a gyroscope about 0.23.

With Clockwork, a gas duct joined to it also turns hot gas (above 370 K) into energy.

- Crafting: 4 x `#forge:plates/iron`, `ad_astra:steel_cable`, 2 x `ad_astra:gas_tank`, `ad_astra:coal_generator`, `ad_astra:fan`. Gives Thruster Fuel Injector. Always.
- Crafting: 4 x `create:iron_sheet`, `create:fluid_pipe`, 2 x `create:fluid_tank`, `create:blaze_burner`, `#bons_space_program:injector_duct` (`vs_clockwork:duct`). Gives Thruster Fuel Injector. Only with Create, with Create: Clockwork.
- Crafting: 4 x `create:iron_sheet`, `create:fluid_pipe`, 2 x `create:fluid_tank`, `create:blaze_burner`, `create:mechanical_pump`. Gives Thruster Fuel Injector. Only with Create, without Create: Clockwork.
- Crafting: 4 x `#forge:ingots/steel`, `mekanism:basic_mechanical_pipe`, 2 x `mekanism:basic_fluid_tank`, `#forge:circuits/basic`, `mekanism:electric_pump`. Gives Thruster Fuel Injector. Only with Mekanism.

The default fuel list of the settings file:

| Fluid or fluid tag | FE per mB |
| --- | --- |
| `#forge:lpg` | 1843 |
| `#forge:gasoline` | 1536 |
| `#ad_astra:efficient_fuel` | 2048 |
| `#forge:kerosene` | 1126 |
| `#forge:biodiesel` | 1024 |
| `#forge:diesel` | 1024 |
| `#ad_astra:fuel` | 1126 |
| `#forge:ethene` | 11280 |
| `#forge:ethanol` | 410 |
| `#forge:bioethanol` | 410 |
| `#forge:crude_oil` | 205 |
| `#forge:oil` | 205 |
| `#forge:hydrogen` | 80 |
| `#forge:creosote` | 82 |

With Create, Engineer's Goggles show the injector's fuel, its stored energy and its output.

## Thruster modes and the wrench

Allows you to change the mode of thrusters. When in GLOBAL mode, thrusters will apply force along the entire ship. In POSITION mode, they will apply the force at their position. POSITION mode can cause unwanted rotation with un-balanced thruster placements, which is where GLOBAL mode helps. Thrusters default to POSITION mode (can be changed in the config).

- Crafting: 2 x `#forge:ingots/steel`, 2 x `minecraft:stick`. Gives Wrench. Always.
- Crafting: 2 x `#forge:ingots/osmium`, 2 x `minecraft:stick`. Gives Wrench. Only with Mekanism.
- Crafting: 2 x `#forge:ingots/brass`, 2 x `minecraft:stick`. Gives Wrench. Only with Create.

## The flame

A thruster's flame pushes and burns what stands in its path and sets the first block it hits on fire. A [Thruster Vent](Steering-and-docking#thruster-vent) lets the flame through a hull.

## When a thruster does nothing

With Jade, a thruster says why it is idle or held back:

- Power ...% of ...% asked
- Idle: no redstone signal
- Idle: its computer asks for no power
- Held back: not enough energy (... FE/t each at full power)
- Held back: not enough fuel in its tanks
- Held back: thin air, it needs water
- Held back: not enough steam (... mB/t each at full power)
- Broken: a block of this engine is missing. Break it and place it again

## Default numbers

These are the defaults of the server settings. A server can change them.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `air_thruster_strength` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `7500.0` | Air thruster force at full signal, in newtons. |
| `air_thruster_energy_consume_rate` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `32` | Air thruster energy use, in FE per tick. |
| `air_thruster_max_water_consume_rate` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `4` | Air thruster water use at full signal in vacuum, in mB per tick. |
| `air_thruster_density` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `minecraft:overworld=1.0`, ... (5 entries, see the lists at the end) | Air density per dimension for the air thruster, as "dimension=density". Below 1 it uses water. The first matching entry wins. |
| `powerful_thruster_strength` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `450000.0` | Powerful thruster force at full signal, in newtons. |
| `powerful_thruster_energy_consume_rate` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `0` | Powerful thruster energy use, in FE per tick. |
| `powerful_thruster_fuel_consume_rate` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `10` | Powerful thruster oxygen use at full signal, in mB per tick. Hydrogen use is twice as much. |
| `thruster_mode_toggle` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `true` | The wrench can switch a thruster between POSITION and GLOBAL mode. |
| `thruster_default_mode` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `POSITION` | Mode of a newly placed thruster. |
| `thruster_flame_impact` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `true` | The flame pushes and burns entities in its path and sets the first block it hits on fire. |
| `limit_speed` | `serverconfig/bons_space_program-server.toml` | `[ships.Misc]` | `true` | Thrusters stop pushing a ship past `max_speed`. |
| `max_speed` | `serverconfig/bons_space_program-server.toml` | `[ships.Misc]` | `150.0` | Speed limit for thrusters, in blocks per second. |

Thrusters push a ship. The blocks on this page turn it, stop it, dock it and keep things on its deck.

## Gyroscope

Turns the ship it sits on. Each pair of opposite sides steers one axis: east against west, up against down, south against north. A redstone signal on one side turns the ship one way, on the opposite side the other way. CC:Tweaked computers can steer it too.

The wrench sets its strength in tenths. It uses energy only on a ship, up to 256 FE per tick. A gyro turns a ship; it does not hold it still. Stop a spin with the opposite signal or a drag inducer.

Sneak and use the wrench to switch it to LEVEL: while it has no signal it then keeps the ship upright (it still turns freely left and right), for a third of its energy.

- Crafting: 4 x `#forge:ingots/steel`, `ad_astra:etrionic_capacitor`, 2 x `ad_astra:engine_frame`, `ad_astra:fan`, `ad_astra:steel_rod`. Gives Gyroscope. Always.
- Crafting: 4 x `#forge:ingots/brass`, `create:electron_tube`, 2 x `create:gearbox`, `create:brass_casing`, `create:precision_mechanism`. Gives Gyroscope. Only with Create.
- Crafting: 4 x `#forge:ingots/steel`, `#forge:circuits/advanced`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing`, `#forge:ingots/osmium`. Gives Gyroscope. Only with Mekanism.

## Drag inducer

Causes artificial drag to be applied to your ship when powered with redstone. Useful for coming to a complete stop in space.

- Crafting: 4 x `#forge:plates/steel`, 4 x `ad_astra:rocket_fin`, `ad_astra:engine_frame`. Gives Drag inducer. Always.
- Crafting: 4 x `#forge:plates/steel`, 4 x `create:white_sail`, `create:brass_casing`. Gives Drag inducer. Only with Create.
- Crafting: 4 x `#forge:plates/steel`, 4 x `mekanism:hdpe_sheet`, `mekanism:steel_casing`. Gives Drag inducer. Only with Mekanism.

## Magnet Block

A docking magnet: its north pole is the face it points to, its south pole the back. Two magnets within 6 blocks, on two ships or on a ship and the ground, push or pull each other: matching poles push apart, opposite poles pull together.

Redstone sets its strength: 15 is full, 8 is off, and no signal is full strength reversed. Use a pair to pull a small ship onto a dock and hold it there.

- Crafting: 4 x `#forge:plates/titanium`, 2 x `minecraft:redstone`, 2 x `ad_astra:steel_cable`, `ad_astra:etrionic_capacitor`. Gives 2 x Magnet block. Always.
- Crafting: 4 x `#forge:plates/titanium`, 2 x `minecraft:redstone`, 2 x `create:electron_tube`, `create:brass_casing`. Gives 2 x Magnet block. Only with Create.
- Crafting: 4 x `#forge:plates/titanium`, 2 x `minecraft:redstone`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing`. Gives 2 x Magnet block. Only with Mekanism.

## Gravity Inducer

Placed on a ship, it pulls loose items, mobs and other creatures aboard down onto the deck, so they do not drift away in zero gravity. It does not pull players: wear [Magnet Boots](Steering-and-docking#magnetic-boots) for that.

- Crafting: 5 x `#forge:plates/steel`, `ad_astra:etrionic_capacitor`, 2 x `ad_astra:steel_cable`, `ad_astra:engine_frame`. Gives Gravity inducer. Always.
- Crafting: 5 x `#forge:plates/steel`, `create:precision_mechanism`, 2 x `create:electron_tube`, `create:brass_casing`. Gives Gravity inducer. Only with Create.
- Crafting: 5 x `#forge:plates/steel`, `#forge:circuits/advanced`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing`. Gives Gravity inducer. Only with Mekanism.

## Thruster Vent

A grate that a thruster flame passes through. Set vents into the hull in front of the nozzles and the thrusters can fire from inside the ship. The flame still burns and pushes whatever it reaches beyond the vent.

- Crafting: 4 x `#forge:plates/steel`, 4 x `ad_astra:vent`. Gives 4 x Thruster vent. Always.
- Crafting: 4 x `#forge:plates/steel`, 4 x `#forge:ingots/osmium`. Gives 4 x Thruster vent. Only with Mekanism.
- Crafting: 4 x `#forge:plates/steel`, 4 x `create:iron_sheet`. Gives 4 x Thruster vent. Only with Create.

## Magnetic boots

Magnetic boots. Pulls you towards blocks below, useful as artificial gravity in space.

- Crafting: 2 x `#forge:plates/titanium`, `minecraft:iron_boots`, 2 x `ad_astra:steel_cable`. Gives Magnet Boots. Always.
- Crafting: 2 x `#forge:plates/titanium`, `minecraft:iron_boots`, 2 x `create:electron_tube`. Gives Magnet Boots. Only with Create.
- Crafting: 2 x `#forge:plates/titanium`, `minecraft:iron_boots`, 2 x `#forge:circuits/basic`. Gives Magnet Boots. Only with Mekanism.

The boots have a toggle key, "Toggle Magnet Boots" in Controls. With Curios they can sit in a boots slot.

## Default numbers

These are the defaults of the server settings.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `gyro_strength` | `serverconfig/bons_space_program-server.toml` | `[ships.Gyro]` | `350000.0` | Most torque a gyroscope applies on any axis. |
| `gyro_energy_consume_rate` | `serverconfig/bons_space_program-server.toml` | `[ships.Gyro]` | `256` | Gyroscope energy use, in FE per tick. |
| `gyro_limit_speed` | `serverconfig/bons_space_program-server.toml` | `[ships.Gyro]` | `true` | Limits how fast a gyroscope spins the ship. |
| `gyro_max_speed` | `serverconfig/bons_space_program-server.toml` | `[ships.Gyro]` | `80.0` | Spin in radians per second above which gyroscopes only slow the ship's turning. |
| `max_drag` | `serverconfig/bons_space_program-server.toml` | `[ships.Misc]` | `15000.0` | Most force the drag inducer uses to slow a ship. |
| `magnet_block_distance` | `serverconfig/bons_space_program-server.toml` | `[ships.Magnetics]` | `6.0` | Distance in blocks at which magnet blocks act on each other. |
| `magnet_block_max_force` | `serverconfig/bons_space_program-server.toml` | `[ships.Magnetics]` | `50000.0` | Most force one magnet block applies, at a distance of 1 block. |
| `magnet_block_consume_energy` | `serverconfig/bons_space_program-server.toml` | `[ships.Magnetics]` | `0` | Energy a magnet block uses at full power, in FE per tick. |
| `magnet_boot_distance` | `serverconfig/bons_space_program-server.toml` | `[ships.Magnetics]` | `6.0` | Distance in blocks at which magnetic boots pull you down. |
| `magnet_boot_max_force` | `serverconfig/bons_space_program-server.toml` | `[ships.Magnetics]` | `0.08` | Most downward acceleration magnetic boots apply. |
| `gravity_gen_distance` | `serverconfig/bons_space_program-server.toml` | `[ships.Misc]` | `6.0` | Distance in blocks at which a gravity inducer pulls down. |
| `gravity_gen_max_force` | `serverconfig/bons_space_program-server.toml` | `[ships.Misc]` | `0.08` | Most downward acceleration a gravity inducer applies. |
